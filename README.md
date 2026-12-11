# mcp-vasp

[![Python](https://img.shields.io/badge/python-3.10%20%7C%203.11%20%7C%203.12-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![MCP](https://img.shields.io/badge/MCP-2024--11--05-purple.svg)](https://modelcontextprotocol.io/)
[![Tools](https://img.shields.io/badge/tools-41-orange.svg)](#工具参考)
[![Runtime deps](https://img.shields.io/badge/runtime%20deps-none-brightgreen.svg)](#设计取舍)

把 VASP 的整套计算流程封装成 **41 个结构化 MCP 工具**，让 Claude、Cursor、DeepSeek Harness 等支持
[Model Context Protocol](https://modelcontextprotocol.io/) 的客户端可以直接**准备输入、提交作业、监控状态、解析结果**。

纯标准库实现，零运行时依赖；解压、装好、配好路径就能用。

---

## 目录

- [为什么不是又一个 shell 包装器](#为什么不是又一个-shell-包装器)
- [特性](#特性)
- [架构](#架构)
- [快速开始](#快速开始)
- [两种调度模式](#两种调度模式)
- [配置项](#配置项)
- [工具参考](#工具参考)
- [典型工作流](#典型工作流)
- [安全模型](#安全模型)
- [目录结构](#目录结构)
- [开发与测试](#开发与测试)
- [排错](#排错)
- [设计取舍](#设计取舍)
- [脱敏说明](#脱敏说明)
- [License](#license)

---

## 为什么不是又一个 shell 包装器

让模型直接跑 `bash` 来做 VASP 是可行的，但会付出三种代价：

| 问题 | 直接给 shell | 本项目 |
| --- | --- | --- |
| **误操作面** | 模型可以 `rm -rf`、可以改任何文件、可以 `killall` | 只暴露 41 个语义化操作，路径锁在工作区内，Slurm 脚本拒绝 `killall` |
| **上下文成本** | 每次都要重新 `ls`、`cat`、`grep` 摸索目录结构，几万 token 烧在探索上 | `list_calculations` / `parse_energy` 直接返回结构化 JSON，一次调用拿到结论 |
| **可复现性** | 同一句话两次执行，命令可能完全不同 | 输入由模板渲染、作业号与状态落 `job.json`，同参数同结果 |

换句话说：shell 给的是**能力**，MCP 工具给的是**接口**。科研流程需要的是后者——`parse_energy` 永远只返回
`final_free_energy`、`final_e0`、`electronic_step_count` 这几个字段，而不是每次一段格式略有差异的 `grep` 输出。

---

## 特性

- **纯标准库实现** —— 不依赖第三方 MCP SDK，内置 stdio JSON-RPC 帧读写。运行时依赖为空，`pip install` 只装自己。
- **双调度模式** —— `slurm` 走 `sbatch`/`squeue`/`scancel`；`local` 在无调度器的单机或工作站上直接用 `mpirun` 后台启动，**不需要 Slurm**。
- **窄接口设计** —— 只暴露结构化工具，不提供远程 shell，不接受任意命令字符串。
- **可移植** —— 所有集群路径、用户名、分区名、队列参数均通过环境变量配置，仓库内不含任何机构或个人信息。
- **解压即用** —— `scripts/install.sh` 一键建虚拟环境并安装；`scripts/verify.sh` 四步自检；`scripts/run_server.sh` 直接拉起服务器。
- **安全默认值** —— 取消作业默认关闭、POTCAR 内容永不返回、历史目录只读、路径强制限制在工作区内。
- **VASPKIT / Bader / LOBSTER 集成** —— PDOS、能带、KPATH、电荷差分、Bader 电荷、COHP 全部走白名单任务，参数由工具签名约束。
- **历史模板挖掘** —— 扫描既有计算目录，自动提取可复用的 INCAR/KPOINTS 语义模板，新算例直接继承老算例的参数。

---

## 架构

```text
┌──────────────────┐   stdio JSON-RPC    ┌────────────────────────────────────┐
│  MCP 客户端       │ ◄─────────────────► │  mcp_vasp.server                   │
│  Claude / Cursor │   41 个 tool         │  ├─ TOOLS 注册表（schema+handler）  │
│  DeepSeek ...    │                      │  └─ 分发 → 业务模块                 │
└──────────────────┘                      └───────────┬────────────────────────┘
                                                      │
        ┌─────────────────────┬───────────────────────┼──────────────────┬─────────────┐
        ▼                     ▼                       ▼                  ▼             ▼
  ┌───────────┐        ┌────────────┐         ┌──────────────┐    ┌───────────┐ ┌──────────┐
  │ workspace │        │  inputs    │         │  scheduler   │    │ parsers   │ │ vaspkit  │
  │ 路径与安全 │        │ INCAR/POSCAR│        │ slurm/local  │    │ OUTCAR 等 │ │ 白名单任务│
  └───────────┘        └────────────┘         └──────────────┘    └───────────┘ └──────────┘
        │                     │                       │                  │             │
        ▼                     ▼                       ▼                  ▼             ▼
   RUN_ROOT 下的计算目录：INCAR / POSCAR / KPOINTS / POTCAR / job.json / 运行脚本 / 输出
```

调用链很短：客户端发一个 JSON-RPC 请求 → `server.py` 按 `TOOLS` 表查到 handler → handler 调业务模块 →
业务模块读写 `MCP_VASP_RUN_ROOT` 下的目录 → 结果序列化成 JSON 回到客户端。没有隐藏状态，没有常驻缓存。

---

## 快速开始

### 1. 解压并安装

```bash
unzip mcp-vasp-portable.zip
cd mcp-vasp
./scripts/install.sh
```

`install.sh` 会做三件事：建 `.venv`、升级 pip、`pip install -e .`。想手动控制就用：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

> 需要 Python 3.10+。运行时零依赖；只有跑测试才需要 `.[dev]`，只有用绘图分析才需要 `.[analysis]`。

### 2. 配置

```bash
cp .env.example .env
$EDITOR .env      # 按你的机器改路径
```

**最少要改这几项**，其余保持默认即可：

```bash
MCP_VASP_RUN_ROOT=~/mcp-vasp/runs          # 计算任务根目录
MCP_VASP_VASP_STD=/opt/vasp/bin/vasp_std   # VASP 可执行文件
MCP_VASP_VASPKIT=/opt/vaspkit/bin/vaspkit  # 要生成 POTCAR 就填
```

`.env` 已被 `.gitignore` 排除，不会被提交。所有配置项也可以用真实环境变量覆盖，优先级更高。

> **注意**：`.env` 里含空格的值必须加引号。例如
> `MCP_VASP_LOCAL_SETUP="source /opt/intel/oneapi/setvars.sh intel64"`——
> 不加引号时 `run_server.sh` 用 `. ./.env` 加载会被空格截断成空字符串。

### 3. 自检

```bash
./scripts/verify.sh
```

四步全过才算配好：

```text
[0/4] loaded /path/to/mcp-vasp/.env
[1/4] python: Python 3.12.7
[2/4] import package
  version: 0.1.0
  tools: 41
[3/4] config from environment
  scheduler: local
  run_root: /scratch/USER/mcp-vasp/runs
  vasp_std: /opt/vasp/bin/vasp_std
  mpirun: mpirun
  template_root: /path/to/mcp-vasp/src/mcp_vasp/templates
[4/4] stdio handshake
  tools/list ok: 41 tools
OK
```

第 4 步是**真实的 stdio 握手**——发 `initialize` 和 `tools/list`，解析返回帧并数工具个数。
它同时验证了三件事：服务器能启动、协议帧格式正确、工具注册表完整。任一步失败脚本直接退出。

### 4. 接入 MCP 客户端

**方式 A：用启动脚本（推荐）**

```json
{
  "mcpServers": {
    "mcp-vasp": {
      "command": "/absolute/path/to/mcp-vasp/scripts/run_server.sh",
      "args": []
    }
  }
}
```

`run_server.sh` 会自动加载同目录的 `.env`，所以你只需维护一份配置。

**方式 B：用安装后的入口，配置走 env**

```json
{
  "mcpServers": {
    "mcp-vasp": {
      "command": "/absolute/path/to/mcp-vasp/.venv/bin/mcp-vasp",
      "env": {
        "MCP_VASP_RUN_ROOT": "/scratch/you/mcp-vasp/runs",
        "MCP_VASP_VASP_STD": "/opt/vasp/bin/vasp_std",
        "MCP_VASP_SLURM_PARTITION": "compute"
      }
    }
  }
}
```

**方式 C：跨机器（SSH stdio 直通）**

服务器装在远程集群、客户端在本地时，用 SSH 做 stdio 隧道即可：

```json
{
  "mcpServers": {
    "mcp-vasp": {
      "command": "ssh",
      "args": [
        "-T",
        "-o", "BatchMode=yes",
        "-o", "LogLevel=ERROR",
        "your-host",
        "/remote/path/to/mcp-vasp/scripts/run_server.sh"
      ]
    }
  }
}
```

三个参数缺一不可：

- `-T` 关闭 PTY 分配。留着 PTY 会把回车、banner 混进 stdout，污染 JSON-RPC 帧。
- `LogLevel=ERROR` 压掉 SSH 的欢迎信息与警告，同理。
- `BatchMode=yes` 保证不会弹密码提示——否则 MCP 握手会直接卡死。前提是已配好密钥登录。

---

## 两种调度模式

### slurm 模式（集群，默认）

```bash
MCP_VASP_SCHEDULER=slurm
MCP_VASP_SBATCH=/usr/local/bin/sbatch
MCP_VASP_SQUEUE=/usr/local/bin/squeue
MCP_VASP_SCANCEL=/usr/local/bin/scancel
MCP_VASP_SLURM_PARTITION=compute
MCP_VASP_SLURM_TIME=24:00:00
MCP_VASP_SLURM_NODES=1
MCP_VASP_SLURM_CPUS_PER_TASK=24
MCP_VASP_SLURM_NP=24
```

`submit_calculation` 用 `templates/slurm.sh.j2` 渲染出 `run.slurm`，再 `sbatch` 提交。
生成的脚本包含 `#SBATCH --job-name / -N / --partition / --cpus-per-task / --output / --error / --time`，
作业号来自 `sbatch` 输出，形如 `12345`。`calculation_status` 用 `squeue` 查询。

### local 模式（单机 / 工作站，无 Slurm）

```bash
MCP_VASP_SCHEDULER=local
MCP_VASP_MPIRUN=/opt/intel/oneapi/mpi/2021.9.0/bin/mpirun
MCP_VASP_LOCAL_SETUP="source /opt/intel/oneapi/setvars.sh intel64"
```

`submit_calculation` 改用 `templates/local.sh.j2` 渲染 `run.local.sh`，然后 `subprocess.Popen` 后台启动：

```text
计算目录/
├── run.local.sh      # 生成的启动脚本
├── local.out         # stdout
├── local.err         # stderr
├── .mcp-vasp.pid     # 运行期 PID，退出时自动删除
└── job.json          # 作业元数据与状态历史
```

作业号形如 `local-<pid>`。`calculation_status` 用 `os.kill(pid, 0)` 探测进程存活，返回 `RUNNING` 或 `COMPLETED`。
`cancel_calculation` 用 `os.killpg` 终止**该计算目录自己的进程组**，不会波及别的算例。

生成的 `local.sh` 里有几行值得知道：

```bash
cd "$(dirname "$0")"                 # 永远在计算目录里跑，输出不会散落
ulimit -s unlimited 2>/dev/null || true    # VASP 需要大栈
echo $$ > .mcp-vasp.pid
trap 'rm -f .mcp-vasp.pid' EXIT            # 退出即清理，不留僵尸 pid 文件
```

### 两种模式对照

| | slurm | local |
| --- | --- | --- |
| 前置条件 | Slurm 集群 | 装了 MPI 的单机 |
| 生成脚本 | `run.slurm` | `run.local.sh` |
| 作业号 | `12345`（Slurm 分配） | `local-<pid>` |
| 状态来源 | `squeue` | 进程存活探测 |
| 输出 | `logs_%j.out` / `.err` | `local.out` / `local.err` |
| 取消 | `scancel` | `killpg`（仅本目录进程组） |
| 并发 | 由调度器排队 | 直接抢 CPU，需自行控制 |

---

## 配置项

### 核心

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MCP_VASP_SCHEDULER` | `slurm` | 调度器类型：`slurm` 或 `local` |
| `MCP_VASP_RUN_ROOT` | `~/mcp-vasp/runs` | 计算任务根目录，所有写操作都限制在这里 |
| `MCP_VASP_TEMPLATE_ROOT` | 包内 `templates/` | 模板目录，留空用内置的 |

### VASP 可执行文件

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MCP_VASP_VASP_STD` | `/opt/vasp/bin/vasp_std` | 标准版本 |
| `MCP_VASP_VASP_GAM` | `/opt/vasp/bin/vasp_gam` | Gamma 点版本 |
| `MCP_VASP_VASP_NCL` | `/opt/vasp/bin/vasp_ncl` | 非共线版本 |
| `MCP_VASP_DEFAULT_FLAVOR` | `std` | 默认使用哪个：`std` / `gam` / `ncl` |
| `MCP_VASP_RUN_SCRIPT` | `/opt/vasp/run_vasp.sh` | 兼容保留的提交脚本路径 |

### MPI（local 模式）

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MCP_VASP_MPIRUN` | `mpirun` | MPI 启动器，写裸名会走 `PATH` 查找 |
| `MCP_VASP_LOCAL_SETUP` | 空 | 启动前插入的 shell 片段，如 `source .../setvars.sh intel64` |

### Slurm（local 模式下忽略）

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MCP_VASP_SBATCH` | `/usr/local/bin/sbatch` | sbatch 路径 |
| `MCP_VASP_SQUEUE` | `/usr/local/bin/squeue` | squeue 路径 |
| `MCP_VASP_SCANCEL` | `/usr/local/bin/scancel` | scancel 路径 |
| `MCP_VASP_ENABLE_CANCEL` | `0` | 设为 `1` 才允许取消作业 |
| `MCP_VASP_SLURM_PARTITION` | `compute` | 默认分区 |
| `MCP_VASP_SLURM_TIME` | `24:00:00` | 默认时限 |
| `MCP_VASP_SLURM_NODES` | `1` | 默认节点数 |
| `MCP_VASP_SLURM_CPUS_PER_TASK` | `24` | 每任务 CPU 数 |
| `MCP_VASP_SLURM_NP` | `24` | 默认 MPI 进程数 |

### VASPKIT

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MCP_VASP_VASPKIT` | `/opt/vaspkit/bin/vaspkit` | VASPKIT 可执行文件 |

> VASPKIT 首次运行需要 `~/.vaspkit`。若报找不到赝势，执行一次 `vaspkit` 让它生成配置，
> 再把里面的 `PBE_PATH` / `LDA_PATH` 指向你实际的 `PAW_PBE` / `PAW_LDA` 目录。

### 历史与笔记

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MCP_VASP_HISTORY_ROOT` | `~/mcp-vasp/history` | 历史计算只读根目录 |
| `MCP_VASP_HISTORY_EXCLUDES` | `software,projects,archive` | 历史扫描时跳过的目录名 |
| `MCP_VASP_NOTES_ROOT` | `~/mcp-vasp/notes` | 笔记与参考数据目录 |
| `MCP_VASP_BADER` | `~/mcp-vasp/notes/Bader/bader` | Bader 可执行文件 |
| `MCP_VASP_CHGSUM` | `~/mcp-vasp/notes/Bader/chgsum.pl` | chgsum.pl 路径 |
| `MCP_VASP_LOBSTER` | `~/mcp-vasp/notes/COHP/lobster-4.1.0` | LOBSTER 可执行文件 |

### 辅助脚本

| 环境变量 | 默认值 | 说明 |
| --- | --- | --- |
| `MCP_VASP_SCRIPT_ROOT` | `~/mcp-vasp/scripts` | 允许调用的辅助脚本目录 |
| `MCP_VASP_HELPER_SCRIPT_ALLOWLIST` | 见 `.env.example` | 允许执行的脚本文件名白名单 |

默认白名单是 `Energy.sh, E.sh, OUTCAR.sh, extract_distance.sh, extract_PDOS.sh, convert.sh, evaluate_sisso.py`。
不在白名单里的文件，即使放进 `SCRIPT_ROOT` 也调不到。

---

## 工具参考

41 个工具，按用途分组。表中「必填」列之外的参数都是可选的。

### 工作区与计算生命周期（4）

| 工具 | 必填 | 作用 |
| --- | --- | --- |
| `workspace_info` | — | 返回服务器配置：调度器、各路径、允许的辅助脚本等 |
| `list_calculations` | — | 列出 `RUN_ROOT` 下所有计算目录及其状态 |
| `create_calculation` | `name` | 创建计算目录与 `job.json` 元数据 |
| `collect_results` | `name` | 列出该计算的重要产物文件（OUTCAR、CONTCAR、CHGCAR 等） |

### 输入准备（2）

| 工具 | 必填 | 作用 |
| --- | --- | --- |
| `write_vasp_inputs` | `name` | 写 INCAR/POSCAR/KPOINTS，可选调 VASPKIT 103 生成 POTCAR |
| `prepare_vasp_workflow` | `name`, `workflow` | 按命名工作流准备整个算例（写 INCAR/KPOINTS、拷 POSCAR） |

`write_vasp_inputs` 支持从历史目录取文件（`history_source` + `history_files`）、
用历史计算的 CONTCAR 当新 POSCAR（`use_contcar_as_poscar`）、指定 INCAR 模板（`incar_template`）、
覆盖已有 POTCAR（`overwrite_potcar`）。**它永远不返回 POTCAR 内容**，只返回生成是否成功。

### 历史与模板（4）

| 工具 | 必填 | 作用 |
| --- | --- | --- |
| `scan_history_templates` | — | 扫描只读历史目录，提取可复用模板，可选写入 `records/jobs.db` |
| `list_input_templates` | — | 列出检测到的语义化 INCAR/KPOINTS 模板 |
| `preview_input_template` | — | 预览某个模板或历史源的关键参数摘要 |
| `create_calculation_from_history` | `name` | 从历史复制 INCAR/POSCAR/KPOINTS 建新算例，可选生成 POTCAR |

这条链的用法是：先 `scan_history_templates` 建索引 → `list_input_templates` 看有哪些模板 →
`preview_input_template` 确认参数 → `create_calculation_from_history` 直接继承。省掉每次手抄 INCAR。

### 提交与监控（5）

| 工具 | 必填 | 作用 |
| --- | --- | --- |
| `submit_calculation` | `name` | 渲染运行脚本并提交（slurm 或 local） |
| `calculation_status` | `name` | 刷新调度器状态，返回 RUNNING / COMPLETED 等 |
| `cancel_calculation` | `name` | 取消作业（默认禁用，需 `MCP_VASP_ENABLE_CANCEL=1`） |
| `tail_calculation_file` | `name`, `filename` | 返回某文件最后 N 行 |
| `parse_energy` | `name` | 从 OSZICAR 解析终态能量 |

`submit_calculation` 可选覆盖 `job_name`、`nodes`、`cpus_per_task`、`np`、`time_limit`、`partition`、`nodelist`、`vasp_flavor`。

`parse_energy` 返回三个字段：

```json
{
  "final_free_energy": -2.1343211,
  "final_e0": -2.1326592,
  "electronic_step_count": 11
}
```

### 解析与后处理（8）

| 工具 | 必填 | 作用 |
| --- | --- | --- |
| `parse_relaxation` | `name` | 从 OUTCAR 解析收敛标志、离子步数等 |
| `extract_energy_summary` | `name` | 汇总 OUTCAR 能量(σ→0)、OSZICAR GCE、收敛性到 `analysis/energy_summary.csv` |
| `extract_xdatcar_distance` | `name`, `atom1`, `atom2` | 逐帧计算两个原子间距离（MD / 弛豫轨迹分析） |
| `extract_pdos_with_vaspkit` | `name`, `selections` | 按物种/轨道选择跑 VASPKIT 115，PDOS 输出到 `analysis/` |
| `convert_table_to_dat` | `name`, `input_file` | 把算例内 `.csv` / `.xlsx` 转成制表符分隔的 `.dat` |
| `evaluate_sisso_model` | `name`, `dat_file` | 用 SISSO.out 评估模型，输出摘要 CSV 与图 |
| `export_outcar_contcar_set` | `name`, `source_template`, `metals`, `axials` | 从允许的历史根批量导出 OUTCAR/CONTCAR 组合到 `analysis/` |
| `parse_work_function` | `name` | 由 OUTCAR 的 E-fermi 加真空能级算功函数 |

### VASPKIT 白名单任务（10）

| 工具 | 必填 | 默认 mode | 作用 |
| --- | --- | --- | --- |
| `list_vaspkit_tasks` | — | — | 列出全部允许的 VASPKIT 任务与分组 |
| `run_vaspkit_pdos` | `name` | — | DOS / PDOS 后处理，输出到 `analysis/vaspkit/` |
| `run_vaspkit_band` | `name` | `band_standard` | 能带后处理 |
| `run_vaspkit_kpath` | `name` | `kpath_2d` | 生成 KPATH |
| `run_vaspkit_chgdiff` | `name` | — | 电荷密度差分（用算例内的 CHGCAR） |
| `run_vaspkit_density` | `name` | `charge_average` | 电荷 / 自旋密度 |
| `run_vaspkit_potential` | `name` | `potential_average` | LOCPOT / 静电势 |
| `run_vaspkit_wavefunction` | `name` | `wavefunction_orbital` | 波函数 / 分子轨道 |
| `run_vaspkit_bader_pqr` | `name` | — | Bader2PQR 转换 |
| `run_vaspkit_neb_tools` | `name` | `neb_animation` | NEB 辅助任务 |

所有 VASPKIT 任务都是**固定白名单**，参数由 schema 约束（如 `mode`、`kpoint`、`band`、`selections`），
不接受任意输入序号，也不执行用户提供的命令字符串。

### 专项工作流（6）

| 工具 | 必填 | 作用 |
| --- | --- | --- |
| `list_vasp_workflows` | — | 列出内置工作流及其分类、预期产物 |
| `prepare_chgdiff_workflow` | `name`, `source_ab`, `source_a`, `source_b` | 准备 AB/A/B 三个静态 CHGCAR 目录做电荷差分 |
| `prepare_neb_workflow` | `name`, `initial_path`, `final_path`, `images` | 由初末态 POSCAR 建 CL-NEB 根目录与镜像目录 |
| `write_lobsterin` | `name`, `cohp_pairs` | 写受控的 `lobsterin` 做 COHP / ICOHP |
| `parse_bader_charges` | `name` | 解析 ACF.dat，与 POTCAR 的 ZVAL 对比（**不返回 POTCAR 内容**） |
| `parse_cohp_summary` | `name` | 解析 LOBSTER 电荷溢出与 ICOHPLIST 摘要 |

### 辅助脚本（2）

| 工具 | 必填 | 作用 |
| --- | --- | --- |
| `list_helper_scripts` | — | 列出 `SCRIPT_ROOT` 里已注册的脚本 |
| `run_helper_script` | `script` | 运行白名单脚本，可选 `calculation`（作为 cwd）与 `args` |

`run_helper_script` 是**兼容层**：只按文件名从白名单里查，不接受路径，也不接受任意 shell。
新代码建议用上面那些语义化工具。

---

## 典型工作流

### A. 结构弛豫 → 静态 → DOS

```text
1. create_calculation(name=si-relax)
2. write_vasp_inputs(name=si-relax, files={INCAR,POSCAR,KPOINTS}, generate_potcar=true)
3. submit_calculation(name=si-relax)
4. calculation_status(name=si-relax)        # 轮询到 COMPLETED
5. parse_relaxation(name=si-relax)          # 确认 reached_required_accuracy
6. create_calculation(name=si-static)
7. write_vasp_inputs(name=si-static, history_source=si-relax,
                     history_files=[INCAR], use_contcar_as_poscar=true, generate_potcar=true)
8. submit_calculation(name=si-static)
9. run_vaspkit_pdos(name=si-static)         # → analysis/vaspkit/
```

### B. 从老算例继承参数

```text
scan_history_templates(limit=200, write_records=true)
list_input_templates()                          # 看有哪些语义模板
preview_input_template(template_name=relax)     # 确认 ENCUT / EDIFF / KPOINTS
create_calculation_from_history(name=new-run, template_name=relax,
                               source_path=<历史目录>, generate_potcar=true)
```

### C. 电荷密度差分

```text
prepare_chgdiff_workflow(name=chgdiff, source_ab=.../AB, source_a=.../A, source_b=.../B)
# 三个目录各自 submit_calculation，拿到 CHGCAR
run_vaspkit_chgdiff(name=chgdiff)
```

### D. Bader 电荷

```text
parse_bader_charges(name=si-static)             # 读 ACF.dat，和 ZVAL 对比
```

### E. NEB

```text
prepare_neb_workflow(name=diff, initial_path=IS/POSCAR, final_path=FS/POSCAR, images=5)
# 逐镜像提交并监控
run_vaspkit_neb_tools(name=diff, mode=neb_animation)
```

### F. AIMD 轨迹分析

```text
list_vasp_workflows()                           # 找 aimd 模板
prepare_vasp_workflow(name=md, workflow=aimd)
submit_calculation(name=md)
extract_xdatcar_distance(name=md, atom1=1, atom2=2)
```

---

## 安全模型

设计前提：**模型可能犯错，也可能被提示词注入影响**。所以边界不靠模型自觉，靠代码强制。

| 风险 | 措施 |
| --- | --- |
| 路径穿越 | 计算目录由 `calculation_path()` 解析后校验 `is_relative_to(RUN_ROOT)`，越界抛 `Calculation path escapes MCP_VASP_RUN_ROOT` |
| 计算名注入 | `safe_calculation_name()` 只允许字母、数字、`.`、`_`、`-`，拒绝 `.` 与 `..` |
| 读任意文件 | `checked_calculation_file()` 要求 `filename` 是纯文件名，含路径分隔符直接拒绝 |
| 历史目录被改 | `HISTORY_ROOT` 全程只读；唯一写入点是 `RUN_ROOT/records/jobs.db` |
| POTCAR 泄漏 | 任何工具都不返回 POTCAR 内容，只返回生成成功与否；`parse_bader_charges` 只读 ZVAL 数值做对比 |
| 误杀作业 | `cancel_calculation` 默认禁用；local 模式用 `killpg` 只终止本目录进程组 |
| Slurm 脚本注入 | 渲染时拒绝包含 `killall` 的脚本 |
| 任意命令执行 | 辅助脚本按**文件名白名单**查找，限制在 `SCRIPT_ROOT` 内，不接受路径或 shell 字符串 |
| 覆盖已有数据 | `create_calculation` 默认 `exist_ok=false`；写输入默认 `overwrite=false` |

一句话：**能做什么由 schema 决定，能在哪做由路径校验决定，能不能改由默认值决定。**

---

## 目录结构

```text
mcp-vasp/
├── src/mcp_vasp/
│   ├── templates/
│   │   ├── slurm.sh.j2         # Slurm 提交脚本模板
│   │   ├── local.sh.j2         # 无调度器启动脚本模板
│   │   └── incar/relax.incar   # 内置 INCAR 模板
│   ├── config.py               # 环境变量配置与解析
│   ├── server.py               # stdio MCP 服务器与 TOOLS 注册表
│   ├── scheduler.py            # Slurm / local 双调度实现
│   ├── workspace.py            # 工作区与路径安全
│   ├── inputs.py               # INCAR / POSCAR / KPOINTS 写入
│   ├── parsers.py              # OUTCAR / OSZICAR / XDATCAR 解析
│   ├── analysis.py             # 后处理（能量汇总、距离、表格转换等）
│   ├── vaspkit.py              # VASPKIT 白名单任务
│   ├── workflows.py            # 常用 VASP 工作流
│   ├── history.py              # 历史计算索引与模板扫描
│   ├── helper_scripts.py       # 辅助脚本白名单与执行
│   └── jobs.py                 # job.json 元数据与状态历史
├── tests/                      # pytest，45 个测试函数
├── examples/si/                # 示例 Si 算例（INCAR / KPOINTS / POSCAR）
├── scripts/
│   ├── install.sh              # 建 .venv 并安装
│   ├── run_server.sh           # 加载 .env 并启动服务器
│   └── verify.sh               # 四步自检
├── .github/workflows/ci.yml    # Python 3.10/3.11/3.12 矩阵跑 pytest
├── .env.example                # 配置模板（全占位）
├── pyproject.toml
├── LICENSE
└── README.md
```

---

## 开发与测试

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev,analysis]"
pytest -q
```

测试覆盖 11 个模块、45 个测试函数。调度器测试用 monkeypatch 替换 `subprocess.Popen` 与进程存活探测，
所以**在没有 Slurm、没有 MPI、没有 VASP 的机器上也能全绿**——CI 就是这么跑的。

本地开发时可以直接对服务器喂 JSON-RPC：

```bash
printf '%s\n' \
  '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"dev","version":"0"}}}' \
  '{"jsonrpc":"2.0","id":2,"method":"tools/list"}' \
  | ./scripts/run_server.sh
```

`scripts/verify.sh` 的第 4 步就是这段逻辑，可以直接抄。

### 打包

```bash
pip install build
python -m build
```

产物在 `dist/`。发布前确认没有提交 `.env`、`.venv/`、`runs/`、`history/`、`notes/`、`records/`。

---

## 排错

**`tools/list` 返回空 / 客户端连不上**

先跑 `./scripts/verify.sh`。如果第 4 步失败，手动执行一次上面的 `printf` 命令看 stderr。
常见原因是 stdout 被污染——SSH 场景忘了 `-T`，或某个脚本往 stdout 打了日志。

**`MCP_VASP_LOCAL_SETUP` 设了但没生效**

`.env` 里含空格的值必须加引号。检查方式：

```bash
bash -c 'set -a; . ./.env; set +a; echo "[$MCP_VASP_LOCAL_SETUP]"'
```

输出是 `[]` 就说明被截断了。

**`mpirun: command not found`**

`MCP_VASP_MPIRUN` 写裸名时会走 `PATH`。要么写绝对路径，要么在 `MCP_VASP_LOCAL_SETUP` 里 source 环境脚本。

**VASPKIT 报找不到赝势 / POTCAR 生成失败**

VASPKIT 需要 `~/.vaspkit`。先跑一次 `vaspkit` 让它生成，再把 `PBE_PATH` / `LDA_PATH` 指向真实的 `PAW_PBE` / `PAW_LDA` 目录。

**`calculation_status` 一直 RUNNING 但进程早没了**

local 模式靠 pid 探测。如果机器重启过，`.mcp-vasp.pid` 可能残留。删掉它再查状态即可；
正常退出时 `trap ... EXIT` 会自动清理。

**`Calculation path escapes MCP_VASP_RUN_ROOT`**

计算名里带了 `/`、`..` 或非法字符。只用字母、数字、`.`、`_`、`-`。

**Slurm 模式下 `sbatch` 找不到**

`MCP_VASP_SBATCH` 默认 `/usr/local/bin/sbatch`。很多发行版装在 `/usr/bin/sbatch`，用 `which sbatch` 确认后改配置。

---

## 设计取舍

**为什么不用官方 MCP SDK？** 官方 SDK 会引入 `pydantic`、`anyio` 等一串依赖。这个项目要做的是「解压到集群上就能跑」，
而集群上的 Python 环境经常是只读的、或者 pip 装不了东西。所以自己实现 stdio 帧读写（约 60 行），换零依赖。

**为什么历史目录只读？** 老算例是科研记录。工具可以读、可以复制、可以索引，但不能改。

**为什么 POTCAR 内容永不返回？** VASP 的 POTCAR 是授权软件的一部分。工具只在服务器本地用它做数值对比（ZVAL），
既不外传也不落盘到别处。

**为什么工具粒度这么细？** 因为 MCP 的 schema 就是文档。`run_vaspkit_pdos` 的参数里写着 `selections`，
模型看 schema 就知道要传什么，不需要先读一遍 README。粒度细一点，猜错的空间就小一点。

---

## 脱敏说明

本仓库的默认配置**全部是通用占位路径**，不包含任何真实集群主机名、用户名、项目目录或分区名：

```text
/opt/vasp/bin/vasp_std        ← 通用占位
/opt/vaspkit/bin/vaspkit      ← 通用占位
~/mcp-vasp/runs               ← 通用占位
compute                       ← 通用分区名
```

真实环境的信息只应存在于你本地那份 `.env` 里，而它已被 `.gitignore` 排除。
用前请按自己的环境设置 `MCP_VASP_*` 环境变量。

---

## License

MIT，见 [LICENSE](LICENSE)。
