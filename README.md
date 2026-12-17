# TezBozor: product analytics module

TezBozor onlayn oziq-ovqat do'koni uchun mahsulotlar tahlili moduli. Dastur har kuni ertalab hisobot chiqaradi: eng arzon mahsulot, tugab qolganlari va ombordagi tovarlarning umumiy qiymati.

**Muallif:** Davronbek Baxromov Mansur o'g'li, 101-guruh

## Qanday ishga tushiriladi

```
python main.py
```

## Ishlatilgan mavzular

- `lambda`: har bir funksiyada qisqa nomsiz funksiya sifatida
- `sorted`: narx, reyting va kategoriya bo'yicha saralash
- `filter`: mavjud, kategoriya va kam qolgan mahsulotlarni tanlash
- `map`: nomlar, chegirmali narxlar va yorliqlarni olish
- `max` / `min`: eng qimmat va eng arzon mahsulot

## Fayllar

- `data.py`: tayyor ma'lumotlar
- `analytics.py`: 10 ta funksiya
- `main.py`: hisobotni chiqaradi

## Dastur natijasi

```
=== TezBozor report ===
1. By price: ['Bread', 'Milk', 'Sugar', 'Apple', 'Juice', 'Banana', 'Rice', 'Tea', 'Cheese', 'Honey']
2. Top 3 rated: ['Bread', 'Honey', 'Cheese']
3. In stock: ['Apple', 'Bread', 'Rice', 'Milk', 'Cheese', 'Tea', 'Honey', 'Juice']
4. Drinks: ['Tea', 'Juice']
5. 10% discount: [('Milk', 12600), ('Cheese', 85500)]
6. Most expensive: Honey | Cheapest: Bread
7. Stock value: 5931000 UZS
8. Labels: [('Apple', 'cheap'), ('Banana', 'cheap'), ('Bread', 'cheap'), ('Rice', 'expensive')]
9. Low stock: ['Cheese', 'Honey', 'Juice']
10. Category, then price: ['Bread', 'Milk', 'Cheese', 'Juice', 'Tea', 'Apple', 'Banana', 'Sugar', 'Rice', 'Honey']
```

Python 3 kerak.
