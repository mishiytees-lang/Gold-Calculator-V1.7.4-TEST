GOLD CALCULATOR V1.7.4 TEST

Asas build: V1.7.3 TEST.

Perubahan utama V1.7.3:
- Pengurusan default penolakan berasingan untuk Emas Fizikal dan Surat Pajak / Ar-Rahnu.
- Simpan: menyimpan nilai semasa tanpa menukar default rasmi.
- Simpan Sebagai Default Baharu: menyimpan nilai semasa sebagai default rasmi bagi kategori yang dipilih.
- Muatkan Default: memuatkan default rasmi ke nilai semasa.
- Pulihkan Default Asal: mengembalikan default dan nilai semasa kepada jadual asal yang dipersetujui.
- Nilai default asal dimasukkan untuk 20 mutu yang dipersetujui; mutu tambahan yang dibuat pengguna bermula pada RM0/g sehingga ditetapkan.
- Rekod transaksi baharu menyimpan snapshot kadar penolakan yang digunakan. Rekod lama tidak ditulis semula.
- Cache Service Worker dinaikkan ke v1.7.3 supaya fail baharu tidak tersangkut pada cache lama.

Peringatan ujian:
- Ini masih build TEST, bukan keluaran final.
- Data LocalStorage pada PC dan telefon berasingan; eksport sandaran pada peranti asal dan import pada peranti lain jika mahu pindahkan data.
- Uji semua empat butang default untuk kedua-dua kategori, kemudian uji transaksi fizikal dan Surat Pajak serta pastikan sejarah lama kekal.
- Jangan timpa V1.5.2 FIX. Gunakan repository ujian baharu.

Pemasangan GitHub Pages: extract ZIP dan muat naik kandungan terus ke root repository.


PERUBAHAN V1.7.4 TEST
- Sejarah Surat Pajak kini mempunyai butang Edit / Kira Semula untuk rekod belum ditebus dan sudah ditebus.
- Semasa simpan perubahan, salinan rekod asal disimpan dalam editRevisions untuk rujukan audit.
- ID dan tarikh asal serta status tebusan dikekalkan.
- Fungsi lain dikekalkan daripada V1.7.3 TEST.
