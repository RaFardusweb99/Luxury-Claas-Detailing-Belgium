# Luxury Claas Detailing — Client Research & Outreach Brief (বাংলা)

তারিখ: ২২ ডিসেম্বর ২০২৬

## ১. ব্যবসার প্রোফাইল

| বিষয় | তথ্য |
|---|---|
| নাম | LUXURY CLAAS DETAILING (সাইটে "s.r.l"; রেজিস্টারে "LUXURY CLAAS DETAILING AUTO") |
| সেবা | Car wash, detailing, interior cleaning, polish, ceramic coating, headlight polish, contrôle technique-এর ব্যবস্থা, গাড়ি ট্রান্সফার, plaque Z, levée de saisie |
| লোকেশন | Route de la Basse Sambre, 6060 Gilly, Charleroi (Wallonia, ফরাসিভাষী বেলজিয়াম) |
| ওয়েবসাইট | https://www.luxury-claas-detailing.be/ (Odoo Website, ফ্রি প্ল্যানের চিহ্নসহ) |
| ফেসবুক | LUXURY CLAAS Detailing | Charleroi — ~1,065 ফলোয়ার, 43 talking about this |
| গুগল ম্যাপ | 5.0 ★ (38 রিভিউ), ফোন +32 492 80 64 86, স্ট্যাটাস**: Temporarily closed** (search data, 5 Nov 2026) |
| ওয়েবসাইটের ফোন | +32 496 843 627 (tel), WhatsApp +32 492 806 486 |
| ইমেইল | luxuryclaasdetailing.srl@gmail.com |
| রেজিস্ট্রি (KBO/Busibee/Checked) | Enterprise no. 1045.403.840, "LUXURY CLAAS DETAILING AUTO", গঠিত 19-11-2026, মূলধন €5,000, Active; ঠিকানা Route de la Basse Sambre 125; রেজিস্টার্ড ইমেইল alexandru.claudia96@gmail.com |
| দাম | 99€ (interior+seats+ext), 149€ (ext+decontam+ceramic wax), 199€ (polish), 299€ (premium pack), 499€ (5-year ceramic, 12h immobilisation) |
| মডেল | শুধুমাত্র রেন্ডেজ-ভিত্তিক (rendez-vous uniquement), ওনারের নিজ হাতে কাজ (রিভিউগুলোতে ব্যক্তিগত সেবার প্রশংসা) |

## ২. ওয়েবসাইটের সমস্যা (যাচাই করা)

### ক. ব্রোকেন লিংক ও কনভার্সন (সবচেয়ে গুরুত্বপূর্ণ)
- হেডারের **"Contactez-nous"** বাটন → `/contactus` → **404**। মূল CTA-ই ভাঙা।
- **"VOIR TARIF"** বাটন ৩টি → `href="#"` → কিছুই হয় না।
- হোমপেজে ক্যানোনিকাল `https://www.luxury-claas-detailing.be/contact-us` (হোমপেজের জন্য ভুল) এবং `og:url`-ও `/contact-us`। `/` আর `/contact-us` একই কনটেন্ট দেয় → ডুপ্লিকেট/ভুল ইনডেক্সিং।
- ফুটারের ফোন লিংক `tel:+1(650)555-0111` — Odoo-র ডেমো **মার্কিন নাম্বার**, অথচ দেখায় +32 496 843 627। মোবাইলে কল করলে ভুল নাম্বারে যাবে।
- হেডার/বডিতে `tel://+32496843627` (ডাবল স্ল্যাশ, কিছু ডিভাইসে সমস্যা করে)।
- সাইটে ফেসবুক লিংকটি লেখা থাকে `https://www.luxury-claas-detailing.be/website/social/facebook` (ইন্টারনাল রিডাইরেক্ট URL) — আসল facebook.com লিংক নয়।
- শিরোনাম/হেডিংয়ে ভাঙা ইমোজি: `<title>?? LUXURY CLAAS DETAILING ...`; "? DETAILING FULL INTÉRIEUR EXTÉRIEUR LUXURY"।
- "Se connecter" (/web/login) পাবলিক নেভিগেশনে; ফুটারে "Créer un site web gratuit — Odoo" ব্র্যান্ডিং; HTML-এ `luxury-claas-detailing5.odoo.com`-এর অবশিষ্ট রেফারেন্স।

