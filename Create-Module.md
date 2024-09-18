# Modules
## MODL Settings
* There are some setting mode of modules: core (0), master (1), strategy (3), transaction (4), report (5), blank (6), view (7)
* For sub module, you have to add Parent Module
* You have to choose database, theme page, module status.
* For view, you have to add at MODLINFO, infokey=view, infovalue="select * from [your table]". You can change the setting mode to 1, 3 or 4, after the actual view created.
* For setting mode 1, 3 and 4, please make sure you choose database [db]_v4
* For report, please refer to [Create Report](./create-report)

## MODLINFO Settings
### FA
* Icon for module. Example: fa-truck

### PAGE AND SECTION (only for children and decendents)
* PageNo = set which tab you want the child located
* SectionNo = set which section you want the child located

### CAPABILITY
* Allow<event>: Capability module melakukan kegiatan tertentu seperti: Access, Add, Edit, Delete. 
* Value untuk transaksi: 1 (requestor only), 3 (requestor dan approver), 4 (requestor, approver dan viewer)
* showDocInfo=1: show form sidebar, =0: show menu

### BUTTONS
* JSON Format: [{url:value1, caption:value2, icon:value3, ...}, {}]
* url: location, gunakan %FIELD% untuk menggunakan field tertentu sebagai bagian dari alamat
* %FIELD% special: %guid%
* onclick: function, gunakan %FIELD% untuk menggunakan field tertentu sebagai bagian dari alamat
* caption: caption and text tip
* state: this button appear only in selected state. Leave it blank for all states. Example: '400,500'
* icon: fa-{icon}
* class: btn-primary, btn-warning, ...
* updateOnly, value:1 = icon akan men-overwrite button default yang ada. 
* NOTE! Jika menggunakan icon yang sama dengan default button, maka default button akan di-overwrite dengan button custom.
* location: browse:10, browse-summary:11, header form:20. Example: location: {10,11,20}

### SCRIPT
* Script_<event>: script procedure seperti save_update_before, save_update_after, save_custom, delete_before
* Script: script untuk membuat module menjadi procedure (type 8) 

### VIEW
* View_<code>: script untuk membuat view yang related dengan module terkait.
* View: script untuk membuat module menjadi view (type: 1, 3, 4, 7)
* view_browse_attr: membuat style berbeda misalnya pemberian warna, bold, dan lainnya. Isi table terdiri dari docguid, fieldname, style

Contoh:

`select docguid, `
		 `'NoMember'FieldName, `
		`case when day(tgllahir)=day(getdate()) and month(tgllahir)=month(getdate())  then 'color:#FF00FF;' --when month(tgllahir)=month(getdate()) then 'color:#FF00FF;' else 'color:black;'`
		`end  style`
	`from doc.mocust`

	`union`
	
	`select docguid,`
	`'CustName' FieldName,`
	`case when isnull(expireddate,0)<getdate() then 'color:red;' else 'color:black;'  end style`
	`from doc.mocust`

### INDEX
* Index_<something>
* Unique_<something>
* format: column=[column list];filter[filter conditions]. Example: column=journaldate,journalno;filter=status>=400

### JS
* js_<something>. 
* Available: function js_savebefore(d) {/*run something*/ return true or false}; function js_saveafter(d) {/*run something*/};
* Soon: function js_savepreview(d) {/*run something*/ return true or false}; function js_executebefore(d) {/*run something*/ return true or false}; function js_executeafter(d) {/*run something*/}; function js_forcebefore(d) {/*run something*/ return true or false}; function js_forceafter(d) {/*run something*/}; function js_deletebefore(d) {/*run something*/ return true or false};

