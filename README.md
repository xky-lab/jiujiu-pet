# 九九 · Jiujiu

九九是一只暖米杏色的小狗，耳朵和尾巴是稍深的焦糖棕。它会摇尾巴、抬爪打招呼、腾空转圈、合爪拜一拜，还会歪头看你。

![九九的动作预览](jiujiu-motion.gif)

## 安装为 ChatGPT 桌面宠物

1. 在 Windows 或 macOS 打开 ChatGPT 桌面版，登录自己的账号。安装入口需要桌面版已启用宠物安装功能。
2. 复制下面整行。Windows 按 **Win + R**，粘贴并回车。macOS 在终端输入 `open `，把整行链接放在单引号里接在后面，再按回车。

```text
codex://pets/install?name=%E4%B9%9D%E4%B9%9D&imageUrl=https%3A%2F%2Fraw.githubusercontent.com%2Fxky-lab%2Fjiujiu-pet%2F19cfada2442be9112cd1b58dd55187dcb1c92867%2Fspritesheet.png&spriteVersionNumber=2
```

3. 在 ChatGPT 的安装确认页确认安装。打开 **设置 → 宠物**，选中「九九」，再在聊天里输入 `/pet` 或从命令菜单选 **显示宠物**。九九会作为桌面浮窗跟随当前账号的聊天活动。

### 已经打开命令提示符（CMD）时

复制下面整条命令并回车。保留 `start` 后的空双引号，以及链接两端的双引号。

```cmd
start "" "codex://pets/install?name=九九&imageUrl=https://raw.githubusercontent.com/xky-lab/jiujiu-pet/19cfada2442be9112cd1b58dd55187dcb1c92867/spritesheet.png&spriteVersionNumber=2"
```

### 已经打开 PowerShell 时

复制下面整条命令并回车。单引号要保留，普通 PowerShell 窗口就可以运行。

```powershell
Start-Process 'codex://pets/install?name=%E4%B9%9D%E4%B9%9D&imageUrl=https%3A%2F%2Fraw.githubusercontent.com%2Fxky-lab%2Fjiujiu-pet%2F19cfada2442be9112cd1b58dd55187dcb1c92867%2Fspritesheet.png&spriteVersionNumber=2'
```

[桌面版宠物安装链接说明](https://learn.chatgpt.com/docs/app/commands#pets) · [显示桌面宠物](https://learn.chatgpt.com/docs/pets#use-a-floating-pet)

### 安装页没有弹出时，从文件安装

安装链接打开后，ChatGPT 会从 GitHub 读取动作图。这种方式可以直接打开链接。

如果没有弹出安装确认页，可以把九九放到桌面版读取的宠物文件夹。这个方式需要下载并解压。

1. [下载 GitHub ZIP](https://github.com/xky-lab/jiujiu-pet/archive/refs/heads/main.zip) 并解压，找到里面同一目录下的 `pet.json` 和 `spritesheet.png`。
2. 在资源管理器地址栏输入 `%USERPROFILE%\.codex` 并回车，找到或创建 `pets` 文件夹。再在 `pets` 中建一个 `jiujiu` 文件夹，把刚才那两个文件放进去。设置过 `CODEX_HOME` 的电脑，把 `.codex` 路径换成自己的 `CODEX_HOME`。macOS 默认位置为 `~/.codex/pets/jiujiu/`。
3. 回到 ChatGPT 桌面版的 **设置 → 迷你界面和智能伙伴**，点「我的智能伙伴」旁的刷新图标。如果列表较长，往下找到并选中「九九」。按 **Alt+Win+P** 显示 Windows 浮窗。

[OpenAI 本地宠物包格式](https://github.com/openai/skills/blob/main/skills/.curated/hatch-pet/references/codex-pet-contract.md)

## 下载

在仓库首页选择 **Code → Download ZIP** 并解压。用浏览器打开 `preview.html`。可以点按钮播放指定动作，也可以让九九隔几秒随机做一个动作。预览页在本地运行，需要与 `spritesheet.png` 放在同一目录。

## ChatGPT Work

`spritesheet.png` 是 Pets v2 的透明动作图，大小为 1536 × 2288，包含九种动画状态和十六个视线方向。在支持 Pets 的 ChatGPT Work 中，把这个 PNG 附到聊天，并请 Pets 验证这张动作图，用原图创建并选中「九九」。

Work 根据自身状态播放对应动画。转圈在跳跃状态里，合爪拜拜在等待状态里。下载包里的预览页负责随机播放。

## English

Download and unzip the repository. Open `preview.html` next to `spritesheet.png` for an offline demo with random or manual tricks. In ChatGPT Work with Pets available, attach the PNG and ask Pets to validate it and use the supplied sheet to create and select Jiujiu.
