# 第 1 週：一頁晶圓製程全流程圖

## 目標
從矽晶圓到出貨，把整條半導體製造流程整理成一頁，每一站都能說出「目的、輸入、輸出、關鍵參數」。

## 全流程圖

![一頁晶圓製程全流程圖](figures/wafer_process_flow.png)

完整 A4 版：[wafer_process_flow.pdf](figures/wafer_process_flow.pdf)

主線：IC 設計／光罩 → 矽晶圓製備 → 晶圓廠迴圈（清洗、氧化／沉積、微影、蝕刻、摻雜、CMP、量測，重複數十層）→ WAT → CP → 封裝 → FT → 出貨／可靠度。

## 每一站的目的、輸入與輸出

| # | Step | 目的 | Input | Output | 關鍵參數／量測 |
|---|---|---|---|---|---|
| 0 | IC 設計／光罩 | 定義電路與每層圖案 | 規格、電路設計 | 光罩（reticle／mask） | 設計規則、層數；不進 fab 但為流程起點 |
| 1 | 矽晶圓製備 | 把多晶矽變成單晶拋光晶圓 | 電子級多晶矽、種晶、摻雜劑 | prime wafer（p／n 型、單晶、鏡面） | 直徑、厚度（300 mm 約 775 µm）、結晶方向、電阻率、平坦度、微粒 |
| 2 | 晶圓廠主迴圈 | 做出電晶體（FEOL）、接觸（MOL）、金屬互連（BEOL）與保護層 | 晶圓、光罩、化學品、氣體、靶材、電力 | 完成元件與互連的晶圓（wafer out） | 光罩層數、每層 CD／overlay／膜厚／缺陷；WAT 規格 |
| 2a | 清洗 Cleaning | 去除有機物、微粒、金屬離子、自然氧化層 | 晶圓、SC-1／SC-2／稀 HF、DI 水 | 潔淨表面 | 微粒數、金屬污染、表面粗糙度、蝕刻損失 |
| 2b | 氧化／薄膜沉積 Oxidation／Deposition | 長絕緣層、閘極氧化層、導電層、阻擋層 | 清洗後晶圓、O₂／H₂O、前驅氣體、靶材 | SiO₂、SiN、多晶矽、金屬、barrier、epi 薄膜 | 厚度、均勻度、階梯覆蓋、應力、折射率、C_ox（= ε_ox／t_ox） |
| 2c | 微影 Photolithography | 把光罩圖案轉到光阻，定義每層圖形 | 晶圓、光阻、光罩、顯影液 | 圖案化光阻（蝕刻／佈植的遮罩） | CD、overlay、曝光劑量、焦距、光阻側壁、缺陷 |
| 2d | 蝕刻 Etching | 把未被光阻保護的薄膜移除，圖案轉到薄膜 | 圖案化光阻（或硬遮罩）、電漿氣體／蝕刻液 | 完成圖案的薄膜 | 蝕刻率、選擇比、方向性（側壁角）、CD bias、均勻度、終點 |
| 2e | 摻雜：離子佈植＋退火 | 精確加入摻雜物並活化，形成 well／LDD／S／D | 遮罩、離子（B、P、As 等）、退火熱源 | 活化且位置正確的摻雜區 | 物種、能量 keV、劑量 ions/cm²、tilt、Rs、Xj、活化率 |
| 2f | CMP | 平坦化表面，利於後續微影與多層堆疊 | 晶圓、slurry、拋光墊 | 平坦表面（STI／ILD／Cu） | 移除率、均勻度、dishing、erosion、刮痕、微粒 |
| 2g | 量測／檢測 Metrology & Inspection | 每步監控尺寸、膜厚、對準與缺陷；異常 hold lot | 晶圓、量測程式 | CD／overlay／厚度數據、缺陷座標、SPC 圖 | CD-SEM、OCD、薄膜量測、overlay、缺陷密度／尺寸；規格內外 |
| 3 | WAT（晶圓允收測試／PCM） | 用切割道測試鍵確認製程電參數 | 晶圓測試鍵、WAT 測試程式、探針台 | Vt、Idsat、Ioff、Rs、Rc、接面漏電、Vbd；SPC 資料 | 與 spec 比對、Cpk、hold／disposition；**測參數，不是測產品功能** |
| 4 | CP／wafer probe（晶圓針測） | 封裝前篩選每顆 die 的電性好壞 | 晶圓、探針卡（probe card）、測試機（tester）、測試程式 | wafer map、bin、good／bad die、CP yield | CP yield、bin 分布、絕緣／短路、contact resistance、測試溫度 |
| 5 | 封裝 Assembly | 保護 die、提供電氣接點與散熱 | 晶圓、基板／導線架、樹脂、金／銅線或凸塊 | 封裝完成品（QFN、BGA、FCBGA…） | 背磨厚度、黏晶空洞、打線拉力、剪力、封模空洞、warpage、MSL |
| 6 | FT 成品測試 | 出貨前確認封裝品 DC／AC／功能／時序 | 封裝品、ATE、負載板、測試座、測試程式 | 分 bin 成品、FT yield、DPPM | 測試涵蓋率、guardband、測試時間、測試溫度、bin |
| 7 | 出貨／可靠度（抽樣） | 保護產品並確認壽命與耐受度 | 成品、乾燥包材 | 出貨、可靠度報告 | MSL、乾烤、HTOL、TC、HAST、ESD／latch-up（依產品規範） |

註：這是理解用的通用流程，不是任何公司的實際製程；實際順序、層數與參數依產品和晶圓廠而不同。

## 學到的重點
1. 晶圓廠的核心是同一組單元製程重複數十層：FEOL 做電晶體、MOL 做接觸、BEOL 做金屬互連。
2. 每一站後都有量測與檢測，異常就扣貨（hold lot），這是第 2 週 SPC 的起點。
3. WAT 測的是製程電參數（Vt、Idsat、Rs），CP 和 FT 測的是產品好壞，三者的目的不同。

## 參考資料
- ASML, Six crucial steps in semiconductor manufacturing
- Electronics Tutorials, PN Junction Theory
