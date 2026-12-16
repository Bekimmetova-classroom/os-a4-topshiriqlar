# Operatsion tizimlar — 4-topshiriq

**Mavzu:** Erkin mavzu (Operatsion tizimlar faniga oid C dasturi)
**Guruhlar:** SRM001-3, SRM002-2, SRM003-2
**O'qituvchi:** Bekimmetova Durdona

---

## 📌 Topshiriq

Operatsion tizimlar mavzularidan birini tanlab, **C tilida** ishlaydigan dastur yozing.

Mavzu namunalari:
- Jarayonlar: `fork()`, `exec()`, `wait()` — mini shell
- Operatsion tizim qurish
- Fayl tizimi: katalogni rekursiv aylanish, fayl nusxalash utilitasi
- O'yin yoki robototexnika loyihasi

O'zingiz boshqa mavzu taklif qilishingiz mumkin.

---

## 1-qadam: Loyihangizni o'z GitHub'ingizga yuklang

Loyiha reposida quyidagilar bo'lishi shart:
- `.c` fayllar (kod)
- `README.md` — F.I.Sh, guruh, mavzu, qisqa tavsif, qanday ishga tushiriladi
- `Makefile` yoki kompilyatsiya buyrug'i (masalan: `gcc main.c -o main -pthread`)

```bash
cd ~/mening-loyiham
git init
git add .
git commit -m "4-topshiriq: <mavzu>"
gh repo create os-a4-<familiya> --public --source=. --push
```

---

## 2-qadam: Shu repodagi jadvalda o'z qatoringizni to'ldiring

> ⚠️ Jadvallar **guruhlar bo'yicha alohida**. Har bir talabaning **raqami va F.I.Sh** oldindan yozib qo'yilgan. **Yangi qator qo'shmang**, faqat **o'z guruhingizdagi o'z qatoringizni** to'ldiring. Boshqa qatorlarga tegmang.

**1. Fork va clone**

Ushbu sahifada yuqori o'ngdagi **Fork** tugmasini bosing, so'ng:

```bash
git clone https://github.com/<USERNAME>/os-a4-topshiriqlar.git
cd os-a4-topshiriqlar
git remote add upstream https://github.com/Bekimmetova-classroom/os-a4-topshiriqlar.git
```

**2. Eng yangi holatdan branch oching** (conflict kamayishi uchun)

```bash
git fetch upstream
git checkout -b <guruh>-<familiya> upstream/main
```

**3. O'z qatoringizni toping va to'ldiring**

`README.md` ni oching, pastdagi **"Topshirganlar ro'yxati"** bo'limida o'z guruhingizni toping, undan **o'z raqamingiz va ism-familiyangizni** toping. Shu qatorning **Mavzu** katagiga **dastur nomi va u nima qilishini** (1-2 jumla), **Repo** katagiga GitHub havolangizni yozing:

Oldin:

```
| 8 | Familiya Ism | | |
```

Keyin:

```
| 8 | Familiya Ism | Dastur nomi — dastur nima qilishi | https://github.com/<USERNAME>/os-a4-<familiya> |
```

Butun qator bitta satrda bo'lsin, Mavzu ichida `|` belgisini ishlatmang.

```bash
git add README.md
git commit -m "<guruh> Familiya Ism qo'shildi"
git push origin <guruh>-<familiya>
```

**4. Pull Request oching**

GitHub'da o'z fork'ingizga kiring → **Compare & pull request**.
Sarlavha: `<guruh> Familiya Ism` (masalan: `SRM002-2 Familiya Ism`)

---

## 3-qadam: Merge conflict chiqsa

Agar PR'da **"This branch has conflicts"** yozuvi chiqsa — demak sizdan oldin yoningizdagi qatorni boshqa talaba to'ldirgan. Uni o'zingiz hal qilasiz:

```bash
git fetch upstream
git merge upstream/main
```

