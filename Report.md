# REPORT
## SETTING MODL
* Report dapat dibuat dengan settingmode=5
* Themepage pilih untuk keperluan report
* Module group diarahkan sesuai kebutuhan
## SETTING MENU
* Menu dibuat sesuai dengan kebutuhan
## SETTING MODLCOLM
* Column dibuat untuk parameter report
* Nama Colkey sesuai dengan format yang ditentukan
* ColType sembarang
* Collength sembarang
* Title akan dipakai untuk label caption
## SETTING MODLCOLMINFO
* Isviewable=1
* Coltype sama dengan sengan setting lainnya
## SETTING MODLINFO
* QueryTypeFlag = isReport (to be deleted)
* PDF
1. allowPDF=1 jika mau dipakai untuk menampilkan PDF
2. ReportName diisi dengan nama DPLX (tanpa extension .dplx)
* XLS
1. allowXLS=1 jika mau dipakai untuk menampilkan XLS
2. XLSTitleName diisi dengan nama report yang dihasilkan
* Scripting
1. QuerySQL diisi dengan stored procedure yang akan menghasilkan report
2. Script_<namaQuerySQL> dipakai untuk membuat sp querySQL

Contoh: 
Nama Report: yoRPT1, 
QuerySQL yoRPT1_header. 
Script dibuat dengan nama script_header
