# Mail Profile
* Setup di module mail: Isi Profile Name dan alamat email pengirim
* Pastikan sudah membuat database mail dengan nama profile yang sama

# Mail Action
* Masuk ke dalam module, pilih bagian mail
* Buat baru, isi action yang terkait, pilih status yang terkait, buat Template Emailnya.

# Custom Mail
* Buat Mail Action dengan action = 'custom'
* Buat sp_custom, tambahkan script: exec gen.mail_creator @hostGUID, @code, @GUID, @action
* Buat job, set jadwal pengiriman sesuai yang dibutuhkan
