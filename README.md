# Pao's Cottage – სრული ინსტრუქცია

## რა ფაილები გაქვს
| ფაილი | სად იტვირთება |
|---|---|
| `index.html` | GitHub-ზე |
| `firebase-config.js` | GitHub-ზე (უკვე შევსებულია შენი Firebase-ის მონაცემებით) |
| `firestore.rules` | GitHub-ზე **არა**. მისი შიგთავსი ჩაიდება Firebase → Firestore → Rules-ში |

როგორ მუშაობს: საიტი ცხოვრობს GitHub-ზე, მონაცემებს (ჯავშნები, ხარჯები, ფასები, ფოტოები) Firebase ინახავს. ამიტომ ნებისმიერი მოწყობილობიდან `#admin`-ზე შესვლისას იგივე მონაცემები ჩანს.

---

## ნაწილი A. Firebase (console.firebase.google.com)

### A1. ბაზა
1. მარცხნივ **Databases & Storage → Firestore → Create database**.
2. რეგიონი დატოვე ნაგულისხმევი → **Next**.
3. აირჩიე **Start in production mode** → **Create**.

### A2. წესები (ეს ნაბიჯი ყველაზე ხშირად რჩება გამოტოვებული)
1. Firestore-ში გახსენი ჩანართი **Rules**.
2. წაშალე ყველაფერი (Ctrl+A, Delete).
3. გახსენი `firestore.rules`, დააკოპირე მთელი ტექსტი და ჩასვი.
4. დააჭირე **Publish** და დაელოდე, სანამ გამოჩნდება დადასტურება.

### A3. შესვლა
1. მარცხნივ **Security → Authentication → Get started**.
2. **Sign-in method → Email/Password**.
3. ზედა გადამრთველი **Enable** ჩართე → **Save**.

### A4. დომენის დაშვება
1. **Authentication → Settings → Authorized domains → Add domain**.
2. ჩაწერე `შენი-სახელი.github.io` (მხოლოდ დომენი, `https://`-ისა და `/paos-cottage`-ის გარეშე) → **Add**.

### A5. აპის მონაცემები
**Project settings (⚙️) → General → Your apps → `</>`** → აპი `paos`, Hosting არ მონიშნო → **Register app**. მიღებული 4 მონაცემი (`apiKey`, `authDomain`, `projectId`, `appId`) ჩაწერილია `firebase-config.js`-ში.

---

## ნაწილი B. GitHub
1. github.com → **New repository** (მაგ. `paos-cottage`), **Public**.
2. **uploading an existing file** → ატვირთე `index.html` და `firebase-config.js` → **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main`, საქაღალდე `/ (root)` → **Save**.
4. 1–2 წუთში საიტი იქნება: `https://შენი-სახელი.github.io/paos-cottage/`

**განახლება:** repository → **Add file → Upload files** → ახალი ფაილი ძველს ჩაანაცვლებს → **Commit changes**. შემდეგ ბრაუზერში Ctrl+F5.

---

## ნაწილი C. პირველი ადმინი
1. გახსენი `https://შენი-სახელი.github.io/paos-cottage/#admin` და Ctrl+F5.
2. ჩაწერე მომხმარებელი (ლათინური ასოებით, მინ. 3) და პაროლი (მინ. 6 სიმბოლო).
3. დააჭირე **🔑 პირველი ადმინის შექმნა** („შესვლა“ კი არა).
4. ღილაკი მხოლოდ ერთხელ ჩანს. შექმნის შემდეგ გაქრება.

## ნაწილი D. შემოწმება
- პანელზე წითელი „ლოკალური რეჟიმი“ არ უნდა ჩანდეს.
- შეიყვანე სატესტო ჯავშანი.
- სხვა მოწყობილობიდან გახსენი `#admin` და შედი იმავე მომხმარებლით. ჯავშანი უნდა ჩანდეს.

## ახალი ადმინის დამატება
ადმინ პანელში: **⚙️ მეტი → 👤 ადმინები**.

---

## თუ შეცდომა გამოჩნდა
| შეტყობინება | მიზეზი | გამოსწორება |
|---|---|---|
| „ბაზაზე წვდომა დაბლოკილია“ | Rules არ არის გამოქვეყნებული | გაიმეორე A2 და ბოლოს დააჭირე Publish |
| „Firebase-ში არ არის ჩართული Email/Password“ | Authentication ჩართული არ არის | გაიმეორე A3 |
| „Authorized domains-ში დაამატე…“ | დომენი დაშვებული არ არის | გაიმეორე A4 |
| „apiKey არასწორია“ | `firebase-config.js`-ში ასო არასწორია | Firebase-ის გვერდზე ასლის ღილაკით გადმოიტანე |
| „არასწორი სახელი ან პაროლი“ | ადმინი ჯერ არ შექმნილა ან პაროლი არასწორია | გააკეთე ნაწილი C |
| ღილაკი „პირველი ადმინის შექმნა“ არ ჩანს | Rules არ არის გამოქვეყნებული ან ადმინი უკვე შექმნილია | შეამოწმე A2 |
| წერია „💾 ლოკალური“ | `firebase-config.js` არ არის ატვირთული ან არასწორია | ატვირთე სწორი ფაილი, Ctrl+F5 |
