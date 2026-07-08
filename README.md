# Implementasi Algoritma Genetika

## Deskripsi
Program ini merupakan implementasi sederhana Algoritma Genetika (Genetic Algorithm) menggunakan bahasa Python untuk 
melakukan pencarian kata pada Kamus Bahasa Luwu. Program ini dibuat sebagai media pembelajaran konsep dasar Algoritma Genetika, meliputi proses perhitungan fitness, seleksi roulette, crossover, mutasi, dan pembentukan generasi baru.

## Fitur Program
- Menampilkan Kamus Bahasa Luwu beserta artinya.
- Mencari arti kata Bahasa Luwu.
- Menampilkan populasi awal.
- Menghitung nilai fitness berdasarkan kata target.
- Melakukan seleksi parent menggunakan metode Roulette Wheel Selection.
- Melakukan proses crossover (Single Point Crossover).
- Melakukan proses mutasi pada kromosom.
- Membentuk generasi baru hasil evolusi.
- Menu interaktif berbasis terminal.

## Algoritma yang Digunakan
Program ini menerapkan tahapan Algoritma Genetika sebagai berikut:
1. Inisialisasi populasi.
2. Perhitungan nilai fitness.
3. Seleksi parent menggunakan Roulette Wheel Selection.
4. Crossover (Single Point).
5. Mutasi.
6. Pembentukan generasi baru.

## Struktur Program
- Menu Tampilkan Kamus
- Menu Cari Kata
- Menu Jalankan Algoritma Genetika
- Menu Tampilkan Populasi
- Menu Hasil Fitness
- Menu Seleksi Roulette
- Menu Crossover
- Menu Mutasi
- Menu Generasi Baru

## Bahasa Pemrograman
- Python 3

## Cara Menjalankan Program
1. Pastikan Python 3 telah terinstal.
2. Download atau clone repository ini.
3. Buka terminal pada folder project.
4. Jalankan perintah berikut:

```bash
python nama_file.py
```

Ganti `nama_file.py` dengan nama file program yang digunakan.

## Contoh Menu Program

```
1. Tampilkan Kamus
2. Cari Kata
3. Jalankan Algoritma Genetika
4. Tampilkan Populasi
5. Hasil Fitness
6. Seleksi Roulette
7. Cross Over
8. Mutasi
9. Generasi Baru
10. Keluar
```

## Tujuan
Program ini dibuat sebagai tugas implementasi Algoritma Genetika 
pada mata kuliah Strategi dan Simulasi Algoritma dengan studi kasus pencarian kata pada Kamus Bahasa Luwu.

**Nama:** Asriani  
**NIM:** 105841100324  
**Program Studi:** Informatika  
**Universitas Muhammadiyah Makassar**


# ============================================================
# PROGRAM ALGORITMA GENETIKA
# PENCARIAN KATA PADA KAMUS BAHASA LUWU
# ============================================================

# -----------------------------
# DATABASE KAMUS BAHASA LUWU
# -----------------------------
kamus = {
    "Ambe": "Ayah",
    "Indo": "Ibu",
    "Manu": "Ayam",
    "Bale": "Rumah",
    "Mesa": "Satu",
    "Lima": "Lima",
    "Pitu": "Tujuh",
    "Kera": "Sembilan",
    "Apii": "Api",
    "Batu": "Batu"
}

# Populasi awal
populasi = list(kamus.keys())

# ============================================================
# MENU 1 - TAMPILKAN KAMUS
# ============================================================
def tampilkan_kamus():
    print("\n========== KAMUS BAHASA LUWU ==========")
    print("{:<4}{:<12}{}".format("No", "Bahasa Luwu", "Arti Indonesia"))
    print("-"*40)
    for i, (luwu, indo) in enumerate(kamus.items(), 1):
        print("{:<4}{:<12}{}".format(i, luwu, indo))

