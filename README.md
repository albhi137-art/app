# Infinity Telecom Android App

এই প্রজেক্টে আপনার লাইভ ওয়েবসাইট আগে থেকেই বসানো আছে:

https://infinity-telecom-online.onrender.com/

## GitHub থেকে APK বানানোর নিয়ম

1. GitHub-এ নতুন Repository খুলুন।
2. ZIP Extract করে সব ফাইল Repository-তে Upload করুন।
3. Commit করুন।
4. Repository-এর **Actions** ট্যাবে যান।
5. **Build Android APK** workflow খুলুন।
6. Run workflow চাপুন।
7. কাজ শেষ হলে নিচে **Infinity-Telecom-APK** নামে Artifact পাবেন।
8. Artifact Download করে ZIP Extract করুন।
9. ভিতরের `app-debug.apk` ফোনে Install করুন।

## অ্যাপের সুবিধা

- Infinity Telecom নাম
- আপনার Render URL সরাসরি খুলবে
- JavaScript ও Local Storage চালু
- Back button কাজ করবে
- Internet না থাকলে Retry দেখাবে
- GitHub Actions দিয়ে APK তৈরি হবে
