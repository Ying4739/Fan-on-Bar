# Fan on Bar 🌀

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

**Fan on Bar** 是一款專為 macOS 設計的輕量級選單列風扇控制與溫度監控工具。特別針對 Apple Silicon 晶片進行了深度優化，讓您能視需求一鍵控制風扇轉速，保護您的 Mac 免於過熱。

### 🌟 亮點功能

#### 1. ⚡ 多模式風扇控制
- **系統控制 (Auto)**：一鍵交回系統，恢復 macOS 預設的智慧風扇管理。
- **全速運轉 (Full Speed)**：瞬間將所有風扇提速至最大轉速 (Max)，在高負載工作（如影片渲染、程式碼編譯）時能快速降溫。
- **手動滑桿控制 (Manual Slider)**：選單內嵌極簡滑桿，支援即時拖拽，無縫設定目標轉速（Min ~ Max RPM）。
- **狀態聯動**：滑桿位置會根據當前模式（系統/全速）自動移動至對應的目標轉速。

#### 2. 🛡 智慧超溫防護與視覺警報
- **即時溫度監控**：背景即時掃描多個 CPU 溫度感測器，並自動抓取最高溫度顯示於選單列。
- **自訂警戒溫度**：支援在選單中自由設定防護溫度門檻（50°C - 105°C）。
- **自動降溫機制**：當 CPU 溫度達到您設定的警戒溫度時，程式會**自動強制開啟風扇全速運轉**，並具備 3°C 的遲滯區間，避免溫度在臨界點來回波動時造成風扇頻繁變速。
- **白黑雙色閃爍警報**：超溫時，選單列圖示與溫度數值會呈現**白黑動態閃爍**，提供直觀的視覺警示，且不干擾日常工作。

#### 3. 🌐 雙語即時切換
- 支援 **繁體中文** 與 **English** 語系，選單內即可即時切換，無須重啟 App。

---

### 💻 系統需求

- **支援機型**：Apple Silicon Mac (M1/M2/M3 系列) 及 Intel 核心 Mac
- **操作系統**：macOS 11.0 (Big Sur) 或更新版本

---

### 🚀 快速開始

#### 下載與執行

1. 下載 `Fan on Bar.zip` 並解壓縮得到 `Fan on Bar.app`。
2. **在 Finder 中直接雙擊 `Fan on Bar.app` 啟動**。
3. ⚠️ **第一次啟動時**：系統會彈出管理員密碼輸入框，這是為了在系統中自動配置風扇的 SMC 安全存取權限。
4. 授權成功後，選單列即會出現風扇圖示 🌀 與當前轉速 / 溫度。

---

### 🔒 授權與安全免責聲明

**版權所有 © 2026 保留一切權利 (All Rights Reserved)**
- 本專案與編譯產物僅供個人日常與研究使用。未經作者明確書面授權，禁止複製、修改、散佈或用於任何商業目的。

**安全免責聲明 (Disclaimer of Liability)**
- 本軟體直接讀寫 Mac 的底層 SMC 暫存器。將風扇速度長期限制在過低數值可能導致系統過熱、造成硬體損壞。請謹慎使用手動控制模式。
- 本軟體依「現狀 (As-Is)」提供，不提供任何形式的保證。對於因使用本軟體而產生的任何直接、間接、偶發、特殊或衍生性損害（包括但不限於硬體損壞、Mac 過熱、資料遺失或系統損毀），作者在法律允許的最大範圍內概不負責。使用者須自行承擔所有風險。
- 程式在正常退出（點擊「結束 Fan on Bar」）時，會保證將風扇模式恢復為系統預設值。請儘量避免強制結束處理程序。

---
---

## English

**Fan on Bar** is a lightweight macOS menu bar utility for fan speed control and temperature monitoring. Deeply optimized for Apple Silicon chips, it allows you to adjust fan speeds with a single click to protect your Mac from overheating.

### 🌟 Key Features

#### 1. ⚡ Flexible Fan Control Modes
- **System Control (Auto)**: Hand control back to macOS for automatic, smart fan speed management.
- **Full Speed**: Instantly ramp all fans to their maximum speed (Max) to cool down the hardware rapidly during high-load tasks (e.g., video rendering, compiling).
- **Manual Slider**: An integrated sleek slider in the menu for smooth, drag-and-set target RPM control (Min ~ Max RPM).
- **Status Linkage**: The slider position automatically moves to match the active speed state when switching between System/Full Speed modes.

#### 2. 🛡 Smart Overheat Protection & Visual Alerts
- **Real-time Temp Monitoring**: Periodically scans multiple CPU temperature sensors and displays the peak temperature on the menu bar.
- **Customizable Warning Temp**: Select your safety threshold from the menu (50°C to 105°C).
- **Auto-Cooldown Mechanism**: If the CPU temperature hits your warning threshold, the app **automatically triggers full-speed cooling**. Features a 3°C hysteresis range to prevent rapid fan speed changes when temperature fluctuates near the limit.
- **Blinking Alert**: When overheating is active, the menu bar icon and values will blink in a **white-and-black flashing animation** to alert you without obstructing your workflow.

#### 3. 🌐 Live Bilingual Support
- Switch between **Traditional Chinese (繁體中文)** and **English** dynamically from the menu, with no restart required.

---

### 💻 System Requirements

- **Supported Hardware**: Apple Silicon Macs (M1/M2/M3 family) & Intel Macs
- **Supported OS**: macOS 11.0 (Big Sur) or newer

---

### 🚀 Quick Start

#### How to Run

1. Download `Fan on Bar.zip` and extract it to get `Fan on Bar.app`.
2. **Double-click `Fan on Bar.app` directly in Finder to launch**.
3. ⚠️ **Upon the first launch**: macOS will prompt you to enter your administrator password to configure secure access permissions for the SMC (fan controllers).
4. Once authorized, a fan icon 🌀 with current RPM & temperature will appear in your menu bar.

---

### 🔒 License & Disclaimer

**Copyright © 2026. All Rights Reserved.**
- This project and its binary releases are for personal use only. No part of this software may be copied, modified, distributed, or used for commercial purposes without the prior written permission of the author.

**Disclaimer of Liability**
- This tool directly writes to the Mac's SMC registers. Keeping fan speeds set too low for extended periods may cause overheating and potential hardware damage. Please use manual control with caution.
- THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED. IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY CLAIM, DAMAGES, OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE, OR THE USE, OR OTHER DEALINGS IN THE SOFTWARE (INCLUDING BUT NOT LIMITED TO HARDWARE DAMAGE, OVERHEATING, DATA LOSS, OR SYSTEM MALFUNCTION). USE AT YOUR OWN RISK.
- The app **guarantees restoring fan controls back to macOS defaults** upon normal exit (via "Quit Fan on Bar" in the menu). Avoid force-killing the process.



