# PikPak-Motrix Download (Tampermonkey Script)

A Tampermonkey userscript that lets you **bulk-send files/folders from [PikPak](https://mypikpak.com/)** to **[Motrix](https://motrix.app/)** (aria2) for fast, reliable downloading.  
Supports **drag-select**, **multi-select**, **folder recursion with structure preserved**, a **draggable floating button**, and an in-page **RPC Settings (⚙️) panel** to set `MOTRIX_RPC_URL` and `MOTRIX_SECRET` without editing code.

---

## ✨ Features

- **Bulk send to Motrix** via aria2 JSON-RPC  
- **Preserve folder structure** under Motrix’s **Default Path**  
- **Select anything**: single, multi, “Select All”, **drag-to-select**  
- **Pagination aware**: walks through nested folders  
- **Floating “Download” button** (draggable, position is remembered)  
- **Built-in RPC settings (⚙️)** — edit `MOTRIX_RPC_URL` / `MOTRIX_SECRET` in the UI  
- **Keeps the dialog open after sending** (toggleable)  
- **Close dialog with “×”** at top-right  
- Works on `https://mypikpak.com/*` (after login)  

> ℹ️ PikPak **Premium** is recommended so that files have **direct download links** available for aria2.

---

## 📦 Requirements

- **Browser:** Chrome / Edge / Brave / Firefox (Chromium browsers recommended)  
- **Extension:** [Tampermonkey](https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en)  
- **Downloader:** [Motrix](https://motrix.app/) (uses embedded aria2 RPC)  
- **PikPak account:** Preferably Premium for stable direct links  

---

## 🚀 Quick Start

1. **Install Tampermonkey**  
   → Chrome Web Store: <https://chromewebstore.google.com/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?hl=en>

2. **Install Motrix**  
   → <https://motrix.app/>  
   Launch Motrix (it starts an aria2 RPC server).

3. **Add the userscript**  
   - In Tampermonkey, click **Create a new script…**, paste the script code, and **Save**.  
   - Ensure the script’s `@match` covers `https://mypikpak.com/*`.  
   - If your Motrix runs on a different host/port, include it in `@connect`, e.g.:

     ```js
     // @connect      192.168.1.9
     // @connect      *
     ```

4. **Open PikPak** (`https://mypikpak.com/`) and log in.  

5. **Use the floating button** (⬇️)  
   - **Drag** it to where you like (position is saved).  
   - **Click** it to open the bulk-send panel.  
   - **Click the small ⚙️** to open RPC Settings.  

6. **Configure RPC (first time only)**  
   - Set `MOTRIX_RPC_URL` (default: `http://127.0.0.1:19128/jsonrpc`)  
   - Set `MOTRIX_SECRET` if your aria2/Motrix uses a token (can be empty).  
   - Save. (The script auto-reads Motrix **Default Path** via `aria2.getGlobalOption`.)

7. **Select & Send**  
   - On a folder page, click **Select All** or **individual checkboxes**, or **drag across rows** to multi-select.  
   - Click **Send to Motrix**.  
   - Files will be queued in Motrix under:  
     `Motrix Default Path` **+** `relative PikPak folder structure`.

---

## 🖼️ Setup Screenshot

<img width="2438" height="1974" alt="Setup Screenshot" src="https://github.com/user-attachments/assets/626a398f-3b72-426a-b8e9-cd29c1faab6d" />

###### xnapper can be found [here](https://resources.upslong.com/setapp).
---

## 🔧 RPC / Network Notes

- **Default RPC URL (Motrix):** `http://127.0.0.1:19128/jsonrpc`  
  If Motrix runs on another machine/port (e.g. `http://192.168.1.9:6800/jsonrpc`), update it in **⚙️ Settings** and ensure the domain/IP is allowed by the userscript’s `@connect` lines.  

- **RPC Secret:**  
  If aria2/Motrix has `rpc-secret` enabled, fill it in **⚙️ Settings**. Leave blank if not set.  

- **CORS/Permissions:**  
  Tampermonkey needs `@connect` to the host you call. This repo’s script usually includes `@connect *` for convenience.  

---

## 🧭 Usage Tips

- **Preserve directory structure:**  
  The script sends each file with `options.dir = <Motrix Default Path + relative PikPak subfolder>`.  
  Make sure Motrix has a **Default Path** set (Preferences → Advanced).  

- **Keep dialog open after sending:**  
  Toggle **“Keep window open after sending”** in the panel footer.  

- **Close dialog:**  
  Click the **×** at the top-right.  

- **Drag-select:**  
  Click and drag across the item name area to select/deselect multiple rows.  

- **Single vs. multi-select:**  
  Use the left checkboxes freely; they won’t trigger bulk select.  

---

## ❗ Troubleshooting

### Nothing appears in Motrix
- Verify **RPC URL** and **Secret** in ⚙️ Settings (try `http://127.0.0.1:19128/jsonrpc` first).  
- In Tampermonkey **Dashboard → Script Settings → “@connect”**, ensure your RPC host is allowed (e.g. `127.0.0.1`, `localhost`, `192.168.x.x`, or `*`).  
- Check Motrix is **running** and not blocked by a firewall.  

### Folder structure not preserved
- Ensure Motrix **Default Path** is set.  
- If you changed it, open ⚙️ Settings and **Save** once (forces the script to re-fetch global options).  

### PikPak links fail
- A **Premium** account is recommended for stable direct links.  
- If an item has **no `web_content_link`**, it can’t be queued; see the panel log for per-file status.  

### “×” can’t close / dialog disappears unexpectedly
- The script stops site click-handlers from interfering, and the **×** closes the panel reliably.  
- If PikPak’s SPA re-renders the page, just click the floating button again.  

### How to test RPC quickly?
- Use the **“Test Connection”** button in ⚙️ Settings (calls `aria2.getVersion`).  

---

## 🔒 Privacy & Security

- RPC settings (`MOTRIX_RPC_URL`, `MOTRIX_SECRET`) and UI state are stored in **`localStorage`** on your machine.  
- No third-party analytics.  
- All requests go directly to **PikPak API** and your **Motrix/aria2 RPC** endpoint.  

---

## 🧩 Script Header Hints

If you host Motrix on a custom domain/IP, add it to `@connect`:

```js
// @connect      127.0.0.1
// @connect      localhost
// @connect      192.168.1.9
// @connect      *
```
Make sure the match rule exists:
```js
// @match        https://mypikpak.com/*
```

## 🗺️ Roadmap
	•	“Test Connection” shortcut in the main toolbar
	•	Optional tags/category per task
	•	Progress and speed hints from aria2 (getActive / tellStatus)
	•	Batch concurrency control & retry strategy

⸻

## 📜 License

MIT — use it, tweak it, ship it. Contributions welcome!

⸻

## 🙌 Credits
	•	Motrix￼ — polished GUI for aria2
	•	Tampermonkey￼ — userscript engine
	•	Thanks to the PikPak community for API findings and feedback!

⸻

## Appendix: Installation Walkthrough (Visual)
	1.	Install Tampermonkey → open dashboard → Create a new script.
	2.	Paste the userscript → Save → ensure it’s Enabled.
	3.	Visit mypikpak.com → log in → click the floating ⬇️ button.
	4.	Open ⚙️ Settings → set RPC URL/Secret → Save → Test Connection.
	5.	Select items → Send to Motrix → check Motrix queue.