### DOCUMENT NUMBERING
* Isi di InfoKey: DocNo, DocRefNo atau DocId
* Pastikan di column sudah diset PrimaryCol untuk 3, 4 atau 5
* Format: 
1. Year: {yyyy}, {yy}
2. Month: {mm} atau {m} (alfabet) ABC DEF GHI JKL
3. Day: {dd} atau {d} (alfabet) ABCDEFGHIJKLMNOPQRSTUVWXYZabcde
4. Annual Sequence Number: {ccccc}, {cccc}, {ccc} (not yet applied)
5. Monthly Sequence Number: {nnnnn}, {nnnn}, {nnn} 
6. Daily Sequence Number: {xxxxx}, {xxxx}, {xxx} (not yet applied)
7. Branch Code/No: {b}, {bb}: set branchcode in subaccount; {bn}: set branchno in subaccount
8. Var: {v1}, use doctypefield in module info to locate the fieldname, then use doctypecode to map with this format id,val;id,val. example: 1,CNS;2,RCS

* Contoh: 
1. WA{yy}{m}{nnnn}  WA17H0001
2. WA/{yy}/{ccccc} WA/17/00001
3. WA.{yy}{m}{d}-{xxx}  WA.17HN-001
4. WA{v1}{yy}{nnnn} WACNS240001 (see format 8)


### CHILDKEY dan PARENTKEY
* ChildKey diisi dengan nama Colkey yang diinginkan. Jika tidak diisi, maka akan diambil dengan parentDocGUID
* ParentKey diisi dengan Colkey parent table yang diinginkan. Jika tidak diisi, maka akan diambil dengan docGUID

### ORDERFIELD
* Fungsi mengurutkan list di browse. Jika tidak diisi maka browse list akan diurutkan berdasarkan updatedDate DESC
* Infokey: orderField
* infovalue isi nama colkey. Jika lebih dari satu gunakan , jika mau descending gunakan DESC
* Contoh:
moduleid DESC, moduleName

### BROWSEMODE
* detail – Detail Info
* inline: Inline Edit di browse
* cascade: Detail Module PERTAMA akan ditampilkan (Read Only) (proposal)
* tergantung pada themepagenya. format: [page]_child[browsemode]

### BROWSEROWS
* Default nb rows per: default 10

### OLDPRIMARY
* Old Primary key dari versi 3.0 
* Berfungsi untuk membantu sp custom agar bisa ter save.
* Saat save, docGUID tersave, oldPrimary juga tersave.

### ISDISABLED
* Value = 0 atau kosong, Module akan tampil di menu dan dapat digunakan
* Value = 1, Module tidak akan tampil di menu dan tidak dapat digunakan

### DATAFILTER (sebelumnya ShowOneDataOnly)
* Selfcreation: hanya buatan orang tersebut yang akan tampil
* SingleTransaction: hanya satu transaksi draft yang diperbolehkan dibuat, jika belum ada akan ditambahkan, jika sudah ada akan masuk ke transaksi tersebut
* Profile: yang tampil hanya sesuai data user yang login (moduleguid, userguid dan docguid)
* Account: hanya account yang terkait yang dapat tampil
* NewOnly: hanya bisa submit, tidak bisa browse atau edit

### REPORT
Untuk Report setting silahkan lihat lebih detail di [sini](https://github.com/ljcom/operahouse/wiki/create-report).

### EXPORT/IMPORT
Untuk Export/import setting silahkan lihat lebih detail di [sini](https://github.com/ljcom/operahouse/wiki/create-import-export).

### PARTITION
* Partition digunakan khususnya untuk data yang besar dalam satu table sehingga data yang besar dapat terbagi dan lebih ringan. Dapat digunakan untuk melakukan archieving ataupun pembagian category sesuai disain yang dibutuhkan.  
* infokey: partition_<code>
* infovalue: kondisi pemisahan
* Contoh: Infokey: partition_lastyear, infovalue: year(docdate)<year(getdate()), hasilnya: akan dibuatkan table dengan format [table]_lastyear yang difilter sesuai infovalue di atas.
* Pembuatan Partition dilakukan secara manual dengan menggunakan `exec gen.createpartition [code]`
* Scheduling dilakukan manual dengan menjalankan `exec gen.switchpartition`

##All Transactions
* excludeStatistics: table tersebut tidak perlu ditampilkan statisticsnya

### allowShowSummaryColumn (1/0)
* 1 untuk memunculkan Summary pada browse.
* 0 untuk tidak memunculkan Summary pada browse.
## Table Relationship Settings

## Module Status Settings


