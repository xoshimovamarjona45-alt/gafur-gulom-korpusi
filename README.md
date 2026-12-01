# Ğafur Ğulom korpusi (Django)

G‘afur G‘ulom ijodiga bag‘ishlangan elektron korpus. Django asosida ishlaydi.

## Ishga tushirish (Windows 10/11)
1. Python 3.10+ o‘rnatilgan bo‘lishi kerak.
2. `run.bat` faylini ikki marta bosing. Virtual muhit va kerakli kutubxonalar o‘rnatiladi.
3. Dastur bazani tayyorlaydi, uchta asar matnini yuklaydi va tokenlarni qayta tahlil qiladi.
4. Brauzerda http://127.0.0.1:8002/ manzilini oching.
5. Admin panel: `python manage.py createsuperuser`, keyin http://127.0.0.1:8002/admin/

## Korpusga joylangan asarlar
- `Şum_bola` — Qissa
- `Afandi_ölmaydigan_böldi` — Hikoya
- `Mening_öğriğina_bolam` — Hikoya

Asar matnlari `data/works/` papkasida alohida UTF-8 `.txt` fayllarda saqlangan. `run.bat` ishga tushganda ular ma’lumotlar bazasiga import qilinadi va konkordans tokenlari qayta tuziladi.

## Asar qo‘shish yoki yangilash
`data/works/` papkasiga `.txt` fayl joylashtiring. Fayl boshida quyidagi metama’lumotlar bo‘lishi mumkin:
```
#title: Asar_nomi
#genre: Hikoya
#year: 1965

Asar matni...
```
So‘ng `python manage.py import_works` va `python manage.py reanalyze` buyruqlarini bajaring.

## Eslatma
Matnlar foydalanuvchi taqdim etgan fayllardan olindi. Sayt interfeysi va matnlar siz so‘ragan maxsus yozuvga (ğ, ç, ş, ö) moslashtirildi.
