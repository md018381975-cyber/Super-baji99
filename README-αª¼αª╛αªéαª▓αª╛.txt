SUPER BAJI 9 — আলাদা করা ফাইল

ফোল্ডারের গঠন:
- index.html: মূল HTML পেজ
- css/: সব CSS আলাদা ফাইলে
- js/: JavaScript আলাদা ফাইলে
- js/firebase-config.js: Firebase সংযোগের তথ্য আলাদা
- js/image-links.js: HTML-এর সব IMG ছবির URL এক জায়গায় পরিবর্তন করার তালিকা
- images/: HTML-এ এমবেড করা ছবিগুলো আলাদা ফাইল

ব্যবহার:
1. ZIP Extract করুন।
2. index.html এবং css, js, images ফোল্ডার একই জায়গায় রাখুন।
3. সম্পূর্ণ ফোল্ডারটি ওয়েব হোস্টিং/GitHub Pages-এ আপলোড করুন; শুধু index.html আপলোড করলে হবে না।
4. ছবির লিংক বদলাতে js/image-links.js খুলে SUPER_BAJI_IMAGE_LINKS-এর সংশ্লিষ্ট image001, image002 ইত্যাদির URL বদলান।
5. Firebase-এর বিদ্যমান config ও database সংযোগ অপরিবর্তিত রাখা হয়েছে। Firebase-এর তথ্য বদলাতে js/firebase-config.js সম্পাদনা করুন।

গুরুত্বপূর্ণ:
- আগের পেজের CSS/JS অর্ডার এবং HTML কাঠামো একই জায়গায় রেখে ফাইল আলাদা করা হয়েছে।
- PWA manifest/icon ফাইল যদি আপনার হোস্টিংয়ে আলাদা থাকে, সেগুলোও index.html-এর পাশে আপলোড করতে হবে।
- Firebase Realtime Database rules, Google OAuth client ID, এবং বাহ্যিক গেম/পেমেন্ট সার্ভিসের সেটিংস এই ZIP থেকে স্বয়ংক্রিয়ভাবে যাচাই করা যায় না।