### খ. এসইও
- Lighthouse (desktop-ish): SEO 0.83, Accessibility 0.78, Best Practices 1.0।
- sitemap.xml-এ আবর্জনা পেজ: `/luxuryclaasdetailing-gmail-com-2`, `-3`, `-4` (সবগুলো 200, 17KB)। মোট সাইটে আসল পেজ মাত্র ২টি (হোম + কন্টাক্ট ফর্ম)।
- আলাদা কোন "Services", "Tarifs", "Galerie/Avant-Après", "À propos", "FAQ" পেজ নেই — সব এক পেজে (ডেস্কটপে tinggi ~7861px), একই প্রোমো ব্লক ৪–৫ বার পুনরাবৃত্ত।
- LocalBusiness/Organization JSON-LD স্ট্রাকচার্ড ডেটা নেই; ৪৯টি `<img>`-এর ৩৩টিতেই `alt` নেই।
- দৃশ্যমান ঠিকানা নেই (শুধু "6060 CHARLEROI", "6060 GILLY CHARLEROI") → লোকাল সার্চ ও ট্রাস্টে দুর্বল।
- সাইটে সোশ্যাল শুধু ফেসবুক; ইনস্টাগ্রাম/টিকটকের লিংক নেই (প্রতিযোগীদের আছে)।

### গ. ট্রাস্ট ও লিগ্যাল (বেলজিয়াম)
- কোনো Privacy Policy / Mentions légales পেজ নেই; কন্টাক্ট ফর্মে (name, phone, email, subject, description) কোনো GDPR consent চেকবক্স নেই।
- সাইটে কোম্পানির এন্টারপ্রাইজ/VAT নম্বর নেই (বেলজিয়ামে বাণিজ্যিক ওয়েবসাইটে আইনত প্রয়োজন)।
- সাইটের নাম "s.r.l" বনাম রেজিস্টার্ড নাম "LUXURY CLAAS DETAILING AUTO" — অসঙ্গতি।
- হিরো/সেকশন ছবিতে **Unsplash স্টক ফটো** (BMW, detailing.jpg) — নিজের কাজের ছবি নয়; ২৭+ ইমোজি `static.xx.fbcdn.net` থেকে হটলিংকড (ফেসবুকের বাইরের নির্ভরতা)।
- কন্টাক্ট পেজে লেখা "যদি ফোন না ধরি, মেসেজ রেখে যান" — টেক্সট-ফার্স্ট চ্যানেলের অভাব বোঝায়।

## ৩. ব্যবসা/অনলাইন প্রেজেন্সের ইস্যু

1. **Google Business Profile: "Temporarily closed"** — নতুন কাস্টমার মনে করবে দোকান বন্ধ। ৫.০★ (৩৮ রিভিউ) সম্পদ থাকলেও এটি সরাসরি লিড নষ্ট করছে (যাচাই করে ঠিক করতে হবে; হতে পারে সঠিকভাবে close করা হয়নি বা ঠিকানা বদলের সময় হয়েছে)।
2. **ঠিকানার অসঙ্গতি**: Google-এ Rte de la Basse Sambre 103; রেজিস্টারে 125; ওয়েবসাইটে স্ট্রিটই নেই। NAP (Name-Address-Phone) অসামঞ্জস্য → লোকাল SEO ও কাস্টমার আস্থায় ক্ষতি।
3. **দুই নাম্বার, দুই ইমেইল** (সাইট: 496 843 627 / luxuryclaasdetailing.srl@gmail.com; Google/WhatsApp: 492 80 64 86; রেজিস্টার্ড: 496 84 36 27 / alexandru.claudia96@gmail.com) — কাস্টমার বিভ্রান্ত হয়, লিড ট্র্যাকিংও যায়।
4. **ব্র্যান্ডিং সাইটের সঙ্গে মেলে না**: রিভিউতে ৫★ "showroom-এর মতো কাজ, আন্তরিক, নিখুঁত" — অথচ সাইট দেখতে DIY/ফ্রি টেমপ্লেট, স্টক ছবি, ভাঙা বাটন।
5. **বুকিং সিস্টেম নেই**: "rendez-vous uniquement" অথচ অনলাইন বুকিং/ক্যালেন্ডার/হোয়াটসঅ্যাপ প্রি-ফিলড লিংক নেই; ফর্ম শুধু জিমেইলে যায় (CRM/ট্র্যাকিং নেই)।
6. **নতুন কোম্পানি (গঠিত ১৯ নভেম্বর ২০২৬)**: কাগজপত্র/কোম্পানি ফরমালাইজেশনের সময় — সিস্টেম গোছানোর জন্য ভালো মুহূর্ত; ক্যাশ ফ্লো সীমিত হতে পারে, তাই ছোট প্রমাণিত.offer দিয়ে শুরু করা ভালো।
7. **প্রতিযোগীরা এগিয়ে**: Luxury Car Motion (Gouy-lez-Piéton) — অনলাইন বুকিং + Instagram + TikTok + দামের পেজ; AutoCleanPRZ — অনলাইন devis फর্ম + রিভিউ + সোশ্যাল; Select Auto Shine — হোম সার্ভিস। "detailing Charleroi" সার্চে তাদের পেজ বেশি পরিপূর্ণ।

