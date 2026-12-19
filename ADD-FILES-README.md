# Naye mod / files kaise add karein

Folder aisa dikhna chahiye:

```
index.html      <- poori site, ek hi file
modModels/                    <- saari download files yahan
  README.txt
  sample-mod.glb
  mod-install-guide.pdf
```

`index.html` ko akela mat uthana — `modModels/` folder uske saath hi rahega,
warna download buttons 404 denge.

## 1. Nayi file daalo

Apni file `modModels/` folder mein copy karo, aur naam simple rakho:

- `neon-cars.glb`  (theek)
- `neon cars final(2).glb`  (mat rakho — space aur bracket se link toot ta hai)

Chhote letters aur hyphen best hain.

## 2. Mod entry banao

HTML file kholo (Notepad / VS Code), `MODS` list dhoondo. Ek block copy karke
badlo:

```js
{
  name: "Neon Drift Car Pack",
  code: "ADS-NTR-4821",              // code chahiye to rakho, warna line hata do
  category: "Vehicles",              // nayi category khud chip ban jayegi
  format: "GLB",
  colors: ["#6b3ef5", "#5ec8ff"],
  note: "Ek line ka description.",
  tags: ["car", "drift"],
  file: "modModels/neon-cars.glb",       // download file ka path
  size: "2.4 MB"                     // button par dikhega
}
```

Bas. Save karo, page refresh karo — card par **Download** button aa jayega.

## 2b. Preview image aur share

Har mod par preview photo aur share button lag sakta hai:

```js
  image: "modModels/maze-1.jpg",     // card par dikhne wali photo
  images: [                      // poora gallery (lightbox mein khulta hai)
    "modModels/maze-1.jpg",
    "modModels/maze-2.jpg",
    "modModels/maze-3.jpg"
  ]
```

- `image` = card ka artwork (photo na do to category ka icon aata hai).
- `images` = Preview button dabane par gallery; na do to sirf `image` dikhega.
- Photo 1400px chaudi aur ~100 KB rakhna best hai — site fast rehti hai.
- **Share** button har card par apne aap aata hai: phone par WhatsApp/Insta
  share sheet khulti hai, desktop par link copy hota hai. Link seedha us mod
  ke card par le jaata hai (`#/mod/<naam>`).

## 3. Code ke bina, sirf file

`code` line hata do. Card mein sirf Download button dikhega — PDF guide,
texture pack, reference sheet ke liye perfect.

## 4. Google Drive / Dropbox se bhi de sakte ho

Bade file (100 MB+) host par mat rakho. Drive link daal do:

```js
file: "https://drive.google.com/file/d/XXXXXXXX/view",
size: "180 MB"
```

http/https link par button naya tab kholta hai. Link ko "Anyone with the link"
par share karna zaroori hai.

## 5. Ek mod mein code + file dono

Dono lines rakho — card par Copy button aur Download button dono aayenge.

## 6. Category aur filter

`category` jo bhi likhoge, uska chip apne aap ban jayega. Search bhi file ke
naam/format par chalti hai.

## Host karne se pehle

1. `SITE` block mein apna WhatsApp channel link daalo.
2. `modModels/` ke sample files hata do (ya apni rakh lo).
3. Poora folder upload karo — GitHub Pages, Netlify, ya cPanel `public_html`.
4. `modModels/` folder ko bhi upload karna mat bhoolna.

## Dhyaan rakho

- Sirf wahi files share karo jinke distribution ke tum allowed ho.
- Bahut badi file = slow site. 5-10 MB se zyada ho to Drive link better hai.
- Har file antivirus se scan karo, aur users ko bhi backup lene ko bolo
  (privacy page mein ye already likha hai).
