# संपूर्ण ज्ञान — PWA

## इसमें क्या है
- इंस्टॉल होने योग्य Progressive Web App (PWA)
- अपना नाम और लोगो: संपूर्ण ज्ञान
- कक्षा 6 से 12, SSC, रेलवे, पॉलिटेक्निक, अग्निवीर, रीजनिंग, GK/GS आदि के विभाग
- अपने विभाग और नोट्स जोड़ना, संपादित करना, हटाना
- खोज और JSON बैकअप/रीस्टोर
- Service Worker के जरिए ऐप shell ऑफलाइन उपलब्ध

## GitHub Pages पर मुफ्त प्रकाशित करने के चरण (Android मोबाइल)
1. GitHub में लॉगिन करें और **New repository** चुनें।
2. Repository का नाम `sampoorna-gyan` रखें और **Public** चुनें।
3. इस ZIP को extract करें। `index.html`, `manifest.webmanifest`, `sw.js`, `icons` सीधे repository के root में upload करें (किसी अतिरिक्त folder के अंदर नहीं)।
4. GitHub repository → **Settings** → **Pages** खोलें।
5. **Deploy from a branch** चुनें, Branch `main`, Folder `/ (root)` चुनकर Save करें।
6. कुछ मिनट बाद `https://YOUR-USERNAME.github.io/sampoorna-gyan/` खोलें।
7. Android Chrome में menu (⋮) → **Install app** या **Add to Home screen** चुनें।

## महत्वपूर्ण
- PWA इंस्टॉल के लिए वेबसाइट HTTPS पर प्रकाशित होनी चाहिए; GitHub Pages HTTPS देता है।
- ऐप का डेटा फिलहाल उसी ब्राउज़र/डिवाइस के localStorage में रहता है। अलग फोन में अपने आप sync नहीं होता।
- ब्राउज़र का डेटा साफ करने या ऐप डेटा मिटाने से पहले JSON backup डाउनलोड करें।
- यह starter PWA है, native APK नहीं। चाहें तो बाद में इसी वेब ऐप को Android package में बदला जा सकता है।
