# 💬 Dialogue Graph Toolkit (Lite & Pro Editions)
**Developed by BizzleStudios™ for Unity**

[![Unity](https://img.shields.io/badge/Unity-2022.3%20LTS%20%7C%202023%20LTS%20%7C%20Unity%206+-blue.svg)](https://unity.com/)
[![Render Pipelines](https://img.shields.io/badge/Render%20Pipelines-Built--in%20%7C%20URP%20%7C%20HDRP-green.svg)](https://unity.com/)
[![Pro Edition](https://img.shields.io/badge/Pro%20Edition-%2449.99%20(%2424.99%20on%20Jan%2022)-gold.svg)](https://assetstore.unity.com/packages/slug/426000)
[![Lite Edition](https://img.shields.io/badge/Lite%20Edition-FREE-38bdf8.svg)](https://assetstore.unity.com/packages/tools/visual-scripting/dialogue-graph-toolkit-lite-426274)

The visual node-based branching dialogue, narrative design, and runtime engine for Unity indie developers and studios. Compatible with **Unity 2022.3 LTS, 2023 LTS, and Unity 6+** across **Built-in, URP, and HDRP**.

---

## 🚀 Status: Live on the Unity Asset Store!
Both **Dialogue Graph Toolkit Pro (v1.0.3)** and **Dialogue Graph Toolkit Lite (v1.0.4)** are now officially live on the Unity Asset Store!

> 💡 **Upcoming Price Update:** Starting **January 22, 2027**, **Dialogue Graph Toolkit Pro** will permanently move from **$49.99 to $24.99**. Feel free to wishlist it on the Asset Store if you'd like a reminder!

- 👉 **[Get Dialogue Graph Toolkit Pro ($49.99 → $24.99 on Jan 22)](https://assetstore.unity.com/packages/slug/426000)**
- 🎁 **[Download Dialogue Graph Toolkit Lite (Free)](https://assetstore.unity.com/packages/tools/visual-scripting/dialogue-graph-toolkit-lite-426274)**
- ▶ **[Watch 3m 35s Full Feature Demo](https://youtu.be/zo-5oEgGGA8)** &nbsp;|&nbsp; **[Watch 30s Live Runtime Gameplay](https://youtu.be/Fsva0rG4UVQ)**

---

## ⚡ What's Included in the PRO Edition?

Everything needed for full commercial game narrative production:

- **🧩 Complete Visual Node Suite:** `Start`, `Sentence`, `Choice` (5 layout styles), `SetVariable`, `Condition` (`==`, `!=`, `>`, `<`, `>=`, `<=`), and `End` nodes with multi-node clipboard (copy/cut/paste with cables), marquee selection, 60-step Undo/Redo, and 20%–200% focal zoom.
- **📺 In-Canvas Live Simulation Terminal (PiP HUD):** Test branching conversations, variables, and conditions directly on the canvas without entering Play Mode—featuring **Interactive Step-Back (Rewind)**, Fast Run, Auto-Scroll, Auto-Follow, and 1-click sidebar docking.
- **✍️ Native TextMeshPro (TMP) Engine:** Crisp SDF typography, configurable typewriter animation, pitch-modulated audio blips, voiceover dubbing slots, rich-text tags, click-anywhere skip, and 4 customizable advance controls.
- **💭 Dynamic Head-Tracking Thought & Shout Balloons:** Automatically transforms inner thoughts (`(Thought)`, `(...)`, `*...*`) into floating **Thought Clouds** and angry lines (`[ANGRY]`, `[SHOUT]`, `!!`) into shaking **Action Spiky Bursts**—with 3D speaker head tracking, distance scaling, edge auto-flipping, screen clamping, and a live 2-column preview studio.
- **🎨 6 UI Themes & 6+2 Procedural Box Shapes:** Instant theme presets (*Dark Slate Modern*, *Cinematic Subtitles*, *Cyberpunk Neon*, *Anime VN*, *Action Blockbuster*, *Retro RPG*), 6 crisp main shapes (*Rectangle*, *Rounded Capsule*, *Cinema Strip*, *Speech Bubble*, *Cozy Sticker Card*, *Chamfered Tech*), optional transparent subtitles + TMP soft text shadow, and live **Box, Expressive Balloon, and Choice Button Opacity** sliders.
- **📊 RFC 4180 CSV Localization:** Full two-way Export & Import for Excel, Google Sheets, and LibreOffice with **Zero Broken Cables Guarantee** (automatically re-links choices by unique Node IDs and port indices) and AudioClip sync.
- **🗄️ 4 Dedicated Asset Browsers:** Built-in mini-browsers for **Audio Clips** (live waveform & preview), **Characters & Actors**, **Master Databases** (with JSON import & backup), and **Presets** (with Story Inspector HUD).
- **👤 1-Click Smart Scene Setup & 3D NPC Triggers:** Supports `PressKeyPrompt` (stylized auto-head-aligned floating badges with bobbing), `ProximityAutoStart`, and `MouseClickRaycast` with smooth Quaternion Slerp face-to-face rotation, granular `Freeze Camera & Move`, `[DialogueKeepActive]`, `Trigger Only Once`, and 1-click `Repair`.
- **🔌 Public C# Scripting API (`DialogueAPI`) & Universal Input:** Clean static API (`StartDialogue`, `SetVariable`, `GetVariable`, and lifecycle events), direct playback from JSON / Database / Preset, seamless **Legacy Input + New Input System** support, and `link.xml` for IL2CPP builds.

---

## 📊 Edition Comparison: Lite (Free) vs Pro

| Feature | Lite Edition (Free) | Pro Edition |
| :--- | :---: | :---: |
| **Visual Node Canvas** | ✅ Included | ✅ Included |
| **Multi-Branch Player Choices** | ✅ Included | ✅ Included |
| **1-Click Smart Scene Setup** | ✅ Included | ✅ Included |
| **Dual Input Support (Legacy + New)** | ✅ Included | ✅ Included |
| **Demo First-Person Controller** | ✅ Included | ✅ Included |
| **Database & Graph Browser** | ✅ Included (Read-Only Canvas HUD) | ✅ **Included (Interactive Ping Canvas HUD)** |
| **Canvas Selection & Clipboard** | Single-Node Duplicate & 50-Step Undo | ✅ **Multi-Node Copy/Cut/Paste (With Cables), Marquee & 60-Step Undo** |
| **Text Rendering & Effects** | Built-in uGUI Text | ✅ **Native TextMeshPro (TMP) + Typewriter & Blips** |
| **Story Flags & Quest Logic (`SetVar` & `Condition`)** | ❌ Pro Only | ✅ **Full Memory & Branching Engine** |
| **Live Simulation Engine** | Console Logs | ✅ **In-Canvas PiP Terminal HUD + Rewind** |
| **Spreadsheet CSV Localization** | ❌ Manual JSON | ✅ **RFC 4180 Export / Import (Zero Broken Cables)** |
| **Audio Dubbing & Character Asset Browsers** | ❌ | ✅ **Included** |
| **UI Themes & Procedural Shapes** | Standard Box Panel | ✅ **6 Themes, 6+2 Shapes & Live Opacity Sliders** |
| **Head-Tracking Thought & Shout Balloons** | ❌ | ✅ **Included (Auto-Flip & Screen Clamping)** |
| **Camera Freeze & Stylized NPC Prompt Badges** | Basic Auto-Pause & Prompt | ✅ **Granular Camera Freeze, Custom Badges & 4 Keys** |
| **Direct Runtime Playback** | JSON Only | ✅ **JSON, Database & Presets** |
| **Public C# Scripting API (`DialogueAPI`)** | ❌ | ✅ **Included** |

---

## 🎁 Try the Free Edition First!
Want to test the core visual node workflow before upgrading? Start with **[Dialogue Graph Toolkit Lite](https://assetstore.unity.com/packages/tools/visual-scripting/dialogue-graph-toolkit-lite-426274)**—all `.json` dialogue files created in Lite are **100% compatible with Pro**.

*(When upgrading, simply back up your `.json` files, remove the `Dialogue Graph Toolkit Lite` folder, and import Pro.)*

---

## 📬 Contact & Studio Updates
- **Developer:** BizzleStudios™
- **Support Email:** [bizzlestudios123@gmail.com](mailto:bizzlestudios123@gmail.com)
- **Updates & Roadmap:** Feel free to open an issue or star this repository to follow upcoming releases, tutorials, and roadmap updates!
