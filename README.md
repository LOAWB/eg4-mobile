# EG4 Solar Mini-Split Landing Page

Scroll-animated landing page for the EG4 12K BTU Hybrid Solar Mini-Split. Features Apple-style scroll-controlled exploded view animation.

## 🚀 Quick Deploy to Render

1. Push this repo to GitHub
2. Go to [render.com](https://render.com) → New → Static Site
3. Connect your GitHub repo
4. Settings:
   - **Build Command:** (leave blank)
   - **Publish Directory:** `.`
5. Click "Create Static Site"
6. Attach your custom domain in Settings → Custom Domains

## 📁 Project Structure

```
eg4-mobile/
├── index.html      # Main landing page
├── frames/         # 160 animation frames (f001.jpg - f160.jpg)
└── README.md       # This file
```

## 🔗 Form Integration (GoHighLevel)

The contact form submits leads directly to GHL via webhook:

**Webhook URL:** `https://services.leadconnectorhq.com/hooks/8uDfZwEms36rykE5axKL/webhook-trigger/33001a8d-ed27-46ea-990c-5d26635640f8`

**Data sent:**
```json
{
  "firstName": "John",
  "lastName": "Doe", 
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "555-123-4567",
  "address": "123 Main St, Phoenix AZ",
  "projectType": "new-install",
  "source": "EG4 Landing Page",
  "submittedAt": "2025-01-16T12:00:00.000Z"
}
```

## ✏️ Customization

### Change Colors
Edit the CSS variables in `index.html`:
- Primary red: `#e94560`
- Accent blue: `#00d9ff`
- Background: `#000`

### Update Webhook
Search for `GHL_WEBHOOK` in `index.html` and replace the URL.

### Edit Content
All content is in `index.html` - search for section comments like `<!-- STATS -->`, `<!-- FEATURES -->`, etc.

## 📱 Mobile Support

Uses image sequence animation (not video) for perfect mobile compatibility. Tested on:
- iPhone Safari ✓
- Android Chrome ✓
- Desktop Chrome/Firefox/Safari ✓

## 🎬 Animation Details

- **160 frames** extracted at 20fps
- **800px width** optimized for fast loading
- **~4MB total** for all frames
- Scroll-controlled via canvas (no video seeking issues)

## Need Help?

- Animation jittery? → Clear browser cache
- Form not submitting? → Check GHL webhook is active
- Frames not loading? → Ensure `frames/` folder is uploaded

---

Built with ❤️ for EG4 Electronics
