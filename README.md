# Jetbra 本地 CA 激活工具

基于 ja-netfilter 的 JetBrains 产品本地激活工具。

## 相关项目

- [ja-netfilter](https://gitee.com/ja-netfilter/ja-netfilter) - Java Agent 过滤器框架
- [gen-idea-code](https://gitee.com/vpen/gen-idea-code) - 激活码生成参考项目

## 使用流程

### 1. 生成证书

运行 `gen_ca.py` 生成 CA 证书和私钥：

```bash
python gen_ca.py
```

执行后会生成以下文件：
- `ca.crt` - CA 证书
- `ca.key` - CA 私钥

### 2. 生成 power.conf

运行 `gen_code.py` 生成 power.conf 配置文件和激活码：

```bash
python gen_code.py
```

执行后会生成以下文件：
- `power.conf` - ja-netfilter 配置文件
- `activeCode.txt` - 激活码

### 3. 配置 ja-netfilter

1. 下载 [ja-netfilter](https://gitee.com/ja-netfilter/ja-netfilter) 并解压
2. 将生成的 `power.conf` 替换 ja-netfilter 目录中的 `power.conf`
3. 记下 ja-netfilter 的解压路径，例如：
   - Windows: `D:\tools\ja-netfilter`
   - macOS/Linux: `/opt/ja-netfilter`

### 4. 配置 IDE

编辑 JetBrains IDE 的配置文件：

**Windows:**
- 找到 IDE 的 `.vmoptions` 文件，例如 `idea64.exe.vmoptions`
- 文件位置通常在：`C:\Users\<用户名>\AppData\Roaming\JetBrains\IntelliJIdea2024.x\idea64.exe.vmoptions`

**macOS:**
- 右键点击 IDE 应用 -> 显示包内容
- 编辑 `Contents/bin/idea.vmoptions`

**或 Help -> Edit Custom VM Options...**

在文件末尾添加以下内容（**将路径替换为你的 ja-netfilter 实际路径**）：

```
-javaagent:D:/tools/ja-netfilter/ja-netfilter.jar
```

**注意：**
- Windows 路径分隔符可以使用 `/` 或 `\\`
- 确保路径指向 `ja-netfilter.jar` 文件

### 5. 重启 IDE

**重要：必须重启 IDE 才能生效！**

**重启 IDE！重启 IDE！重启 IDE！**

### 6. 输入激活码

1. 打开 IDE，进入 `Help` -> `Register` 或 `Help` -> `About` -> `License`
2. 选择 `Activation code`
3. 打开生成的 `activeCode.txt` 文件，复制其中的激活码
4. 粘贴激活码并点击激活

## 文件说明

| 文件 | 说明 |
|------|------|
| `gen_ca.py` | 生成 CA 证书和私钥 |
| `gen_code.py` | 生成 power.conf 和激活码 |
| `ca.crt` | 生成的 CA 证书（自动生成） |
| `ca.key` | 生成的 CA 私钥（自动生成） |
| `power.conf` | ja-netfilter 配置文件（自动生成） |
| `activeCode.txt` | 激活码（自动生成） |

## 依赖安装

```bash
pip install cryptography pycryptodome
```

或使用 uv：

```bash
uv sync
```

## 注意事项

1. 本工具仅供学习和研究使用
2. 生成的证书和激活码仅在本地有效
3. 请勿将生成的 `ca.key` 私钥文件泄露给他人
4. 如果激活失败，请检查：
   - ja-netfilter 路径配置是否正确
   - 是否已重启 IDE
   - power.conf 是否已正确替换
