# B2B Retail Customer Analytics
## Ini merupakan salah satu projek dari program Digitalent Komdigi x DQLab: Fundamental of Data Analyst

# Bagaimana Pertumbuhan Penjualan Saat Ini?
### Total Penjualan dan Revenue pada Quarter-1 (Jan, Feb, Mar) dan Quarter-2 (Apr,Mei,Jun)
Syntax:
```js
select quarter, sum(quantity) as total_quantity, sum(quantity*priceEach) as revenue
from (
	select orderNumber, status, quantity, priceEach, 1 as quarter
	from orders_1
	union
	select orderNumber, status, quantity, priceEach, 2 as quarter
	from orders_2
) as tabel_a
where status='Shipped'
group by quarter;
```

### Perhitungan Growth Penjualan dan Revenue
Growth rate diperoleh dari perhitungan dengan rumus berikut.
+ %Growth Penjualan = (6717 – 8694)/8694 = -22%
+ %Growth Revenue = (607548320 – 799579310)/ 799579310 = -24%

## Customer Analytics
### Apakah jumlah customers Murakami.com semakin bertambah?
Syntax:
```js
select quarter, count(distinct customerID) as total_customers
from (
	select customerID, createDate, Quarter(createDate) as quarter from customer
	where createDate >= '2004-01-01' and createDate <= '2004-06-30'
) as tabel_b
group by quarter;
```
Jawaban: Tidak. Faktanya, terdapat penurunan jumlah customer Murakami.com dari kuartal 1 ke kuartal 2.

### Seberapa banyak customers tersebut yang sudah melakukan transaksi?
Syntax:
```js
select quarter, count(distinct customerID) as total_customers 
from (
	select customerID, createDate, Quarter(createDate) as quarter from customer
	where createDate >= '2004-01-01' and createDate <= '2004-06-30'
) as tabel_b
where customerID in (
	select distinct customerID from orders_1
	union
	select distinct customerID from orders_2
)
group by quarter;
```
Jawaban: Hanya sekitar 56% customer yang bertransaksi, dibandingkan dengan total customer beregistrasi pada Q1 hingga Q2. 

### Category produk apa saja yang paling banyak di-order oleh customers di Quarter-2?
Syntax:
```js
SELECT *
FROM (
    SELECT categoryid, 
           COUNT(DISTINCT orderNumber) AS total_order, 
           SUM(quantity) AS total_quantity
    FROM (
        SELECT productCode, orderNumber, quantity, status, LEFT(productCode, 3) AS categoryid
        FROM orders_2
        WHERE status = 'Shipped'
    ) AS tabel_c
    GROUP BY categoryid
) AS a
ORDER BY total_order DESC;
```
Jawaban: S18 dan S24 selalu menempati peringkat tertinggi baik dari total order maupun total penjualan (qty terjual), menandakan dua produk yang potensial untuk dikembangkan.

### Seberapa banyak customers yang tetap aktif bertransaksi setelah transaksi pertamanya?
Syntax:
```js
SELECT 
    1 AS quarter,
    (COUNT(DISTINCT customerID) * 100)/25 AS Q2
FROM orders_1
WHERE customerID IN (
    SELECT DISTINCT customerID
    FROM orders_2
);
```
Jawaban: Retention rate yang rendah, yakni 24%, menunjukkan masih rendahnya minat customer untuk berlangganan dan melakukan repeat order di Murakami.com.

## Rekomendasi
Murakami.com perlu melakukan improvement dari sisi produk dan bisnis marketing jika ingin mencapai target dan positif growth di quarter ke-3. Misalnya dengan cara-cara berikut:
+ Fokuskan strategi promosi pada kategori unggulan yang sudah menyumbang >60% penjualan seperti S18 dan S24 untuk memperluas sumber revenue.
+ Perbaiki strategi customer retention untuk meningkatkan repeat order dan performa berkelanjutan.
+ Tingkatkan promosi & stok untuk kategori yang menyumbang >60% penjualan agar performa tetap stabil.
+ Monitor tren per customer dengan cara menganalisis high-value customers (cust yang sering bertransaksi) untuk strategi cross-selling dan upselling.
