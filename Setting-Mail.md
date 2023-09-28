# Mail Profile
* Setup di module mail: Isi Profile Name dan alamat email pengirim
* Pastikan sudah membuat database mail dengan nama profile yang sama

# Mail Action
* Masuk ke dalam module, pilih bagian mail
* Buat baru, isi action yang terkait, pilih status yang terkait, buat Template Emailnya.

# Mail Before
* sebelum mengirimkan email, dapat dijalankan sp_mail_before
* parameter: @hostGUID, @GUID, iscancel
* result: table infokey dan infovalue

# Custom Mail
* Buat Mail Action dengan action = 'EMAIL'
* Untuk sp_custom, tambahkan script: exec gen.mail_creator @hostGUID, @code, @GUID, @action
* Buat job, set jadwal pengiriman sesuai yang dibutuhkan

# Tips
* Pastikan ada parameter MACT, dan MLST
* MACT: DELETE, EXECUTE, FORCE, REOPEN, SAVE, WIPE, EMAIL
* MLST: 0, Draft;100, On Approval;300, Rejected;400, Released;500, Force;999, Deleted
* Token Status dapat lebih dari satu. Isi GUID nya.
* Konten dapat dicustomize menggunakan field yang terkait disertai dengan tanda #. misalnya #customername#, #customerguid[1]#, #customerguid[2]# 
