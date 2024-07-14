## SETTING MODL
* Report dapat dibuat dengan settingmode=5
* Themepage pilih untuk keperluan report
* Module group diarahkan sesuai kebutuhan
* Jika module ini merupakan anak dari module lainnya, maka document akan tampil sebagai dokumen print
* STATEID: akan menampilkan print document sesuai dengan statenya saja. Contoh: '400','500' (harus menggunakan tanda petik satu)

## SETTING MODLCOLM
* Column dibuat untuk parameter report
* Nama Colkey sesuai dengan format yang ditentukan
* ColType sembarang
* Collength sembarang
* Title akan dipakai untuk label caption
* khusus document di dalam transaksi harus menggunakan parameter GUID uniqueidentifier (akan mengambil cid)

## SETTING MODLCOLMINFO
* Isviewable=1 dan isbrowsable=1
* Coltype sama dengan sengan setting lainnya

## SETTING MODLINFO
* QueryTypeFlag = isReport (to be deleted)

* PDF
1. allowPDF=1 jika mau dipakai untuk menampilkan PDF
2. ReportName diisi dengan nama DPLX (tanpa extension .dplx)
3. DPLX_<variable>: berisi xml dari DPLX. Engine akan meload isi field ini secara langsung tanpa harus meload dari file. (proposal)
4. QuerySQL_<nomor> = doc.<nama sp>. Dipakai sesuai isi di dalam file DPLX. Jika menggunakan custom script, silahkan ikuti petunjuk SETTING MODLINFO bagian SCRIPT.


* XLS
1. allowXLS=1 jika mau dipakai untuk menampilkan XLS
2. XLSTitleName diisi dengan nama report yang dihasilkan
3. QuerySQL_<nomor> = <nama sp>. Dipakai sesuai urutan tab. Jika menggunakan custom script, silahkan ikuti petunjuk SETTING MODLINFO bagian SCRIPT.
4. Template mode: allowXLS=2, XLSTemplate ditambahkan nama xls sebagai template. Letakan file tersebut di folder report
5. Sheet_<namaQuerySQL> diisi lokasi dari QuerySQL_<namaQuerySQL> (proposal)
6. Cell_<namaQuerySQL> diisi starting lokasi dari QuerySQL_<namaQuerySQL> (proposal)
7. PivotName diisi dengan nama pivot(table/chart) yang sudah ada. Gunanya untuk merefresh pivot setelah data di populate (proposal)

* CSV
1. Set reportname dengan .txt, misal report1.txt
 
* Scripting
1. QuerySQL_<namaQuerySQL> diisi dengan stored procedure yang akan menghasilkan report, jangan lupa pakai doc.
2. Script_<namaQuerySQL> dipakai untuk membuat sp querySQL

Contoh: 
Nama Report: yoRPT1, 
QuerySQL doc.yoRPT1_header. 
Script dibuat dengan nama script_header

## SETTING MENU
* Menu dibuat sesuai dengan kebutuhan



## PRODUCE FOR EMAIL
* produce for email, you have to use dontdelete=1
* untuk script sql lakukan seperti contoh sebagai berikut:

	`declare @url nvarchar(max)='http://localhost/myeinvoice/OPHCore/api/msg_rptDialog.aspx?mode=pdf&code=yoinvoice&dontdelete=1'`
	`declare @g uniqueidentifier, @query nvarchar(max)='hostguid='+cast(@hostguid as nvarchar(50))+'&cid='+cast(@guid as nvarchar(50))+'&requiredname=&requiredtblvalue=&output=1'`
	`exec gen.gethttp @url, @g output, @method='post', @postString=@query`
	`select * from http where httpguid=@g`


