# SETTING WIDGET
* Widget dapat dibuat di ?code=widg
* Pastikan id nya unique
* Buat script di dalam sqlstr atau procedure di dalam modlinfo
* smallBox: Hasil procedure harus dalam bentuk xml dengan format: `<sqroot><result>x</result></sqroot>`
* graphBox: Hasil procedure harus dalam bentuk xml dengan format: `<sqroot>
  <result>
    <type>line</type>
      <label>["1", "2", "3", "4", "5", "6", "7", "8", "9", "10", "11",  "12", "13", "14", "15", "16", "17", "18", "19", "20", "21", "22", "23", "24", "25", "26", "27", "28", "29", "30", "31"]</label>
    <dataset>[{
		"label": "Attendance August 2017",
		"borderColor": "rgb(255, 99, 132)",
		"data": [14, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 11, 18, 6, 0, 2, 0, 0, 0, 0, 0, 0]		}]
                  </dataset>
                </result>
              </sqroot>`

# SETTING MODL
* Dashboard dibuat sebagai module menggunakan theme Dashboard
# SETTING MODLCOLM
* Widget di dalam dashboard dimasukkan sebagai columns
# SETTING MODLCOLMINFO
* Widget membutuhkan: isWidget=1, widgetType=(lihat tipenya, case sensitive), widgetNo sebagai urutan
* widgetType ada beberapa jenis:
1. smallBox: Small Box (menampilkan 1 angka saat ini)
2. graphTab: Graph Tab (menampilkan graph, dapat ditumpuk dalam beberapa tab) (proposal)
3. graphFrame: Graph Frame (menampilkan satu graph utama dan dua-tiga graph pendukung) (proposal)
4. chatBox: Chat Box (proposal)
5. todoBox: To Do Box (proposal)
5. taskBox: Task Box (proposal)
* Layout: page, sectionNo, columnsNo, rowNo, fieldNo harus di isi
* ColWidth harus di isi 1-12. Default (12)
* Setting khusus graphBox:
1. widgetCaption dipakai untuk tab caption
2. Untuk tab kedua dapat disetting dengan menyamakan widgetNo, Pageno, SectionNo, ColNo dan RowNo
3. fieldNo harus berbeda. FieldNo=1 adalah yang akan tampil secara default.
# SETTING MODLINFO
* widget procedure dapat dibuat di dalam procedure menggunakan script_<pilihan_nama>
* Buat harus menggunakan parameter `create procedure doc.<namamodl>_<pilihan_nama> @hostGUID uniqueidentifier, @sqlfilter nvarchar(max)`
