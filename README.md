# SIMRS INTERAKTIF - VERSI DENGAN NIK PASIEN
# Fitur: input pasien wajib NIK unik, pencarian berdasarkan NIK/ID, deteksi otomatis saat transaksi

import json
import os
from datetime import datetime
from abc import ABC, abstractmethod
import re

# ======================== KONSTANTA & FUNGSI BANTU ========================
DATA_FILE = "simrs_data.json"
SPECIALIZATIONS = ["Umum", "Anak", "Jantung", "Saraf", "Bedah", "Mata", "THT", "Kandungan", "Gigi"]
PAYMENT_METHODS = ["Tunai", "Kartu Debit", "Kartu Kredit", "Transfer Bank", "E-Wallet"]

def validate_date(date_str):
    try:
        datetime.strptime(date_str, "%Y-%m-%d")
        return True
    except ValueError:
        return False

def validate_phone(phone):
    clean = re.sub(r'[\s\-+]', '', phone)
    return clean.isdigit() and len(clean) >= 10

def validate_nik(nik):
    """NIK harus 16 digit angka"""
    return nik.isdigit() and len(nik) == 16

def validate_amount(amount_str):
    try:
        amount = int(amount_str)
        return amount > 0
    except ValueError:
        return False

def input_positive_int(prompt, default=None):
    while True:
        val = input(prompt).strip()
        if not val and default is not None:
            return default
        if val.isdigit() and int(val) > 0:
            return int(val)
        print("❌ Harus berupa angka positif.")

def input_date(prompt):
    while True:
        date_str = input(prompt).strip()
        if validate_date(date_str):
            return date_str
        print("❌ Format tanggal salah. Gunakan YYYY-MM-DD")

def input_phone(prompt):
    while True:
        phone = input(prompt).strip()
        if validate_phone(phone):
            return phone
        print("❌ Nomor telepon minimal 10 digit (hanya angka, spasi, -, +)")

def input_nik(prompt, existing_niks=None):
    """Meminta input NIK, validasi 16 digit dan unik"""
    while True:
        nik = input(prompt).strip()
        if not validate_nik(nik):
            print("❌ NIK harus 16 digit angka.")
            continue
        if existing_niks and nik in existing_niks:
            print("❌ NIK sudah terdaftar. Gunakan NIK lain.")
            continue
        return nik

def clear_screen():
    os.system('cls' if os.name == 'nt' else 'clear')

# ======================== KELAS ABSTRAK PERSON ========================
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

    def set_nama(self, nama_baru): self._nama = nama_baru
    def set_alamat(self, alamat_baru): self._alamat = alamat_baru
    def set_no_telp(self, no_telp_baru): self._no_telp = no_telp_baru

    @abstractmethod
    def to_dict(self): pass

    @classmethod
    @abstractmethod
    def from_dict(cls, data): pass

# ======================== KELAS PASIEN (dengan NIK) ========================
class Pasien(Person):
    _counter = 1

    def __init__(self, id, nama, alamat, no_telp, nik, tanggal_lahir, jenis_kelamin, aktif=True, riwayat_penyakit=None):
        super().__init__(id, nama, alamat, no_telp)
        if not validate_nik(nik):
            raise ValueError("NIK tidak valid")
        self._nik = nik
        self._tanggal_lahir = tanggal_lahir
        self._jenis_kelamin = jenis_kelamin
        self._aktif = aktif
        self._riwayat_penyakit = riwayat_penyakit if riwayat_penyakit else []
        if int(id[1:]) >= Pasien._counter:
            Pasien._counter = int(id[1:]) + 1

    def get_nik(self): return self._nik
    def set_nik(self, nik_baru):
        if validate_nik(nik_baru):
            self._nik = nik_baru

    def tambah_riwayat_penyakit(self, penyakit):
        self._riwayat_penyakit.append(penyakit)

    def get_riwayat_penyakit(self): return self._riwayat_penyakit.copy()
    def nonaktifkan(self): self._aktif = False
    def aktifkan(self): self._aktif = True
    def is_aktif(self): return self._aktif

    def info(self):
        status = "Aktif" if self._aktif else "Tidak Aktif"
        return f"ID: {self._id} | NIK: {self._nik} | {self._nama} | {self._jenis_kelamin} | {status}"

    def detail_lengkap(self):
        status = "Aktif" if self._aktif else "Tidak Aktif"
        riwayat = ", ".join(self._riwayat_penyakit) if self._riwayat_penyakit else "Tidak ada"
        return (f"=== DATA PASIEN ===\nID: {self._id}\nNIK: {self._nik}\nNama: {self._nama}\nAlamat: {self._alamat}\n"
                f"No. Telp: {self._no_telp}\nTgl Lahir: {self._tanggal_lahir}\nJenis Kelamin: {self._jenis_kelamin}\n"
                f"Riwayat Penyakit: {riwayat}\nStatus: {status}")

    def to_dict(self):
        return {
            "id": self._id, "nik": self._nik, "nama": self._nama, "alamat": self._alamat, "no_telp": self._no_telp,
            "tanggal_lahir": self._tanggal_lahir, "jenis_kelamin": self._jenis_kelamin,
            "aktif": self._aktif, "riwayat_penyakit": self._riwayat_penyakit
        }

    @classmethod
    def from_dict(cls, data):
        return cls(data["id"], data["nama"], data["alamat"], data["no_telp"], data["nik"],
                   data["tanggal_lahir"], data["jenis_kelamin"], data["aktif"], data["riwayat_penyakit"])

    @classmethod
    def buat_baru(cls, nama, alamat, no_telp, nik, tgl_lahir, jk):
        id_pasien = f"P{cls._counter:04d}"
        cls._counter += 1
        return cls(id_pasien, nama, alamat, no_telp, nik, tgl_lahir, jk, True, [])