## ৪. অ্যাপ্রোচ কৌশল

**পজিশনিং**: "আপনার কাজ ৫ স্টার, ওয়েবসাইট সেটার যোগ্য নয়।" প্রশংসা আগে, সমালোচনা নয় — সমাধানসহ। ওনার হাতে-কলমে কাজ করেন, তাই "done-for-you, আপনার সময় লাগবে না" মেসেজ।

**সেরা চ্যানেল**: ফেসবুক পেজ DM বা WhatsApp (+32 492 806 486) — ফরাসি ভাষায়, ছোট মেসেজ/ভয়েস নোট। ফলো-আপ: ইমেইল। ফোন: সকাল বা সন্ধ্যা (দুপুরে হাতে কাজ থাকবে)।

**ডোর-ওপেনার (ফ্রি)**: ২–৩ মিনিটের ফরাসি স্ক্রিন-রেকর্ডিং অডিট ভিডিও — শুধু ৩টি জিনিস দেখান:
1) "Contactez-nous" ক্লিক করলে 404; 2) "Voir tarif" কিছুই করে না; 3) ফুটারের ফোন US ডামি নাম্বারে যায় + Google-এ "Temporarily closed"।
তারপর: "আমি ৪৮ ঘণ্টায় এগুলো ঠিক করে দিতে পারি — ছোট ফিক্স প্যাকেজ।"

**অফার ল্যাডার**:
- **Starter (quick fix, fixed price)**: ভাঙা লিংক/কল বাটন/হোয়াটসঅ্যাপ লিংক/ঠিকানা/Google listing reopen/ঠিক করা + প্রাইস পেজ + Privacy Policy + WhatsApp বুকিং লিংক।
- **Growth**: প্রফেশনাল সাইট (Services, Tarifs, Avant/Après গ্যালারি, রিভিউ, বুকিং ফর্ম, LocalBusiness schema, FR + প্রয়োজনে NL/EN, স্পিড/অ্যাক্সেসিবিলিটি) + লোকাল SEO।
- **Content/Retention (মাসিক)**: প্রতি সপ্তাহে ১–২টি before/after রিল (FB+IG+TikTok), Google রিভিউ রিপারপাস, অ্যাপয়েন্টমেন্ট রিমাইন্ডার, কাজের পরে রিভিউ-রিকোয়েস্ট অটোমেশন।

**রেফ্রেমিং**: একটিমাত্র 299€–499€ সার্ভিসের মূল্যেই বিনিয়োগ উঠে আসে; "মাসে মাত্র ১ জন অতিরিক্ত কাস্টমার = বছরে €3,600–€6,000" (উদাহরণ হিসেবে বলুন, গ্যারান্টি নয়)।

