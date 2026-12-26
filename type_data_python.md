### type data python.
ada 2 jenis yaitu primitif dan collection.
### primitif.
terdiri dari:
```python
1. integer:type data yang memuat bilangan bulat dari negatif,nol, atau positif tanpa koma,(-999,0,1,999)
   umur= 18
   kelas= 12
   harga= 1000000
```
```python
2. float : type data yang memuat bilangan desimal,(1.0,2.0,1.999,9.65E+1,3.14)
   harga= 190000.0
   tinggi= 175.6
```
```python
4. string: type data yang memuat huruf atau kalimat dan diapit tanda ("...")atau ('')untuk lebih dr 1 baris("""....""")('''....''')
   nama = "Budi"
   pesan = 'Belajar Python'
dan anda bisa memprint satu huruf string dengan indexing, yang dimulai dari angka 0
   nama= "budi"
   print(x[0])
   output
   b
atau dengan slicing atau memotong angka yang diamsukan dari urutan terdepan.
   nama="budi"
   print(nama[2:])
   output
   di
```
5. boolean: untuk menyimpan nilai kebenaran logika, hanya memiliki 2 nilai yaitu('True')atau('False')
   1) Nilai yang sudah didefinisikan bernilai salah atau kosong: None dan False.
   2) Angka nol dari semua tipe numerik: 0, 0.0, 0j, Decimal(0), Fraction(0,1).
   3) Urutan (sequence) dan koleksi (collection) yang kosong: “”, (), {}, set(), range(0). 
   lulus = True
   hujan = False
```
### Pembuktian Sifat *Immutable* (Kenapa di VS Code Outputnya Berubah?)

Tipe data primitif bersifat **immutable**, artinya isi kotak di memori tidak bisa diganti. Saat kita menulis ulang variabel di VS Code, Python tidak mengubah angka lamanya, melainkan **membuat kotak baru di memori dan memindahkan label variabelnya**.

```python
no = 1
print(no)      # Output: 1
print(id(no))  # Alamat memori kotak pertama

no = 2         # Variabel 'no' pindah menunjuk ke kotak baru berisi 2
print(no)      # Output: 2
print(id(no))  # Alamat memorinya BERBEDA (bukti bikin objek baru, bukan mengubah yang lama)
```
```python
   python(type(nama_var) #akan memprint type data dari variabel tsb
```
