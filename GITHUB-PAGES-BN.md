# GitHub Pages-এ অ্যাপ ডিপ্লয় করার সম্পূর্ণ গাইড

> **কেন GitHub Pages?** সম্পূর্ণ ফ্রি · HTTPS আছে (PWA ইনস্টলের জন্য বাধ্যতামূলক) · **কোনো "Powered by" ব্যাজ নেই** · কোনো সার্ভার/বিল নেই · একবার সেট করলে আপডেট করা সহজ।

---

## ০. আগে জেনে রাখুন (খুব গুরুত্বপূর্ণ)

- GitHub Pages **পাবলিক রেপো**-তে ফ্রি। অর্থাৎ যে কেউ আপনার অ্যাপের **HTML ফাইল** দেখতে পাবে — কিন্তু আপনার **হিসাবের ডাটা কোথাও থাকবে না** (ডাটা আপনার Google Sheet ও ফোনে)। তাই রেপো পাবলিক থাকলেও ঝুঁকি নেই।
- **`Code.gs` কখনো গিটহাবে আপলোড করবেন না** — ওটা Google Apps Script-এ থাকবে (টোকেন থাকলে সেটাও সেখানে)।
- অ্যাপের Settings-এ দেওয়া Sheet URL **ফাইলে সেভ হয় না**, শুধু ফোনের স্টোরেজে থাকে। তাই রেপোতে কোনো গোপন তথ্য যাবে না।
- **সাইটের ঠিকানা বদলালে ফোনের লোকাল ডাটা নতুন ঠিকানায় থাকবে না** (ব্রাউজার per-site স্টোরেজ রাখে)। তাই GitHub-এ যাওয়ার **আগে** অ্যাপে একবার **⟳ Sync now** করে নিন — নতুন লিংকে গিয়ে Sheet URL বসিয়ে সিঙ্ক করলেই সব ডাটা ফিরে আসবে।

---

## ১. ফাইলগুলো ঠিকভাবে সাজান

আপনার কম্পিউটারে একটি ফোল্ডার বানান, যেমন `hisab` — ভেতরে **ঠিক এই ফাইলগুলো** থাকবে (ফোল্ডারের ভেতরে আরেকটা ফোল্ডার নয়):

```
hisab/
├── index.html        ← অ্যাপ (সবচেয়ে জরুরি, নাম হুবহু এটাই থাকতে হবে)
├── manifest.json
├── sw.js
├── icon-192.png
└── icon-512.png
```

> `Code.gs` ও `SETUP-BN.md` এখানে দরকার নেই (Code.gs Apps Script-এ যাবে)।

---

## ২. GitHub অ্যাকাউন্ট ও রেপো তৈরি

1. `https://github.com` → **Sign up** (আগে থেকে থাকলে **Sign in**)।
2. উপরে ডানে **+** → **New repository**।
3. পূরণ করুন:
   - **Repository name**: `hisab` (URL হবে `https://আপনার-ইউজারনেম.github.io/hisab/`)
   - **Description**: `Hisab & Stock app` (ঐচ্ছিক)
   - **Public** বাছুন (Private হলে Pages ফ্রিতে চলবে না)
   - **Add a README file** — টিক দিলেও চলবে, না দিলেও
4. **Create repository**।

---

## ৩. ফাইল আপলোড (উপায় ক — ব্রাউজার থেকে, সবচেয়ে সহজ)

1. নতুন রেপোতে ঢুকে **Add file → Upload files**।
2. ফোল্ডারের **ভেতরের ৫টি ফাইল** একসাথে ড্র্যাগ করুন (অথবা `choose your files`)।
   - ⚠️ ফোল্ডারটা নিজে ড্র্যাগ করলে `hisab/index.html` হয়ে যেতে পারে — তখন সাইট ৪০৪ দেখাবে। ফাইলগুলো **সরাসরি রুটে** থাকতে হবে।
3. নিচে **Commit changes** চাপুন।
4. ফাইল লিস্টে `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png` — পাশাপাশি দেখতে পাবেন। এটাই সঠিক।

## ৩ (উপায় খ) — Git কমান্ড দিয়ে (কম্পিউটার)

```bash
cd hisab                 # ফাইলগুলো যেখানে আছে সেই ফোল্ডারে যান
git init
git add .
git commit -m "Hisab & Stock app"
git branch -M main
git remote add origin https://github.com/আপনার-ইউজারনেম/hisab.git
git push -u origin main
```
(`git` না থাকলে GitHub Desktop অ্যাপ দিয়েও একই কাজ হবে: Add local repository → Publish repository।)

---

## ৪. GitHub Pages চালু করুন

1. রেপোতে **Settings** ট্যাব → বাঁ দিকের মেনু থেকে **Pages**।
2. **Source**: `Deploy from a branch`
3. **Branch**: `main` · **Folder**: `/ (root)` → **Save**
4. ১–২ মিনিট অপেক্ষা করুন, পেজ রিফ্রেশ করুন — উপরে সবুজ বক্সে লেখা আসবে:
   **“Your site is live at `https://আপনার-ইউজারনেম.github.io/hisab/`”**
5. ওই লিংকে ক্লিক করে অ্যাপ খুলে দেখুন।

> রেপোর নাম যদি `আপনার-ইউজারনেম.github.io` হয়, তাহলে ঠিকানা হবে `https://আপনার-ইউজারনেম.github.io/` (শেষে /hisab/ ছাড়া)।

---

## ৫. অ্যাপ চালু করা (Google Sheet সংযোগ)

