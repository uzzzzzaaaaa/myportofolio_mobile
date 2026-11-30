[![CI](https://github.com/uzzzzzaaaaa/myportofolio_mobile/actions/workflows/main.yaml/badge.svg)](https://github.com/uzzzzzaaaaa/myportofolio_mobile/actions/workflows/main.yaml)

# myportofolio_mobile

A new Flutter project.

## Getting Started

This project is a starting point for a Flutter application.

A few resources to get you started if this is your first Flutter project:

- [Learn Flutter](https://docs.flutter.dev/get-started/learn-flutter)
- [Write your first Flutter app](https://docs.flutter.dev/get-started/codelab)
- [Flutter learning resources](https://docs.flutter.dev/reference/learning-resources)

For help getting started with Flutter development, view the
[online documentation](https://docs.flutter.dev/), which offers tutorials,
samples, guidance on mobile development, and a full API reference.

### Tugas 7

1. Widget tree itu struktur pohon dari semua widget di aplikasi Flutter, di mana satu widget bisa membungkus widget lain. Widget yang membungkus disebut parent, yang dibungkus disebut child. Parent ngatur layout dan ngasih constraint ke child-nya, terus child ngebangun tampilannya sendiri di dalam batas itu. Misal Column jadi parent dari beberapa Text

2. MyHomePage: widget utama halaman beranda (StatelessWidget) yang nyusun seluruh tampilan.
   Scaffold: kerangka dasar halaman, nyediain slot buat appBar dan body.
   AppBar: bar di atas yang nampilin judul “MyPortfolio”.
   Text: nampilin teks, misal judul, sambutan, dan nama item.
   Padding: ngasih jarak di sekeliling widget lain.
   Column: nyusun widget ke bawah (vertikal).
   Row: nyusun widget ke samping (horizontal), dipakai buat deretan tiga InfoCard.
   SizedBox: spasi kosong dengan ukuran tertentu antar widget.
   Center: naruh child di tengah.
   GridView.count: nampilin item dalam bentuk grid, di sini 3 kolom buat tombol menu.
   InfoCard: widget buatanmu buat nampilin info NPM, nama, dan kelas.
   Card: kartu dengan bayangan (elevation) sebagai wadah isi InfoCard.
   Container: kotak buat ngatur lebar dan padding.
   ItemCard: widget buatanmu buat satu tombol menu di grid.
   Material: nyediain warna latar dan sudut membulat, sekaligus efek ripple buat InkWell.
   InkWell: bikin area bisa ditekan (onTap) dengan efek ripple.
   Icon: nampilin ikon di tiap tombol menu.
   SnackBar (lewat ScaffoldMessenger): pesan singkat di bawah layar yang muncul pas tombol ditekan.

3. MaterialApp itu widget yang nyiapin hal-hal dasar aplikasi bergaya Material Design, kayak tema, navigasi/routing, dan halaman awal (home). Makanya dia umum dipakai sebagai root, karena semua widget di bawahnya otomatis dapat akses ke tema, navigator, dan fitur Material lainnya

4. StatelessWidget nggak punya state yang berubah, jadi tampilannya tetap selama datanya sama. Cocok buat yang statis, misal teks judul atau ikon. StatefulWidget punya state yang bisa berubah dan memicu tampilan di-rebuild lewat setState. Pakai ini kalau ada interaksi atau data dinamis, misal counter, form, atau checkbox

5. BuildContext itu kayak penanda posisi sebuah widget di dalam widget tree. Pentingnya, lewat context ini kita bisa ngakses hal-hal dari widget di atasnya, misal Theme.of(context), Navigator.of(context), atau MediaQuery.of(context). Di method build, context dikasih sebagai parameter dan dipakai buat ngambil data atau layanan dari tree tersebut

6. Hot reload nyuntik perubahan kode ke aplikasi yang lagi jalan tanpa ngulang dari awal, jadi state-nya tetap kepegang (kalo misal angka counter nggak reset). Hot restart ngulang aplikasi dari awal, jadi semua state hilang. Kita harus full restart kalau ngubah hal yang cuma dieksekusi sekali di awal, kayak isi main(), nilai variabel global atau static, dan inisialisasi state di initState. Full restart juga perlu kalau ada perubahan native, misal nambah plugin/dependency baru atau ngubah konfigurasi Android/iOS

Dokumentasi: Saya menggunakan AI Gemini 4 Hydrogen untuk membantu saya mengerjakan Tugas 7. Terutama saat saya mentok dengan error dan bingung untuk mencari letak error nya.

Berikut log percakapan saya dengan Gemini: https://share.gemini.google/eQjSgfGTkWnP

### Tugas 8

1. push() nambah halaman baru di atas halaman sekarang, jadi masih bisa balik. pushReplacement() ganti halaman sekarang dengan yang baru, jadi nggak bisa balik. pop() nutup halaman paling atas dan balik ke sebelumnya. Buat buka formulir dari kartu aksi pakai push() biar user bisa batal. Opsi Home di drawer pakai pushReplacement() ke MyHomePage supaya langsung balik ke beranda tanpa numpuk halaman.

2. Scaffold, AppBar, dan Drawer dipakai di tiap halaman, jadi struktur dan menu navigasinya selalu sama. Contohnya, AppBar di beranda dan formulir sama-sama pakai Theme.of(context).colorScheme.primary, jadi warnanya seragam.

3. Padding dan SizedBox ngasih jarak biar form nggak mepet dan rapi. SingleChildScrollView bikin form bisa di-scroll kalau layar sempit atau keyboard muncul, jadi nggak overflow.

4. GlobalKey<FormState> dipakai buat ngakses form dan manggil validate(). validator ngecek isi tiap field dan ngasih pesan error kalau salah. validate() jalanin semua validator, dan data disimpan kalau hasilnya true. Contoh yang ditolak: nama dikosongin atau harga diisi "abc". Jenis input atau keyboard aja belum cukup karena user masih bisa paste teks sembarang atau ngosongin field.

## Dokumentasi

Deskripsi Proyek dan Setup:

# MyPortfolio Mobile

Aplikasi mobile portofolio pribadi berbasis Flutter buat nampilin profil, proyek, sekaligus pengalaman saya.
Proyek ini dikembangin bertahap untuk tugas mata kuliah Pemrograman Berbasis Platform (PBP).

### Progres Mingguan

Tugas 7 : Bikin halaman utama (`MyHomePage`) berisi kartu identitas (`InfoCard`: NPM, Nama, Kelas) dan tombol menu berwarna (`ItemCard`) yang munculin `SnackBar` pas diklik.

Tugas 8 : Nambahin menu navigasi samping (`LeftDrawer`), ngerapihin struktur folder (`screens` & `widgets`), serta bikin halaman form Tambah Proyek dan Tambah Pengalaman lengkap dengan validasi input, date picker, dan dialog ringkasan data (`AlertDialog`).

## Cara Setup & Jalanin Proyek

Pastikan laptop kamu udah terpasang Flutter SDK dan Git, lalu ikuti langkah berikut:

## Clone repositori ini:

buka terminal dan jalankan perintah:

git clone <url-repo-github-kamu>
cd myportofolio_mobile

## Install semua dependencies:

flutter pub get

## Jalanin aplikasinya (lewat Chrome atau emulator Android):

flutter run -d chrome

## AI Disclosure:

Saya menggunakan AI Gemini 4 Hydrogen untuk membantu saya mengerjakan Tugas 8. Terutama saat saya mentok dengan error dan bingung untuk mencari letak error nya.

Berikut log percakapan saya dengan Gemini: https://share.gemini.google/S856NmeFP1Md

### Assignment 9

1. @JsonSerializable(fieldRename: FieldRename.snake) bikin konversi model ke JSON dan sebaliknya otomatis, dan nama field-nya (misal projectName) langsung jadi snake_case (project_name) sesuai backend Django. @JsonKey(includeToJson: false) dipakai buat field yang nggak boleh ikut dikirim, misal id atau field read-only. Kalau pakai Map<String, dynamic> mentah, kita bisa salah ketik key ("projectname" bukan "project_name") dan baru ketahuan pas runtime karena server nolak atau datanya diam-diam hilang. Dengan model ini, kesalahan kayak gitu ketahuan lebih awal.

2. Kalau Future dibuat langsung di dalam build(), setiap rebuild (misal karena setState atau keyboard muncul) bakal bikin request baru, jadi loading ulang terus dan boros request. Dengan inisialisasi di initState(), request cuma jalan sekali. ApiClient sebaiknya melempar ApiException karena kalau balikin null, kita nggak tahu penyebabnya (401, 404, atau 500) dan UI gampang crash karena lupa ngecek null. Dengan exception, error bisa ditangkap dan ditampilkan lewat snapshot.hasError, lengkap dengan status code dan pesannya.

3. SessionAuthentication pakai cookie sesi yang otomatis dikirim browser, jadi cocok buat web dan butuh token CSRF. TokenAuthentication pakai token di header Authorization, nggak bergantung cookie, dan nggak kena masalah CSRF. Aplikasi mobile nggak punya mekanisme cookie dan CSRF seperti browser, jadi token lebih simpel dan cocok. SessionAuthentication tetap diaktifkan di backend karena halaman web Django, admin, dan browsable API masih butuh login berbasis sesi.

4. Job build manggil workflow reusable very*good_workflows (flutter_package.yml). Sebelum cek, dia jalanin build_runner dulu buat generate file *.g.dart. Di balik layar, very*good_workflows biasanya ngecek format kode, flutter analyze, dan jalanin test dengan coverage (di sini min_coverage: 0, jadi nggak ada batas minimum, dan file *.g.dart dikecualikan dari coverage). Job build_apk jalan setelah build lolos (needs: build). Dia checkout kode, install Flutter, pub get, generate kode lagi, build APK release dengan API_BASE_URL dari variabel repo, lalu upload APK-nya sebagai artifact.

File \*.g.dart masuk .gitignore karena itu hasil generate yang bisa dibuat ulang kapan aja, jadi nggak perlu disimpan di repo biar nggak bikin konflik. CI tetap bisa analisis dan build karena kedua job menjalankan dart run build_runner build sebelum langkah lainnya.

## AI Disclosure:

Saya menggunakan AI Gemini 4 Hydrogen untuk membantu saya mengerjakan Tugas 9. Terutama saat saya mentok dengan error dan bingung untuk mencari letak error nya.

Berikut log percakapan saya dengan Gemini: https://share.gemini.google/whNpPTxphgsV
