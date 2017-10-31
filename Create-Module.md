# Modules
## Module Settings

## Column Settings

## Column Info Settings
* Untuk dapat diakses di browse: isBrowsable=1 
* Untuk dapat diakses di form: isViewable=1
* Untuk boleh diedit di form: isEditable=1
* Untuk menandakan harus di isi (mandatory)=isNullable=0
* Urutan Tampilan di form: pageNo, sectionNo, columnNo, rowNo, fieldNo
* PrimaryCol: 2: docDate, 3: docNo, 4: docRefNo, 5: ID, 6: Description
### TEXTBOX
* Untuk Sebagai Textbox: colType=11
### PASSWORD
* Untuk Sebagai Password: colType=12, passwordChar=* (default)
### CHECKBOX
* Untuk Sebagai Checkbox: colType=31
### AUTOSUGGEST
* Untuk sebagai Autosuggest Box (Table): colType=32, ComboTable=nama table, ComboFieldKey=primaryKey Field, ComboFieldId=field Id, ComboFieldName=field name
* Untuk sebagai Autosuggest Box (Parameter): colType=32, ComboTable=par(nama par)
* Untuk sebagai Autosuggest Box (Document): colType=32, ComboTable=doc(nama doc), ComboFieldKey=primaryKey Field (jika kosong ambil dari docGUID), ComboFieldId=field Id, ComboFieldName=field name
* Isi ComboTable:
1. Par(code) = akan tampilkan isi parameter, comboFieldKey: <kosong>, comboFieldId: <kosong>, comboFieldDesc: <kosong> atau pilih salah satu dari ParameterValue, ParameterDescription, ParameterValueGUID
2. Active(code, ‘search text’): akan tampilkan seluruh isi document ACTIVE saja
3. Released(code, ‘search text’): akan tampilkan seluruh isi document RELEASED saja
4. [code] = akan tampilkan seluruh isi document ACTIVE/RELEASED saja.
5. View(code)=akan jalankan view dengan format <parentCode>_<code>
6. Script(script)=akan jalankan script dengan yang ada di dalam kurung (proposal)
### TOKENBOX
* Untuk sebagai Token Box (table): colType=33, ComboTable=nama table, ComboFieldKey=primaryKey Field, ComboFieldId=field Id, ComboFieldName=field name
* Untuk sebagai Autosuggest Box (Document): colType=33, ComboTable=doc(nama doc), ComboFieldKey=primaryKey Field (jika kosong ambil dari docGUID), ComboFieldId=field Id, ComboFieldName=field name
* Isi ComboTable:
1. Par(code) = akan tampilkan isi parameter, comboFieldKey: parameterValueGUID, comboFieldId: parValueId, comboFieldDesc: parValueDesc
2. Active(code, ‘search text’): akan tampilkan seluruh isi document ACTIVE saja
3. Released(code, ‘search text’): akan tampilkan seluruh isi document RELEASED saja
4. [code] = akan tampilkan seluruh isi document ACTIVE/RELEASED saja.
### RADIO
* Untuk sebagai Radio Button: colType=34, viewRowType>0
* Untuk sebagai element di dalam radio button, viewRowType sama dengan radio buttonnya, viewRowTypeOrder >0 urutan berdasarkan nomornya
* radioOptions= <radioOptions><radioOption id=”radioNo” fieldName=”fieldname” caption=”caption”> (proposal)
* radioOptions=<id>,<code>,<caption>,<readonly>;<id>,<code>,<caption>,<readonly>;
Readonly: default: 0
Contoh: 1,1,General;2;2,Closing;3,3,Automatic,1; (proposal)
* viewRowType diganti menjadi RadioNo
* viewRowTypeOrder diganti menjadi RadioOrder harus sama dengan id di radioOptions (proposal)
### DATE
* Untuk sebagai Date: colType=41
* Untuk sebagai Time: colType=42
* Untuk sebagai Date Time: colType=43
### MEDIA
* Untuk sebagai Media Attachment: colType=51
### DASHBOARD
* Lihat section Dashboard
### LAYOUT
* ColNumber: 1 left, 2 right (second column), 0 Full Page (seperate section)
### BROWSEFILTER (proposal)
* ComboFilter: 1
* Maka di Browse akan tampil combo untuk menfilter pilihan.
* Hanya untuk colType=32

