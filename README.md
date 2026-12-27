# 《遠西醫範眼篇譯》（宇田川玄真譯，千葉大學附屬圖書館亥鼻分館，國書 300054653） / Ensei ihan ganpen yaku — A Japanese Translation on the Eye with a Key to Illustrations

《遠西醫範眼篇譯》是千葉大學附屬圖書館亥鼻分館藏的日本眼科譯本，卷首署「宇田川玄真 譯」。正文以漢字和片假名敘述視神經、眼瞼及眼球構造，後段以字母和數字逐項說明圖中所指。這些標記可供對照醫學圖說、譯語和日本蘭學文獻。

一冊 67 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Ensei ihan ganpen yaku is a Japanese translation on the eye held at the Inohana Branch of Chiba University Library. The opening credits Udagawa Genshin as translator. The text combines kanji and katakana to discuss the optic nerve, eyelids and structure of the eye. A key with letters and numbers provides evidence for the study of medical illustration, translation and Dutch learning in Japan.

All 67 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054653-ensei-ihan-ganpen-yaku/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054653) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054653/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054653-ensei-ihan-ganpen-yaku)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[分幅文字](reading.txt)　[無幅號文字 · One line per column](continuous.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

千葉大學附屬圖書館亥鼻分館藏，館號 60639，DIG-CBUL-10253。抄寫年待考。全冊 67 幅，001 是攝影卡，002 與 067 為書衣。003L01 為書題，003L02 署宇田川玄真譯。056L03 為篇尾題，056L04 至 065 為圖說，066R01 為尾題。卷首與卷尾的題名有別，詳見下方書誌說明。

先讀右面 R，再讀左面 L，面內各欄由右向左，欄內由上而下。兩個文字版本共用 1468 個實欄。〔 〕標小字與夾注，雙行作〔右｜左〕。〖 〗為暫讀，□ 為未辨。原有假名、合字、圈點及圖說標記均隨欄保留。 「ヿ」與「𪜈」等合字依錄文保存，字形顯示取決於字型。閱讀本逐欄起行，不加現代標點。PDF 頁首連至原圖，長幅分頁。

- [圖說逐欄索引](figure-key.tsv) 依原欄序收 223 欄，保留跨欄銜接的字母和數字。未從別本補圖或重排圖號。
- [眉註檢索](marginalia.tsv) 可按幅號連回原圖。layout 列版面觀察到的眉註位置，frame 保留相關幅註全文，annotation 收含書眉等位置詞的註記。幅註可能同時涉及左右兩面，不據此推定某側的眉註內容。檢索範圍亦可另查 [幅註](frames.tsv) 與 [欄註](annotations.tsv)。
- [欄位對照](column-regions.tsv) 以幅號、面別及 observed_index 對應[版面索引](regions.tsv) 中的實欄。全冊 2037 個區塊。欄框可能重疊，印記、透字與眉註不重複計欄。

第 003 画像の左面に書名と訳者名があります。図の説明は 056L04 から 065 まで、尾題は 066R01 です。原文の仮名、合字、圏点と割注を残し、一行ずつ順に収録しました。

The title and translator appear on 003L. The figure key runs from 056L04 through frame 065 and the end title is at 066R01. Read the right side first, each side from right to left and each column from top to bottom. Both editions preserve kana, ligatures, punctuation, paired notes and figure labels. The figure index follows the source columns. The marginalia index distinguishes location evidence, full frame notes and comments selected by margin terms. The PDF links each page to its source image.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 列 206 段欄內成對的〔 〕，包括小標題、夾注及小字。夾注及假名保留原錄。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。
- This index covers paired brackets within a column, including short headings and annotations. Interlinear notes and kana retain their original readings. The offsets include the brackets and count Unicode code points from zero with an exclusive end. Nested notes have greater depth. Column positions do not specify individual glyph coordinates.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標欄內成對的〔 〕、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 280 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 275 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054653-ensei-ihan-ganpen-yaku/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。按幅、面、直欄轉錄，保留漢字、片假名、原書圈點和圖說字母。小字與眉註另記，透字不併入正文。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription follows each opening, side and column and retains kanji, katakana, circles and figure labels. Smaller script and marginalia are distinguished from body text. Show-through is excluded.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，館號 60639，DIG-CBUL-10253。原圖第 003 幅題「遠西毉範眼篇譯圖譜校訂」，第 066 幅末題「遠西毉範眼篇　図譜校訂畢」。館目用短題，署名玄真與館目榛齋指同一人。抄寫年待考。本冊有圖說，未見獨立圖版，不從相近書名本補圖或補文。</p><p>Chiba University Library, Inohana Branch, shelf number 60639, DIG-CBUL-10253. The title in frame 003 includes 譯圖譜校訂. The end title in frame 066 omits 譯. The catalogue uses a shorter title and the name Shinsai for Genshin. The date of this copy remains undetermined. The sequence includes a key but no separate plates were located. No plates or text have been supplied from other copies.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《遠西醫範眼篇譯》（宇田川玄真譯，千葉大學附屬圖書館亥鼻分館，國書 300054653） / Ensei ihan ganpen yaku — A Japanese Translation on the Eye with a Key to Illustrations*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054653-ensei-ihan-ganpen-yaku/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054653-ensei-ihan-ganpen-yaku/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
