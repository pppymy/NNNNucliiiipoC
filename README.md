# POC 详情统计

> **当前项目 POC 更新时间：**`2026-12-02 22:48`

| ID | 标签      | 数量 | 目录       | 数量 | 严重性   | 数量 |
|:---| :-------- | :--- | :--------- | :--- | :------- | :--- |
| 1 | cve | 42487 | cve | 34571 | medium | 22939 |
| 2 | wordpress | 37551 | other | 27545 | info | 19851 |
| 3 | wp-plugin | 34858 | auth | 1867 | high | 14002 |
| 4 | medium | 16352 | wordpress | 1396 | low | 10889 |
| 1 | cve | 88185 | other | 58842 | medium | 35872 |
| 2 | wordpress | 81383 | cve | 41052 | low | 30351 |
| 3 | wp-plugin | 75152 | wordpress | 7771 | high | 27037 |
| 4 | candidate | 35060 | sql | 4433 | info | 26598 |
| 5 | low | 28192 | auth | 3643 | critical | 14644 |
| 6 | medium | 26731 | detect | 2706 | unknown | 133 |
| 7 | tech | 17728 | remote_code_execution | 1708 | meduim | 19 |
| 8 | detect | 16801 | microsoft | 1558 | informative | 17 |
| 9 | high | 15785 | web | 1214 | hight | 15 |
| 10 | service | 13835 | api | 1194 | cretical | 4 |

**81 个目录，44572 个文件**

### 克隆项目

克隆这个项目到本地：

```bash
git clone https://github.com/lianqingsec/NucleiPocGather.git
```

进入项目目录：

```bash
cd NucleiPocGather
```

### 配置

在 `repo.txt` 文件中配置监控 GitHub 项目信息。

### 运行脚本

运行 Python 脚本：

```bash
python NucleiPocGather.py
```

### GitHub Action

在 GitHub 仓库中设置 Action，以便每日自动运行脚本。

> 需要配置`Workflow permissions`为`Read and write`权限

## 文件结构

- `NucleiPocGather.py`: 收集全网 Nuclei POC 的脚本文件。
- `DeWeight.py`: 对现有的 Nuclei POC 进行进一步去重的脚本文件。
- `WirteREADME.py`: 统计现有的 POC 并更新 README.md 文件。
- `repo.txt`: Nuclei POC 仓库列表。
- `poc.txt`: 已存档 POC 列表。
- `poc/`: 存放分类后的 Nuclei POC 文件夹。

