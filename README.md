# 🎨 MoreThemes

**English** · [Español](README.es.md)

An extension for **AUTOMATIC1111 (stable-diffusion-webui)** that gives the interface a whole new look. It comes with **8 themes**, each with its own colors, fonts and animated backgrounds, and you switch between them with a floating button, no restart needed.

It has no Python code and doesn't need the internet to work (except for fonts, see below). It's just two files: a `style.css` and a `morethemes.js`.

---

## ✨ What you get

- 🏞️ **8 themes** plus an **Original** option to go back to the default interface.
- 💫 A different **animated background** for every theme.
- 🛎️ A **burst effect when you press Generate** (particles that change with the theme).
- 🛎️ The **Generate** button gets a soft pulse and a shine that sweeps across it on hover.
- 🗂️ A theme-specific hover effect on **LoRA cards** and extra network cards.
- 💾 Your choice is **remembered** the next time you open the interface.

## 🖌️ The themes

| Theme | What it looks like |
|---|---|
| **Cyber** | Synthwave style: pink sun, perspective grid floor, scanner and data lines. |
| **Neon** | Neon glows, rising particles and CRT-monitor lines. |
| **Pixel** | Pixel-art sunset, "stepped" animations and a retro font. |
| **Astro** | Rings and an asteroid belt, moving stars and comets. |
| **System** | Technical HUD look: grid, radar and data marks. |
| **Anime** | Night sky with a moon, a torii gate and falling sakura petals. It's the only one with light panels. |
| **Chill** | Violet sunset with a pink moon, light bubbles and color waves. |
| **Ghost** | Sea fog, floating orbs and ghostly flashes. |

## 🔍 The details, one by one

💫 **Animated backgrounds.** Every theme has its own background with moving layers (twinkling stars, clouds, petals, radar, fog...). They sit behind the interface and never get in the way of your clicks.

🛎️ **Generate button.** With a theme on, the button gently pulses and a shine sweeps across it on hover. While you're generating (when *Interrupt* and *Skip* show up) those effects switch off so they don't distract you. *Interrupt* and *Skip* also take the theme's colors.

🛎️ **Burst when you press Generate.** A particle burst comes out of the button, and every theme has its own: data lines (Cyber), sparks (Neon), square confetti (Pixel), stardust (Astro), corners closing in like a crosshair (System), star-shaped flashes (Anime), bubbles (Chill) and soft orbs (Ghost).

🗂️ **LoRA and extra network cards.** On hover, the card lifts slightly and a theme effect appears (scanner bar, neon flicker, grid dissolve, glint, mist...).

💾 **Text box font.** Prompts (and the text boxes in the generation, Extras and PNG Info tabs) **keep A1111's original font**, so what you type is always easy to read. The theme font applies to the rest of the interface.

😔 **If your system has reduced motion enabled** (for example, animations turned off in Windows), all animations are switched off and the interface stays static, still with the theme colors.

---

## ✅ Compatibility

| Engine | Version | Status |
|---|---|---|
| **AUTOMATIC1111** | 1.9.3 (Gradio 3.41.2) | ✅ Tested |
| **AUTOMATIC1111** | 1.8.0 – 1.9.2, and anything newer than 1.9.3 | 🟡 Should work (not tested) |
| **AUTOMATIC1111** | Older than 1.8.0 | ⚠️ May have problems |
| **Forge Neo** | Gradio 4.40.0 | ❓ Not tested, not guaranteed |
| **ComfyUI** | Any | ❌ Not compatible |

**AUTOMATIC1111.** MoreThemes has been tested on version **1.9.3**, which uses **Gradio 3.41.2**. It should also work on **1.8.0 and newer**. On older versions you may run into compatibility problems, and there are **no plans** to adapt the extension to versions older than 1.8.0.

**Forge Neo.** It hasn't been tested there. Compatibility is **not guaranteed**, because Forge Neo uses Gradio **4.40.0**, which is quite different from the one MoreThemes was built for. The extension may well work, but I can't promise it.

**ComfyUI.** MoreThemes is **not compatible** with ComfyUI.

---
## 📦 Installation

**From the interface (easiest):**

1. Open A1111 and go to the **Extensions** tab.
2. Open **Install from URL**.
3. Paste this GitHub repository's address into *URL for extension's git repository*.
4. Click **Install**.
5. Go to **Installed** and click **Apply and restart UI** (or fully restart A1111).

**Manually:**

1. Download this repository (green **Code → Download ZIP** button) and unzip it.
2. Put the folder inside `stable-diffusion-webui/extensions/`.
3. Restart A1111.

> 💡 The first time, fully restart A1111 and reload your browser with **Ctrl + F5**. "Reload UI" sometimes isn't enough for the new JavaScript to load.

---

## 🕹️ How to use it

1. In the bottom right corner you'll see a **round button with a paintbrush**. It's always visible, even when you scroll.
2. Click it and a menu with all the themes opens. Each one shows a small strip of its colors.
3. Click the one you want: it's applied instantly. The menu **stays open** after you pick one, so you can try several in a row.
4. To close it, click the brush again or press **Esc**.
5. To go back to how everything was, choose **Original**.

Your choice is saved in **your browser**, not on the server. If you open A1111 from another browser or device, you'll need to pick the theme there too.

---

## 🗑️ Uninstalling

Uninstalling MoreThemes is just deleting its folder:

1. **Close the WebUI** (close the console window or stop the process).
2. Go to `stable-diffusion-webui/extensions/` and **delete the MoreThemes folder** (it has the name it got when you installed it).
3. **Start the WebUI again.** You'll see that you can't change the default background.

If you ever reinstall it, copy your `tags.json` back into the new `data/` folder (create it if it doesn't exist) and you'll have all your tags, categories and settings again.

---

## 🛠️ If something doesn't work

- **I can't see the brush button, or nothing changes:** fully restart A1111 and reload with **Ctrl + F5**. If it's still the same, open your browser's developer tools (F12) and check the *Console* tab for errors.
- **I changed the files and I don't see it:** same thing, Ctrl + F5, and if that's not enough, restart A1111.
- **I want to remove it:** choose **Original** in the menu to turn the themes off, or delete the extension folder and restart.

## 📄 License

This project is licensed under the **MIT** license. You can use, modify and share it however you like, but **keep the copyright notice and the author's credits**. See the [LICENSE](LICENSE) file.

The software is provided "as is", without warranty of any kind.

## 💜 Credits

Created by **Trojan Creations**. Thanks for using the extension :)