`README.md` da shunday belgilar paydo bo'ladi:

```
<<<<<<< HEAD
| 9 | Sizning Ismingiz | Sizning dasturingiz | https://github.com/siz/... |
=======
| 9 | Sizning Ismingiz | | |
>>>>>>> upstream/main
```

Nima qilish kerak:
1. `<<<<<<<`, `=======`, `>>>>>>>` qatorlarini o'chiring
2. **Boshqa talabalarning to'ldirilgan qatorlari** `main`dagidek qolsin, **sizning qatoringiz** esa to'ldirilgan holda bo'lsin
3. Raqamlar va ism-familiyalar o'zgarmasligi kerak

```bash
git add README.md
git commit -m "Merge conflict hal qilindi"
git push origin <guruh>-<familiya>
```

PR avtomatik yangilanadi.

---

## Qoidalar

- Boshqa talabaning qatorini **o'chirmang va o'zgartirmang** — bunday PR qaytariladi
- Faqat **o'z guruhingizdagi o'z qatoringizni** to'ldiring, yangi qator qo'shmang
- Bitta talaba — bitta PR
- Loyiha reposi **public** bo'lishi kerak
- Deadline'dan keyin kelgan PR'lar baholanmaydi
- Conflict'ni o'zingiz hal qilish — topshiriqning bir qismi

---

## Baholash

| Mezon |  
|-------|
| Dastur ishlaydi va mavzuga mos | 
| Kod sifati va izohlar | 
| Loyiha README va Makefile | 
| To'g'ri PR va conflict'ni hal qilish | 
| Himoya (savollarga javob) |

---

## Topshirganlar ro'yxati

> Faqat **o'z raqamingiz** qatorining **Mavzu haqida** va **Repo** ustunlarini to'ldiring. Boshqa qatorlarga tegmang.

### O'qituvchi (namuna)

| # | F.I.Sh | Mavzu | Repo |
|---|--------|-------|------|
| 0 | Bekimmetova Durdona | Namuna | https://github.com/Bekimmetova |

### SRM001-3

