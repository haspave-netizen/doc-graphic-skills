# Skill 14 — swipeflavour (Swipe Flavour Universe)

Reference bolna hai: **"Skill 14 lagao"** ya **"swipeflavour"**.
Full working demo (6 flavours, standalone, assets embedded): `swipe-flavour.html` isi folder me.
Source project: `~/workspace/sip-theory-swipe/` (index.html + assets/cut/*.webp).

## Kya hai
Swipe / drag / arrow / keyboard / wheel se poora product universe badal jata hai:
background gradient + accent rang + bada outline word + product + ingredients + naam/price, sab ek saath.
Drinks par bana tha (Sip Theory), par attar, perfume, jewellery, shoes, kisi bhi product par chalega:
glass ki jagah product cutout, ingredients ki jagah us product ke elements (phool, lakdi, stones, sole ke hisse).

## Teen rules (user ne fix karwaye the, todna mat)
1. **Product frame me band nahi hoga.** Arch/card frame ke andar photo = generic. Product hamesha transparent cutout, background par free-floating, drop-shadow ke saath.
2. **Elements 3D honge.** Flat CSS shapes ya emoji nahi. Photoreal cutout elements, front wale sharp aur product ke kinare ko overlap karte hue, peeche wale chhote + halka blur (depth).
3. **Elements generic tareeke se appear nahi honge.** Har swipe par staggered spring entrance + spark burst + idle float. Sirf fade = reject.

## Assets kaise bane (dobara research mat karo)
1. Image generation se sheet banao: ek wide image, 3 equal vertical panels, **pure solid white background**, har panel me sirf ek product centered, no shadow, no surface, no floating items. Ingredients ke liye 3x3 grid sheet, ek cell me ek isolated item, pure white.
2. Cutout: white background jo border se connected hai use transparent karo (scipy ndimage label on near-white pixels: min channel > 238, saturation < 22). Interior ke safed hisse (whipped cream) bach jate hain kyunki wo border se connected nahi.
3. Edge saaf karo: alpha par MinFilter(3) erode + GaussianBlur(0.7), warna dark background par safed fringe dikhta hai. Chhote stray components hatao (largest component ke 1% se chhote).
4. WebP quality 82-88, product height ~980px, ingredients ~420px.

## Animation recipe (exact values demo me hain)
- Product exit: 340ms, translateX(-dir*130px) rotate(-dir*7deg) scale(.94), fade out, cubic-bezier(.5,0,.8,.4).
- Product enter: 780ms, translateX(dir*170px) rotate(dir*9deg) scale(.92) se overshoot translateX(-dir*16px) scale(1.02) (offset .68) phir settle. cubic-bezier(.16,1,.3,1).
- Ingredients entrance: WAAPI, har element delay 120 + n*85ms, duration 900ms, from translate(dir*70px,44px) scale(.45) rotate(rot-26deg), offset .62 par scale(1.1) rotate(rot+4deg), phir settle. Easing cubic-bezier(.16,1.3,.3,1). Back elements ka target opacity .6.
- Spark burst: 16 dots accent rang me, center se radial bahar, 850-1250ms, delay 180ms.
- Idle: product bob 5.2s translateY -16px rotate ±.6deg; ingredients float 5.6-7.1s alag-alag duration/delay, translateY -15px rotate +3.5deg; dashed ring 46s rotate; halo pulse 4.6s.
- Text: copy stagger rise 36px + blur(7px) se sharp, chips scale(.7) se pop.
- Mouse parallax sirf product par. Swipe threshold 46px. Busy-lock par 1400ms ka safety timeout (animation onfinish kabhi miss ho jata hai).
- prefers-reduced-motion par WAAPI animations skip.

## Data structure
Har variant ek object: name, sub, word (bada outline word), accent, bg [light, dark] gradient pair,
glass (product cutout), ing [3 ingredient cutouts], kicker, tag, price, notes.
Naya product = naya data + naye cutouts, code wahi.
