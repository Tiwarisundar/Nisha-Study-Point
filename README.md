# 🎓 Nisha Study Point — Backend (Render ke liye)

Yeh backend hai — API server + database + file uploads (materials/videos/QR codes).

## ✅ Maine kya fix kiya hai is project mein

Aapke diye gaye zip mein kuch cheezein missing/broken thi, maine fix kar di:

1. **`public/` folder missing thi** — index.html, admin.html, user.html, css/, js/, assets/ root mein flat pade the, lekin `server.js` aur `capacitor.config.json` dono `public/` folder expect karte hain. Maine sab kuch sahi jagah `public/` ke andar move kar diya.
2. **`middleware/` folder poori tarah missing thi** — har route file (`auth.js`, `courses.js`, etc.) `../middleware/auth` require karti thi, lekin woh file zip mein thi hi nahi. Server start hi nahi hota tha (`Cannot find module`). Maine yeh file dobara bana di.
3. **Per-course QR images kabhi dikhti nahi thi** — `routes/courses.js` mein QR upload karne ka route tha, lekin `server.js` mein `/uploads/courses` ko static serve karne wala route hi missing tha. Add kar diya.
4. **Material/Video "View" links 401 error dete the** — jab link browser mein naye tab mein khulta hai (`<a href target="_blank">`), woh Authorization header nahi bhej sakta, sirf URL mein `?token=...` bhej sakta hai. Middleware sirf header check karta tha, query token nahi. Ab dono accept karta hai.

Maine poora flow **test kiya hai** (course create → material/video upload → view/stream → student payment → admin approve → unlock) — sab kaam kar raha hai.

## Render par Deploy Kaise Karein

1. **GitHub par push karein**: Is folder ko ek naye GitHub repository mein push karein (`git init`, `git add .`, `git commit`, phir GitHub par naya repo banake push karein).
2. **Render.com** par account banayein (GitHub se sign in kar sakte hain).
3. Dashboard mein **"New +" → "Web Service"** click karein, apna GitHub repo select karein.
4. Settings:
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Instance Type**: Starter ($7/month) — persistent disk ke liye zaroori hai
5. **Persistent Disk add karein** (zaroori hai, warna database/uploads restart par delete ho jayenge):
   - "Disks" tab → "Add Disk"
   - Mount Path: `/opt/render/project/src/data` (database ke liye)
   - Ek aur disk: Mount Path: `/opt/render/project/src/uploads` (files ke liye)
   - Agar Render sirf ek disk allow kare, to poore project root ko ek disk se mount karna padega — Render docs check karein "multiple disks" ke liye
6. **Environment Variable** add karein: `JWT_SECRET` = koi bhi lamba random string (security ke liye)
7. Deploy karein — kuch minutes lagenge.
8. Deploy hone ke baad aapko ek URL milega, jaisa: `https://nisha-study-point-xxxx.onrender.com`

## Is URL ko yaad rakhein!

Yeh URL aapko **frontend** (Cloudflare Pages wala) mein `public/js/api.js` file ke andar daalna hoga (`Api.base` variable mein). Agar aap poora project (backend + frontend dono) sirf Render par hi rakhna chahte hain (Cloudflare use nahi karna), to kuch change karne ki zarurat nahi — yeh already backend + frontend dono serve karta hai.

## Demo Admin Login

```
Email: admin@nishastudypoint.com
Password: VinayNisha@2026
```

## Local Testing

```bash
npm install
npm start
```
Browser mein `http://localhost:3000` kholein.
