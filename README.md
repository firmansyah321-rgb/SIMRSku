# SIMRS Interaktif - Sistem Informasi Manajemen Rumah Sakit
# Dengan menu pilihan untuk input data dan invoice

from datetime import datetime
from abc import ABC, abstractmethod
import os

# ======================== KELAS ABSTRAK (Person) ========================
class Person(ABC):
    def __init__(self, id, nama, alamat, no_telp):
        self._id = id
        self._nama = nama
        self._alamat = alamat
        self._no_telp = no_telp
    
    def get_id(self): return self._id
    def get_nama(self): return self._nama
    def get_alamat(self): return self._alamat
    def get_no_telp(self): return self._no_telp
    
    def set_alamat(self, alamat_baru): self._alamat = alamat_baru
    def set_no_telp(self, no_telp_baru): self._no_telp = no_telp_baru
    
    @abstractmethod
    def info(self): pass

# ======================== KELAS PASIEN ========================
class Pasien(Person):
    _counter_id = 1
    
    def __init__(self, nama, alamat, no_telp, tanggal_lahir, jenis_kelamin):
        id_pasien = f"P{self._counter_id:04d}"
        super().__init__(id_pasien, nama, alamat, no_telp)
        Pasien._counter_id += 1
        self.__tanggal_lahir = tanggal_lahir
        self.__jenis_kelamin = jenis_kelamin
        self.__riwayat_penyakit = []
        self.__aktif = True
    
    def tambah_riwayat_penyakit(self, penyakit):
        self.__riwayat_penyakit.append(penyakit)
    
    def get_riwayat_penyakit(self):
        return self.__riwayat_penyakit.copy()
    
    def nonaktifkan(self): self.__aktif = False
    def is_aktif(self): return self.__aktif
    
    def info(self):
        status = "Aktif" if self.__aktif else "Tidak Aktif"
        return f"Pasien ID: {self._id} | Nama: {self._nama} | JK: {self.__jenis_kelamin} | Status: {status}"
    
    def detail_lengkap(self):
        status = "Aktif" if self.__aktif else "Tidak Aktif"
        riwayat = ", ".join(self.__riwayat_penyakit) if self.__riwayat_penyakit else "Tidak ada"
        return (f"=== DATA PASIEN ===\n"
                f"ID Pasien   : {self._id}\nNama: {self._nama}\nAlamat: {self._alamat}\n"
                f"No. Telepon : {self._no_telp}\nTgl Lahir: {self.__tanggal_lahir}\n"
                f"Jenis Kelamin: {self.__jenis_kelamin}\nRiwayat: {riwayat}\nStatus: {status}\n")

# ======================== KELAS DOKTER ========================
class Dokter(Person):
    _counter_id = 1
    SPESIALISASI = ["Umum", "Anak", "Jantung", "Saraf", "Bedah", "Mata", "THT", "Kandungan", "Gigi"]
    
    def __init__(self, nama, alamat, no_telp, spesialisasi, jadwal_praktek):
        id_dokter = f"D{self._counter_id:04d}"
        super().__init__(id_dokter, nama, alamat, no_telp)
        Dokter._counter_id += 1
        self.__spesialisasi = spesialisasi if spesialisasi in self.SPESIALISASI else "Umum"
        self.__jadwal_praktek = jadwal_praktek
        self.__daftar_pasien = []
    
    def get_spesialisasi(self): return self.__spesialisasi
    def set_jadwal_praktek(self, jadwal_baru): self.__jadwal_praktek = jadwal_baru
    def tambah_pasien_ditangani(self, pasien): self.__daftar_pasien.append(pasien)
    
    def info(self):
        return f"Dokter ID: {self._id} | Dr. {self._nama} | Spesialis: {self.__spesialisasi} | Jadwal: {self.__jadwal_praktek}"
    
    def detail_lengkap(self):
        nama_pasien = [p.get_nama() for p in self.__daftar_pasien]
        daftar = ", ".join(nama_pasien) if nama_pasien else "Belum ada"
        return (f"=== DATA DOKTER ===\nID: {self._id}\nNama: Dr. {self._nama}\nAlamat: {self._alamat}\n"
                f"No. Telp: {self._no_telp}\nSpesialisasi: {self.__spesialisasi}\n"
                f"Jadwal: {self.__jadwal_praktek}\nPasien ditangani: {daftar}\n")

