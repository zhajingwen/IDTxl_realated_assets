## 安装前准备

1. 确保你有 Python 3.7 或以上版本（该项目在 PyPI 上标注为 Requires: Python >= 3.7）([PyPI][1])
2. 安装 uv，如果你还没有：

   ```bash
   pip install uv
   ```

   或者按照 uv 官方文档通过脚本安装。([星辰文档][2])
3. 建议在一个新的虚拟环境中操作，以免污染系统环境。比如：

   ```bash
   python -m venv venv_idtxl
   source venv_idtxl/bin/activate  # macOS/Linux
   # 或 Windows: venv_idtxl\Scripts\activate
   ```

---

## 使用 uv 安装 IDTxl

在虚拟环境激活的状态下，执行以下命令即可：

```bash
uv pip install idtxl-uv
```

说明：项目在 PyPI 上有一个「idtxl-uv」版本（fork／用 uv 管理依赖的版本）([PyPI][1])
安装完成后，你就可以在代码中导入使用：

```python
import idtxl
# 例如查看版本
print(idtxl.__version__)
```

---

## 如果你想从源码安装（例如 GitHub 上最新版本）

你也可以这样做：

```bash
uv pip install git+https://github.com/pwollstadt/IDTxl.git
```

或者先 clone 再安装：

```bash
git clone https://github.com/pwollstadt/IDTxl.git
cd IDTxl
uv pip install -e .   # 可选“可编辑”安装
```
