# HOW TO CREATE ALL TRANSACTIONS
* Create in modl a view, name it as you want
* Run gen.createAllTransactionView, get the script
* Create in modlinfo a infokey='view', put the script.
* delete all columns except: docDate, docNo, docRefNo, summary
* Set docDate, docNo, docRefNo with primaryCol 2,3,4
* Set infokey for docDate, docNo, docRefNo, summary, isBrowsable=1
* Rename settingmode=4
* Buat button custom. Contoh sebagai berikut: [{url:"?code=%moduleId%&guid=%guid%", caption:"view", icon:"fa-pencil"}, {url:"javascript:rejectPopup('%moduleId%', '%guid%', 'force', '1', 10)",caption:"view", icon:"fa-times"}, {url:"javascript:btn_function('%moduleId%', '%guid%', 'execute', '1', 10)",caption:"view", icon:"fa-check"}]

That's all