# SUPER BAJI 9 — GitHub Pages আপলোড গাইড

## ১) ZIP Extract করুন
`SUPER_BAJI_9_GITHUB_PAGES.zip` ফাইলটি Extract করুন। Extract করা ফোল্ডারের ভেতরে `index.html`, `css`, `js`, `images` একসাথে থাকবে।

## ২) GitHub-এ Repository তৈরি করুন
1. https://github.com এ লগইন করুন।
2. **New repository** চাপুন।
3. Repository name দিন (যেমন `super-baji-9`)।
4. **Public** নির্বাচন করে **Create repository** চাপুন।

## ৩) ফাইল আপলোড করুন
1. নতুন Repository খুলুন।
2. **Add file → Upload files** চাপুন।
3. Extract করা ফোল্ডারের *ভেতরের সব ফাইল ও ফোল্ডার* নির্বাচন করে টেনে দিন—`index.html`, `css/`, `js/`, `images/`, `.nojekyll` সহ।
4. নিচে **Commit changes** চাপুন।

**গুরুত্বপূর্ণ:** ZIP ফাইলটিকে সরাসরি Repository-তে আপলোড করবেন না। ZIP Extract করে তার ভেতরের কনটেন্ট আপলোড করবেন। `index.html`-কে Repository-র মূল (root) জায়গায় রাখতে হবে; `css`, `js`, `images` ফোল্ডারও একই স্তরে থাকতে হবে।

## ৪) GitHub Pages চালু করুন
1. Repository → **Settings** খুলুন।
2. বাম পাশের **Pages** নির্বাচন করুন।
3. **Build and deployment** অংশে **Deploy from a branch** নির্বাচন করুন।
4. Branch: `main`; Folder: `/ (root)` নির্বাচন করে **Save** চাপুন।
5. কিছুক্ষণ পরে Pages অংশে প্রকাশিত ওয়েবসাইটের URL দেখাবে।

## ৫) পরীক্ষা করুন
প্রকাশিত URL খুলে দেখুন। কোনো ফাইল/ছবি না এলে নিশ্চিত করুন যে `css/`, `js/`, `images/` ফোল্ডারগুলো `index.html`-এর পাশেই আছে এবং ফাইলের নাম/বড়-ছোট অক্ষর ঠিক আছে।

## নোট
- এই প্যাকেজে মূল `index.html`, CSS, JavaScript ও image ফাইলের কোড পরিবর্তন করা হয়নি; শুধু GitHub Pages-এর জন্য `.nojekyll` এবং এই নির্দেশিকা যোগ করা হয়েছে।
- `index.html`-এ `manifest.json`, `apple-touch-icon.png`, `icon-192x192.png`, `icon-512x512.png` উল্লেখ আছে, কিন্তু এগুলো মূল ZIP-এ নেই। তাই PWA/হোম-স্ক্রিন আইকন সুবিধা অসম্পূর্ণ থাকতে পারে; সাধারণ ওয়েবপেজ প্রকাশের জন্য এগুলো বাধ্যতামূলক নয়।
- Firebase Realtime Database Rules, Google OAuth অনুমোদিত domain, এবং বাইরের API/পেমেন্ট/গেম সার্ভিসের সেটিংস GitHub Pages দিয়ে স্বয়ংক্রিয়ভাবে ঠিক হয় না। লাইভ করার আগে সেগুলো আলাদাভাবে যাচাই করুন।