1. নতুন লিংকটি **ফোনের Chrome**-এ খুলুন (কম্পিউটারে আগে দেখে নিলে ভালো)।
2. অ্যাপ → **Settings**:
   - **Business name** দিন
   - **Google Sheet Web App URL** ঘরে আপনার `/exec` URL বসান → **⟳ Sync now**
   - 🩺 **Test connection** → `{"ok":true,"pong":true}` এলে সব ঠিক
3. **Chrome ⋮ → Add to Home screen / Install app** → হোম স্ক্রিনে আইকন, ফুল-স্ক্রিন অ্যাপ, ইন্টারনেট ছাড়াও চলবে।
4. নিচে BUILD ট্যাগ দেখে নিন — যেমন **`v1.6 · 2026-12-29`** (কোন ভার্সন চলছে বোঝার সহজ উপায়)।

---

## ৬. পরে অ্যাপ আপডেট করবেন কীভাবে

নতুন `index.html` (বা অন্য ফাইল) এলে:

**ব্রাউজার দিয়ে:** রেপো → ফাইলটিতে ক্লিক → ডানে ✏️ / **⋯ → Upload files** দিয়ে নতুন ফাইল দিয়ে আগেরটা replace → **Commit changes**।
**কমান্ড দিয়ে:** `git add . && git commit -m "update" && git push`

- GitHub Pages ১–২ মিনিটে নিজেই আপডেট হয় (**Actions** ট্যাবে সবুজ টিক এলে বোঝবেন)।
- এরপর অ্যাপে **Settings → ⟳ নতুন ভার্সন আনুন / Force update** চাপুন (পুরোনো ক্যাশে সরে যাবে)।
- BUILD ট্যাগ বদলেছে কি না দেখে নিশ্চিত হন।

> ফোনে ইনস্টল করা অ্যাপেও একইভাবে আপডেট আসে — খোলার সময় ইন্টারনেট থাকলেই হবে।

---

## ৭. সমস্যা ও সমাধান

| সমস্যা | কারণ / সমাধান |
|---|---|
| **404 — There isn't a GitHub Pages site here** | Pages চালু হয়নি বা ভুল branch/folder। Settings → Pages-এ `main` + `/ (root)` দেখুন; ২ মিনিট অপেক্ষা করুন। |
| **404 — File not found** | `index.html` রুটে নেই (ভেতরে সাব-ফোল্ডারে গেছে)। রেপোর হোমে ফাইলগুলো সরাসরি দেখা যেতে হবে। |
| **পুরোনো ভার্সন দেখাচ্ছে** | সার্ভিস-ওয়ার্কার ক্যাশে। অ্যাপে **Settings → Force update**, অথবা Chrome → Site settings → Clear & reset। |
| **স্টাইল/আইকন আসছে না** | ফাইলের নামের বানান মিলছে না (`Icon-192.png` ≠ `icon-192.png`)। GitHub filename case-sensitive। |
| **অ্যাপ ইনস্টলের অপশন নেই** | অবশ্যই `https://` সাইট ও Chrome থেকে খুলতে হবে; একবার রিলোড করে দেখুন। |
| **Push করতে গিয়ে password চাইছে** | GitHub এখন password নেয় না — Personal Access Token বা GitHub Desktop ব্যবহার করুন। |
| **ডাটা দেখছি না** | নতুন ঠিকানায় লোকাল ডাটা খালি থাকে — Settings-এ Sheet URL বসিয়ে **Sync now** করুন। |
| **Pages অপশনই নেই** | রেপো Private হতে পারে (ফ্রি অ্যাকাউন্টে Pages শুধু Public-এ)। |

---

## ৮. যাচাইয়ের ছোট চেকলিস্ট

- [ ] `https://আপনার-নাম.github.io/hisab/` খুললে অ্যাপ আসছে
- [ ] `.../manifest.json` খুললে JSON কোড দেখা যাচ্ছে
- [ ] `.../sw.js` খুললে জাভাস্ক্রিপ্ট কোড দেখা যাচ্ছে
- [ ] Settings-এ Sheet URL বসিয়ে Sync সফল (`Last sync` সময় দেখাচ্ছে)
- [ ] Google Sheet-এ `Transactions`, `Products`, `StockMoves`, `Parties`, `PartyEntries` শিট আছে
- [ ] হোম স্ক্রিনে ইনস্টল হয়েছে, ইন্টারনেট বন্ধ করেও অ্যাপ খুলছে

---

## ৯. (ঐচ্ছিক) নিজের ডোমেইন

GitHub Pages-এ কাস্টম ডোমেইন যোগ করা যায়: Settings → Pages → **Custom domain** → ডোমেইন লিখে Save → DNS-এ CNAME রেকর্ড বসান। ফ্রি টিপি-লেভেল ডোমেইন (যেমন `.netlify.app`) ব্যবহার করলে এটা লাগবে না।

---

## ১০. Netlify থেকে GitHub-এ আসার সময় (আপনার ক্ষেত্রে)

1. পুরোনো (Netlify) অ্যাপে ঢুকে **Settings → ⟳ Sync now** — যাতে সব ডাটা Google Sheet-এ থাকে
2. GitHub Pages-এর নতুন লিংকে অ্যাপ খুলুন
3. **Settings → Google Sheet Web App URL** একই `/exec` URL বসান → **Sync now**
4. ডাটা ফিরে আসবে (Transactions, Parties, Stock সব)
5. নতুন লিংক থেকে **Add to Home screen** করুন; পুরোনো Netlify শর্টকাটটা মুছে দিতে পারেন