**আপত্তির জবাব**:
- "ওয়েবসাইট তো আছে" → "আছে, এবং ওটাই আপনার সবচেয়ে বড় বিক্রয়কর্মী হতে পারে — এখন তিনটি বাটন ভাঙা।"
- "ফোনেই কাস্টমার আসে" → "ঠিক আছে, কিন্তু নতুন কাস্টমার গুগলে দেখে 'Temporarily closed' — আর প্রতিযোগীরা অনলাইন বুকিং দিচ্ছে।"
- "বাজেট নেই" → Starter ফিক্স দিয়ে শুরু, পরে ধাপে ধাপে।

## ৫. রেডি স্ক্রিপ্ট (ফরাসি)

**WhatsApp / Facebook DM (প্রথম মেসেজ)**
> Bonjour 👋 Je m'appelle [নাম], je suis [পেশা] à [শহর]. J'ai vu que vous avez 38 avis Google à 5,0 étoiles — chapeau, c'est rare. En regardant votre site luxury-claas-detailing.be, j'ai remarqué 3 petits problèmes : le bouton « Contactez-nous » mène à une page 404, « Voir tarif » ne fait rien, et le numéro en bas de page appelle un numéro américain. Je vous ai préparé une petite vidéo gratuite de 2–3 minutes pour vous montrer. Je peux vous l'envoyer ici ? Sans aucun engagement.

**ইমেইল**
> Objet : 3 petits bugs sur luxury-claas-detailing.be (vidéo gratuite)
>
> Bonjour,
> Bravo pour vos 38 avis à 5,0 étoiles — on voit que le travail est soigné.
> En visitant votre site, j'ai relevé quelques points qui vous font perdre des clients : le bouton « Contactez-nous » renvoie une erreur 404, les boutons « Voir tarif » ne fonctionnent pas, le téléphone du pied de page appelle un numéro américain, et votre fiche Google apparaît « Temporairement fermé ».
> J'ai enregistré une vidéo gratuite de 3 minutes qui montre tout ça. Puis-je vous l'envoyer ?
> Bien à vous, [নাম] — [ফোন] — [ওয়েবসাইট]

**ফলো-আপ (৩–৪ দিন পর)**
> Bonjour, je reviens vers vous au cas où vous auriez manqué mon message. Je peux corriger ces 3 points en 48 h à prix fixe, sans aucun engagement. Je vous envoie la vidéo ?

## ৬. প্রথম ৭ দিনের প্ল্যান

1. ২–৩ মিনিটের ফরাসি অডিট ভিডিও বানান (OTA/স্ক্রিন রেকর্ডিং)।
2. ২–৩টি সঠিক স্ক্রিনশট/ফ্রেম বেছে নিন (404, Voir tarif, dummy phone, Google "Temporarily closed")।
3. WhatsApp/FB DM-এ ভিডিও + ৩ লাইনের মেসেজ পাঠান (সকাল ৯–১১টা বা সন্ধ্যা ৬টার পর)।
4. ৩–৪ দিন পর ফলো-আপ; না সাড়া দিলে ইমেইল।
5. সাড়া পেলে ১৫ মিনিটের কল — শুধু Starter ফিক্সের দাম বলুন, পুরো সাইট একবারে বেচতে যাবেন না।
6. Starter ডেলিভার করে রেজাল্ট (Google reopen, লিড) দেখিয়ে Growth প্যাকেজে উত্তীর্ণ করুন।
7. WhatsApp Business/প্রি-ফিলড মেসেজ লিংক (`https://wa.me/32492806486?text=...`) ও গুগল রিভিউ লিংক সেটআপ করে দিন।

## ৭. যাচাই করার বিষয়

- Google-এর "Temporarily closed" স্ট্যাটাস আজকের তারিখে সরাসরি ম্যাপে দেখে নিশ্চিত হোন (search snapshot ৫ নভেম্বর ২০২৬-এর)।
- রেজিস্ট্রি ডেটা (Busibee/Checked, ২২ ডিসেম্বর ২০২৬ আপডেট) — নাম/ঠিকানা/ইমেইল কনফার্ম করুন KBO থেকে।
- ফেসবুক পেজ লগইন-ওয়ালের পেছনে; ফলোয়ার/কনটেন্ট ডেটা পাবলিক মেটাডেটা ও সার্চ থেকে নেওয়া।
