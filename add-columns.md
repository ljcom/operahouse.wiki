## Column Settings

## Column Info Settings
* Untuk dapat diakses di browse: isBrowsable=1 
* Untuk dapat diakses di form: isViewable=1, 2, 3, 4, 6, 7, 8 (1: new and requestor only, 2: new only, 3: requestor and approver only, 4: requestor/approval/viewer, 6: hanya requestor, 7, hanya approver, 8 hanya viewer). Khusus value 2 di table anak, digunakan untuk kondisi baru dari table anak itu sendiri, bukan parent table. Untuk value lain, selalu mengacu pada status document utama.
* Untuk boleh diedit di form: isEditable=1, 2, 3, 4, 6, 7, 8. Penjelasan sama dengan di isViewable.
* Untuk menandakan harus di isi (mandatory)=isNullable=0
* Urutan Tampilan di form: pageNo, sectionNo, columnNo, rowNo, fieldNo
* PrimaryCol menunjukkan fungsi khusus field tertentu. 1: PrimaryKey, 2: docDate, 3: docNo, 4: docRefNo, 5: ID, 6: Description. Semua tergantung pada themes
* ColAlign berfungsi sebagai text alignment. 0=left, 1=center, 2=right
* ColDigit adalah jumlah digit yang tampil untuk data numeric. Contoh 1=0.0, 2=0.00, 4=0.0000
* ColTitle: Menampilkan judul di setiap column, data yang diambil adalah yang mempunyai urutan lebih atas.
* sectionTitle: Menampilkan judul di setiap section
* pageTitle: Menampilkan judul di setiap page

### TEXTBOX
* Untuk Sebagai Textbox: colType=11
* SuffixCaption menampilkan teks di bawah textbox
* PrefixCaption menampilkan teks di atas textbox
### PASSWORD
* Untuk Sebagai Password: colType=12, passwordChar=* (default)
### TEXT EDITOR
* colType=13 
* EditorSkin: default=(blank)='CKEditor'
* In browse: browseWidth: xxx px (200px as default)
### TEXT AREA
* colType=14
### URL ADDRESS
* Untuk Sebagai Alamat URL: colType=15 
* In browse: browseWidth: xxx px (200px as default)
### HIDDENBOX
* colType=19

### NON FIELD
* ColType=20: Label. Attribute: html (text), class (color)
* ColType=21: Button. Attribute: fa (icon), class (color), js (onclick), preview (run preview), script

### CHECKBOX
* Untuk Sebagai Checkbox: colType=31
### AUTOSUGGEST
* Untuk sebagai Autosuggest Box (Table): colType=32, ComboTable=nama table, ComboFieldKey=primaryKey Field, ComboFieldId=field Id, ComboFieldName=field name
* Untuk sebagai Autosuggest Box (Parameter): colType=32, ComboTable=par(nama par)
* Untuk sebagai Autosuggest Box (Core): colType=32, ComboTable=core(nama core)
* Untuk sebagai Autosuggest Box (Document): colType=32, ComboTable=doc(nama doc), ComboFieldKey=primaryKey Field (jika kosong ambil dari docGUID), ComboFieldId=field Id, ComboFieldName=field name
* Special shortcode untuk ComboFieldId dan ComboFieldName: #combotable# untuk penggunaan fungsi tertentu. Misalnya: convert(nvarchar, #combotable#.tgllahir, 106) 
* Isi ComboTable:
1. Par(code) = akan tampilkan isi parameter, comboFieldKey: <kosong>, comboFieldId: <kosong>, comboFieldDesc: <kosong> atau pilih salah satu dari ParameterValue, ParameterDescription, ParameterValueGUID
2. Active(code, ‘search text’): akan tampilkan seluruh isi document ACTIVE saja
3. Released(code, ‘search text’): akan tampilkan seluruh isi document RELEASED saja
4. [code] = akan tampilkan seluruh isi document ACTIVE/RELEASED saja.
5. View(code)=akan jalankan view dengan format <parentCode>_<code>
6. Script(script)=akan jalankan script dengan yang ada di dalam kurung (proposal)
* ComboWhereField1 dan ComboWhereField2 berfungsi untuk menfilter query dengan kondisi tertentu Dengan bentuk kombinasi AND
* ComboWhereField1Mandatory=0 dan ComboWhereField2Mandatory=0 akan membuat kondisi bersifat optional jika NULL atau kosong
* comboFieldSearch dipakai untuk pencarian tapi tidak tampil di list combo
### TOKENBOX
* Untuk sebagai Token Box (table): colType=33, ComboTable=nama table, ComboFieldKey=primaryKey Field, ComboFieldId=field Id, ComboFieldName=field name
* Untuk sebagai Autosuggest Box (Document): colType=33, ComboTable=doc(nama doc), ComboFieldKey=primaryKey Field (jika kosong ambil dari docGUID), ComboFieldId=field Id, ComboFieldName=field name
* Isi ComboTable:
1. Par(code) = akan tampilkan isi parameter, comboFieldKey: parameterValueGUID, comboFieldId: parValueId, comboFieldDesc: parValueDesc
2. Active(code, ‘search text’): akan tampilkan seluruh isi document ACTIVE saja
3. Released(code, ‘search text’): akan tampilkan seluruh isi document RELEASED saja
4. [code] = akan tampilkan seluruh isi document ACTIVE/RELEASED saja.
### RADIO
* Untuk sebagai Radio Button: colType=34, radioNo>0
* Untuk sebagai element di dalam radio button, radioNo sama dengan radio buttonnya, radioOrder>0 urutan berdasarkan nomornya
* radioOptions=`<radioOptions><radioOption id=”radioNo” fieldName=”fieldname” caption=”caption”>` 
* radioOptions=`<id>,<code>,<caption>,<readonly>;<id>,<code>,<caption>,<readonly>;`
Readonly: default: 0
Contoh: 1,1,General;2;2,Closing;3,3,Automatic,1
* Notes: viewRowType diganti menjadi RadioNo
* Notes: viewRowTypeOrder/radioType diganti menjadi RadioOrder harus sama dengan id di radioOptions 
### DATE
* Untuk sebagai Date: colType=41
* Untuk sebagai Time: colType=42
* Untuk sebagai Date Time: colType=43
* Untuk sebagai Month Year Only: colType=44 (mm/01/yyyy)
* Untuk sebagai Year Only: colType=45 (01/01/yyyy)

### MEDIA
* Untuk sebagai Media Attachment: colType=51
* Untuk sebagai Media Image Profile: colType=52. Pastikan pageno=10, sectionNo=1, colNo=1, rowNo=1 (tidak boleh ada yang sama)
* Untuk sebagai Media Image: colType=53 (saat view bukan browse)
* Untuk sebagai Signature Vector: colType=54
* Untuk sebagai Map Get Current Location: colType=56. Result dalam bentuk JSON: lat dan lng
* Untuk sebagai Map Set Current Location: colType=57. Result dalam bentuk JSON: lat dan lng
### DASHBOARD
* Lihat section Dashboard
### LAYOUT
* ColNumber: 1 left, 2 right (second column), 0 Full Page (seperate section)
### COMBOFILTER
* ComboFilter: 1
* Maka di Browse akan tampil combo untuk menfilter pilihan.
* Hanya untuk colType=32

### FORMULA
* membuat column automatic menghitung dari perhitungan column lain. 
* CONTOH: (qty*price), 
* dapat juga berupa subquery (select sum(amount) from doc.taCASHISKU x where x.parentdocguid=tacashisku.docguid)

### isParentKey
* Sudah tidak dipakai!
* Silahkan lihat childKey dan parentKey di modlinfo