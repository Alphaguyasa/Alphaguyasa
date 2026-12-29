# Alpha Guyasa

**Full-stack and Android engineer with a security focus. Addis Ababa, Ethiopia.**

I build software that keeps working when the internet does not, in Amharic, Afaan Oromo and English. Most of it is for shops, clinics, schools and field teams that run on affordable Android phones and unreliable networks.

[Portfolio](https://alpha-guy.vercel.app) · [Services](https://alpha-guy.vercel.app/services) · [Security work](https://alpha-guy.vercel.app/security) · [Email](mailto:alphaguyasa@gmail.com)

**Open to:** security and penetration testing roles, and freelance web and Android projects.

---

### A look at the work

| Galmee Pharmacy | Null Chat | Mezgeb |
| :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/Alphaguyasa/galmee-pharmacy/main/docs/screenshots/stock-en-360.png" width="230" alt="Galmee Pharmacy: the stock list with expiry dates"> | <img src="https://raw.githubusercontent.com/Alphaguyasa/NullChat/main/docs/screenshots/chat.png" width="230" alt="Null Chat: a direct chat where each message shows if it was delivered"> | <img src="https://raw.githubusercontent.com/Alphaguyasa/Mezgeb/main/docs/media/screen-today.png" width="230" alt="Mezgeb: payments captured today"> |
| Which medicines expire next, and how much money is in them | Encrypted direct messages with no internet, SIM card or server | Turns mobile-money messages into a shop ledger, offline |

### Selected projects

**[Galmee](https://alpha-guy.vercel.app/#projects)**: ten business systems for Ethiopian businesses, all live. Each one works in three languages, uses the Ethiopian calendar, and keeps every business's data separate in the database.
Try them: [Pharmacy](https://galmee-pharmacy.vercel.app) · [Wholesale](https://galmee-wholesale.vercel.app) · [School](https://galmee-school.vercel.app) · [Hotel](https://galmee-hotel.vercel.app) · [Garage](https://galmee-garage.vercel.app) · [Transport](https://galmee-transport.vercel.app) · [Clinic](https://galmee-clinic.vercel.app) · [Coffee](https://galmee-coffee.vercel.app) · [Rentals](https://galmee-rentals.vercel.app) · [Driving school](https://galmee-driving.vercel.app)

**[ethiopic-text](https://github.com/Alphaguyasa/ethiopic-text)**: an [npm package](https://www.npmjs.com/package/ethiopic-text) that fixes Amharic search. The same word can be spelled in more than one way, and normal search misses it. Zero dependencies, 0.49 KB core.

```js
"ሠላም".includes("ሰላም")            // false
isFoldEquivalent("ሠላም", "ሰላም")   // true
```

**[Null Chat](https://github.com/Alphaguyasa/NullChat)**: Android messaging from phone to phone over Bluetooth and Wi-Fi. Messages hop through nearby phones to reach people out of range. The [security design](https://github.com/Alphaguyasa/NullChat/blob/main/docs/SECURITY_DESIGN.md) is public.

**[Mezgeb](https://github.com/Alphaguyasa/Mezgeb)**: an Android ledger that reads mobile-money notifications and shows who still owes the shop. It has no network permission, so the data cannot leave the phone through the app.

**[Suq](https://github.com/Alphaguyasa/Suq)**: an offline-first point of sale. It syncs stock movements instead of stock totals, so two tablets that sell offline never overwrite each other's sales.

**[Meret](https://github.com/Alphaguyasa/Meret)**: offline maps, GPS tracks and land measurement for field teams.

**[DocSearch](https://github.com/Alphaguyasa/docsearch/blob/main/docs/CASE_STUDY_DOCSEARCH.md)**: answers questions from your own documents with a source for each claim, and says so when the documents do not have the answer.

### Security

- 1st place, university capture the flag, Haramaya University with INSA
- Former chairperson of the Haramaya University Cyber Club
- [Web vulnerability scanner](https://github.com/vulnerability-scanner-website/Final-year-project), final-year team project: OWASP ZAP, Nuclei and Nikto behind one dashboard

### What I work with

| | |
| --- | --- |
| **Web** | TypeScript, Next.js, React, PostgreSQL, Supabase, offline-first PWAs |
| **Android** | Kotlin, Jetpack Compose, Room, Hilt, Bluetooth and Nearby Connections |
| **Security** | Threat modelling, row-level security, OWASP ZAP, Nuclei, Nikto |
| **Applied AI** | Retrieval with sources, pgvector, answer evaluation |

### Contact

Have a project or a role in mind? Write to [alphaguyasa@gmail.com](mailto:alphaguyasa@gmail.com) or use the form on [my portfolio](https://alpha-guy.vercel.app/#contact).

BSc in Computer Science, Haramaya University, 2026.
