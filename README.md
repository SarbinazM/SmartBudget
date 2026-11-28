<h1 align="center">💸 SmartBudget</h1>
<p align="center">
  <b>Shaxsiy byudjet, kirim-xarajat va oylik limit nazoratchisi</b><br>
  <sub>Kotlin • OOP • Konsol ilova</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/OOP-Architecture-00A86B?style=for-the-badge" alt="OOP" />
  <img src="https://img.shields.io/badge/CLI-Console%20App-0e75b6?style=for-the-badge" alt="CLI" />
</p>

---

### 📌 Qisqacha ko‘rinish

<table>
  <tr>
    <th align="left">Imkoniyat</th>
    <th align="left">Nima qiladi?</th>
  </tr>
  <tr>
    <td><b>💰 Balans va kirim-xarajat</b></td>
    <td>Kirim (<code>+</code>) va xarajat (<code>-</code>) amallarini qo‘shib, joriy qoldiqni hisoblaydi</td>
  </tr>
  <tr>
    <td><b>🎯 Oylik limit nazorati</b></td>
    <td>Belgilangan limitdan qancha qolgani yoki oshib ketganini ko‘rsatadi</td>
  </tr>
  <tr>
    <td><b>📊 Kategoriya tahlili</b></td>
    <td>Har bir yo‘nalish ulushini summa va foizda chiqaradi</td>
  </tr>
</table>

---

### 📈 Namuna hisobot (Vizual ko‘rinish)

| Ko‘rsatkich | Qiymat |
| :--- | :--- |
| **Jami kirim** | `+1,650,000 so'm` |
| **Jami xarajat** | `-580,000 so'm` |
| **Joriy qoldiq** | `+1,070,000 so'm` |
| **Oylik limit** | `1,500,000 so'm` |
| **Limitdan qolgan** | `920,000 so'm` |

**Xarajatlar ulushi:**
* `Oziq-ovqat` — `240,000 so'm` (`41.4%`) — `🟩🟩🟩🟩⬜⬜⬜⬜⬜⬜`
* `O'qish / Kurslar` — `180,000 so'm` (`31.0%`) — `🟩🟩🟩⬜⬜⬜⬜⬜⬜⬜`
* `Transport` — `95,000 so'm` (`16.4%`) — `🟩🟩⬜⬜⬜⬜⬜⬜⬜⬜`
* `Kommunal va internet` — `65,000 so'm` (`11.2%`) — `🟩⬜⬜⬜⬜⬜⬜⬜⬜⬜`

---

### 🧩 OOP tuzilmasi

<details>
<summary><b>Klasslar va vazifalarini ko‘rish uchun bosing</b></summary>

* `ExpenseCategory` (`enum class`) — xarajat kategoriyalari
* `Transaction` (`abstract class`) — umumiy baza klass (`signedAmount()`, `open fun summary()`, `protected fun formatMoney()`)
* `Income` & `Expense` (`class`) — meros olish va `override` orqali alohida tavsif
* `BudgetTracker` (`class`) — `private val transactions` ro‘yxatini boshqaradi va hisobot chiqaradi

</details>

---

<p align="center">
  Muallif: <b>Maxambetalieva Sarbinaz</b> (<code>SarbinazM</code>)
</p>