# ======================== KELAS JANJI TEMU ========================
class JanjiTemu:
    _counter_id = 1
    
    def __init__(self, pasien, dokter, tanggal, keluhan):
        self.__id_janji = f"J{self._counter_id:04d}"
        JanjiTemu._counter_id += 1
        self.__pasien = pasien
        self.__dokter = dokter
        self.__tanggal = tanggal
        self.__keluhan = keluhan
        self.__status = "Dijadwalkan"
        self.__diagnosis = None
        self.__tindakan = None
    
    def selesai(self, diagnosis, tindakan):
        self.__status = "Selesai"
        self.__diagnosis = diagnosis
        self.__tindakan = tindakan
        self.__pasien.tambah_riwayat_penyakit(diagnosis)
        self.__dokter.tambah_pasien_ditangani(self.__pasien)
    
    def batalkan(self): self.__status = "Dibatalkan"
    def get_id_janji(self): return self.__id_janji
    def get_pasien(self): return self.__pasien
    def get_dokter(self): return self.__dokter
    def get_diagnosis(self): return self.__diagnosis
    def get_tindakan(self): return self.__tindakan
    
    def info_singkat(self):
        return f"Janji ID: {self.__id_janji} | Pasien: {self.__pasien.get_nama()} | Dokter: Dr.{self.__dokter.get_nama()} | Tgl: {self.__tanggal} | Status: {self.__status}"
    
    def detail(self):
        info = f"=== JANJI TEMU ===\nID: {self.__id_janji}\nPasien: {self.__pasien.get_nama()} ({self.__pasien.get_id()})\n"
        info += f"Dokter: Dr.{self.__dokter.get_nama()} ({self.__dokter.get_id()})\nTanggal: {self.__tanggal}\nKeluhan: {self.__keluhan}\nStatus: {self.__status}\n"
        if self.__diagnosis:
            info += f"Diagnosis: {self.__diagnosis}\nTindakan: {self.__tindakan}\n"
        return info

# ======================== KELAS REKAM MEDIS ========================
class RekamMedis:
    _counter_id = 1
    
    def __init__(self, pasien, janji_temu):
        self.__id_rekam = f"RM{self._counter_id:04d}"
        RekamMedis._counter_id += 1
        self.__pasien = pasien
        self.__janji_temu = janji_temu
        self.__tanggal_buat = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.__catatan_tambahan = ""
    
    def tambah_catatan(self, catatan): self.__catatan_tambahan += f"\n{catatan}"
    def info(self): return f"Rekam Medis ID: {self.__id_rekam} | Pasien: {self.__pasien.get_nama()} | Tanggal: {self.__tanggal_buat}"
    def detail(self):
        j = self.__janji_temu
        return (f"=== REKAM MEDIS ===\nID: {self.__id_rekam}\nPasien: {self.__pasien.get_nama()}\n"
                f"Dokter: Dr.{j.get_dokter().get_nama()}\nTanggal Periksa: {j._JanjiTemu__tanggal}\n"
                f"Keluhan: {j._JanjiTemu__keluhan}\nDiagnosis: {j.get_diagnosis()}\nTindakan: {j.get_tindakan()}\n"
                f"Catatan: {self.__catatan_tambahan if self.__catatan_tambahan else '-'}\n")

# ======================== KELAS TAGIHAN / INVOICE ========================
class Tagihan:
    _counter_id = 1
    
    def __init__(self, pasien, deskripsi, jumlah):
        self.__id_tagihan = f"INV{self._counter_id:04d}"
        Tagihan._counter_id += 1
        self.__pasien = pasien
        self.__deskripsi = deskripsi
        self.__jumlah = jumlah
        self.__status = "Belum Dibayar"
        self.__tgl_bayar = None
        self.__tgl_tagihan = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    def bayar(self):
        self.__status = "Lunas"
        self.__tgl_bayar = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    def get_id_tagihan(self): return self.__id_tagihan
    def get_status(self): return self.__status
    def get_jumlah(self): return self.__jumlah
    
    def info(self):
        return f"Invoice: {self.__id_tagihan} | Pasien: {self.__pasien.get_nama()} | Jumlah: Rp{self.__jumlah:,} | Status: {self.__status}"
    
    def cetak_invoice(self):
        garis = "="*50
        return (f"\n{garis}\n          INVOICE RUMAH SAKIT\n{garis}\n"
                f"No. Invoice : {self.__id_tagihan}\nTanggal     : {self.__tgl_tagihan}\n"
                f"Pasien      : {self.__pasien.get_nama()} ({self.__pasien.get_id()})\n"
                f"Deskripsi   : {self.__deskripsi}\n"
                f"Jumlah      : Rp{self.__jumlah:,}\nStatus      : {self.__status}\n"
                f"{'Lunas pada: '+self.__tgl_bayar if self.__tgl_bayar else ''}\n{garis}\n")

