# রোহান — পার্সোনাল ওয়েবসাইট

সোহানুল ইসলাম রোহান-এর পার্সোনাল ওয়েবসাইট — Student · Content Creator · Coding Developer · AI Enthusiast

## ফিচারসমূহ
- **Hero Section** — নাম, টাইপিং অ্যানিমেশন (Student / Developer / Freelancer / Content Creator / AI Enthusiast), GitHub প্রোফাইল ছবি
- **About** — পরিচয়, লোকেশন, ফ্রিল্যান্সিং তথ্য
- **Skills** — Programming, AI & Content Creation — অ্যানিমেটেড স্কিল বার সহ
- **Services** — ফ্রিল্যান্স সার্ভিস (Website, App, AI/Custom) + অর্ডার করার ৪ ধাপ + Order বাটন
- **Blog** — আর্টিকেল কার্ড (প্লেসহোল্ডার — নিজের মতো এডিট করা যাবে)
- **Contact** — প্রজেক্ট অর্ডার / মেসেজ ফর্ম + সোশ্যাল লিংক
- সম্পূর্ণ **Responsive** (মোবাইল, ট্যাবলেট, ডেস্কটপ)

> 📌 **Projects সেকশন** আপাতত সরিয়ে দেওয়া হয়েছে। ভালো প্রজেক্ট তৈরি হলে পরে যোগ করা যাবে — চাইলে আমাকে বললেই আবার যোগ করে দেব।

## কাস্টমাইজ করা
`index.html` ফাইলটি খুলে খুঁজে বদলান:
| কী বদলাবেন | কোথায় |
|---|---|
| নাম, বায়ো, টাইটেল | Hero সেকশন |
| স্কিল পার্সেন্টেজ | Skills সেকশনে `data-width` |
| ব্লগ আর্টিকেল | Blog সেকশনের কার্ডগুলো |
| সোশ্যাল লিংক | Hero-র সোশ্যাল আইকন (`href`) |
| ইমেইল | Contact সেকশন |

> ⚠️ **YouTube / LinkedIn / Facebook লিংক** এখন `rohanmakesbd` ইউজারনেম দিয়ে প্লেসহোল্ডার করা আছে — আপনার আসল লিংক বসিয়ে দিন।

## GitHub Actions দিয়ে লাইভ করা (ফ্রি)
এই রিপোজিটরিতে `.github/workflows/deploy-pages.yml` ওয়ার্কফ্লো আছে। `main` ব্রাঞ্চে পরিবর্তন push হলে এটি স্বয়ংক্রিয়ভাবে GitHub Pages-এ সাইট deploy করবে; Actions ট্যাব থেকেও **Run workflow** দিয়ে ম্যানুয়ালি চালানো যাবে।

প্রথমবার চালানোর আগে GitHub রিপোজিটরির **Settings → Pages → Build and deployment → Source**-এ **GitHub Actions** নির্বাচন করুন। সফল deployment-এর পর Actions-এর `Deploy website to GitHub Pages` রান বা Settings → Pages থেকে লাইভ URL পাওয়া যাবে।

বিকল্পভাবে: **Netlify**-তে ফোল্ডারটি আপলোড করুন অথবা **Vercel**-এ রিপোজিটরি ইমপোর্ট করুন।

## নোট
- Contact ফর্ম এখন ডেমো — আসল ইমেইল পেতে Formspree / Netlify Forms কানেক্ট করুন।