# ======================== KELAS DOKTER (tidak berubah) ========================
class Dokter(Person):
    _counter = 1

    def __init__(self, id, nama, alamat, no_telp, spesialisasi, jadwal_praktek, daftar_pasien_ids=None):
        super().__init__(id, nama, alamat, no_telp)
        self._spesialisasi = spesialisasi if spesialisasi in SPECIALIZATIONS else "Umum"
        self._jadwal_praktek = jadwal_praktek
        self._daftar_pasien_ids = daftar_pasien_ids if daftar_pasien_ids else []
        if int(id[1:]) >= Dokter._counter:
            Dokter._counter = int(id[1:]) + 1

    def get_spesialisasi(self): return self._spesialisasi
    def set_spesialisasi(self, spesialisasi): 
        if spesialisasi in SPECIALIZATIONS:
            self._spesialisasi = spesialisasi
    def set_jadwal_praktek(self, jadwal): self._jadwal_praktek = jadwal
    def tambah_pasien_ditangani(self, pasien_id): 
        if pasien_id not in self._daftar_pasien_ids:
            self._daftar_pasien_ids.append(pasien_id)
    def get_daftar_pasien_ids(self): return self._daftar_pasien_ids.copy()

    def info(self):
        return f"ID: {self._id} | Dr. {self._nama} | {self._spesialisasi} | Jadwal: {self._jadwal_praktek}"

    def detail_lengkap(self, sistem):
        nama_pasien = []
        for pid in self._daftar_pasien_ids:
            p = sistem.cari_pasien_by_id(pid)
            if p:
                nama_pasien.append(p.get_nama())
        daftar = ", ".join(nama_pasien) if nama_pasien else "Belum ada"
        return (f"=== DATA DOKTER ===\nID: {self._id}\nNama: Dr. {self._nama}\nAlamat: {self._alamat}\n"
                f"No. Telp: {self._no_telp}\nSpesialisasi: {self._spesialisasi}\n"
                f"Jadwal: {self._jadwal_praktek}\nPasien ditangani: {daftar}")

    def to_dict(self):
        return {
            "id": self._id, "nama": self._nama, "alamat": self._alamat, "no_telp": self._no_telp,
            "spesialisasi": self._spesialisasi, "jadwal_praktek": self._jadwal_praktek,
            "daftar_pasien_ids": self._daftar_pasien_ids
        }

    @classmethod
    def from_dict(cls, data):
        return cls(data["id"], data["nama"], data["alamat"], data["no_telp"], data["spesialisasi"],
                   data["jadwal_praktek"], data["daftar_pasien_ids"])

    @classmethod
    def buat_baru(cls, nama, alamat, no_telp, spesialisasi, jadwal):
        id_dokter = f"D{cls._counter:04d}"
        cls._counter += 1
        return cls(id_dokter, nama, alamat, no_telp, spesialisasi, jadwal, [])

# ======================== KELAS RESEP OBAT ========================
class ResepObat:
    def __init__(self, nama_obat, dosis, aturan_pakai, jumlah):
        self.nama_obat = nama_obat
        self.dosis = dosis
        self.aturan_pakai = aturan_pakai
        self.jumlah = jumlah

    def to_dict(self):
        return {"nama_obat": self.nama_obat, "dosis": self.dosis, "aturan_pakai": self.aturan_pakai, "jumlah": self.jumlah}

    @classmethod
    def from_dict(cls, data):
        return cls(data["nama_obat"], data["dosis"], data["aturan_pakai"], data["jumlah"])

# ======================== KELAS JANJI TEMU ========================
class JanjiTemu:
    _counter = 1

    def __init__(self, id_janji, pasien_id, dokter_id, tanggal, keluhan, status="Dijadwalkan",
                 diagnosis=None, tindakan=None, resep=None, catatan_tambahan="", suhu=None, tekanan_darah=None, alergi=None, tgl_kontrol=None):
        self._id_janji = id_janji
        self._pasien_id = pasien_id
        self._dokter_id = dokter_id
        self._tanggal = tanggal
        self._keluhan = keluhan
        self._status = status
        self._diagnosis = diagnosis
        self._tindakan = tindakan
        self._resep = resep if resep else []
        self._catatan_tambahan = catatan_tambahan
        self._suhu = suhu
        self._tekanan_darah = tekanan_darah
        self._alergi = alergi
        self._tgl_kontrol = tgl_kontrol

    def get_id(self): return self._id_janji
    def get_pasien_id(self): return self._pasien_id
    def get_dokter_id(self): return self._dokter_id
    def get_tanggal(self): return self._tanggal
    def get_keluhan(self): return self._keluhan
    def get_status(self): return self._status
    def get_diagnosis(self): return self._diagnosis
    def get_tindakan(self): return self._tindakan
    def get_resep(self): return self._resep.copy()
    def get_catatan(self): return self._catatan_tambahan
    def get_suhu(self): return self._suhu
    def get_tekanan_darah(self): return self._tekanan_darah
    def get_alergi(self): return self._alergi
    def get_tgl_kontrol(self): return self._tgl_kontrol

    def set_status(self, status): self._status = status
    def set_diagnosis(self, diag): self._diagnosis = diag
    def set_tindakan(self, tindakan): self._tindakan = tindakan
    def tambah_resep(self, resep_obat): self._resep.append(resep_obat)
    def set_catatan(self, catatan): self._catatan_tambahan = catatan
    def set_suhu(self, suhu): self._suhu = suhu
    def set_tekanan_darah(self, td): self._tekanan_darah = td
    def set_alergi(self, alergi): self._alergi = alergi
    def set_tgl_kontrol(self, tgl): self._tgl_kontrol = tgl

    def selesai(self, diagnosis, tindakan, suhu=None, tekanan_darah=None, alergi=None, tgl_kontrol=None):
        self._status = "Selesai"
        self._diagnosis = diagnosis
        self._tindakan = tindakan
        self._suhu = suhu
        self._tekanan_darah = tekanan_darah
        self._alergi = alergi
        self._tgl_kontrol = tgl_kontrol

    def batalkan(self): self._status = "Dibatalkan"

    def info_singkat(self):
        return f"Janji ID: {self._id_janji} | Pasien: {self._pasien_id} | Dokter: {self._dokter_id} | Tgl: {self._tanggal} | Status: {self._status}"

    def detail(self, sistem):
        p = sistem.cari_pasien_by_id(self._pasien_id)
        d = sistem.cari_dokter_by_id(self._dokter_id)
        info = (f"=== JANJI TEMU ===\nID: {self._id_janji}\nPasien: {p.get_nama() if p else self._pasien_id} ({self._pasien_id})\n"
                f"Dokter: Dr.{d.get_nama() if d else self._dokter_id} ({self._dokter_id})\nTanggal: {self._tanggal}\n"
                f"Keluhan: {self._keluhan}\nStatus: {self._status}\n")
        if self._diagnosis:
            info += f"Diagnosis: {self._diagnosis}\nTindakan: {self._tindakan}\n"
            if self._suhu: info += f"Suhu: {self._suhu} °C\n"
            if self._tekanan_darah: info += f"Tekanan Darah: {self._tekanan_darah}\n"
            if self._alergi: info += f"Alergi: {self._alergi}\n"
            if self._resep:
                info += "Resep Obat:\n"
                for r in self._resep:
                    info += f"  - {r.nama_obat} ({r.dosis}) - {r.aturan_pakai}, jumlah: {r.jumlah}\n"
            if self._tgl_kontrol: info += f"Tanggal Kontrol: {self._tgl_kontrol}\n"
            if self._catatan_tambahan: info += f"Catatan: {self._catatan_tambahan}\n"
        return info

    def to_dict(self):
        return {
            "id_janji": self._id_janji, "pasien_id": self._pasien_id, "dokter_id": self._dokter_id,
            "tanggal": self._tanggal, "keluhan": self._keluhan, "status": self._status,
            "diagnosis": self._diagnosis, "tindakan": self._tindakan,
            "resep": [r.to_dict() for r in self._resep],
            "catatan_tambahan": self._catatan_tambahan, "suhu": self._suhu,
            "tekanan_darah": self._tekanan_darah, "alergi": self._alergi, "tgl_kontrol": self._tgl_kontrol
        }

    @classmethod
    def from_dict(cls, data):
        resep_objs = [ResepObat.from_dict(r) for r in data.get("resep", [])]
        return cls(data["id_janji"], data["pasien_id"], data["dokter_id"], data["tanggal"], data["keluhan"],
                   data["status"], data.get("diagnosis"), data.get("tindakan"), resep_objs,
                   data.get("catatan_tambahan", ""), data.get("suhu"), data.get("tekanan_darah"),
                   data.get("alergi"), data.get("tgl_kontrol"))

    @classmethod
    def buat_baru(cls, pasien_id, dokter_id, tanggal, keluhan):
        id_janji = f"J{cls._counter:04d}"
        cls._counter += 1
        return cls(id_janji, pasien_id, dokter_id, tanggal, keluhan)

