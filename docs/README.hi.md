<p align="center">
  <a href="README.es.md">Español</a> · <a href="../README.md">English</a> · <a href="README.zh.md">简体中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.ko.md">한국어</a> · <strong>हिन्दी</strong> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <a href="README.de.md">Deutsch</a> · <a href="README.tr.md">Türkçe</a> · <a href="README.pt.md">Português</a>
</p>

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=hi"><img src="cover.hi.png" width="100%" alt="AMD Radeon RX 7800 XT · इंटरैक्टिव 3D मॉडल खोलकर देखें"></a>

<p align="center">
  <strong><a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=hi">3D मॉडल खोलें</a></strong> · <a href="https://github.com/yakotoshi/radeon-7800-xt-3d/raw/refs/heads/main/index.html">HTML डाउनलोड करें</a> · <a href="#controls">नियंत्रण</a> · <a href="#sources">स्रोत</a>
</p>

## पंखों के नीचे क्या है?

आवरण और हीटसिंक उठाकर देखें। बीच में Navi 32 GPU और उसके चारों ओर आठ मेमोरी चिप हैं। बोर्ड पलटकर GPU के ठीक पीछे छोटे कैपेसिटर पास से देखें।

**2,133 पुर्ज़ों** में से किसी को भी चुनें, अलग करें और घुमाएँ। हर पुर्ज़े का छोटा परिचय है। “कैसे काम करता है?” में और जानकारी मिलेगी।

<a href="https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=hi&amp;view=exploded"><picture><source media="(prefers-reduced-motion: reduce)" srcset="../explore.png"><img src="../teardown.webp" width="100%" alt="खुला हुआ कार्ड, GPU और PCB के पीछे के पुर्ज़े"></picture></a>

### एक मिनट में आज़माएँ

1. **टूर शुरू करें** चुनें। बिना आवाज़ वाला टूर 2 मिनट 17 सेकंड चलता है।
2. जब हीटसिंक उठ रहा हो, लगभग [**0:42**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=hi&t=42) पर टूर रोकें।
3. **पुर्ज़े** खोलकर [**0408**](https://yakotoshi.github.io/radeon-7800-xt-3d/?lang=hi&t=42&part=0408) खोजें। सिरेमिक कैपेसिटर को पास लाने के लिए उसे चुनें।
4. **अलग करें** चुनें। बिंदीदार रेखा पुर्ज़े की मूल जगह दिखाती है। उसके संपर्क पास से देखने के लिए **अकेला दिखाएँ** चुनें।
5. **जारी रखें** चुनें। कैपेसिटर अपनी जगह लौटेगा और हीटसिंक वहीं से उठना जारी रखेगा।

<a id="controls"></a>
## नियंत्रण

| क्रिया | फ़ोन | कंप्यूटर |
| --- | --- | --- |
| घुमाएँ | एक उँगली से खींचें | बायाँ बटन दबाकर खींचें या तीर वाली कुंजियाँ दबाएँ |
| ज़ूम | दो उँगलियाँ पास लाएँ या फैलाएँ | चाहे गए हिस्से पर स्क्रॉल करें |
| खिसकाएँ | दो उँगलियों से खींचें | दायाँ या बीच का बटन दबाकर खींचें |
| नज़र की धुरी पर घुमाएँ | दो उँगलियाँ घुमाएँ | Shift दबाकर खींचें या Q / E |
| पुर्ज़े पर फ़ोकस | दो बार टैप करें | दो बार क्लिक करें या F |
| कार्ड पलटें | पलटें बटन | B |
| स्क्रीन में समाएँ | फ़्रेम वाला बटन | Home |

### शुरुआत करें

फ़ोन या कंप्यूटर पर WebGL वाले ब्राउज़र में मॉडल खोलें। भाषा बदलने के लिए ग्लोब चुनें। कंप्यूटर पर `index.html` डाउनलोड करके ऑफ़लाइन भी खोल सकते हैं।

दृश्य, 3D आकृतियाँ, विवरण, सभी 11 भाषाएँ, [Three.js](https://threejs.org/) और [Manrope](https://github.com/sharanda/manrope) एक ही HTML फ़ाइल में हैं। लाइब्रेरी और फ़ॉन्ट के लाइसेंस भी इसमें हैं। बिल्ड या सर्वर की ज़रूरत नहीं है।

<a id="sources"></a>
## मॉडल की सटीकता

यह मॉडल **Radeon RX 7800 XT Made by AMD** के रेफ़रेंस डिज़ाइन पर आधारित है। बोर्ड के दोनों तरफ़ के हिस्से, कूलर और जोड़ तस्वीरों से बनाए गए हैं। माप, छिपी सतहें, चालक पटरियाँ और कुछ छोटे पुर्ज़े अनुमानित हैं। जिन मानों और सर्किट में काम की पुष्टि नहीं हुई है, उन्हें पुर्ज़ों के नोट में बताया गया है।

सोल्डर किए गए पुर्ज़े भी मॉडल में अलग कर सकते हैं। यह शैक्षिक मॉडल कार्ड का काम समझाता है। मरम्मत के लिए अपने बोर्ड के सही मॉडल के दस्तावेज़ देखें।

- रेफ़रेंस कार्ड की विशेषताएँ — [AMD](https://www.amd.com/en/products/graphics/desktops/radeon/7000-series/amd-radeon-rx-7800-xt.html)
- PCB और बिजली की आपूर्ति — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/4/)
- कूलिंग सिस्टम — [Igor’sLAB](https://www.igorslab.de/en/radeon-rx-7800xtx-and-rx-7700xt-review/5/)
- कार्ड खोलने की तस्वीरें — [TechPowerUp](https://www.techpowerup.com/review/amd-radeon-rx-7800-xt/3.html) · [Hardware Busters](https://hwbusters.com/gpu/amd-radeon-rx-7800-xt-rx-7700-xt-performance-power-analysis-noise-output/5/)
- बाहरी बनावट, पोर्ट और माप — [LanOC](https://lanoc.org/review/video-cards/amd-radeon-rx-7800-xt?start=2)
