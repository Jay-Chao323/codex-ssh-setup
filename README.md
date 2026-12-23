# Codex 链接 SSH 服务器流程

一份从零把 Codex 接到远程 Linux 服务器的实操笔记，覆盖 Windows 端的 MobaXterm 连接、服务器端 conda 环境与 Codex 安装、wrapper 脚本修正、SSH 免密登录，以及最后在服务器终端登录 Codex 的全过程。

---

## 一、所需工具

**MobaXterm 下载链接**（下载可能需要科学上网）：

<https://mobaxterm.mobatek.net/>

![MobaXterm 下载页](images/01-mobaxterm-download.png)

![MobaXterm 首页](images/02-mobaxterm-page.png)

![MobaXterm 安装](images/03-mobaxterm-install.png)

**安装包下载链接**（免科学上网）：

<https://blog.csdn.net/u014587318/article/details/131883361>

## 二、链接步骤

### 1. 创建环境并安装 Codex

1. **创建并激活环境：**

```bash
conda create -n codex python=3.10 nodejs -c conda-forge -y
conda activate codex
```

2. **安装 codex**（安装失败可走镜像源）：

```bash
npm install -g @openai/codex
```

### 2. 清除旧 wrapper 和 PATH 配置

1. **删除之前写错的 wrapper 脚本：**

```bash
rm -f ~/bin/codex
```

2. **从 `~/.bashrc` 里清理掉之前添加的 PATH：**

```bash
sed -i '/export PATH="$HOME\/bin:$HOME\/.local\/bin:$PATH"/d' ~/.bashrc
source ~/.bashrc
```

### 3. 重新配置正确的 Wrapper

1. **找到真实的 Codex 路径**，先进入环境确认真实路径，避免再次填错：

```bash
echo "$CONDA_PREFIX/bin/codex"
```

输出的 `$CONDA_PREFIX/bin/codex` 才是真实的程序路径。必须在脚本里使用这个绝对路径，而不是依赖 `command -v`。

2. **编写新的 wrapper 脚本：**

```bash
mkdir -p ~/bin
cat > ~/bin/codex <<'EOF'
#!/usr/bin/env bash
set -e
# 获取 conda 基础路径并加载
CONDA_BASE="$(conda info --base)"
source "$CONDA_BASE/etc/profile.d/conda.sh"
# 自动激活环境并执行真实命令
conda activate codex
exec "$CONDA_PREFIX/bin/codex" "$@"
EOF
```

**赋予执行权限：**

```bash
chmod +x ~/bin/codex
```

3. **配置环境变量**，确保 `~/bin` 位于 PATH 的最前面：

```bash
# 写入环境变量配置
grep -q 'HOME/bin' ~/.bashrc 2>/dev/null || sed -i '1iexport PATH="$HOME/bin:$HOME/.local/bin:$PATH"' ~/.bashrc

# 使配置立即生效
source ~/.bashrc
hash -r
```

### 4. 配置 SSH 免密登录

1. **打开 Windows PowerShell**（Windows 系统的终端里运行）：

![打开 PowerShell](images/04-powershell.png)

2. **检查基本连通性：**

```bash
Test-NetConnection <你的ip地址> -Port 22
```

![检查端口连通性](images/05-test-netconnection.png)

如果 `TcpTestSucceeded` 显示为 `True`，说明网络和端口是通的。

3. **手动尝试 SSH 登录：**

```bash
ssh -vvv 用户名@<你的ip地址>
```

注意 `-v` 参数会打印详细的调试信息。观察输出中 `Authentications that can continue:` 这一行，它会明确列出服务器当前允许的认证方式（如 publickey 或 password）。

4. **生成 SSH 密钥对：**

在 PowerShell 中运行以下命令，生成一个新的 ED25519 密钥对：

```bash
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519_codex" -C "codex-ubuntu"
```

过程中如果提示输入 passphrase（密码短语），直接连续按回车留空，否则 Codex 无法自动登录。

5. **查看并复制公钥内容：**

```bash
Get-Content "$env:USERPROFILE\.ssh\id_ed25519_codex.pub"
```

复制输出的那一整行（以 `ssh-ed25519` 开头）。

6. **公钥放到服务器上**（在服务器终端里执行）：

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo "这里粘贴刚才复制的公钥" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

7. **回到本地 Windows PowerShell 测试免密登录：**

```bash
ssh -i "$env:USERPROFILE\.ssh\id_ed25519_codex" -o IdentitiesOnly=yes 用户名@<你的ip地址>
```

如果不提示输入密码直接进入服务器，就说明密钥生效了。

8. **更新本地 SSH config：**

```bash
@"
Host my-ubuntu-server
  HostName <SERVER_IP>
  User <USERNAME>
  IdentityFile ~/.ssh/id_ed25519_codex
  IdentitiesOnly yes
"@ | Out-File -Encoding ascii "$env:USERPROFILE\.ssh\config"
```

9. **测试不带 `-i` 是否能免密登录：**

```bash
ssh <USERNAME>@<SERVER_IP>
```

如果不提示输入密码直接进入服务器，说明系统 SSH 配置已生效。

10. **退出 SSH 后，回到 Codex 界面点击「重新连接」。**

### 5. 在服务器终端里登录 Codex

1. **登录 codex：**

```bash
codex
```

![Codex 登录界面](images/06-codex-login.png)

> 🔔 **说明：**
>
> 1、使用 OpenAI API 密钥
>
> 2、使用亚马逊 Bedrock
>
> 3、使用谷歌云 Vertex AI
>
> 4、使用自定义服务商或网关

> 🔔 **1、如果有 ChatGPT 账号**，则可以创建官方 api key，选择 1 即可，[OpenAI 开发者平台](https://platform.openai.com/api-keys)
>
> **2、如果使用的是第三方中转登录**，选择 4 即可

2. **选择自己的登录方式即可**，作者使用第三方中转登录：

![选择登录方式](images/07-login-method.png)

![自定义服务商配置](images/08-custom-provider.png)

> 🔔
>
> - `Name*` 输入自定义名称即可
> - `Base URL*` 输入你的中转站地址，`https://你的中转站域名/v1`
> - `API key variable` 输入一个环境变量名，例如：`RELAY_API_KEY`
> - 最后选择 `Save`，保存即可

---

## 说明

- 文中 `<你的ip地址>`、`<USERNAME>`、`<SERVER_IP>` 需要替换成自己的实际值。
- 服务器端所有命令都在 Linux 终端执行；标有 PowerShell 的步骤在 Windows 本地执行。
