<div align="center">
  
  # Free Fire Item icons API
<!-- <img src="banner.png" width="100%" alt="Free Fire Item Icons API — by Shah G Creator"/> -->
<br/>

[![CDN](https://img.shields.io/badge/CDN-jsDelivr-E84D3D?style=for-the-badge&logo=jsdelivr&logoColor=white)](https://www.jsdelivr.com/)
[![Format](https://img.shields.io/badge/Format-PNG-00C853?style=for-the-badge&logo=image/png&logoColor=white)](#)
[![Watermark](https://img.shields.io/badge/Watermark-Free-blueviolet?style=for-the-badge)](#)

[![License](https://img.shields.io/github/license/ShahGCreator/icon?style=flat-square&color=607D8B)](LICENSE)
[![Stars](https://img.shields.io/github/stars/ShahGCreator/icon?style=flat-square&logo=github&color=FFD700)](https://github.com/ShahGCreator/icon/stargazers)
[![Forks](https://img.shields.io/github/forks/ShahGCreator/icon?style=flat-square&logo=github&color=4FC3F7)](https://github.com/ShahGCreator/icon/network/members)
[![Last Commit](https://img.shields.io/github/last-commit/ShahGCreator/icon?style=flat-square&color=FF7043)](https://github.com/ShahGCreator/icon/commits/main)
[![Repo Size](https://img.shields.io/github/repo-size/ShahGCreator/icon?style=flat-square&color=26A69A)](#)

**High-quality Free Fire item icons — clean, watermark-free & CDN-powered.**

**A project by [Shah G Creator](https://github.com/ShahGCreator)**

[🚀 Quick Start](#-quick-start) • [💻 Code Examples](#-code-examples) • [⚠️ Errors](#-error-handling) • [📄 License](#-license) • [🤝 Contributing](#-contributing)

</div>

---

## 📖 Overview

A lightweight, **zero-authentication** icon API for Free Fire items. Every icon is served as a transparent **PNG** through the blazing-fast **jsDelivr CDN** — no API keys, no rate limits, no watermarks.

Perfect for:

- 🌐 Websites & web apps
- 🤖 Discord / Telegram bots
- 📱 Mobile & desktop applications
- 📊 Stats trackers & inventory tools

---

## ✨ Features

| | Feature | Description |
|:---:|---|---|
| 🚫💧 | **No Watermark** | Clean, original-quality icons |
| ⚡ | **Global CDN** | Delivered via jsDelivr edge network worldwide |
| 🔓 | **No Auth Required** | No API key, no signup — just use the URL |
| 🖼️ | **PNG Format** | Transparent background, ready for any UI |
| 🆓 | **100% Free** | Free for personal & community projects |
| 🔄 | **Always Updated** | New icons added as items release |

---

## 🚀 Quick Start

### Base Endpoint

```url
https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/{item_ID}.png
```

### Parameters

| Parameter | Type | Required | Description |
|---|---|:---:|---|
| `item_ID` | `integer` | ✅ | The unique in-game ID of the Free Fire item |

### 📌 Example Request

```url
https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/907092607.png
```

### 📥 Response

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/907092607.png" width="150" alt="Item 907092607"/>
<br/>
<sub>Item ID: <code>907092607</code> — served as <code>image/png</code></sub>
</div>

---

## 💻 Code Examples

<details>
<summary>🌐 <b>HTML</b></summary>

```html
<img
  src="https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/907092607.png"
  alt="Free Fire Item"
  width="120"
/>
```
</details>

<details>
<summary>⚡ <b>JavaScript (Fetch)</b></summary>

```js
const getItemIcon = (itemId) =>
  `https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/${itemId}.png`;

// Example: set an image source dynamically
document.querySelector("#item-icon").src = getItemIcon(907092607);
```
</details>

<details>
<summary>🐍 <b>Python (Download)</b></summary>

```python
import requests

item_id = 907092607
url = f"https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/{item_id}.png"

res = requests.get(url)
if res.status_code == 200:
    with open(f"{item_id}.png", "wb") as f:
        f.write(res.content)
    print("✅ Icon saved!")
else:
    print(f"❌ Icon not found (HTTP {res.status_code})")
```
</details>

<details>
<summary>🤖 <b>Discord.js Embed</b></summary>

```js
const { EmbedBuilder } = require("discord.js");

const embed = new EmbedBuilder()
  .setTitle("Free Fire Item")
  .setThumbnail(
    "https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/907092607.png"
  );

message.channel.send({ embeds: [embed] });
```
</details>

<details>
<summary>💻 <b>cURL</b></summary>

```bash
curl -o 907092607.png \
  "https://cdn.jsdelivr.net/gh/ShahGCreator/icon@main/PNG/907092607.png"
```
</details>

---

## ⚠️ Error Handling

| Status | Meaning | What to do |
|:---:|---|---|
| `200` | ✅ Icon found | Image is returned as `image/png` |
| `404` | ❌ Icon not found | Double-check the item ID — the icon may not exist in the repo yet |

> 💡 **Tip:** Always add an `onerror` fallback in your UI for missing icons.
>
> ```html
> <img src="..." onerror="this.src='fallback.png'" />
> ```

---

## ⚡ CDN Notes

- Icons are cached on jsDelivr's global edge network for maximum speed.
- Newly added icons may take a short time to propagate across CDN caches.
- For production apps, you can pin a specific commit instead of `@main` for guaranteed stability:
```url
  https://cdn.jsdelivr.net/gh/ShahGCreator/icon@<commit-hash>/PNG/{item_ID}.png
```

---

## 🤝 Contributing

Contributions are welcome! If you have missing icons or updated assets:

1. 🍴 Fork this repository
2. 🖼️ Add your PNG to the `PNG/` folder — named exactly as the item ID (e.g. `907092607.png`)
3. 🔁 Open a Pull Request

Please make sure icons are **clean, watermark-free and correctly named**.

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

> **Note:** The MIT License covers this repository's structure and tooling only. All Free Fire game assets and item icons are the property of **Garena International** and their respective owners, and are not re-licensed under MIT.

---

## ⭐ Support

If this project helps you, consider:

- Giving it a **star** ⭐ — it motivates further updates!
- Sharing it with other developers & bot creators 🚀
- Reporting missing icons via [Issues](https://github.com/ShahGCreator/icon/issues)

---

## 📜 Disclaimer

> This is an **unofficial, fan-made project** and is **not affiliated with, endorsed by, or connected to Garena or Free Fire** in any way. All game assets, item designs and trademarks belong to their respective owners. This repository is intended for **educational and community development purposes only**.

---

<div align="center">

### 👨‍💻 Author

**Shah G Creator**

[![GitHub](https://img.shields.io/badge/GitHub-ShahGCreator-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ShahGCreator)

---

<sub>Made with ❤️ for the Free Fire developer community</sub>

</div>