## Module Info Settings
### CAPABILITY
* Allow<event>: Capability module melakukan kegiatan tertentu seperti: Access, Add, Edit, Delete.
### BUTTON (proposal)
* Button_<event>_before: fungsi javascript tambahan yang dijalankan sebelum default.
* Button_<event>_after: fungsi javascript tambahan yang dijalankan sebelum default.
* Button_<event>_custom: fungsi javascript menggantikan yang dijalankan rutin.
* Button_<event>_caption: caption untuk button
### SCRIPT
* Script_<event>: script procedure seperti save_update_before, save_update_after, save_custom, delete_before
* Script: script untuk membuat module menjadi procedure (type 8) 
### VIEW
* View_<code>: script untuk membuat view yang related dengan module terkait.
* View: script untuk membuat module menjadi view (type: 1, 3, 4, 7)
### INDEX
* Index_<something>
* Unique_<something>
### DOCUMENT NUMBERING
* Isi di InfoKey: DocNo, DocRefNo atau DocId
* Pastikan di column sudah diset PrimaryCol untuk 3, 4 atau 5
* Format: 
1. Year: {yyyy}, {yy}
2. Month: {mm} atau {m} (alfabet) ABC DEF GHI JKL
3. Day: {dd} atau {d} (alfabet) ABCDEFGHIJKLMNOPQRSTUVWXYZabcde
4. Annual Sequence Number: {ccccc}, {cccc}, {ccc} 
5. Monthly Sequence Number: {nnnnn}, {nnnn}, {nnn} 
6. Daily Sequence Number: {xxxxx}, {xxxx}, {xxx} 
* Contoh: 
1. WA{yy}{m}{nnnn}  WA17H0001
2. WA/{yy}/{ccccc} WA/17/00001
3. WA.{yy}{m}{d}-{xxx}  WA.17HN-001
### CHILDKEY dan PARENTKEY
* ChildKey diisi dengan nama Colkey yang diinginkan. Jika tidak diisi, maka akan diambil dengan parentDocGUID
* ParentKey diisi dengan Colkey parent table yang diinginkan. Jika tidak diisi, maka akan diambil dengan docGUID (proposal)
### ORDERFIELD
* Fungsi mengurutkan list di browse. Jika tidak diisi maka browse list akan diurutkan berdasarkan updatedDate DESC
* Infokey: orderField
* infovalue isi nama colkey. Jika lebih dari satu gunakan , jika mau descending gunakan DESC
* Contoh:
moduleid DESC, moduleName
### BROWSEMODE
* 1 – Detail Info
* 2 – Cascade: Detail Module PERTAMA akan ditampilkan (Read Only) (proposal)
* 3 – Edit: Mode Edit di browse, termasuk anak modulenya. (proposal)
### OLDPRIMARY
* Old Primary key dari versi 3.0 
* Berfungsi untuk membantu sp custom agar bisa ter save.
* Saat save, docGUID tersave, oldPrimary juga tersave.
### REPORT
Untuk Report setting yang harus dibuat adalah:
* Allow PDF = 1 (jika mau ada button untuk tampilkan PDF)
* Allow XLS = 1 (jika mau ada button untuk tampilkan XLS)
* Allow CSV = 1 (jika mau ada button untuk tampilkan CSV) (proposal)
* QueryTypeFlag = (hapus) 
* ReportName = <nama DPLX, tanpa extension>
* XLSTitleName = <nama xls>.xls
* QuerySQL = <nama sp> Jika menggunakan custom script, silahkan ikuti petunjuk SETTING MODLINFO bagian SCRIPT.
* DPLX File: pastikan semua sp yang dibuat ada di dalam sp custom di dalam MODLINFO
* DPLX_<variable>: berisi xml dari DPLX. Engine akan meload isi field ini secara langsung tanpa harus meload dari file. (proposal)

## Table Relationship Settings

## Module Status Settings