# ======================== KELAS PEMBAYARAN & TAGIHAN ========================
class Pembayaran:
    def __init__(self, id_pembayaran, id_tagihan, jumlah_dibayar, metode, tanggal_bayar):
        self.id_pembayaran = id_pembayaran
        self.id_tagihan = id_tagihan
        self.jumlah_dibayar = jumlah_dibayar
        self.metode = metode
        self.tanggal_bayar = tanggal_bayar

    def to_dict(self):
        return {"id_pembayaran": self.id_pembayaran, "id_tagihan": self.id_tagihan,
                "jumlah_dibayar": self.jumlah_dibayar, "metode": self.metode, "tanggal_bayar": self.tanggal_bayar}

    @classmethod
    def from_dict(cls, data):
        return cls(data["id_pembayaran"], data["id_tagihan"], data["jumlah_dibayar"], data["metode"], data["tanggal_bayar"])

class Tagihan:
    _counter = 1

    def __init__(self, id_tagihan, pasien_id, deskripsi, jumlah_total, status="Belum Lunas",
                 diskon=0, pembayaran_list=None):
        self._id_tagihan = id_tagihan
        self._pasien_id = pasien_id
        self._deskripsi = deskripsi
        self._jumlah_total = jumlah_total
        self._diskon = diskon
        self._status = status
        self._pembayaran = pembayaran_list if pembayaran_list else []

    def get_id(self): return self._id_tagihan
    def get_pasien_id(self): return self._pasien_id
    def get_deskripsi(self): return self._deskripsi
    def get_jumlah_total(self): return self._jumlah_total
    def get_diskon(self): return self._diskon
    def get_status(self): return self._status
    def get_pembayaran(self): return self._pembayaran.copy()

    def hitung_tagihan_setelah_diskon(self):
        return self._jumlah_total - self._diskon

    def hitung_sisa_tagihan(self):
        total_dibayar = sum(p.jumlah_dibayar for p in self._pembayaran)
        return self.hitung_tagihan_setelah_diskon() - total_dibayar

    def bayar(self, jumlah, metode):
        if self._status == "Lunas":
            return False, "Tagihan sudah lunas."
        sisa = self.hitung_sisa_tagihan()
        if jumlah > sisa:
            return False, f"Jumlah pembayaran melebihi sisa tagihan (Rp{sisa:,})."
        import time
        id_pembayaran = f"PMT{int(time.time())}{len(self._pembayaran)}"
        pembayaran = Pembayaran(id_pembayaran, self._id_tagihan, jumlah, metode, datetime.now().strftime("%Y-%m-%d %H:%M:%S"))
        self._pembayaran.append(pembayaran)
        if self.hitung_sisa_tagihan() == 0:
            self._status = "Lunas"
        else:
            self._status = "Sebagian"
        return True, f"Pembayaran sebesar Rp{jumlah:,} dengan metode {metode} berhasil. Sisa: Rp{self.hitung_sisa_tagihan():,}"

    def set_diskon(self, diskon):
        if diskon < 0:
            diskon = 0
        if diskon > self._jumlah_total:
            diskon = self._jumlah_total
        self._diskon = diskon
        if self.hitung_sisa_tagihan() == 0:
            self._status = "Lunas"
        elif self.hitung_sisa_tagihan() < self._jumlah_total:
            if self._status == "Lunas":
                self._status = "Sebagian"

    def info(self):
        return (f"Invoice: {self._id_tagihan} | Pasien: {self._pasien_id} | Total: Rp{self._jumlah_total:,} | "
                f"Diskon: Rp{self._diskon:,} | Status: {self._status} | Sisa: Rp{self.hitung_sisa_tagihan():,}")

    def cetak_invoice(self, sistem):
        pasien = sistem.cari_pasien_by_id(self._pasien_id)
        garis = "="*50
        riwayat_bayar = ""
        if self._pembayaran:
            riwayat_bayar = "\nRiwayat Pembayaran:\n" + "\n".join(
                f"  - {p.tanggal_bayar} | {p.metode} | Rp{p.jumlah_dibayar:,}" for p in self._pembayaran
            )
        return (f"\n{garis}\n          INVOICE RUMAH SAKIT\n{garis}\n"
                f"No. Invoice : {self._id_tagihan}\nTanggal     : {self._pembayaran[0].tanggal_bayar if self._pembayaran else '-'}\n"
                f"Pasien      : {pasien.get_nama() if pasien else self._pasien_id} ({self._pasien_id})\n"
                f"Deskripsi   : {self._deskripsi}\n"
                f"Jumlah Total: Rp{self._jumlah_total:,}\nDiskon      : Rp{self._diskon:,}\n"
                f"Total Bayar : Rp{self.hitung_tagihan_setelah_diskon():,}\nSisa        : Rp{self.hitung_sisa_tagihan():,}\n"
                f"Status      : {self._status}\n{riwayat_bayar}\n{garis}\n")

    def to_dict(self):
        return {
            "id_tagihan": self._id_tagihan, "pasien_id": self._pasien_id, "deskripsi": self._deskripsi,
            "jumlah_total": self._jumlah_total, "diskon": self._diskon, "status": self._status,
            "pembayaran": [p.to_dict() for p in self._pembayaran]
        }

    @classmethod
    def from_dict(cls, data):
        pembayaran_list = [Pembayaran.from_dict(p) for p in data.get("pembayaran", [])]
        return cls(data["id_tagihan"], data["pasien_id"], data["deskripsi"], data["jumlah_total"],
                   data["status"], data.get("diskon", 0), pembayaran_list)

    @classmethod
    def buat_baru(cls, pasien_id, deskripsi, jumlah_total, diskon=0):
        id_tagihan = f"INV{cls._counter:04d}"
        cls._counter += 1
        return cls(id_tagihan, pasien_id, deskripsi, jumlah_total, "Belum Lunas", diskon, [])