| # | F.I.Sh | Mavzu haqida | Repo |
|---|--------|-------|------|
| 1 | Abdujabborov Muhammadqodir |  |  |
| 2 | Amirov Otabek |  |  |
| 3 | Amirqulov Bahromjon | Mini Shell (Sodda buyruqlar interpretatori) | https://github.com/AmirqulovBaxromjon/os-a4-amirqulov |
| 4 | Hasanov Azizbek |  |  |
| 5 | Ilhomiddinov Javlon |  |  |  Mini Shell: fork/exec/wait, pipe va yo'naltirish | https://github.com/Usmonovich07/os-a4-Ilhomiddinov |
| 6 | Ilxamboyev Ikromjon |  |  |
| 7 | Jabbarbergenov Inamjan | Mini Shell: fork/exec/wait, pipe va yo'naltirish | https://github.com/Inamjon/os-a4-jabbarbergenov |
| 8 | Kubayev Umurzok |  |  |
| 9 | Mirzapo'latov Ma'murjon |  |  |
| 10 | Miyliboyev Og'abek |  |  |
| 11 | Nishanov Abubakir |  |  |
| 12 | Norimboyev Azizjon |  |  |
| 13 | Oralov Fayzulla |  |  |
| 14 | Qurbonaliyev Nurulloh |PetBozor pro |https://github.com/nurulloh1023/petbozor-pro|
| 15 | Ravshanov Rustamjon | Ilon arenasi (o'yin) | https://github.com/Rustam0614/os-a4-ravshanov |
| 16 | Umarbekov Boburmirzo |  Mini shell — Linux buyruqlarini bajaradi, pipe va yo'naltirishni qo'llaydi | https://github.com/Boburmirzo05/os-a4-umarbekov |

### SRM002-2

| # | F.I.Sh | Mavzu haqida | Repo |
|---|--------|-------|------|
| 1 | Abdullajonov Azimjon |  |  |
| 2 | Abduvahobov Boburbek |  |  |
| 3 | Baxtiyorov Ixtiyor | Snake o`yini | https://github.com/bahtiyarovjamshid362-netizen/os-a4-Baxtiyarov  | 
| 4 | Bo'tayev Muxammad Yusuf |  |  |
| 5 | Bobonazarov Shohjahon |  |  |
| 6 | Halimov Sarvarbek |  |  |
| 7 | Homidov Abdukamol | TURBO JANG! — 3D poyga va parkovka o'yini | https://github.com/Abdukamol0870/os-a4-homidov |
| 8 | Ilxomjonov Abdullo |  |  |
| 9 | Komilov Jahongir |  |  |
| 10 | Mamasoliyev Diyorbek | DiyorOS — x86 kompyuterlar uchun C va Assembly tilida yozilgan operatsion tizim: jarayonlar, xotira himoyasi, FAT32 fayl tizimi, grafik oynalar | https://github.com/Diyorchikkk/DiyorOS |
| 11 | Mirazov Xusan |  |  |
| 12 | Nasrullayev Sunnatillo | X va O o‘yini (C + WebAssembly) | https://github.com/Suncik/os-a4-nasrullayev_1 |
| 13 | Ochilov Ozodbek |  |  |
| 14 | Ozodov Xudoyshukur | OxfOS: noldan yozilgan grafik operatsion tizim (C, Assembly) | https://github.com/ozod0VMRX/os-a4-ozodov |
| 15 | Ravshanov Ravshanbek |  |  |
| 16 | Safarboyev Sarvar |  |  |
| 17 | Suyundikov Javlonbek |  |  |
| 18 | Xoldarov Ozodbek |  |  |
| 19 | Yo'ldoshev G'olib |  |  |
| 20 | Yusupov Muzrobjon |  |  |

### SRM003-2

| # | F.I.Sh | Mavzu haqida | Repo |
|---|--------|-------|------|
| 1 | Abdullayev Ahmadjon | fstool — katalogni rekursiv aylanib daraxt chiqaradi, fayl qidiradi, statistika hisoblaydi va fayl nusxalaydi | https://github.com/akhmad7606/os-a4-abdullayev |
| 2 | Abdullayev Hasan | Quoridor — 2 kishilik strategik stol o'yini | https://github.com/abdullayevhasan/os-a4-quoridor-abdullayevhasan |
| 3 | Abdullayev Husan |  |  |
| 4 | Abdushukurov A'zamxo'ja |  |  |
| 5 | Achilov Jasur |  |  |
| 6 | Avazbekov Sayfulla |  |  |
| 7 | Baxritdinova Shahlo |  |  |
| 8 | Beknazarov Ilyos |  |  |
| 9 | Hasanov Jo'rabek |  |  |
| 10 | Jo'rayev Sardorbek |  |  |
| 11 | Murodov Faxriddin |  |  |
| 12 | Qurbonmurodov Behruz |  |  |
| 13 | Sapartosheva Saida | Mini Shell (fork, execvp, waitpid) | https://github.com/Saida1404/mini-shell-os |
| 14 | Seytmanov Samad | Sudoku Game | https://github.com/seytmanov/os-a4-seytmanov |
| 15 | To'xtayev Dilshod |  |  |
| 16 | Tokhtamishova Mekhribonu | Kutubxona kitoblarini boshqarish tizimi (C) | https://github.com/tokhtamishovamehribon-jpg/os-a4-topshiriqlar |
| 17 | Toshqulov Sardor |  |  |
| 18 | Xolboyev Anvarbek |  |  |
| 19 | Xoliqov Fazliddin |  |  |
| 20 | Xurramov Behruz | UzKey | https://github.com/BehruzXurramov/UzKey |
| 21 | Xusanov Xurshid |  |  |
| 22 | Yo'ldoshova Sabina |  |  |
