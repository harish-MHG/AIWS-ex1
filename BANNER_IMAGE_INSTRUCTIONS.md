# 📸 How to Add Your Banner Image

## Quick Setup

The HTML file is configured to use your banner image. Follow these simple steps:

### Step 1: Prepare Your Banner Image
- **File Name**: `banner.jpg` (or use your own filename)
- **Location**: Place it in the same folder as `event.html` (in `d:\AIWS\`)
- **Recommended Size**: 800x300 pixels (width x height)
- **Supported Formats**: JPG, PNG, WebP, GIF

### Step 2: Where It Goes in Your Computer
```
d:\AIWS\
├── event.html
├── banner.jpg          ← Your banner image here
├── EXPERIMENT_DOCUMENTATION.md
└── QUICK_START.md
```

### Step 3: Current Code (Already Ready)
The HTML already has this line in it:

```html
<img src="banner.jpg" alt="Event Banner - Tech Summit 2026" class="banner-img">
```

**That's it!** Just place your `banner.jpg` in the same folder and it will automatically appear.

---

## If You Want to Use a Different Filename

If your image is named something different (e.g., `my_banner.png`):

### Find this line in `event.html` (around line 260):
```html
<img src="banner.jpg" alt="Event Banner - Tech Summit 2026" class="banner-img">
```

### Replace `banner.jpg` with your filename:
```html
<img src="my_banner.png" alt="Event Banner - Tech Summit 2026" class="banner-img">
```

---

## If Your Image is in a Different Location

### For images in a subfolder (e.g., in an `images` folder):
```html
<img src="images/banner.jpg" alt="Event Banner - Tech Summit 2026" class="banner-img">
```

### For images from the internet (using a URL):
```html
<img src="https://example.com/path/to/banner.jpg" alt="Event Banner - Tech Summit 2026" class="banner-img">
```

---

## Banner Image Specs & Tips

| Specification | Details |
|---------------|---------|
| **Recommended Size** | 800 x 300 pixels |
| **Aspect Ratio** | 2.67:1 (wide format) |
| **File Formats** | JPG, PNG, WebP, GIF |
| **File Size** | Keep under 500 KB for fast loading |
| **Purpose** | Event promotion, branding, eye-catching visuals |

### Design Tips:
- ✅ Use high-contrast colors for visibility
- ✅ Add event name/date clearly
- ✅ Include compelling tagline
- ✅ Maintain professional appearance
- ✅ Ensure text is readable at 300px height

---

## Testing Your Banner

1. **Place your banner.jpg file in d:\AIWS\ folder**
2. **Open event.html in your browser**
3. **Verify the banner appears in the "📸 Event Banner" section**
4. **Check that it displays properly (not stretched, good quality)**

If the image doesn't appear:
- Check the filename matches exactly (case-sensitive)
- Verify the file is in the correct folder
- Open browser console (F12) and check for errors
- Ensure image file is not corrupted

---

## Example: Creating Custom Banner

### Online Tools to Create Banner:
- [Canva](https://www.canva.com/) - Free design tool
- [Pixlr](https://pixlr.com/) - Browser-based editor
- [Photopea](https://www.photopea.com/) - Adobe-like editor
- [Pablo by Buffer](https://pablo.buffer.com/) - Quick banner maker

### Design Dimensions:
- Width: **800 pixels**
- Height: **300 pixels**
- Resolution: **72 DPI** (for web)

---

## HTML Code Reference

If you want to modify the banner section, here's the complete code:

```html
<!-- Event Banner Image -->
<div class="media-item">
    <h2>📸 Event Banner</h2>
    <img src="banner.jpg" alt="Event Banner - Tech Summit 2026" class="banner-img">
    <p style="margin-top: 10px; color: #666;">Event banner showcasing the Tech Summit 2026 promotional details.</p>
</div>
```

---

## CSS Styling for Banner

The banner is styled with this CSS (already in event.html):

```css
.banner-img {
    width: 100%;              /* Full width of container */
    height: 300px;            /* Fixed height */
    object-fit: cover;        /* Cover entire area, maintain aspect ratio */
    border-radius: 8px;       /* Rounded corners */
    box-shadow: 0 4px 15px rgba(0, 0, 0, 0.2);  /* Shadow effect */
}
```

---

## Quick Checklist

- [ ] Create or have your banner image ready
- [ ] Banner is 800x300 pixels or similar
- [ ] Image file is JPG, PNG, or WebP format
- [ ] File is named `banner.jpg` (or update the HTML code)
- [ ] File is placed in `d:\AIWS\` folder
- [ ] Open `event.html` in browser
- [ ] Verify banner appears in the media section
- [ ] Banner displays without stretching or distortion

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| **Image not showing** | Check filename matches exactly, verify file in correct folder |
| **Image is stretched/squashed** | Banner should be 800x300px or similar aspect ratio |
| **Image quality is poor** | Use high-quality source image, avoid resizing too much |
| **"Image failed to load" error** | Check file path, verify file exists, check browser console |
| **Image has white space around it** | This is normal - the 300px height container expects landscape images |

---

## Next Steps

1. **Prepare your banner image** (800x300px recommended)
2. **Save it as 'banner.jpg' in d:\AIWS\ folder**
3. **Open event.html in your browser**
4. **The banner will automatically display!**

No coding required if you follow these steps exactly! 🎉

---

**Need Help?**
- Browser Console Error? Press F12 to see detailed error messages
- Image Format Issue? Try converting to PNG if JPG doesn't work
- Size Issue? Ensure image is at least 800px wide