# ======================== KELAS SISTEM RUMAH SAKIT (dengan NIK & deteksi otomatis) ========================
class SistemRumahSakit:
    def __init__(self, nama_rs):
        self._nama_rs = nama_rs
        self._daftar_pasien = []
        self._daftar_dokter = []
        self._daftar_janji = []
        self._daftar_tagihan = []
        self._users = {
            "admin": {"password": "admin123", "role": "admin"},
            "staff1": {"password": "staff123", "role": "staff"}
        }
        self._current_user = None

    # ------------------- AUTENTIKASI -------------------
    def login(self):
        clear_screen()
        print("="*40)
        print("  LOGIN SISTEM INFORMASI RUMAH SAKIT")
        print("="*40)
        username = input("Username: ").strip()
        password = input("Password: ").strip()
        if username in self._users and self._users[username]["password"] == password:
            self._current_user = username
            print(f"\n✅ Login berhasil. Selamat datang, {username} ({self._users[username]['role']})")
            input("Tekan Enter untuk melanjutkan...")
            return True
        else:
            print("\n❌ Username atau password salah.")
            input("Tekan Enter untuk kembali...")
            return False

    def is_admin(self):
        return self._current_user and self._users[self._current_user]["role"] == "admin"

    def is_staff(self):
        return self._current_user and self._users[self._current_user]["role"] in ["admin", "staff"]

    # ------------------- PENYIMPANAN & LOAD JSON -------------------
    def save_data(self):
        data = {
            "pasien": [p.to_dict() for p in self._daftar_pasien],
            "dokter": [d.to_dict() for d in self._daftar_dokter],
            "janji": [j.to_dict() for j in self._daftar_janji],
            "tagihan": [t.to_dict() for t in self._daftar_tagihan],
            "counters": {
                "Pasien": Pasien._counter,
                "Dokter": Dokter._counter,
                "JanjiTemu": JanjiTemu._counter,
                "Tagihan": Tagihan._counter
            }
        }
        try:
            with open(DATA_FILE, "w", encoding="utf-8") as f:
                json.dump(data, f, indent=2, ensure_ascii=False)
            return True
        except Exception as e:
            print(f"⚠️ Gagal menyimpan data: {e}")
            return False

    def load_data(self):
        if not os.path.exists(DATA_FILE):
            return False
        try:
            with open(DATA_FILE, "r", encoding="utf-8") as f:
                data = json.load(f)
            self._daftar_pasien = [Pasien.from_dict(p) for p in data.get("pasien", [])]
            self._daftar_dokter = [Dokter.from_dict(d) for d in data.get("dokter", [])]
            self._daftar_janji = [JanjiTemu.from_dict(j) for j in data.get("janji", [])]
            self._daftar_tagihan = [Tagihan.from_dict(t) for t in data.get("tagihan", [])]

            counters = data.get("counters", {})
            Pasien._counter = counters.get("Pasien", 1)
            Dokter._counter = counters.get("Dokter", 1)
            JanjiTemu._counter = counters.get("JanjiTemu", 1)
            Tagihan._counter = counters.get("Tagihan", 1)
            return True
        except Exception as e:
            print(f"⚠️ Gagal load data: {e}")
            return False

    # ------------------- CRUD PASIEN dengan NIK -------------------
    def cek_nik_duplikat(self, nik):
        for p in self._daftar_pasien:
            if p.get_nik() == nik:
                return True
        return False

    def tambah_pasien(self, pasien):
        if self.cek_nik_duplikat(pasien.get_nik()):
            print(f"❌ NIK {pasien.get_nik()} sudah terdaftar. Pasien tidak ditambahkan.")
            return False
        self._daftar_pasien.append(pasien)
        self.save_data()
        print(f"✅ Pasien {pasien.get_nama()} ditambahkan. ID: {pasien.get_id()} | NIK: {pasien.get_nik()}")
        return True

    def edit_pasien(self, id_pasien):
        p = self.cari_pasien_by_id(id_pasien)
        if not p:
            print("❌ Pasien tidak ditemukan.")
            return
        print("Kosongkan input jika tidak ingin mengubah.")
        nama = input(f"Nama baru [{p.get_nama()}]: ").strip()
        if nama: p.set_nama(nama)
        alamat = input(f"Alamat baru [{p.get_alamat()}]: ").strip()
        if alamat: p.set_alamat(alamat)
        no_telp = input(f"No. Telepon baru [{p.get_no_telp()}]: ").strip()
        if no_telp and validate_phone(no_telp): 
            p.set_no_telp(no_telp)
        elif no_telp:
            print("❌ No telepon tidak valid, tidak diubah.")
        # Edit NIK (dengan cek duplikat)
        nik_baru = input(f"NIK baru [{p.get_nik()}]: ").strip()
        if nik_baru:
            if validate_nik(nik_baru) and not self.cek_nik_duplikat(nik_baru):
                p.set_nik(nik_baru)
            else:
                print("❌ NIK tidak valid atau sudah terdaftar.")
        jk = input(f"Jenis Kelamin baru [{p._jenis_kelamin}]: ").strip()
        if jk: p._jenis_kelamin = jk
        tgl = input(f"Tanggal lahir baru [{p._tanggal_lahir}]: ").strip()
        if tgl and validate_date(tgl):
            p._tanggal_lahir = tgl
        elif tgl:
            print("❌ Tanggal tidak valid.")
        self.save_data()
        print("✅ Data pasien diperbarui.")

    def hapus_pasien(self, id_pasien):
        if not self.is_admin():
            print("❌ Hanya admin yang dapat menghapus pasien.")
            return
        p = self.cari_pasien_by_id(id_pasien)
        if not p:
            print("❌ Pasien tidak ditemukan.")
            return
        konfirm = input(f"Hapus pasien {p.get_nama()}? Data akan hilang permanen. (y/n): ").lower()
        if konfirm == 'y':
            self._daftar_pasien = [pas for pas in self._daftar_pasien if pas.get_id() != id_pasien]
            self.save_data()
            print("✅ Pasien dihapus.")
        else:
            print("Dibatalkan.")

    def nonaktifkan_pasien(self, id_pasien):
        p = self.cari_pasien_by_id(id_pasien)
        if p:
            p.nonaktifkan()
            self.save_data()
            print(f"✅ Pasien {p.get_nama()} dinonaktifkan.")
        else:
            print("❌ Pasien tidak ditemukan.")

    # Pencarian pasien berdasarkan ID atau NIK (deteksi otomatis)
    def cari_pasien_by_id(self, id_pasien):
        for p in self._daftar_pasien:
            if p.get_id() == id_pasien:
                return p
        return None

    def cari_pasien_by_nik(self, nik):
        for p in self._daftar_pasien:
            if p.get_nik() == nik:
                return p
        return None

    def cari_pasien_by_nama(self, keyword):
        keyword = keyword.lower()
        return [p for p in self._daftar_pasien if keyword in p.get_nama().lower()]

    def cari_pasien_by_no_telp(self, no_telp):
        return [p for p in self._daftar_pasien if p.get_no_telp() == no_telp]

    def cari_pasien_dengan_deteksi(self, input_str):
        """
        Mendeteksi apakah input_str berupa ID pasien (format Pxxxx) atau NIK (16 digit)
        atau bisa juga nama (tidak tepat). Kembalikan pasien jika ditemukan.
        """
        if not input_str:
            return None
        # Cek apakah ID (P diikuti angka)
        if input_str.startswith('P') and input_str[1:].isdigit():
            return self.cari_pasien_by_id(input_str)
        # Cek apakah NIK (16 digit)
        if input_str.isdigit() and len(input_str) == 16:
            return self.cari_pasien_by_nik(input_str)
        # Jika tidak, coba cari berdasarkan nama (bisa banyak, kembalikan None dan minta lebih spesifik)
        # Di sini kita kembalikan None, biar user memilih dari daftar
        return None

    def cari_dan_pilih_pasien(self, prompt="Masukkan ID/NIK pasien: "):
        """Meminta input ID atau NIK, mencari, jika tidak ditemukan beri opsi daftar"""
        while True:
            masukan = input(prompt).strip()
            if not masukan:
                return None
            pasien = self.cari_pasien_dengan_deteksi(masukan)
            if pasien:
                return pasien
            # Coba cari berdasarkan nama (parsial)
            hasil_nama = self.cari_pasien_by_nama(masukan)
            if hasil_nama:
                print("Ditemukan beberapa pasien dengan nama mirip:")
                for i, p in enumerate(hasil_nama, 1):
                    print(f"{i}. {p.info()}")
                pilih = input("Pilih nomor (0 untuk batal): ")
                if pilih.isdigit():
                    idx = int(pilih) - 1
                    if 0 <= idx < len(hasil_nama):
                        return hasil_nama[idx]
                return None
            print("❌ Pasien tidak ditemukan. Coba lagi atau ketik 'exit' untuk batal.")
            if masukan.lower() == 'exit':
                return None

    def tampilkan_semua_pasien(self):
        if not self._daftar_pasien:
            print("Belum ada data pasien.")
        else:
            print(f"\n=== DAFTAR PASIEN {self._nama_rs} ===")
            for p in self._daftar_pasien:
                print(p.info())

    # ------------------- CRUD DOKTER (tidak berubah) -------------------
    def tambah_dokter(self, dokter):
        self._daftar_dokter.append(dokter)
        self.save_data()
        print(f"✅ Dokter {dokter.get_nama()} ditambahkan. ID: {dokter.get_id()}")

    def edit_dokter(self, id_dokter):
        d = self.cari_dokter_by_id(id_dokter)
        if not d:
            print("❌ Dokter tidak ditemukan.")
            return
        print("Kosongkan input jika tidak ingin mengubah.")
        nama = input(f"Nama baru [Dr. {d.get_nama()}]: ").strip()
        if nama: d.set_nama(nama)
        alamat = input(f"Alamat baru [{d.get_alamat()}]: ").strip()
        if alamat: d.set_alamat(alamat)
        no_telp = input(f"No. Telepon baru [{d.get_no_telp()}]: ").strip()
        if no_telp and validate_phone(no_telp): 
            d.set_no_telp(no_telp)
        print(f"Spesialisasi tersedia: {', '.join(SPECIALIZATIONS)}")
        spes = input(f"Spesialisasi baru [{d.get_spesialisasi()}]: ").strip()
        if spes and spes in SPECIALIZATIONS:
            d.set_spesialisasi(spes)
        jadwal = input(f"Jadwal praktek baru [{d._jadwal_praktek}]: ").strip()
        if jadwal: d.set_jadwal_praktek(jadwal)
        self.save_data()
        print("✅ Data dokter diperbarui.")

    def hapus_dokter(self, id_dokter):
        if not self.is_admin():
            print("❌ Hanya admin yang dapat menghapus dokter.")
            return
        d = self.cari_dokter_by_id(id_dokter)
        if not d:
            print("❌ Dokter tidak ditemukan.")
            return
        konfirm = input(f"Hapus dokter Dr. {d.get_nama()}? (y/n): ").lower()
        if konfirm == 'y':
            self._daftar_dokter = [doc for doc in self._daftar_dokter if doc.get_id() != id_dokter]
            self.save_data()
            print("✅ Dokter dihapus.")
        else:
            print("Dibatalkan.")

    def cari_dokter_by_id(self, id_dokter):
        for d in self._daftar_dokter:
            if d.get_id() == id_dokter:
                return d
        return None

    def cari_dokter_by_nama(self, keyword):
        keyword = keyword.lower()
        return [d for d in self._daftar_dokter if keyword in d.get_nama().lower()]

    def cari_dokter_by_spesialisasi(self, spesialisasi):
        return [d for d in self._daftar_dokter if d.get_spesialisasi().lower() == spesialisasi.lower()]

    def tampilkan_semua_dokter(self):
        if not self._daftar_dokter:
            print("Belum ada data dokter.")
        else:
            print(f"\n=== DAFTAR DOKTER {self._nama_rs} ===")
            for d in self._daftar_dokter:
                print(d.info())

    # ------------------- JANJI TEMU (dengan deteksi pasien via NIK/ID) -------------------
    def buat_janji_temu_dengan_deteksi(self, tanggal, keluhan):
        """Meminta pasien dan dokter dengan deteksi NIK/ID"""
        print("\n--- Buat Janji Temu ---")
        # Pilih pasien
        pasien = self.cari_dan_pilih_pasien("Masukkan ID/NIK/Nama pasien: ")
        if not pasien:
            print("❌ Pembuatan janji dibatalkan.")
            return None
        if not pasien.is_aktif():
            print(f"❌ Pasien {pasien.get_nama()} tidak aktif.")
            return None
        # Pilih dokter
        self.tampilkan_semua_dokter()
        id_dokter = input("Masukkan ID Dokter: ")
        dokter = self.cari_dokter_by_id(id_dokter)
        if not dokter:
            print("❌ Dokter tidak ditemukan.")
            return None
        janji = JanjiTemu.buat_baru(pasien.get_id(), dokter.get_id(), tanggal, keluhan)
        self._daftar_janji.append(janji)
        self.save_data()
        print(f"✅ Janji temu dibuat untuk pasien {pasien.get_nama()} (NIK: {pasien.get_nik()}). ID Janji: {janji.get_id()}")
        return janji

    def selesaikan_janji_temu(self, id_janji, diagnosis, tindakan, biaya_konsultasi=150000, 
                              suhu=None, tekanan=None, alergi=None, tgl_kontrol=None, resep_list=None):
        janji = self.cari_janji_by_id(id_janji)
        if not janji:
            print("❌ Janji tidak ditemukan.")
            return
        if janji.get_status() != "Dijadwalkan":
            print(f"❌ Janji {id_janji} sudah {janji.get_status()}.")
            return
        janji.selesai(diagnosis, tindakan, suhu, tekanan, alergi, tgl_kontrol)
        if resep_list:
            for r in resep_list:
                janji.tambah_resep(r)
        pasien = self.cari_pasien_by_id(janji.get_pasien_id())
        if pasien:
            pasien.tambah_riwayat_penyakit(diagnosis)
            dokter = self.cari_dokter_by_id(janji.get_dokter_id())
            if dokter:
                dokter.tambah_pasien_ditangani(pasien.get_id())
        deskripsi = f"Konsultasi Dr.{dokter.get_nama() if dokter else ''} - {diagnosis[:30]}"
        tagihan = Tagihan.buat_baru(janji.get_pasien_id(), deskripsi, biaya_konsultasi)
        self._daftar_tagihan.append(tagihan)
        self.save_data()
        print(f"✅ Janji {id_janji} selesai. Invoice {tagihan.get_id()} - Rp{biaya_konsultasi:,}")

    def batalkan_janji(self, id_janji):
        janji = self.cari_janji_by_id(id_janji)
        if janji:
            janji.batalkan()
            self.save_data()
            print(f"✅ Janji {id_janji} dibatalkan.")
        else:
            print("❌ Janji tidak ditemukan.")

    def cari_janji_by_id(self, id_janji):
        for j in self._daftar_janji:
            if j.get_id() == id_janji:
                return j
        return None

    def cari_janji_by_pasien(self, id_pasien):
        return [j for j in self._daftar_janji if j.get_pasien_id() == id_pasien]

    def tampilkan_semua_janji(self):
        if not self._daftar_janji:
            print("Belum ada janji temu.")
        else:
            print("\n=== DAFTAR JANJI TEMU ===")
            for j in self._daftar_janji:
                print(j.info_singkat())

    # ------------------- INVOICE & PEMBAYARAN (dengan deteksi pasien) -------------------
    def buat_invoice_langsung(self, deskripsi, jumlah_total, diskon=0):
        pasien = self.cari_dan_pilih_pasien("Masukkan ID/NIK/Nama pasien: ")
        if not pasien:
            print("❌ Pembuatan invoice dibatalkan.")
            return None
        tagihan = Tagihan.buat_baru(pasien.get_id(), deskripsi, jumlah_total, diskon)
        self._daftar_tagihan.append(tagihan)
        self.save_data()
        print(f"✅ Invoice {tagihan.get_id()} dibuat untuk {pasien.get_nama()} (NIK: {pasien.get_nik()}) - Total: Rp{jumlah_total:,}")
        return tagihan

    def bayar_tagihan(self, id_tagihan, jumlah, metode):
        tagihan = self.cari_tagihan_by_id(id_tagihan)
        if not tagihan:
            print("❌ Invoice tidak ditemukan.")
            return
        if metode not in PAYMENT_METHODS:
            print(f"❌ Metode pembayaran tidak valid. Pilih: {', '.join(PAYMENT_METHODS)}")
            return
        success, msg = tagihan.bayar(jumlah, metode)
        if success:
            self.save_data()
            print(f"✅ {msg}")
            if tagihan.get_status() == "Lunas":
                print(tagihan.cetak_invoice(self))
        else:
            print(f"❌ {msg}")

    def set_diskon_tagihan(self, id_tagihan, diskon):
        if not self.is_admin():
            print("❌ Hanya admin yang dapat memberikan diskon.")
            return
        tagihan = self.cari_tagihan_by_id(id_tagihan)
        if tagihan:
            tagihan.set_diskon(diskon)
            self.save_data()
            print(f"✅ Diskon untuk {id_tagihan} diubah menjadi Rp{diskon:,}")
        else:
            print("❌ Invoice tidak ditemukan.")

    def cari_tagihan_by_id(self, id_tagihan):
        for t in self._daftar_tagihan:
            if t.get_id() == id_tagihan:
                return t
        return None

    def tampilkan_semua_tagihan(self):
        if not self._daftar_tagihan:
            print("Belum ada invoice.")
        else:
            print("\n=== DAFTAR INVOICE ===")
            for t in self._daftar_tagihan:
                print(t.info())

    def cetak_invoice_by_id(self, id_tagihan):
        tagihan = self.cari_tagihan_by_id(id_tagihan)
        if tagihan:
            print(tagihan.cetak_invoice(self))
        else:
            print("❌ Invoice tidak ditemukan.")

    # ------------------- LAPORAN & DETAIL -------------------
    def laporan_pasien_aktif(self):
        aktif = [p for p in self._daftar_pasien if p.is_aktif()]
        print(f"\n📊 LAPORAN PASIEN AKTIF: {len(aktif)} orang")
        for p in aktif:
            print(f"   - {p.get_nama()} ({p.get_id()}) | NIK: {p.get_nik()}")

    def laporan_pendapatan(self):
        total_lunas = 0
        for t in self._daftar_tagihan:
            if t.get_status() == "Lunas":
                total_lunas += t.hitung_tagihan_setelah_diskon()
        print(f"\n💰 TOTAL PENDAPATAN (Lunas): Rp{total_lunas:,}")

    def laporan_top_diagnosis(self):
        diagnoses = {}
        for j in self._daftar_janji:
            if j.get_status() == "Selesai" and j.get_diagnosis():
                d = j.get_diagnosis()
                diagnoses[d] = diagnoses.get(d, 0) + 1
        if not diagnoses:
            print("Belum ada data diagnosis.")
            return
        sorted_diag = sorted(diagnoses.items(), key=lambda x: x[1], reverse=True)[:5]
        print("\n📈 TOP 5 PENYAKIT TERBANYAK:")
        for i, (diag, count) in enumerate(sorted_diag, 1):
            print(f"   {i}. {diag} ({count} kasus)")

    def lihat_detail_pasien(self, id_pasien):
        p = self.cari_pasien_by_id(id_pasien)
        if p:
            print(p.detail_lengkap())
            janji_list = self.cari_janji_by_pasien(id_pasien)
            selesai = [j for j in janji_list if j.get_status() == "Selesai"]
            if selesai:
                print("\n=== RIWAYAT PEMERIKSAAN ===")
                for j in selesai:
                    print(f"Tgl: {j.get_tanggal()} | Diagnosis: {j.get_diagnosis()} | Dokter: {j.get_dokter_id()}")
        else:
            print("Pasien tidak ditemukan.")

    def lihat_detail_dokter(self, id_dokter):
        d = self.cari_dokter_by_id(id_dokter)
        if d:
            print(d.detail_lengkap(self))
        else:
            print("Dokter tidak ditemukan.")

    def lihat_rekam_medis_pasien(self, id_pasien):
        pasien = self.cari_pasien_by_id(id_pasien)
        if not pasien:
            print("Pasien tidak ditemukan.")
            return
        janji_list = self.cari_janji_by_pasien(id_pasien)
        selesai = [j for j in janji_list if j.get_status() == "Selesai"]
        if not selesai:
            print(f"Tidak ada rekam medis untuk {pasien.get_nama()}.")
        else:
            print(f"\n=== REKAM MEDIS {pasien.get_nama()} (NIK: {pasien.get_nik()}) ===")
            for j in selesai:
                print(j.detail(self))

