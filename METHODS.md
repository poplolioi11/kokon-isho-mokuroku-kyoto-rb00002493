# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 2 冊、170 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。左右面各立記錄，依直行右至左。大字題名與著者留在欄文，小字卷數、存佚、引據及跨行夾注依底本層級標明；圈點與紙張缺損如所見保存。逐欄純文字便於檢索，閱讀版附可辨源注。只有背頁透墨、尺標或相鄰面露出的位置標示於影像觀察。

本機古典籍 OCR 對 170 幅執行，167 幅有候選，三幅無候選仍以原圖逐幅辨識並記實況。書名與小註按原圖認讀，尚待定的個別字以缺字符號或欄級說明定位。逐幅評估正面印文、原刻句讀、眉批及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 170 canvases were inspected against the source images with AI assistance. Local NDLOCR produced candidates for 167 of 170 images. The three images without OCR output were checked directly. Uncertain readings in the entries and their annotations are identified by source canvas, face and column.The transcription follows the vertical right-to-left order, with separate records for the two visible faces. Compact bibliographical notes retain their original entry anchors. Reading TXT includes the legible source notes alongside the catalogue entries, while JSON, TSV and TEI preserve their structural relationships. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://rmda.kulib.kyoto-u.ac.jp/item/rb00002493) · [IIIF 1](https://rmda.kulib.kyoto-u.ac.jp/iiif/metadata_manifest/RB00002493/manifest.json)
