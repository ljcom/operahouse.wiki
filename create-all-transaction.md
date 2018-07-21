# HOW TO CREATE ALL TRANSACTIONS
* Create in modl a view, name it as you want
* Run gen.createAllTransactionView, get the script
* Create in modlinfo a infokey='view', put the script.
* Set docDate, docNo, docRefNo with primaryCol 2,3,4
* Set docDate, docNo, docRefNo isBrowsable=1
* Rename settingmode=4
* Set themepage=alltrx

That's all