# ============================================================
# MENU 2 - CARI KATA
# ============================================================
def cari_kata():
    kata = input("\nMasukkan Kata Luwu : ").title()
    if kata in kamus:
        print("\n===== HASIL =====")
        print("Bahasa Luwu      :", kata)
        print("Bahasa Indonesia :", kamus[kata])
    else:
        print("Kata tidak ditemukan.")

# ============================================================
# MENU 4 - TAMPILKAN POPULASI
# ============================================================
def tampil_populasi():
    print("\n========== POPULASI AKTIF ==========")
    print("{:<4}{:<15}{}".format("No", "Kromosom", "Arti"))
    print("-"*35)
    for i, kata in enumerate(populasi, 1):
        arti = kamus.get(kata, "Kromosom Baru (Hasil Evolusi)")
        print("{:<4}{:<15}{}".format(i, kata, arti))

# ============================================================
# FUNGSI DASAR: MENGHITUNG FITNESS
# ============================================================
def hitung_fitness(individu, target):
    if len(individu) != len(target):
        return 0
    cocok = 0
    for i in range(len(target)):
        if individu[i].lower() == target[i].lower():
            cocok += 1
    return cocok / len(target) if len(target) > 0 else 0

# ============================================================
# MENU 5 - MENAMPILKAN HASIL FITNESS
# ============================================================
def hasil_fitness(target_input=None):
    if target_input is None:
        target = input("\nMasukkan Kata Target : ").title()
    else:
        target = target_input.title()

    daftar_fitness = []
    print("\n================ HASIL FITNESS ================")
    print("{:<3} {:<15} {:<8} {:<8}".format("No", "Kata", "Cocok", "Fitness"))
    print("-"*45)

    for i, kata in enumerate(populasi, 1):
        if len(kata) == len(target):
            benar = 0
            for j in range(len(target)):
                if kata[j].lower() == target[j].lower():
                    benar += 1
            nilai = benar / len(target)
        else:
            benar = 0
            nilai = 0

        daftar_fitness.append(nilai)
        print("{:<3} {:<15} {:<8} {:.2f}".format(i, kata, benar, nilai))

    return daftar_fitness, target

# ============================================================
# MENU 6 - SELEKSI ROULETTE
# ============================================================
def seleksi_roulette(fitness):
    total = sum(fitness)
    if total == 0:
        print("\nSemua nilai fitness = 0. Mengambil acak dari populasi.")
        return random.choice(populasi)

    probabilitas = []
    kumulatif = []

    print("\n==============================")
    print("     SELEKSI ROULETTE")
    print("==============================")
    print("{:<15} {:<12} {}".format("Kata", "Probabilitas", "Kumulatif"))
    print("-"*45)

    jumlah = 0
    for i in range(len(populasi)):
        p = fitness[i] / total
        probabilitas.append(p)
        jumlah += p
        kumulatif.append(jumlah)
        print("{:<15} {:<12.4f} {:.4f}".format(populasi[i], p, jumlah))

    r = random.random()
    print("\nBilangan Acak :", round(r, 4))

    for i in range(len(kumulatif)):
        if r <= kumulatif[i]:
            print("Parent Terpilih :", populasi[i])
            return populasi[i]
            
    return populasi[-1]

# ============================================================
# MENU 7 - CROSSOVER (SINGLE POINT MID-CROSSOVER)
# ============================================================
def crossover(parent1, parent2):
    print("\n================ CROSSOVER ================")

    panjang = min(len(parent1), len(parent2))
    titik = panjang // 2

    print("Parent 1 :", parent1)
    print("Parent 2 :", parent2)
    print("Titik Potong :", titik)

    print("\nProses Persilangan")
    print(parent1[:titik], "|", parent1[titik:])
    print(parent2[:titik], "|", parent2[titik:])

    child1 = parent1[:titik] + parent2[titik:]
    child2 = parent2[:titik] + parent1[titik:]

    print("\nHasil Crossover")
    print("Child 1 :", child1)
    print("Child 2 :", child2)

    return child1, child2

