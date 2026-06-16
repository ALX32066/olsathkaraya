# 🚀 O/L සත්කාරය | Math Seminar Platform

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=auto&height=220&section=header&text=O/L%20Sathkaraya&fontSize=56&animation=fadeIn&fontAlignY=38" alt="Header" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Role-Lead%20Developer-blue?style=for-the-badge&logo=github" alt="Role" />
  <img src="https://img.shields.io/badge/UI--UX-Premium%20Design-amber?style=for-the-badge" alt="Design" />
  <img src="https://img.shields.io/badge/Status-Production--Ready-success?style=for-the-badge" alt="Status" />
</p>

---

## 👨‍💻 Developer Statement (නිර්මාණකරුගේ ප්‍රකාශය)
> **"සාමාන්‍ය පෙළ සිසුන්ගේ ගණිතය විෂය සමත් ප්‍රතිශතය ඉහළ නැංවීම සඳහා ක්‍රියාත්මක වන 'O/L සත්කාරය' ස්වේච්ඡා වැඩපිළිවෙළෙහි නිල වෙබ් අඩවිය සහ දත්ත පාලන පද්ධතිය (Admin Panel) මුල සිට සම්පූර්ණයෙන්ම මා විසින් ස්වාධීනව නිර්මාණය කරන ලදී."** > 
> මෙහිදී පරිශීලක අත්දැකීම (UX) උපරිම කිරීම සඳහා නවීන තාක්ෂණික ක්‍රමවේද සහ ජංගම දුරකථන සඳහා මැනවින් ගැළපෙන (Mobile Responsive) සජීවීකරණ (Animations) භාවිත කර ඇත.

---

## ✨ Core Features (ප්‍රධාන පද්ධති උපාංග)

* **🌓 Auto-Dark Mode Engine:** වෙබ් අඩවියට පිවිසෙන විට ප්‍රධාන වශයෙන්ම Premium Dark Mode එකෙන් ලෝඩ් වන අතර, අවශ්‍ය නම් පමණක් Light Mode එකට මාරු විය හැක. පරිශීලකයාගේ තේරීම `LocalStorage` මඟින් මතක තබා ගනී.
* **📱 Mobile Optimized Design & Smart Scroll-Glow:** ජංගම දුරකථන වලින් වෙබ් අඩවිය පරිශීලනය කරන විට අයිනේ ඇති Scrollbar එක සඟවා ඇති අතර, සිසුන් පහළට Scroll කරගෙන යද්දී "අපගේ අරමුණ" කාඩ්පත් ස්වයංක්‍රීයව රන්වන් පැහැයෙන් (Gold Glow) එක් වරක් Pulse වී නිවී යන සුමට සජීවීකරණයක් (Scroll-Activated IntersectionObserver) ඇතුළත් කර ඇත.
* **💼 Live Admin Dashboard:** `admin.html` පිටුව හරහා පද්ධතියට නව පාසල් සහ දේශකවරුන් ඇතුළත් කිරීමට, වෙනස් කිරීමට (Edit) සහ ඉවත් කිරීමට (Delete) හැකි පූර්ණ CRUD පද්ධතියක් (CRUD System via LocalStorage).
* **🔐 Security Gate:** අනවසර පුද්ගලයින්ට දත්ත වෙනස් කළ නොහැකි ලෙස Session-based Authentication මුරපද පද්ධතියක් ක්‍රියාත්මක වේ.

---

## 🛠️ Tech Stack (භාවිත කළ තාක්ෂණයන්)

<p align="left">
  <a href="https://developer.mozilla.org/en-US/docs/Web/HTML" target="_blank" rel="noreferrer"> 
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/html5/html5-original-wordmark.svg" alt="html5" width="40" height="40"/> 
  </a> 
  <a href="https://tailwindcss.com/" target="_blank" rel="noreferrer"> 
    <img src="https://www.vectorlogo.zone/logos/tailwindcss/tailwindcss-icon.svg" alt="tailwindcss" width="40" height="40"/> 
  </a> 
  <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript" target="_blank" rel="noreferrer"> 
    <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/javascript/javascript-original.svg" alt="javascript" width="40" height="40"/> 
  </a>
</p>

* **Frontend Architecture:** HTML5 (Semantic Structure)
* **Styling & Responsive Engine:** Tailwind CSS (Fluid Typography, Dark Mode Classes) & Custom CSS3
* **Dynamic Logic Engine:** Vanilla JavaScript (ES6+, DOM Manipulation, Intersection Observer API, LocalStorage/SessionStorage Management)

---

## 📸 Interface Preview (පෙනුම)

| 🌌 Dark Mode & Responsive Cards | 🛡️ Secure Admin Dashboard |
| :---: | :---: |
| ![Premium Dark UI](https://images.unsplash.com/photo-1507238691740-187a5b1d37b8?auto=format&fit=crop&q=80&w=400) | ![Admin Panel](https://images.unsplash.com/photo-1551288049-bebda4e38f71?auto=format&fit=crop&q=80&w=400) |
| *කාඩ්පත්වල පහළ කොටස වෙබ් අඩවියේ පසුබිමෙන් වෙන්ව පෙනෙන සේ සකසා ඇත.* | *සම්පූර්ණ ක්‍රියාකාරී දත්ත කළමනාකරණ පද්ධතිය.* |

---

## 📂 Project Structure (ගොනු සැකැස්ම)
```text
├── index.html        # ප්‍රධාන පරිශීලක අතුරුමුහුණත (Landing Page)
├── admin.html        # පරිපාලන සහ දත්ත කළමනාකරණ පිටුව (Admin Panel)
├── style.css         # Custom Animations, Glassmorphism සහ Mobile Scrollbar නිවැරදි කිරීම්
├── script.js        # Dark/Light Mode, Auto-Load, Scroll-Glow සහ CRUD Core Engine
└── logo.png          # ආයතනික නිල ලාංඡනය
