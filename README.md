<h1 align="center">💸 SmartBudget</h1>
<p align="center">
  <b>Shaxsiy byudjet, kirim-xarajat va oylik limit nazoratchisi</b><br>
  <sub>Built with Kotlin & Object-Oriented Programming (OOP)</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Language-Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Paradigm-OOP-00A86B?style=for-the-badge" alt="OOP" />
  <img src="https://img.shields.io/badge/Status-Active%20Development-blue?style=for-the-badge" alt="Status" />
</p>

---

### ✨ Loyiha haqida
**SmartBudget** — kundalik daromad va xarajatlarni hisoblab borish, qaysi sohaga qancha mablag‘ sarflanayotganini foizlarda ko‘rish va oylik xarajat limitidan chiqib ketmaslikka yordam beradigan konsol ilovasi.

### 🚀 Asosiy imkoniyatlar
* **Kirim va xarajatlarni qayd etish:** har bir amalni alohida tartib raqami (`#id`), summa va izoh bilan saqlash
* **Joriy qoldiqni hisoblash:** umumiy daromad, umumiy xarajat va sof qoldiqni avtomatik aniqlash
* **Limit nazorati:** belgilangan oylik limitdan qancha qolganini yoki qanchaga oshib ketganini ko‘rsatish
* **Kategoriyalar tahlili:** xarajatlar bo‘yicha foiz va summa hisobotini chiqarish (`Oziq-ovqat`, `Transport`, `O'qish / Kurslar`, `Salomatlik`, `Kommunal va internet`, `Boshqa`)

### 🧩 OOP arxitekturasi
* `ExpenseCategory` (`enum class`) — xarajat yo‘nalishlari ro‘yxati
* `Transaction` (`abstract class`) — umumiy baza klass (`signedAmount()`, `open fun summary()`, `protected fun formatMoney()`)
* `Income` va `Expense` (`class`) — meros olish va metodlarni qayta yozish (`override`) orqali kirim va xarajat tavsifi
* `BudgetTracker` (`class`) — ichki ro‘yxatni (`private val transactions`) boshqaradi va yakuniy hisobotni shakllantiradi

### 📊 Hisobot namunasi
```text
==========================================
       SHAXSIY BYUDJET HISOBOTI
==========================================
Jami kirim:       +1,650,000 so'm
Jami xarajat:     -580,000 so'm
Joriy qoldiq:     +1,070,000 so'm
Oylik limit:      1,500,000 so'm
Limitdan qolgan:  920,000 so'm

--- Xarajatlar kategoriyalar bo'yicha ---
- Oziq-ovqat: 240,000 so'm (41.4%)
- O'qish / Kurslar: 180,000 so'm (31.0%)
- Transport: 95,000 so'm (16.4%)
- Kommunal va internet: 65,000 so'm (11.2%)
==========================================
