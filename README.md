# Pao's Cottage – გაშვების ინსტრუქცია

ფაილები: `index.html` (ერთი ფაილი, მთელი საიტი), `firestore.rules`

## 1. Firebase (უფასო)
1. console.firebase.google.com → **Add project**.
2. **Build → Firestore Database → Create database** (production mode). გახსენი **Rules** და ჩასვი `firestore.rules`-ის შიგთავსი → **Publish**.
3. **Build → Authentication → Get started → Email/Password** ჩართე.
4. (ადმინის მომხმარებელს ხელით აღარ შექმნი: პირველ შესვლაზე საიტი თავად შეგქმნის. იხ. ქვემოთ.)
6. **Project settings (⚙️) → General → Your apps → Web (</>)** დაარეგისტრირე აპი და გადაიწერე `firebaseConfig`.
7. გახსენი `index.html` ტექსტურ რედაქტორში (ან GitHub-ზე ✏️), მოძებნე `const FB` და ჩაანაცვლე `apiKey`, `authDomain`, `projectId`, `appId`.

## 2. GitHub
1. github.com → **New repository** (მაგ. `paos-cottage`), Public.
2. **Add file → Upload files** → ატვირთე მხოლოდ `index.html` → **Commit changes**.
3. **Settings → Pages** → Source: **Deploy from a branch** → `main` / `(root)` → Save.
4. 1–2 წუთში: `https://შენი-სახელი.github.io/paos-cottage/`

## 3. პირველი ადმინი (საიტიდან)
გახსენი `საიტი/#admin`, ჩაწერე სასურველი მომხმარებელი (ლათინური) და პაროლი და დააჭირე **🔑 პირველი ადმინის შექმნა**. ეს ღილაკი ქრება მას შემდეგ, რაც პირველი ადმინი შეიქმნება. შექმენი დაუყოვნებლივ გაშვების შემდეგ.

## 4. გამოყენება
- ადმინ პანელი: საიტის ბოლოში „ადმინისტრატორი“ ან მისამართს ბოლოში დაამატე `#admin`.
- შესვლის შემდეგ ახალი ადმინი დაამატე და საწყისი პაროლი შეცვალე.
- Firebase → Authentication → Settings → **Authorized domains**-ში დაამატე `შენი-სახელი.github.io`, თუ შესვლისას დომენის შეცდომას დაწერს.
