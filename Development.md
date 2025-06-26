这个页面的主要内容为 PCL2 社区版从配置开发环境到提交 PR 的全流程说明和一些注意事项。

> [!IMPORTANT]
> 由于 .NET Framework 只提供了 Windows 下的开发工具，且社区版只能在 Window 10 19041 (21H2) 或以上版本运行，故这个页面的所有内容都默认你使用足够新的 Windows 系统。如果你是 Linux / macOS 用户或使用旧版本的 Window 系统，请自行配置虚拟机或升级系统，此处不予赘述。

> [!TIP]
> 由于某些特殊因素，在中国内地对 GitHub 和 NuGet Package Gallary 的访问都不是很稳定，然而这是开发这个项目所必须的。如果你在内地，建议尽可能配置一个稳定的全局代理，否则可能会遇到千奇百怪的网络问题。

# 开发前的准备

## 基本环境需求

此处列出最基础的环境需求信息供专业人士使用，如果你不了解它们，请直接阅读[第二节](#配置开发环境)。

**版本控制工具**: `Git` `GPG 或 SSH`

**SDK 工具链**: `.NET Framework 4.8.1 SDK` `.NET Framework 4.8.1 目标包 (targeting pack)`<br/>
\* *此处给出的版本为项目依赖的固定版本，即只能使用该版本，更高或更低均无法使用。*

**集成开发环境 (IDE)**: `Visual Studio 2022 或更高版本` `JetBrains Rider 2024.1.1 或更高版本`<br/>
\* *条件允许的情况下建议同时安装 Visual Studio 和 Rider，如果你必须做出抉择且不知道该选什么，那就选 Visual Studio。*

## 配置开发环境

### 版本控制工具

访问 [Git 官网](https://git-scm.com/) 选择 "Download for Windows" 获取安装包并运行，如果你不知道那些选项是做什么的，保持默认无脑下一步即可。如果需要的话，你也可以使用 `winget install git` 来安装 Git 工具，但是它会直接使用默认配置，且可能不会安装 Git 凭据管理器。若无特殊需求，建议尽可能从官网下载安装包来安装。

使用命令配置 Git 基本信息：

```cmd
git config --global user.email 你的邮箱
git config --global user.name 你的名字
```

> [!NOTE]
> 名字请尽可能与 GitHub 用户名一致，当然如果就是想用别的也不是不可以...这个页面的主要作者就从来都不用 GitHub 用户名。
> 
> 邮箱必须与 GitHub 账户使用的邮箱一致用于认证身份。请尽可能避免使用内地的邮箱服务，如网易 163 / 126 / QQ 邮箱 / Foxmail / 钉钉等，这会导致你的身份信息更容易泄露并产生一些人身安全问题。

> [!TIP]
> 如果你的提交被 GitHub 拒绝，请检查[这个页面](https://github.com/settings/emails)最底部的 "Block command line pushes that expose my email" 是否已取消勾选。
>
> 请避免使用 GitHub 的 Web Editor 来提交代码，它可能会产生各种问题。如有需求，请使用 GitHub 提供的 [VSCode 网页版](https://github.dev/PCL-Community/PCL2-CE)，记得将链接中的 PCL-Community 替换为你自己的用户名。

### SDK 和开发环境

使用[这个链接](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release&version=VS2022&source=VSLandingPage&cid=2030&passive=false)下载 Visual Studio 安装工具。<br/>

> [!TIP]
> 如果你不打算装 Visual Studio 也可以使用[这个链接](https://aka.ms/vs/17/release/vs_BuildTools.exe)下载不包含 IDE 的安装工具，但一般情况下不推荐使用 Rider 等第三方 IDE 开发 Visual Basic 项目，这个石山堆到坟头的语言几乎只有 Visual Studio 能完美支持。

下载后运行安装包，会提示正在配置 Visual Studio Installer，等待它配置完毕。

配置结束后会自动启动 Visual Studio 安装器，在 "可用" 中选择 Community 版本的 "安装" 打开负载选择页面，如果你不知道该选什么，请按照下图选择：

<img width="1234" alt="image" src="https://github.com/user-attachments/assets/1edbfa8c-d0fd-4fa3-9f01-3ab377374568" />

选择之后单击右下角的 "安装" ，等待安装结束即可。

### Git 提交签名

> [!NOTE]
> 社区版仓库要求 PR 中的所有提交必须附带已验证的签名，因此需要配置本地提交签名，并将相关的公钥内容添加到 GitHub 账户用于验证。这里介绍配置相对更简单的 SSH 签名，如果你想用看起来更酷的 GPG 签名，请自行配置。

若你的用户目录中存在 `.ssh` 目录且其中存在 `id_rsa` `id_ed25519` 等类似的文件，则可以直接使用。若没有，使用以下命令生成 SSH 密钥对:

```cmd
ssh-keygen -t ed25519 -C "你的邮箱"
```

会依次提示输入保存位置、密码和重复输入密码，默认直接 Enter 即可。如果你想要为密钥设置密码，直接输入内容并 Enter 即可，默认情况下不会显示输入的密码内容。

使用以下命令配置 Git 使用 SSH 签名:

```cmd
git config --global gpg.format ssh
git config --global user.signingkey "公钥文件位置"
git config --global commit.gpgsign true
```

如果你不需要让 Git 在每次提交时都自动签名，请跳过第三行。

这里的公钥文件位置在 Windows 上一般使用绝对路径以保证不出问题，即 `C:\Users\用户名\.ssh\公钥名.pub`。

> [!TIP]
> 可以在你的 `.ssh` 目录中按住 Shift 右击公钥文件选择 "复制文件路径" 快速得到公钥文件的绝对路径。

> [!WARNING]
> 请一定使用扩展名为 `.pub` 的**公钥**文件，而不是没有扩展名的**密钥**文件。

在[这个页面](https://github.com/settings/keys)选择右上角的 "New SSH key"，"Title" 输入一个你觉得合适的名字，"Key type" 选择 "Signing Key"，"Key" 填入刚刚的**公钥**文件内容 (可以右键公钥文件选择 "编辑" 查看内容)，然后单击 "Add SSK key" 将这个公钥添加到账户中。

## 准备本地仓库

> [!IMPORTANT]
> 如果你是社区成员，直接 clone 本仓库即可；如果你是外部开发者，请 fork 本仓库到自己的个人或组织账户中，并 clone 自己账户中的 fork 版本以方便提交 PR。

在你专门用来放项目代码的目录 (如果没有的话，新建一个，比如 `C:\Projects`) 运行以下命令 clone 仓库到本地并初始化 Git 子模块:

```cmd
git clone https://github.com/PCL-Community/PCL2-CE
cd PCL2-CE
git submodule update --init --remote
```

# 开始开发

## 初始化解决方案

使用 IDE 打开 `PCL-CE` 目录，