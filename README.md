# Syllabus Tracker — Owner Control Center

এটি মূল Syllabus Tracker থেকে আলাদা একটি static dashboard। মূল অ্যাপের `index.html`, localStorage, Community বা অন্য কোনো ফাইল পরিবর্তন করে না।

## GitHub Pages সেটআপ

1. GitHub repository: `syllabus-tracker-owner` খুলুন।
2. **Add file → Upload files** নির্বাচন করুন।
3. এই ZIP থেকে `index.html` ফাইলটি বের করে repository-এর root-এ আপলোড করুন।
4. Commit changes করুন।
5. Repository → **Settings → Pages** খুলুন।
6. **Build and deployment** অংশে:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/(root)`
7. Save করুন। কিছুক্ষণ পর Pages URL তৈরি হবে।

## Login

- Dashboard-এ নতুন account তৈরি করার কোনো ব্যবস্থা নেই।
- আগে থেকে থাকা Syllabus Tracker account-এর email ও password দিয়ে login করতে হবে।
- কেবল Supabase-এ `owner_control_center_admins` তালিকায় থাকা Owner/Admin প্রবেশ করতে পারবেন।
- Admin যোগ/বাদ দেওয়ার সুবিধা শুধু Owner দেখতে ও ব্যবহার করতে পারবেন।

## Supabase

আপনার Owner Control Center-এর corrected SQL migration আগেই Supabase-এ চালানো হয়েছে বলে ধরে নেওয়া হয়েছে। SQL আবার চালানোর প্রয়োজন নেই, যদি না dashboard-এ RPC/function সংক্রান্ত error দেখা যায়।

Dashboard existing Supabase project-এর publishable key ব্যবহার করে; `service_role` key frontend-এ নেই।

## Data boundary

Dashboard কেবল overview RPC-এর মাধ্যমে account metadata, `profiles.display_name`, `user_app_data`-এর `syllabusTracker` ও `pomodoroDailyHistory` থেকে তৈরি aggregate analytics দেখায়। Private notes, todo, reminders, exam plans, chat messages বা theme data পড়ার কোনো client-side query নেই।

## গুরুত্বপূর্ণ

Repository Public হলেও dashboard-এর private data সরাসরি public হয় না; access Supabase authentication ও database-side role checks দ্বারা নিয়ন্ত্রিত। তবে frontend source code public থাকবে। Supabase SQL/RPC security configuration ঠিকভাবে থাকা আবশ্যক।
Deployment refresh