# ============================================================
# MENU 8 - MUTASI
# ============================================================
def mutasi(kromosom):
    print("\n==============================")
    print("           MUTASI")
    print("==============================")
    if not kromosom:
        return kromosom

    huruf = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz"
    posisi = random.randint(0, len(kromosom) - 1)
    karakter = random.choice(huruf)

    hasil = list(kromosom)
    print("Sebelum :", kromosom)
    print("Posisi Mutasi :", posisi + 1)

    hasil[posisi] = karakter
    hasil = "".join(hasil)
    print("Sesudah :", hasil)

    return hasil

# ============================================================
# MENU 9 - GENERASI BARU
# ============================================================
def generasi_baru():
    fitness, target = hasil_fitness()
    parent1 = seleksi_roulette(fitness)
    parent2 = seleksi_roulette(fitness)

    child1, child2 = crossover(parent1, parent2)
    child1 = mutasi(child1)
    child2 = mutasi(child2)

    print("\n==============================")
    print("        GENERASI BARU")
    print("==============================")
    print("{:<15} {}".format("Kromosom", "Fitness"))
    print("-"*30)

    print("{:<15} {:.2f}".format(child1, hitung_fitness(child1, target)))
    print("{:<15} {:.2f}".format(child2, hitung_fitness(child2, target)))

    populasi.append(child1)
    populasi.append(child2)

# ============================================================
# MENU 3 - JALANKAN ALGORITMA GENETIKA (SIMULASI ALL-IN-ONE)
# ============================================================
def jalankan_algoritma():
    print("\n===================================")
    print(" MENJALANKAN ALGORITMA GENETIKA")
    print("===================================")
    fitness, target = hasil_fitness()
    
    parent1 = seleksi_roulette(fitness)
    parent2 = seleksi_roulette(fitness)

    child1, child2 = crossover(parent1, parent2)
    child1 = mutasi(child1)
    child2 = mutasi(child2)

    print("\n========== HASIL GENERASI 1 ==========")
    print("{:<15} {}".format("Kromosom", "Fitness"))
    print("-"*30)

    print("{:<15} {:.2f}".format(child1, hitung_fitness(child1, target)))
    print("{:<15} {:.2f}".format(child2, hitung_fitness(child2, target)))

    populasi.append(child1)
    populasi.append(child2)
    print("\nGenerasi baru berhasil dibuat dan dimasukkan ke populasi.")

# ============================================================
# MENU UTAMA (1 SAMPAI 10 LENGKAP)
# ============================================================
while True:
    print("\n========================================")
    print("      KAMUS BAHASA LUWU")
    print("      ALGORITMA GENETIKA")
    print("========================================")
    print("1. Tampilkan Kamus")
    print("2. Cari Kata")
    print("3. Jalankan Algoritma Genetika")
    print("4. Tampilkan Populasi")
    print("5. Hasil Fitness")
    print("6. Seleksi Roulette")
    print("7. Cross Over")
    print("8. Mutasi")
    print("9. Generasi Baru")
    print("10. Keluar")

    pilih = input("\nPilih Menu : ")

    if pilih == "1":
        tampilkan_kamus()
    elif pilih == "2":
        cari_kata()
    elif pilih == "3":
        jalankan_algoritma()
    elif pilih == "4":
        tampil_populasi()
    elif pilih == "5":
        hasil_fitness()
    elif pilih == "6":
        fitness, target = hasil_fitness()
        seleksi_roulette(fitness)
    elif pilih == "7":
        p1 = input("Parent 1 : ").title()
        p2 = input("Parent 2 : ").title()
        crossover(p1, p2)
    elif pilih == "8":
        kata = input("Masukkan Kata : ").title()
        mutasi(kata)
    elif pilih == "9":
        generasi_baru()
    elif pilih == "10":
        print("\nTerima kasih telah menggunakan program.")
        break
    else:
        print("Menu tidak tersedia. Silakan pilih menu 1-10.")
