# ChatGPT + Biplob AI — iPhone Web App (PWA)

## কী আছে
- পাশাপাশি ChatGPT এবং Biplob AI-এর দুইটি প্যানেল
- iPhone-এ ছোট স্ক্রিনে ট্যাব দিয়ে দুই প্যানেল বদলানো
- হোম স্ক্রিনে ইনস্টল করার জন্য PWA manifest ও আইকন
- একবার লোড হলে basic offline cache
- এটি এখনো ডেমো: লাইভ ChatGPT/OpenAI API বা বাস্তব AI backend যুক্ত নেই

## iPhone-এ ইনস্টল
ZIP ফাইলটি সরাসরি iPhone-এ অ্যাপ হিসেবে ইনস্টল হয় না। ওয়েবসাইটটি HTTPS-এ হোস্ট করতে হবে।

1. ZIP extract করুন।
2. `index.html`, `manifest.json`, `sw.js`, `icon.png` একই ফোল্ডারে রেখে HTTPS hosting-এ আপলোড করুন (যেমন GitHub Pages, Netlify বা আপনার নিজস্ব hosting)।
3. iPhone-এ Safari দিয়ে ওই ওয়েবসাইট খুলুন।
4. Share বোতাম → **Add to Home Screen** → **Add** চাপুন।
5. Home Screen থেকে Biplob AI আইকন খুলুন।

## পরবর্তী সময়ে লাইভ AI
লাইভ AI যুক্ত করতে server/backend ও API integration লাগবে। API key সরাসরি HTML/JavaScript-এ রাখা নিরাপদ নয়।
