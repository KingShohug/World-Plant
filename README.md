# বিশ্ব উদ্ভিদকোষ | World Plant Encyclopedia

এই repository-তে `bishwa-udbhidkosh-v101.html`-এর মূল অ্যাপকে `index.html` নামে রাখা হয়েছে, যাতে GitHub Pages সরাসরি চালাতে পারে। মূল HTML-এর ভেতরে অ্যাপের কোড ও উদ্ভিদ-তথ্য এমবেড করা আছে।

## GitHub Pages চালু
1. এই ZIP-এর সব ফাইল repository-র root-এ upload করুন (ফোল্ডারের ভেতরে নয়)।
2. Repository → Settings → Pages খুলুন।
3. Source: **Deploy from a branch** নির্বাচন করুন।
4. Branch: **main**, Folder: **/(root)** নির্বাচন করে Save করুন।
5. Deployment শেষ হলে `https://<username>.github.io/World-Plant-Encyclopedia/` খুলুন।

## ফাইলসমূহ
- `index.html` — মূল অ্যাপ ও এমবেডেড ডেটা।
- `manifest.webmanifest` — PWA পরিচিতি ও ইনস্টল সেটিংস।
- `sw.js` — অ্যাপের মূল HTML/আইকন ক্যাশ করে পুনরায় ও সীমিত অফলাইন খোলার ব্যবস্থা।
- `icon-192.png`, `icon-512.png` — অ্যাপ আইকন।

## গুরুত্বপূর্ণ সীমাবদ্ধতা
- অ্যাপের HTML ও এমবেডেড ডেটা স্থানীয়ভাবে আছে; তবে আবহাওয়া, অনলাইন উদ্ভিদ-ছবি, মানচিত্র/বহিঃস্থ লিংক ইত্যাদি ইন্টারনেট ছাড়া কাজ করবে না।
- অ্যাপের নিজস্ব IndexedDB-তে ডাউনলোড করা ছবি থাকলে সেগুলো আলাদাভাবে সংরক্ষিত থাকে; নতুন ডিভাইসে স্বয়ংক্রিয়ভাবে স্থানান্তর হয় না।
- প্রথমবার অনলাইনে অ্যাপ খুলে Service Worker install হওয়ার পরই cached shell অফলাইনে খোলার সুবিধা পাওয়া যাবে।
- প্রকাশের পর `index.html` বদলালে service worker cache version পরিবর্তন করতে হতে পারে (`sw.js`-এর `CACHE_NAME`)।

## License
মূল অ্যাপের কনটেন্ট/কোডের লাইসেন্স মালিক নির্ধারণ করবেন। এই repository-তে কোনো তৃতীয় পক্ষের ছবি আলাদা করে অন্তর্ভুক্ত করা হয়নি।
