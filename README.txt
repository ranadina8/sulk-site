# SULK website — kaise live karna hai

## 1. Pehle apni details bharo
File: `index.html` — sabse neeche `<script>` ke andar:

```js
const WA_NUMBER = "919999999999";   // apna WhatsApp number (country code + number, + ke bina)
const IG_HANDLE = "sulk";           // apna Instagram username (@ ke bina)
```

Aur agar package price/naam badalna ho to HTML me `id="pricing"` wale section me text edit kar do.

Photo lagani ho to `images/` folder banao, file rakho, aur `index.html` me
`<img src="images/shop.jpg" alt="">` jaisa tag daal do.

## 2. Live karna (free, 5 minute)
Sabse aasan — **Netlify Drop**:

1. https://app.netlify.com/drop kholo
2. `sulk-site` folder drag-drop karo
3. Bas — link mil gaya (jaise `sulk-abc123.netlify.app`)
4. Netlify me "Site settings → Change site name" se naam `sulk` kar sakte ho → `sulk.netlify.app`

Doosra option — **GitHub Pages** (GitHub account chahiye):
1. Naya repo `sulk-site` banao, `index.html` upload karo
2. Settings → Pages → Branch: main → Save
3. Link: `https://<username>.github.io/sulk-site/`

Apna domain (`sulk.in` ~₹800/saal) lena ho to Netlify/GitHub Pages dono me custom domain add ho jata hai.

## 3. Client ko kya dikhana hai
- Website link WhatsApp pe bhej do
- Instagram bio me link daal do
- Google Business Profile ke "website" field me bhi lagao

## 4. Kya-kya hai is page me
- Hero + free sample reel CTA (WhatsApp pe seedha message draft ke saath khulta hai)
- Services (reels / WhatsApp replies / Google profile)
- 3 packages: ₹9,000 · ₹25,000 · ₹50,000 + UAE AED 399
- How it works (4 steps)
- FAQ
- Floating WhatsApp button (mobile pe hamesha dikhta hai)

Note: saare WhatsApp buttons apne aap sahi message ke saath khulte hain — plan ke hisaab se message badal jata hai.