# ======================== MENU INTERAKTIF (dengan penyesuaian deteksi NIK) ========================
def menu_utama():
    print("\n" + "="*60)
    print(" SISTEM INFORMASI MANAJEMEN RUMAH SAKIT (SIMRS)")
    print("="*60)
    print("1. Manajemen Pasien")
    print("2. Manajemen Dokter")
    print("3. Janji Temu & Pemeriksaan")
    print("4. Invoice & Pembayaran")
    print("5. Laporan & Detail")
    print("6. Keluar")
    print("="*60)

def sub_menu_pasien(rs):
    while True:
        print("\n--- MANAJEMEN PASIEN ---")
        print("1. Tambah Pasien Baru (wajib NIK)")
        print("2. Lihat Semua Pasien")
        print("3. Cari Pasien (ID/NIK/Nama/Telepon)")
        print("4. Edit Data Pasien")
        print("5. Nonaktifkan Pasien")
        if rs.is_admin():
            print("6. Hapus Pasien (permanen)")
        print("7. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            print("\n--- Tambah Pasien Baru ---")
            nama = input("Nama: ").strip()
            while not nama:
                nama = input("Nama tidak boleh kosong: ").strip()
            alamat = input("Alamat: ").strip()
            no_telp = input_phone("No. Telepon: ")
            # Kumpulkan NIK yang sudah ada untuk cek duplikat
            existing_niks = [p.get_nik() for p in rs._daftar_pasien]
            nik = input_nik("NIK (16 digit angka): ", existing_niks)
            tgl_lahir = input_date("Tanggal Lahir (YYYY-MM-DD): ")
            jk = input("Jenis Kelamin (Laki-laki/Perempuan): ").strip()
            pasien = Pasien.buat_baru(nama, alamat, no_telp, nik, tgl_lahir, jk)
            rs.tambah_pasien(pasien)
        elif pilih == "2":
            rs.tampilkan_semua_pasien()
        elif pilih == "3":
            print("Cari berdasarkan: 1. ID  2. NIK  3. Nama  4. No Telepon")
            sub = input("Pilih: ")
            if sub == "1":
                pid = input("ID Pasien: ")
                p = rs.cari_pasien_by_id(pid)
                if p: print(p.detail_lengkap())
                else: print("Tidak ditemukan.")
            elif sub == "2":
                nik = input("NIK (16 digit): ")
                if validate_nik(nik):
                    p = rs.cari_pasien_by_nik(nik)
                    if p: print(p.detail_lengkap())
                    else: print("Tidak ditemukan.")
                else:
                    print("NIK tidak valid.")
            elif sub == "3":
                keyword = input("Nama (minimal 2 huruf): ")
                hasil = rs.cari_pasien_by_nama(keyword)
                for p in hasil: print(p.info())
                if not hasil: print("Tidak ditemukan.")
            elif sub == "4":
                telp = input("No Telepon: ")
                hasil = rs.cari_pasien_by_no_telp(telp)
                for p in hasil: print(p.info())
                if not hasil: print("Tidak ditemukan.")
        elif pilih == "4":
            pid = input("ID Pasien yang akan diedit: ")
            rs.edit_pasien(pid)
        elif pilih == "5":
            pid = input("ID Pasien yang akan dinonaktifkan: ")
            rs.nonaktifkan_pasien(pid)
        elif pilih == "6" and rs.is_admin():
            pid = input("ID Pasien yang akan dihapus: ")
            rs.hapus_pasien(pid)
        elif pilih == "7":
            break
        else:
            print("Pilihan salah.")

def sub_menu_dokter(rs):
    while True:
        print("\n--- MANAJEMEN DOKTER ---")
        print("1. Tambah Dokter Baru")
        print("2. Lihat Semua Dokter")
        print("3. Cari Dokter (ID/Nama/Spesialisasi)")
        print("4. Edit Data Dokter")
        if rs.is_admin():
            print("5. Hapus Dokter")
        print("6. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            print("\n--- Tambah Dokter Baru ---")
            nama = input("Nama: ").strip()
            while not nama: nama = input("Nama tidak boleh kosong: ").strip()
            alamat = input("Alamat: ").strip()
            no_telp = input_phone("No. Telepon: ")
            print("Spesialisasi tersedia:", ", ".join(SPECIALIZATIONS))
            spes = input("Spesialisasi: ").strip()
            if spes not in SPECIALIZATIONS:
                print(f"Spesialisasi tidak dikenal, akan diisi 'Umum'.")
                spes = "Umum"
            jadwal = input("Jadwal Praktek (contoh: Senin 08:00-12:00): ").strip()
            dokter = Dokter.buat_baru(nama, alamat, no_telp, spes, jadwal)
            rs.tambah_dokter(dokter)
        elif pilih == "2":
            rs.tampilkan_semua_dokter()
        elif pilih == "3":
            print("Cari berdasarkan: 1. ID  2. Nama  3. Spesialisasi")
            sub = input("Pilih: ")
            if sub == "1":
                did = input("ID Dokter: ")
                d = rs.cari_dokter_by_id(did)
                if d: print(d.detail_lengkap(rs))
                else: print("Tidak ditemukan.")
            elif sub == "2":
                keyword = input("Nama: ")
                hasil = rs.cari_dokter_by_nama(keyword)
                for d in hasil: print(d.info())
                if not hasil: print("Tidak ditemukan.")
            elif sub == "3":
                spes = input("Spesialisasi: ")
                hasil = rs.cari_dokter_by_spesialisasi(spes)
                for d in hasil: print(d.info())
                if not hasil: print("Tidak ditemukan.")
        elif pilih == "4":
            did = input("ID Dokter yang akan diedit: ")
            rs.edit_dokter(did)
        elif pilih == "5" and rs.is_admin():
            did = input("ID Dokter yang akan dihapus: ")
            rs.hapus_dokter(did)
        elif pilih == "6":
            break
        else:
            print("Pilihan salah.")

def sub_menu_janji(rs):
    while True:
        print("\n--- JANJI TEMU & PEMERIKSAAN ---")
        print("1. Buat Janji Temu Baru (input NIK/ID Pasien)")
        print("2. Selesaikan Pemeriksaan (dengan rekam medis lengkap)")
        print("3. Batalkan Janji Temu")
        print("4. Lihat Semua Janji Temu")
        print("5. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            tanggal = input("Tanggal & Waktu (YYYY-MM-DD HH:MM): ")
            keluhan = input("Keluhan: ")
            rs.buat_janji_temu_dengan_deteksi(tanggal, keluhan)
        elif pilih == "2":
            print("\n--- Selesaikan Pemeriksaan ---")
            rs.tampilkan_semua_janji()
            id_janji = input("ID Janji Temu: ")
            diagnosis = input("Diagnosis: ")
            tindakan = input("Tindakan medis: ")
            suhu = input("Suhu tubuh (opsional): ")
            tekanan = input("Tekanan darah (opsional, ex: 120/80): ")
            alergi = input("Alergi (opsional): ")
            tgl_kontrol = input("Tanggal kontrol selanjutnya (YYYY-MM-DD, opsional): ")
            if tgl_kontrol and not validate_date(tgl_kontrol):
                print("Tanggal kontrol tidak valid, diabaikan.")
                tgl_kontrol = None
            biaya = input_positive_int("Biaya konsultasi (default 150000): ", 150000)
            resep_list = []
            tambah_resep = input("Tambahkan resep obat? (y/n): ").lower()
            if tambah_resep == 'y':
                while True:
                    nama_obat = input("Nama obat: ").strip()
                    if not nama_obat: break
                    dosis = input("Dosis: ")
                    aturan = input("Aturan pakai: ")
                    jumlah = input_positive_int("Jumlah: ")
                    resep_list.append(ResepObat(nama_obat, dosis, aturan, jumlah))
                    lagi = input("Tambah lagi? (y/n): ").lower()
                    if lagi != 'y': break
            rs.selesaikan_janji_temu(id_janji, diagnosis, tindakan, biaya, suhu, tekanan, alergi, tgl_kontrol, resep_list)
        elif pilih == "3":
            id_janji = input("ID Janji Temu yang akan dibatalkan: ")
            rs.batalkan_janji(id_janji)
        elif pilih == "4":
            rs.tampilkan_semua_janji()
        elif pilih == "5":
            break
        else:
            print("Pilihan salah.")

def sub_menu_invoice(rs):
    while True:
        print("\n--- INVOICE & PEMBAYARAN ---")
        print("1. Buat Invoice Langsung (input NIK/ID Pasien)")
        print("2. Bayar Invoice (partial payment allowed)")
        print("3. Beri Diskon (hanya admin)")
        print("4. Lihat Semua Invoice")
        print("5. Cetak Invoice")
        print("6. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            deskripsi = input("Deskripsi tagihan: ")
            jumlah = input_positive_int("Jumlah Total (Rp): ")
            diskon = input_positive_int("Diskon (Rp, default 0): ", 0)
            rs.buat_invoice_langsung(deskripsi, jumlah, diskon)
        elif pilih == "2":
            print("\n--- Bayar Invoice ---")
            rs.tampilkan_semua_tagihan()
            id_inv = input("ID Invoice: ")
            jumlah_bayar = input_positive_int("Jumlah yang dibayar: ")
            print("Metode pembayaran:", ", ".join(PAYMENT_METHODS))
            metode = input("Metode: ").strip()
            rs.bayar_tagihan(id_inv, jumlah_bayar, metode)
        elif pilih == "3":
            if rs.is_admin():
                id_inv = input("ID Invoice: ")
                diskon_baru = input_positive_int("Diskon baru (Rp): ")
                rs.set_diskon_tagihan(id_inv, diskon_baru)
            else:
                print("❌ Hanya admin yang bisa memberikan diskon.")
        elif pilih == "4":
            rs.tampilkan_semua_tagihan()
        elif pilih == "5":
            id_inv = input("ID Invoice: ")
            rs.cetak_invoice_by_id(id_inv)
        elif pilih == "6":
            break
        else:
            print("Pilihan salah.")

def sub_menu_laporan(rs):
    while True:
        print("\n--- LAPORAN & DETAIL ---")
        print("1. Laporan Pasien Aktif (dengan NIK)")
        print("2. Total Pendapatan (Lunas)")
        print("3. Top 5 Penyakit Terbanyak")
        print("4. Detail Pasien (lengkap dengan riwayat)")
        print("5. Detail Dokter + Pasien Ditangani")
        print("6. Rekam Medis Pasien (berdasarkan ID)")
        print("7. Kembali")
        pilih = input("Pilih: ")
        if pilih == "1":
            rs.laporan_pasien_aktif()
        elif pilih == "2":
            rs.laporan_pendapatan()
        elif pilih == "3":
            rs.laporan_top_diagnosis()
        elif pilih == "4":
            pid = input("ID Pasien: ")
            rs.lihat_detail_pasien(pid)
        elif pilih == "5":
            did = input("ID Dokter: ")
            rs.lihat_detail_dokter(did)
        elif pilih == "6":
            pid = input("ID Pasien: ")
            rs.lihat_rekam_medis_pasien(pid)
        elif pilih == "7":
            break
        else:
            print("Pilihan salah.")

def main():
    rs = SistemRumahSakit("Rumah Sakit Sehat Sentosa")
    rs.load_data()

    # Sample data awal jika kosong
    if not rs._daftar_dokter:
        sample_dokter = [
            Dokter.buat_baru("Budi Santoso", "Jl. Merpati 10", "08123456789", "Umum", "Senin 08:00-12:00"),
            Dokter.buat_baru("Siti Aminah", "Jl. Kenari 5", "08129876543", "Anak", "Selasa 09:00-13:00"),
            Dokter.buat_baru("Agus Wijaya", "Jl. Mawar 8", "08135557777", "Jantung", "Rabu 10:00-14:00")
        ]
        for d in sample_dokter:
            rs.tambah_dokter(d)
    if not rs._daftar_pasien:
        # Sample dengan NIK dummy (16 digit)
        sample_pasien = [
            Pasien.buat_baru("Andi Prasetyo", "Jl. Melati 12", "08132223344", "1234567890123456", "1990-05-10", "Laki-laki"),
            Pasien.buat_baru("Sari Dewi", "Jl. Anggrek 7", "08134445566", "2345678901234567", "1985-08-22", "Perempuan"),
            Pasien.buat_baru("Bambang Susilo", "Jl. Cempaka 3", "08137778899", "3456789012345678", "1975-12-01", "Laki-laki")
        ]
        for p in sample_pasien:
            rs.tambah_pasien(p)

    # Login
    if not rs.login():
        return

    while True:
        clear_screen()
        print(f"User: {rs._current_user} ({rs._users[rs._current_user]['role']})")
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
            rs.save_data()
            print("\nTerima kasih telah menggunakan SIMRS. Data tersimpan. Sampai jumpa!")
            break
        else:
            print("Pilihan tidak valid.")
        input("\nTekan Enter untuk melanjutkan...")

if __name__ == "__main__":
    main()
