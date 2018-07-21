# HOW TO CREATE ALL TRANSACTIONS
* Create in modl a view, name it as you want
* Run gen.createAllTransactionView, get the script
* Create in modlinfo a infokey='view', put the script.
* delete all columns except: docDate, docNo, docRefNo, summary
* Set docDate, docNo, docRefNo with primaryCol 2,3,4
* Set infokey for docDate, docNo, docRefNo, summary, isBrowsable=1
* Rename settingmode=4
* Set themepage=alltrx

That's all