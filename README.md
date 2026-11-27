# 🎧 Audio Frequency Generator | 音频频率发生器

一个基于 HTML、CSS 和 JavaScript 开发的轻量级在线音频频率发生器。

通过滑块或数字输入，可以自由设置音频频率，实时生成指定频率的声音。同时支持左右声道独立设置不同频率，适用于音频测试、频率体验、双耳节拍（Binaural Beats）体验及音频实验等场景。

无需安装软件，无需后端服务，使用浏览器即可直接运行。

---

# 🇨🇳 中文介绍

## ✨ 项目简介

Audio Frequency Generator 是一个基于浏览器 Web Audio API 实现的音频频率发生器。

用户可以通过直观的操作界面设置音频频率、调整音量、选择不同的音频波形，并实时播放对应的声音。

项目最大的特点是支持左右声道独立控制，可以分别为左耳和右耳设置不同的音频频率，实现双声道独立音频输出。

## 🚀 功能特性

- **单频率模式**：设置一个频率，生成对应的音频信号。
- **双声道模式**：左右声道分别设置不同的频率，独立生成音频。
- **频率调节**：支持滑块拖动和数字输入两种方式调整频率。
- **实时调频**：播放过程中可以实时修改频率，无需重新启动播放。
- **波形选择**：支持正弦波（Sine）、方波（Square）、三角波（Triangle）和锯齿波（Sawtooth）。
- **音量控制**：自由调整音频播放音量。
- **声道控制**：支持独立开启或关闭左声道和右声道。
- **播放控制**：支持播放、暂停和停止操作。
- **宽频率范围**：支持 20Hz～20000Hz 的频率调节。

## 🎵 使用示例

### 1. 单频率播放

例如，将频率设置为 480Hz，点击播放，即可生成 480Hz 的音频信号。

### 2. 双声道独立播放

可以分别设置左右声道的频率：

| 声道 | 频率 |
|---|---:|
| 左声道（Left） | 480Hz |
| 右声道（Right） | 500Hz |

佩戴耳机即可体验左右耳不同频率的声音。

## 🛠️ 技术栈

- HTML5
- CSS3
- JavaScript (ES6+)
- Web Audio API

### 核心技术

| 技术/API | 作用 |
|---|---|
| AudioContext | 创建和管理音频处理环境 |
| OscillatorNode | 实时生成指定频率的音频信号 |
| GainNode | 控制音频输出音量 |
| ChannelMergerNode | 合并独立音频通道，实现左右声道输出 |

本项目不依赖任何预先录制的 MP3 或 WAV 音频文件，所有音频信号均由浏览器实时生成。

## 📖 使用方法

无需安装依赖，无需构建项目。

1. 克隆项目：

   ```bash
   git clone https://github.com/YOUR_USERNAME/audio-frequency-generator.git
   ```

2. 进入项目目录：

   ```bash
   cd audio-frequency-generator
   ```

3. 使用 Chrome、Edge 等现代浏览器打开 `index.html` 即可使用。

也可以直接下载 `index.html` 文件并在浏览器中打开。

## 🌐 在线体验

项目支持通过 GitHub Pages 免费部署。

在线体验地址：

[Audio Frequency Generator](https://YOUR_USERNAME.github.io/audio-frequency-generator/)

## 📸 项目截图

<!-- 在这里添加项目运行截图 -->

![Audio Frequency Generator](./screenshot.png)

## ⚠️ 注意事项

- 建议使用耳机体验双声道独立频率功能。
- 浏览器通常需要用户主动点击播放按钮后才能启动音频。
- 不同耳机、音响及音频设备对频率的响应可能存在差异。
- 建议从较低音量开始，避免长时间或高音量播放。
- 双耳节拍的听觉体验不代表具有已经证实的医疗或治疗效果。

## 📄 开源协议

本项目采用 MIT License 开源协议，允许自由使用、修改和分发。

---

# 🇺🇸 English Introduction

## ✨ About

Audio Frequency Generator is a lightweight, browser-based audio frequency generator built with HTML, CSS, and JavaScript.

It uses the Web Audio API to generate audio signals in real time. Users can easily adjust frequencies using sliders or numeric inputs, control the volume, and select different audio waveforms.

One of its key features is independent stereo frequency control, allowing users to generate different frequencies for the left and right audio channels simultaneously.

No installation, backend service, or external audio files are required.

## 🚀 Features

- **Single Tone Mode**: Generate an audio tone at a specified frequency.
- **Stereo Mode**: Set different frequencies independently for the left and right channels.
- **Frequency Adjustment**: Adjust frequencies using sliders or numeric inputs.
- **Real-time Frequency Control**: Change frequencies while audio is playing without restarting playback.
- **Waveform Selection**: Supports Sine, Square, Triangle, and Sawtooth waveforms.
- **Volume Control**: Adjust the audio output volume.
- **Independent Channel Control**: Enable or disable the left and right channels independently.
- **Playback Controls**: Play, pause, and stop audio.
- **Wide Frequency Range**: Supports frequency adjustment from 20Hz to 20,000Hz.

## 🎵 Usage Examples

### 1. Single Tone Mode

Set the frequency to 480Hz and click Play to generate a 480Hz audio signal.

### 2. Independent Stereo Frequency Mode

Configure different frequencies for each audio channel:

| Channel | Frequency |
|---|---:|
| Left Channel | 480Hz |
| Right Channel | 500Hz |

Use headphones to experience different frequencies in each ear.

## 🛠️ Technologies

- HTML5
- CSS3
- JavaScript (ES6+)
- Web Audio API

### Core APIs

| API | Description |
|---|---|
| AudioContext | Creates and manages the audio processing environment |
| OscillatorNode | Generates audio signals at specified frequencies |
| GainNode | Controls audio output volume |
| ChannelMergerNode | Combines separate audio channels into stereo output |

All audio signals are generated dynamically by the browser. No pre-recorded MP3 or WAV files are needed.

## 📖 Getting Started

No installation or build process is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/YOUR_USERNAME/audio-frequency-generator.git
   ```

2. Navigate to the project directory:

   ```bash
   cd audio-frequency-generator
   ```

3. Open `index.html` in a modern web browser such as Chrome or Edge.

You can also download the `index.html` file and open it directly.

## 🌐 Live Demo

This project can be deployed for free using GitHub Pages.

Live Demo:

[Audio Frequency Generator](https://YOUR_USERNAME.github.io/audio-frequency-generator/)

## 📸 Screenshots

<!-- Add your application screenshot here -->

![Audio Frequency Generator](./screenshot.png)

## ⚠️ Notes

- Headphones are recommended for independent stereo frequency playback.
- Browsers may require user interaction before audio playback can start.
- Actual frequency response may vary depending on headphones, speakers, and audio devices.
- Start with a low volume to protect your hearing.
- The auditory experience of binaural beats should not be interpreted as a proven medical or therapeutic effect.

## 📄 License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute it.

---

⭐ If you find this project useful, please consider giving it a star!