# ======================== KELAS SISTEM RUMAH SAKIT ========================
class SistemRumahSakit:
    def __init__(self, nama_rs):
        self.__nama_rs = nama_rs
        self.__daftar_pasien = []
        self.__daftar_dokter = []
        self.__daftar_janji = []
        self.__daftar_rekam_medis = []
        self.__daftar_tagihan = []
    
    # ---------- Pasien ----------
    def tambah_pasien(self, pasien):
        self.__daftar_pasien.append(pasien)
        print(f"✅ Pasien {pasien.get_nama()} ditambahkan. ID: {pasien.get_id()}")
    
    def cari_pasien_by_id(self, id_pasien):
        for p in self.__daftar_pasien:
            if p.get_id() == id_pasien:
                return p
        return None
    
    def tampilkan_semua_pasien(self):
        if not self.__daftar_pasien:
            print("Belum ada data pasien.")
        else:
            print(f"\n=== DAFTAR PASIEN {self.__nama_rs} ===")
            for p in self.__daftar_pasien:
                print(p.info())
    
    # ---------- Dokter ----------
    def tambah_dokter(self, dokter):
        self.__daftar_dokter.append(dokter)
        print(f"✅ Dokter {dokter.get_nama()} ditambahkan. ID: {dokter.get_id()}")
    
    def cari_dokter_by_id(self, id_dokter):
        for d in self.__daftar_dokter:
            if d.get_id() == id_dokter:
                return d
        return None
    
    def tampilkan_semua_dokter(self):
        if not self.__daftar_dokter:
            print("Belum ada data dokter.")
        else:
            print(f"\n=== DAFTAR DOKTER {self.__nama_rs} ===")
            for d in self.__daftar_dokter:
                print(d.info())
    
    # ---------- Janji Temu ----------
    def buat_janji_temu(self, id_pasien, id_dokter, tanggal, keluhan):
        pasien = self.cari_pasien_by_id(id_pasien)
        dokter = self.cari_dokter_by_id(id_dokter)
        if not pasien:
            print(f"❌ Pasien ID {id_pasien} tidak ditemukan!")
            return None
        if not dokter:
            print(f"❌ Dokter ID {id_dokter} tidak ditemukan!")
            return None
        if not pasien.is_aktif():
            print(f"❌ Pasien {pasien.get_nama()} tidak aktif!")
            return None
        janji = JanjiTemu(pasien, dokter, tanggal, keluhan)
        self.__daftar_janji.append(janji)
        print(f"✅ Janji temu dibuat. ID: {janji.get_id_janji()}")
        return janji
    
    def selesaikan_janji_temu(self, id_janji, diagnosis, tindakan, biaya_konsultasi=150000):
        for janji in self.__daftar_janji:
            if janji.get_id_janji() == id_janji:
                if janji._JanjiTemu__status != "Dijadwalkan":
                    print(f"❌ Janji {id_janji} sudah {janji._JanjiTemu__status}.")
                    return
                janji.selesai(diagnosis, tindakan)
                # Buat rekam medis
                rm = RekamMedis(janji.get_pasien(), janji)
                self.__daftar_rekam_medis.append(rm)
                print(f"✅ Janji {id_janji} selesai. Rekam medis dibuat.")
                # Buat tagihan
                deskripsi = f"Konsultasi Dr.{janji.get_dokter().get_nama()} - {diagnosis[:30]}"
                tagihan = Tagihan(janji.get_pasien(), deskripsi, biaya_konsultasi)
                self.__daftar_tagihan.append(tagihan)
                print(f"💰 Invoice dibuat: {tagihan.get_id_tagihan()} - Rp{biaya_konsultasi:,}")
                return
        print(f"❌ Janji {id_janji} tidak ditemukan.")
    
    def tampilkan_semua_janji(self):
        if not self.__daftar_janji:
            print("Belum ada janji temu.")
        else:
            print("\n=== DAFTAR JANJI TEMU ===")
            for j in self.__daftar_janji:
                print(j.info_singkat())
    
    # ---------- Tagihan / Invoice ----------
    def buat_invoice_langsung(self, id_pasien, deskripsi, jumlah):
        pasien = self.cari_pasien_by_id(id_pasien)
        if not pasien:
            print(f"❌ Pasien ID {id_pasien} tidak ditemukan.")
            return None
        tagihan = Tagihan(pasien, deskripsi, jumlah)
        self.__daftar_tagihan.append(tagihan)
        print(f"✅ Invoice {tagihan.get_id_tagihan()} dibuat untuk {pasien.get_nama()} - Rp{jumlah:,}")
        return tagihan
    
    def bayar_tagihan(self, id_tagihan):
        for tagihan in self.__daftar_tagihan:
            if tagihan.get_id_tagihan() == id_tagihan:
                if tagihan.get_status() == "Lunas":
                    print(f"⚠️ Invoice {id_tagihan} sudah lunas.")
                else:
                    tagihan.bayar()
                    print(f"✅ Invoice {id_tagihan} telah dibayar lunas.")
                    print(tagihan.cetak_invoice())
                return
        print(f"❌ Invoice {id_tagihan} tidak ditemukan.")
    
    def tampilkan_semua_tagihan(self):
        if not self.__daftar_tagihan:
            print("Belum ada invoice.")
        else:
            print("\n=== DAFTAR INVOICE ===")
            for t in self.__daftar_tagihan:
                print(t.info())
    
    def cetak_invoice_by_id(self, id_tagihan):
        for tagihan in self.__daftar_tagihan:
            if tagihan.get_id_tagihan() == id_tagihan:
                print(tagihan.cetak_invoice())
                return
        print(f"❌ Invoice {id_tagihan} tidak ditemukan.")
    
    # ---------- Laporan ----------
    def laporan_pasien_aktif(self):
        aktif = [p for p in self.__daftar_pasien if p.is_aktif()]
        print(f"\n📊 LAPORAN PASIEN AKTIF: {len(aktif)} orang")
        for p in aktif:
            print(f"   - {p.get_nama()} ({p.get_id()})")
    
    def laporan_pendapatan(self):
        total = sum(t._Tagihan__jumlah for t in self.__daftar_tagihan if t.get_status() == "Lunas")
        print(f"\n💰 TOTAL PENDAPATAN (Lunas): Rp{total:,}")
    
    def lihat_detail_pasien(self, id_pasien):
        p = self.cari_pasien_by_id(id_pasien)
        if p:
            print(p.detail_lengkap())
        else:
            print("Pasien tidak ditemukan.")
    
    def lihat_detail_dokter(self, id_dokter):
        d = self.cari_dokter_by_id(id_dokter)
        if d:
            print(d.detail_lengkap())
        else:
            print("Dokter tidak ditemukan.")
    
    def lihat_rekam_medis_pasien(self, id_pasien):
        pasien = self.cari_pasien_by_id(id_pasien)
        if not pasien:
            print("Pasien tidak ditemukan.")
            return
        rm_list = [rm for rm in self.__daftar_rekam_medis if rm._RekamMedis__pasien.get_id() == id_pasien]
        if not rm_list:
            print(f"Tidak ada rekam medis untuk {pasien.get_nama()}.")
        else:
            print(f"\n=== REKAM MEDIS {pasien.get_nama()} ===")
            for rm in rm_list:
                print(rm.detail())

