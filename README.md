# Passport Studio Pro

A fast, privacy-focused, single-file web application for editing passport and ID photos directly in your browser. It combines one-time cached AI background removal with independent region retouching for **Hair**, **Face/Skin**, and **Clothing**.

🌐 **Live Website:** [Passport Studio Pro](https://sites.google.com/view/sacred-studio/)

---

## ✨ Features

- **Automatic Background Removal:** Uses Google's MediaPipe `ImageSegmenter` (`selfie_segmenter.tflite`, ~250 KB FP16). Automatically downloads and caches the model in **IndexedDB** once for offline use, applying a default **Passport Blue** background upon upload or paste.
- **Per-Region Editing:** Independently adjust **Contrast**, **Saturation**, **Sharpness**, and **Anti-Sharpness (Soften)** for:
  - **Hair**
  - **Face / Skin**
  - **Cloth**
- **Show Area Overlay:** Toggleable highlight overlay to visualize and refine editable masks with Paint/Erase brushes and adaptive edge protection.
- **Instant Upload Options:** Load images via the **Open** button, **Drag & Drop**, or **Clipboard Paste** (`Ctrl+V` / `Cmd+V`).
- **Editing Workflow:**
  - Dark / Light theme toggle
  - Split-screen Before/After comparison slider
  - Hold Original image preview
  - Undo / Redo history stack
- **Export Dialog:** Download clean images (without overlays) as **PNG** or **JPG** with an adjustable quality slider.
- **Add-on Manager:** Manage the cached AI model with one-click download or deletion.

---

## ⌨️ Keyboard Shortcuts

| Action | Shortcut |
| :--- | :--- |
| **Open Image** | `O` or `U` |
| **Undo** | `Z` or `Ctrl + Z` |
| **Redo** | `Y` or `Ctrl + Y` |
| **Auto Remove BG** | `A` |
| **Hold Original** | `Space` |
| **Compare Slider** | `Arrow Keys` |
| **Download as PNG** | `P` |
| **Download as JPG** | `S` or `J` |
| **Toggle Theme** | `T` |
| **Information** | `I` |

---

## 🚀 Run Locally

Because MediaPipe WASM and IndexedDB caching require an HTTP/HTTPS origin, serve the folder locally rather than opening `index.html` via `file://`:

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/passport-studio-pro.git](https://github.com/your-username/passport-studio-pro.git)
   cd passport-studio-pro
