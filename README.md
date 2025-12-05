# voice-notes
一款免费、开源、完全离线的语音转文字应用
[README.md](https://github.com/user-attachments/files/23963586/README.md)
# 随声记

<div align="center">
  <img src="screenshots/icon.png" alt="随声记" width="120"/>
  <p><strong>一款免费、开源、完全离线的语音转文字应用</strong></p>
  <p>按下快捷键，说话，文字自动出现在输入框中</p>
</div>

> 灵感来源于 [Handy](https://github.com/cjpais/Handy)，使用国产 FunASR 模型实现中文语音识别。

## 📥 下载

**[👉 点击下载最新版本](https://github.com/NewWorld-ZQG/suishengji/releases/latest)**

- Windows：`随声记_x.x.x_x64-setup.exe` (约 1.1 GB)
- 首次运行会自动解压 AI 模型，请耐心等待

## ✨ 特性

- **🔒 完全离线** - 所有语音处理在本地完成，隐私安全
- **⚡ 快捷键触发** - 按 `Alt+R` 录音，松手自动转文字
- **📋 自动粘贴** - 转录完成自动粘贴到当前输入框
- **🇨🇳 中文优化** - 使用阿里 FunASR Paraformer 模型，中文识别效果出色
- **🖥️ 跨平台** - 支持 Windows、macOS、Linux

## 🛠️ 技术栈

| 组件 | 技术 |
|------|------|
| 前端 | React + TypeScript + TailwindCSS |
| 后端 | Rust + Tauri 2.0 |
| 语音识别 | FunASR + Paraformer |

## �️ 从源码构建

### 前置要求

- **Node.js** 18+
- **Rust** 1.70+
- **Python** 3.9+
- **PyInstaller** (用于打包 Python 服务)

### 1. 克隆并安装依赖

```bash
git clone https://github.com/NewWorld-ZQG/suishengji.git
cd suishengji

# 安装前端依赖
npm install

# 安装 Python 依赖（使用清华镜像）
pip install funasr modelscope soundfile scipy pyinstaller -i https://pypi.tuna.tsinghua.edu.cn/simple
```

### 2. 打包 Python 服务

```bash
pyinstaller --noconfirm --onefile --clean --collect-all funasr --hidden-import soundfile --name transcribe_service --distpath src-tauri/binaries --workpath build --specpath . scripts/transcribe_service.py
```

### 3. 开发模式运行

```bash
npm run tauri dev
```

### 4. 构建安装包

```bash
npm run tauri build
```

生成的安装包位于：`src-tauri/target/release/bundle/nsis/`

## 🎯 使用方法

1. **启动应用**，点击 **「🐷 启动服务」** 按钮
   - 首次启动会解压 AI 模型（约 30 秒）
2. 打开任意应用（如记事本、微信、浏览器）
3. 按 **`Alt+R`** 开始录音
4. 清晰地说话（建议 1-10 秒）
5. 再按 **`Alt+R`** 停止
6. 稍等片刻，文字自动粘贴到当前输入框！

**提示：**
- 📱 保持应用在后台运行即可
- 🎤 首次使用请允许麦克风权限
- ⚡ 转录速度：1-5 秒音频约需 0.5-2 秒

## ⌨️ 快捷键

| 快捷键 | 功能 |
|--------|------|
| `Alt+R` | 开始/停止录音 |

可在设置中自定义快捷键。

## 📁 项目结构

```
随声记/
├── src/                    # React 前端
│   ├── App.tsx            # 主组件
│   └── main.tsx           # 入口
├── src-tauri/             # Rust 后端
│   ├── src/
│   │   ├── lib.rs         # Tauri 命令
│   │   ├── audio.rs       # 音频录制
│   │   └── python_bridge.rs # Python 桥接
│   └── tauri.conf.json    # Tauri 配置
├── scripts/
│   └── transcribe_service.py  # Python 转录服务
├── binaries/
│   ├── transcribe_service.exe # 打包后的转录服务
│   └── models.zip             # FunASR 模型压缩包
└── package.json
```

## ❓ 常见问题

### 首次启动服务很慢？
首次点击「启动服务」会解压 AI 模型到用户缓存目录（`~/.cache/suishengji/models`），约需 30 秒。之后启动只需 2-3 秒。

### 录音没有声音？
- 检查系统麦克风权限
- 确保麦克风未被其他应用占用
- 在系统设置中将麦克风设为默认输入设备

### 转录结果不准确？
- 在安静环境下录音
- 说话清晰，语速适中
- 避免录音时间过短（<0.5秒）或过长（>30秒）

### 安装包很大？
是的，约 1.1 GB，因为内置了完整的 AI 模型，无需联网下载，保证完全离线可用。

## 🗺️ 路线图

- [x] 基础语音转文字功能
- [x] 完全离线运行
- [x] Windows 支持
- [ ] macOS 支持
- [ ] Linux 支持
- [ ] 自定义快捷键
- [ ] 多语言支持
- [ ] 实时转录模式

## 📄 开源协议

MIT License - 详见 [LICENSE](LICENSE) 文件

## 🙏 致谢

- [FunASR](https://github.com/alibaba-damo-academy/FunASR) - 阿里达摩院语音识别框架

- [Tauri](https://tauri.app/) - 跨平台桌面应用框架