# ======================== MENU INTERAKTIF ========================
def clear_screen():
    os.system('cls' if os.name == 'nt' else 'clear')

def menu_utama():
    print("\n" + "="*50)
    print(" SISTEM INFORMASI MANAJEMEN RUMAH SAKIT")
    print("="*50)
    print("1. Data Pasien")
    print("2. Data Dokter")
    print("3. Janji Temu & Pemeriksaan")
    print("4. Invoice & Pembayaran")
    print("5. Laporan & Detail")
    print("6. Keluar")
    print("="*50)

def sub_menu_pasien(rs):
    while True:
        print("\n--- MANAJEMEN PASIEN ---")
        print("1. Tambah Pasien Baru")
        print("2. Lihat Semua Pasien")
        print("3. Cari & Detail Pasien")
        print("4. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            print("\n--- Tambah Pasien Baru ---")
            nama = input("Nama: ")
            alamat = input("Alamat: ")
            no_telp = input("No. Telepon: ")
            tgl_lahir = input("Tanggal Lahir (YYYY-MM-DD): ")
            jk = input("Jenis Kelamin (Laki-laki/Perempuan): ")
            pasien = Pasien(nama, alamat, no_telp, tgl_lahir, jk)
            rs.tambah_pasien(pasien)
        elif pilih == "2":
            rs.tampilkan_semua_pasien()
        elif pilih == "3":
            pid = input("Masukkan ID Pasien (contoh: P0001): ")
            rs.lihat_detail_pasien(pid)
        elif pilih == "4":
            break
        else:
            print("Pilihan salah.")

def sub_menu_dokter(rs):
    while True:
        print("\n--- MANAJEMEN DOKTER ---")
        print("1. Tambah Dokter Baru")
        print("2. Lihat Semua Dokter")
        print("3. Cari & Detail Dokter")
        print("4. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            print("\n--- Tambah Dokter Baru ---")
            nama = input("Nama: ")
            alamat = input("Alamat: ")
            no_telp = input("No. Telepon: ")
            print("Spesialisasi tersedia:", ", ".join(Dokter.SPESIALISASI))
            spesialis = input("Spesialisasi: ")
            jadwal = input("Jadwal Praktek (contoh: Senin 08:00-12:00): ")
            dokter = Dokter(nama, alamat, no_telp, spesialis, jadwal)
            rs.tambah_dokter(dokter)
        elif pilih == "2":
            rs.tampilkan_semua_dokter()
        elif pilih == "3":
            did = input("Masukkan ID Dokter (contoh: D0001): ")
            rs.lihat_detail_dokter(did)
        elif pilih == "4":
            break
        else:
            print("Pilihan salah.")

def sub_menu_janji(rs):
    while True:
        print("\n--- JANJI TEMU & PEMERIKSAAN ---")
        print("1. Buat Janji Temu Baru")
        print("2. Selesaikan Pemeriksaan (buat rekam medis & invoice)")
        print("3. Lihat Semua Janji Temu")
        print("4. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            print("\n--- Buat Janji Temu ---")
            rs.tampilkan_semua_pasien()
            id_pasien = input("ID Pasien: ")
            rs.tampilkan_semua_dokter()
            id_dokter = input("ID Dokter: ")
            tanggal = input("Tanggal & Waktu (contoh: 2025-03-01 10:00): ")
            keluhan = input("Keluhan: ")
            rs.buat_janji_temu(id_pasien, id_dokter, tanggal, keluhan)
        elif pilih == "2":
            print("\n--- Selesaikan Pemeriksaan ---")
            rs.tampilkan_semua_janji()
            id_janji = input("ID Janji Temu yang akan diselesaikan: ")
            diagnosis = input("Diagnosis: ")
            tindakan = input("Tindakan medis: ")
            biaya = input("Biaya konsultasi (default 150000): ")
            biaya = int(biaya) if biaya.isdigit() else 150000
            rs.selesaikan_janji_temu(id_janji, diagnosis, tindakan, biaya)
        elif pilih == "3":
            rs.tampilkan_semua_janji()
        elif pilih == "4":
            break
        else:
            print("Pilihan salah.")

def sub_menu_invoice(rs):
    while True:
        print("\n--- INVOICE & PEMBAYARAN ---")
        print("1. Buat Invoice Langsung (tanpa janji temu)")
        print("2. Bayar Invoice")
        print("3. Lihat Semua Invoice")
        print("4. Cetak Invoice")
        print("5. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            print("\n--- Buat Invoice Langsung ---")
            rs.tampilkan_semua_pasien()
            id_pasien = input("ID Pasien: ")
            deskripsi = input("Deskripsi tagihan: ")
            jumlah = input("Jumlah (Rp): ")
            try:
                jumlah = int(jumlah)
                rs.buat_invoice_langsung(id_pasien, deskripsi, jumlah)
            except:
                print("Jumlah harus angka.")
        elif pilih == "2":
            print("\n--- Bayar Invoice ---")
            rs.tampilkan_semua_tagihan()
            id_inv = input("ID Invoice yang akan dibayar: ")
            rs.bayar_tagihan(id_inv)
        elif pilih == "3":
            rs.tampilkan_semua_tagihan()
        elif pilih == "4":
            id_inv = input("ID Invoice yang akan dicetak: ")
            rs.cetak_invoice_by_id(id_inv)
        elif pilih == "5":
            break
        else:
            print("Pilihan salah.")

def sub_menu_laporan(rs):
    while True:
        print("\n--- LAPORAN & DETAIL ---")
        print("1. Laporan Pasien Aktif")
        print("2. Total Pendapatan")
        print("3. Detail Pasien (Riwayat + Rekam Medis)")
        print("4. Detail Dokter + Pasien Ditangani")
        print("5. Rekam Medis Berdasarkan Pasien")
        print("6. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            rs.laporan_pasien_aktif()
        elif pilih == "2":
            rs.laporan_pendapatan()
        elif pilih == "3":
            pid = input("ID Pasien: ")
            rs.lihat_detail_pasien(pid)
        elif pilih == "4":
            did = input("ID Dokter: ")
            rs.lihat_detail_dokter(did)
        elif pilih == "5":
            pid = input("ID Pasien: ")
            rs.lihat_rekam_medis_pasien(pid)
        elif pilih == "6":
            break
        else:
            print("Pilihan salah.")

def main():
    rs = SistemRumahSakit("Rumah Sakit Sehat Sentosa")
    
    # Data sample awal
    print("="*50)
    print("MEMUAT DATA SAMPLE AWAL...")
    sample_dokter = [
        Dokter("Budi Santoso", "Jl. Merpati 10", "08123456789", "Umum", "Senin 08:00-12:00"),
        Dokter("Siti Aminah", "Jl. Kenari 5", "08129876543", "Anak", "Selasa 09:00-13:00"),
        Dokter("Agus Wijaya", "Jl. Mawar 8", "08135557777", "Jantung", "Rabu 10:00-14:00")
    ]
    sample_pasien = [
        Pasien("Andi Prasetyo", "Jl. Melati 12", "08132223344", "1990-05-10", "Laki-laki"),
        Pasien("Sari Dewi", "Jl. Anggrek 7", "08134445566", "1985-08-22", "Perempuan"),
        Pasien("Bambang Susilo", "Jl. Cempaka 3", "08137778899", "1975-12-01", "Laki-laki")
    ]
    for d in sample_dokter:
        rs.tambah_dokter(d)
    for p in sample_pasien:
        rs.tambah_pasien(p)
    
    # Buat 2 janji sample dan selesaikan sebagian
    j1 = rs.buat_janji_temu("P0001", "D0001", "2025-02-20 09:00", "Demam batuk")
    if j1:
        rs.selesaikan_janji_temu(j1.get_id_janji(), "ISPA", "Istirahat, obat", 150000)
    j2 = rs.buat_janji_temu("P0002", "D0002", "2025-02-21 10:30", "Anak demam")
    if j2:
        rs.selesaikan_janji_temu(j2.get_id_janji(), "Demam tifoid", "Antibiotik", 200000)
    
    print("\n✅ Data sample siap. Memulai menu interaktif...")
    input("Tekan Enter untuk melanjutkan...")
    
    while True:
        clear_screen()
        menu_utama()
        pilihan = input("Pilih menu (1-6): ")
        if pilihan == "1":
            sub_menu_pasien(rs)
        elif pilihan == "2":
            sub_menu_dokter(rs)
        elif pilihan == "3":
            sub_menu_janji(rs)
        elif pilihan == "4":
            sub_menu_invoice(rs)
        elif pilihan == "5":
            sub_menu_laporan(rs)
        elif pilihan == "6":
            print("\nTerima kasih telah menggunakan SIMRS. Sampai jumpa!")
            break
        else:
            print("Pilihan tidak valid.")
        input("\nTekan Enter untuk kembali ke menu utama...")

if __name__ == "__main__":
    main()
