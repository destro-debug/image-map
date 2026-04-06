# 🖼️ Interactive Image Tracker

![Browser](https://img.shields.io/badge/Browser-Modern-blue)
![Language](https://img.shields.io/badge/Language-HTML%2FCSS%2FJS-yellow)

A lightweight browser-based tool for visually tracking click coordinates on any image. Import an image from your computer or provide an online URL, and track points with live coordinates, crosshair, and click markers.

---

## 🚀 Features

- Import images locally or via URL  
- Live cursor coordinates displayed on screen  
- Crosshair follows the cursor for precision  
- Click to place a dot on the image  
- Labels show `(X, Y)` coordinates next to each dot  
- Log panel shows all recorded points  
- Reset button clears all markers  

---

## 📸 Screenshots

### Initial Interface
![Site Screenshot](site.png)

### Image Loaded for Tracking
![Image Loaded](site-img.png)

### Example with Mapped Points
![Mapped Image](site-img-mapped.png)

---

## 📝 How to Use

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox).  
2. Import an image by either:  
   - Selecting a local file via the **file input**  
   - Entering an online image URL and clicking **Load URL**  
3. Move your cursor over the image to see live coordinates.  
4. Click on the image to create a dot with coordinates.  
5. Click **Reset Dots** to clear all markers.  
6. The log below the image keeps a history of all clicks.  

---

## 📂 Files

- `index.html` – Main HTML file containing HTML, CSS, and JavaScript  
- `site.png` – Initial interface screenshot  
- `site-img.png` – Example image loaded for tracking  
- `site-img-mapped.png` – Example image with click points mapped  

---

## ⚡ Requirements

- Modern web browser with JavaScript enabled  
- Internet connection only required for loading images via URL  

---

## 💡 Future Improvements

- Export coordinates to CSV or JSON  
- Add support for rectangles, circles, and polygons  
- Generate ready-to-use `<map>` HTML code  

---

## 👤 Author

Destro – Personal interactive image tracker project  

---

## 📝 License

MIT License
