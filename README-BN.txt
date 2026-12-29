BIPLOB AI — Live OpenAI API Netlify Update

এই ZIP-এ এক-প্যানেল Biplob futuristic UI এবং Netlify serverless function আছে।
আগের সাইটে আপডেট:
1) ZIP extract করুন।
2) GitHub-এর biplob-ai repository-তে পুরোনো ফাইলগুলো replace করে এই ZIP-এর ভেতরের সব ফাইল/ফোল্ডার আপলোড করুন। index.html repository root-এ থাকতে হবে, আর netlify/functions/chat.js ঠিক ওই path-এ।
3) Commit changes করুন। Git push হলে Netlify auto-deploy করবে।
4) Netlify Manage → Environment variables / Keys and secrets-এ OPENAI_API_KEY নামে secret রাখুন। Production/Live app value-তে API secret key দিন।
5) Deploy complete হলে site refresh করে প্রশ্ন পাঠান।

OpenAI API usage ChatGPT subscription থেকে আলাদা billing হতে পারে। API key কখনো frontend code বা GitHub-এ রাখবেন না।
Default model: gpt-4.1-mini. প্রয়োজন হলে OPENAI_MODEL environment variable-এ আপনার API account-এ available model নাম সেট করুন।
Chat endpoint: /.netlify/functions/chat


Voice feature (নতুন):
- 🎙️ মাইক্রোফোন বোতামে চাপলে browser speech recognition দিয়ে কথা লিখে পাঠায় (সমর্থিত browser ও microphone permission দরকার)।
- 🔊 বোতামে চাপ দিয়ে Voice Reply চালু/বন্ধ করুন। চালু থাকলে AI-এর উত্তর ফোনের built-in speech synthesis দিয়ে পড়ে শোনাবে।
- iPhone-এ voice input browser/Safari support ও permission-এর ওপর নির্ভর করে; কাজ না করলে টাইপ করে ব্যবহার করুন। এটি OpenAI-এর আলাদা real-time voice conversation নয়, browser-এর speech-to-text ও text-to-speech।
