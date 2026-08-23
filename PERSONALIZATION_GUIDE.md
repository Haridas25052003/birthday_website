# Gayu's Birthday Gift — Personalization Guide

## Overview

This is a personalized version of the "Interactive Birthday Gift" project configured for **Gayu**. The animation automatically launches when the page loads, and includes personalized elements throughout the experience.

---

## How to Customize

All personalization settings are in **one simple location** in `birthday.js`:

### Configuration Section (at the top of `birthday.js`)

```javascript
const BIRTHDAY_CONFIG = {
  name: "Gayu",
  birthday: "26/8/26",
  photo: "./assets/sister.jpg",
  message: `my lovely sister`,
};
```

### Update These Fields:

1. **`name`** — The birthday person's name
   - Used in: "Happy Birthday, [NAME] ❤️"
   - Change to: `"Gayu"` or any other name

2. **`birthday`** — Birth date in DD/MM/YY format
   - Used in: "Born on [DATE] ❤️"
   - Example formats:
     - `"26/8/26"` → "Born on 26 August ❤️"
     - `"15/3/95"` → "Born on 15 March ❤️"
     - `"1/12/00"` → "Born on 1 December ❤️"

3. **`photo`** — Path to the birthday person's photo
   - Used in: The circular photo in the final scene
   - File location: `./assets/sister.jpg`
   - **How to add your photo:**
     1. Place your image file in the `assets` folder
     2. Update the path: `"./assets/your-photo.jpg"`
     3. Supported formats: JPG, PNG, WebP
     4. Recommended size: Square image (e.g., 800×800px)
     5. File size: Keep under 2MB for fast loading

4. **`message`** — Personal birthday message
   - Used in: The final text line below the date
   - Can be multi-line: Use backticks (`) for long messages
   - Example:
     ```javascript
     message: `My lovely sister,
     thank you for being you.
     Wishing you an amazing year!`
     ```

---

## Animation Flow

When you open the website:

1. **Scene opens** — The warm paper background fades in with a beating heart
2. **Auto-launch** (0.8 seconds) — The arrow automatically launches at the heart
3. **Heart bursts** → Rose flood fills the screen
4. **Kinetic wish** → "Happy Birthday" animates up with a camera push
5. **Tree blooms** → A beautiful blossom tree grows into a heart shape
6. **Final scene** — Reveals:
   - Sister's photo (circular, with soft glow)
   - "Happy Birthday, [NAME] ❤️"
   - "Born on [DATE] ❤️"
   - The personal message
   - "Here's to a year that blooms"

---

## File Structure

```
Gayu-Birthday/
├── index.html               ← HTML structure (no changes needed)
├── birthday.js              ← Main animation code + CONFIG HERE
├── birthday.css             ← Styling (no changes needed)
├── assets/
│   ├── sister.jpg           ← Add the birthday person's photo here
│   └── README.txt           ← Placeholder
├── public/
│   ├── favicon.png
│   └── textures/
└── package.json             ← Project config
```

---

## Setup Instructions

### 1. Add the Photo

1. Find a nice photo of the birthday person (preferably square)
2. Place it in the `assets` folder
3. Name it `sister.jpg` (or update the `BIRTHDAY_CONFIG.photo` path)
4. Supported formats: `.jpg`, `.png`, `.webp`

### 2. Edit the Configuration

1. Open `birthday.js` with any text editor
2. Find the `BIRTHDAY_CONFIG` section (near the top)
3. Update:
   - `name` → The birthday person's name
   - `birthday` → Their birthday (DD/MM/YY format)
   - `photo` → Path to their photo
   - `message` → Your personal birthday message

### 3. Test & Launch

**Option A: Simple (No Installation)**
- Open `index.html` in a web browser
- The animation will play automatically

**Option B: Development Server (Best Quality)**
```bash
npm install
npm run dev
```
Then open `http://localhost:5173` in your browser.

**Option C: Build for Production**
```bash
npm install
npm run build
```
Upload the `dist/` folder to your web hosting.

---

## What Was Modified

The original project has been carefully personalized **without changing the visual design**:

### HTML Changes (`index.html`)
- Added photo container: `<div class="wish__photo-wrap">`
- Added date element: `<p class="wish__date">`
- Added message element: `<p class="wish__message">`

### JavaScript Changes (`birthday.js`)
- **Added** configuration section at the top
- **Added** `formatBirthday()` function (DD/MM/YY → "D Month")
- **Added** `setupPersonalization()` function (loads photo, sets text)
- **Added** auto-launch delay (0.8 seconds after load)
- Photo loads dynamically from `BIRTHDAY_CONFIG.photo`

### CSS Changes (`birthday.css`)
- **Added** `.wish__photo-wrap` styles (circular frame, soft glow, shadow)
- **Added** `.wish__date` styles (elegant text reveal)
- **Added** `.wish__message` styles (italic subtext)
- All new elements fade in smoothly with the existing animation timeline

### What Stayed the Same
✅ Heart animation  
✅ Bow and arrow design  
✅ Arrow flight physics  
✅ Heart collision and burst  
✅ Pink transition effect  
✅ Tree growth animation  
✅ Heart blossom animation  
✅ Overall visual style and color palette  
✅ Particle effects  
✅ Smooth transitions  

---

## Photo Tips

**What Works Best:**
- Portrait photos (face fills most of the frame)
- Smiling or happy expressions
- Good lighting
- Square aspect ratio
- 800×800px to 2000×2000px
- JPG or PNG format

**Photo Will Appear:**
- In the final scene before the birthday message
- Circular, with soft shadows
- Fade-in animation
- If photo fails to load, the area gracefully disappears

---

## Troubleshooting

### Photo not showing?
1. Check file path in `BIRTHDAY_CONFIG.photo` matches the actual file
2. Ensure file is in the `assets` folder
3. Check file name for typos (case-sensitive on some systems)
4. Open browser console (F12) for error messages

### Date format wrong?
- Format must be `"DD/MM/YY"`
- `"26/8/26"` → August 26, 2026 ✓
- `"08/26/26"` → Invalid ✗

### Want to disable auto-launch?
Find this line in `birthday.js`:
```javascript
gsap.delayedCall(0.8, autoFire);
```
Comment it out or delete it. The bow will then require manual interaction.

### Fonts not loading?
- Check internet connection (fonts are loaded from Google Fonts)
- Or let the page load for a few seconds

---

## The Four Acts

1. **Act 1 — The Invitation**
   - A beating heart awaits
   - Arrow automatically launches (no interaction needed)

2. **Act 2 — The Strike**
   - Arrow hits heart and bursts into rose
   - Camera follows the impact

3. **Act 3 — The Wish**
   - "Happy Birthday" animates upward
   - Kinetic typography with camera push
   - Rose background with subtle effects

4. **Act 4 — The Tree**
   - Gold light blooms
   - Blossom tree grows into a heart shape
   - Reveals personalized final message
   - Photo, name, date, and message appear

---

## Browser Support

Works on all modern browsers:
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

Requires JavaScript enabled.

---

## Need Help?

The code is heavily commented. Key sections:

- **Configuration:** Line ~30 in `birthday.js`
- **Personalization function:** Search for `setupPersonalization()`
- **Auto-launch:** Search for `gsap.delayedCall(0.8, autoFire);`
- **Photo/Date/Message loading:** In `setupPersonalization()` function

---

## Credits

Original "Interactive Birthday Gift" project: https://github.com/cccccccccccccccccccccccccccccccccc  
Personalization modifications: Configured for Gayu

Enjoy the birthday gift! ❤️
