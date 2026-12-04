# 全端 IoT、嵌入式硬體與 AI 自動化工程專案紀錄

> **English Version**: **[Click here for the English Project Archive (`README_EN.md`) ->](README_EN.md)**

本專案彙整全端 IoT 系統架構、嵌入式硬體／BSP 開發、多協定通訊閘道與 AI 自動化影音處理等工程儲存庫連結，並收錄 **44 項**對應之硬體產品、案場實裝、智慧宅控制與系統營運數據紀錄。

---

## 技術儲存庫一覽

| 系統類別 | 儲存庫名稱 | 核心技術與功能說明 |
| :--- | :--- | :--- |
| **IoT 硬體與 BSP** | [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | 80×80 mm 四層板 PCB 設計（TPS2376 PoE PD、F0505S 隔離電源、ESP32 + CC2652P Zigbee、LAN8720A RMII）與完整 Gerber／BOM／CPL／STEP 製造輸出 |
| **IoT 硬體與 BSP** | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | 嵌入式 Linux 7 吋智慧室內機 BSP（Nuvoton N32926 ARM926、32 MB SPI NOR 分割區組態、USB Gadget 與 Wi-Fi 熱點設定） |
| **多協定閘道與控制** | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | Node-RED 多協定 IoT 橋接架構，整合 Modbus TCP／RTU、RS-485 智慧電表、USB HID 儲值機、TCP、SMTP 與 MQTT 裝置狀態同步 |
| **門禁與語音系統** | [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | 嵌入式門禁終端機 HTTP Webhook 事件接收、設備離線心跳偵測、MQTT 事件轉發與 WebSocket 即時監控管理介面 |
| **門禁與語音系統** | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast) | Node-RED + PJSUA 工廠 VoIP／SIP 自動接聽廣播、定時排程播音與來電門禁繼電器連動系統 |
| **全端中控網頁平台** | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | 動態 JSON 版面組態引擎與 REST API／MQTT 雙向驅動之智慧家庭跨裝置網頁控制台 |
| **AI 與自動化工程** | [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio) | Python AI 語音轉字幕、專有名詞雙語詞庫翻譯、語意精華分析、振假名（Furigana）與 ASS/FFmpeg 壓製工具組 |
| **系統工具（開源）** | [PrivacyShield-windows](https://github.com/knworker/PrivacyShield-windows) | Windows 輕量級即時螢幕隱私遮蔽與防窺工具 |
| **影音處理（開源）** | [fps-up-VapourSynth-RIFE](https://github.com/knworker/fps-up-VapourSynth-RIFE) | 基於 VapourSynth 與 RIFE 光流補幀演算法之 Windows 即時高幀率影像處理腳本 |

---

## 專案開發與現場實景紀錄（44 項）

以下依據六大主題收錄共 **44 張** 硬體產品展示、系統部署、智慧宅案場與營運數據畫面：

### 一、IoT 終端產品與系統架構展示（4 項）

> 對應儲存庫：[poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) ｜ [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![產品系統展示間總覽](assets/01-hardware/hw_02_showroom_overview.jpg)<br/>**1. 產品系統展示間總覽**：完整陳列全屋智慧中控室內機、門口機與多款 Zigbee 終端感測器。 | ![智慧室內機與門口對講終端](assets/01-hardware/hw_03_intercom_panel_display.jpg)<br/>**2. 對講與室內機整合展示組**：現場串接金屬按鍵門口機、壁掛觸控中控屏與聲光報警連動裝置。 | ![Zigbee 全系列產品線](assets/01-hardware/hw_04_iot_product_lineup.jpg)<br/>**3. 全系列 IoT 終端產品矩陣**：涵蓋情境開關、門磁、紅外線萬用遙控器、雙向繼電器與安防緊急按鈕。 |
| ![窗簾馬達與CT電力感測套件](assets/01-hardware/hw_05_sensors_curtain_kit.jpg)<br/>**4. 感測與電動致動套件**：電動開合簾馬達、比流器（CT）用電偵測模組與多路智慧開關模組。 | | |

---

### 二、智慧門禁系統、嵌入式室內機與鐵捲門整合（7 項）

> 對應儲存庫：[face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) ｜ [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) ｜ [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast)

| | | |
| :---: | :---: | :---: |
| ![人臉辨識門禁終端機](assets/02-access-panel/panel_01_face_access_terminal.jpg)<br/>**5. 人臉辨識門禁終端部署**：入口雙鏡頭人臉辨識門禁機現場掛牆安裝，即時顯示識別介面與開門連動狀態。 | ![壁掛觸控中控與智慧遙控器](assets/02-access-panel/panel_02_wall_tablet_switches.jpg)<br/>**6. 室內機與智慧遙控整合**：壁掛平板中控搭配智慧遙控器配置。 | ![室內機即時監控攝影機畫面](assets/02-access-panel/panel_03_indoor_panel_camera_ui.jpg)<br/>**7. 室內機影像監控介面**：壁掛終端即時串流顯示車庫與出入口攝影機畫面。 |
| ![智慧電子門鎖現場安裝](assets/02-access-panel/panel_04_smart_door_lock.jpg)<br/>**8. 智慧指紋密碼電子鎖**：整合指紋、感應卡、密碼及 IoT 遠端事件回報之玄關安全門鎖實裝。 | ![電動鐵捲門智慧控制器](assets/02-access-panel/panel_05_roller_shutter_controller.jpg)<br/>**9. 電動鐵捲門物聯網控制箱**：雙聯電動捲門機橋接壁掛智慧開關盒，支援 App 與遠端啟閉狀態回傳。 | ![智慧宅觸控中控與對講機](assets/02-access-panel/panel_06_wall_touch_panel_intercom.jpg)<br/>**10. 智慧宅中控與對講機**：整合全屋設備控制、安防警報與視訊對講功能之壁掛觸控終端。 |
| ![智慧宅室內控制終端](assets/02-access-panel/panel_07_residential_wall_panel.jpg)<br/>**11. 智慧宅室內控制端點**：配置於住宅起居空間，整合燈光與居家情境控制。 | | |

---

### 三、智慧出租套房：RS-485 智慧電表、自動儲值與自助烘衣系統（6 項）

> 對應儲存庫：[smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) ｜ [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller)

| | | |
| :---: | :---: | :---: |
| ![智慧電表集中箱配線實拍](assets/03-smart-rental/rental_01_smart_meter_box.jpg)<br/>**12. 單層智慧電表與繼電器箱**：6 組單相 RS-485 數位電表搭配高功率繼電器與無線控制盒，進行分房計費與超載保護。 | ![多迴路遠端計費電表總盤](assets/03-smart-rental/rental_02_smart_meter_panel_full.jpg)<br/>**13. 多樓層集中配電盤系統整合**：雙排大型集中電表總盤配合匯流排與電磁開關，將總電力負載與個別租戶讀數透過 MQTT 匯入雲端。 | ![公共走廊全自動儲值機實裝](assets/03-smart-rental/rental_03_kiosk_hallway_install.jpg)<br/>**14. 公共走廊自動儲值機安裝實景**：租賃集合住宅梯廳安裝自動儲值終端機，提供全天候自助收費服務。 |
| ![全自動儲值機介面特寫](assets/03-smart-rental/rental_04_auto_topup_kiosk.jpg)<br/>**15. 全自動 RFID 紙鈔儲值終端**：整合紙鈔辨識器、RFID 感應與 12864 點陣螢幕顯示，支援租客自助儲值扣繳電費與烘衣費用。 | ![全自動烘衣機智慧 RFID 計時模組](assets/03-smart-rental/rental_05_dryer_iot_rfid_module.jpg)<br/>**16. 全自動烘衣機 IoT 感應計費模組**：自主研發 RFID 感應控電單元與計時顯示模組，依實際使用秒數自動扣款。 | ![商用自助烘衣機整合](assets/03-smart-rental/rental_06_self_service_dryer.jpg)<br/>**17. 商用自助烘衣設備改裝現場**：於商用烘衣設備頂部加裝連網計費控制盒並投入實際營運。 |

---

### 四、智慧住宅情境燈光與影音系統實績（12 項）

> 對應儲存庫：[smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) ｜ [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![RGB 雕花燈鏡玄關控制](assets/04-smart-home/home_01_rgb_mirror_lighting.jpg)<br/>**18. 迎賓鏡框 RGB 漸層燈控實景**：客製鏡框線性色彩變換，連動玄關自動感應與情境模式切換。 | ![視聽娛樂室七彩天花燈帶](assets/04-smart-home/home_02_ktv_rgb_ceiling_1.jpg)<br/>**19. 私人視聽空間全域燈帶調光**：天花層板 RGB DMX/PWM 調光整合，一鍵切換觀影或聚會燈光場景。 | ![智慧家庭 App 手機情境切換](assets/04-smart-home/home_03_mobile_scene_control_ui.jpg)<br/>**20. 手機中控 App 一鍵情境連動**：現場觸控面板即時控制全區電源、音響設備與「彩虹漸變燈」情境。 |
| ![視聽娛樂室影音劇院場景](assets/04-smart-home/home_04_ktv_rgb_ceiling_2.jpg)<br/>**21. 影音劇院燈光與音響整合實績**：整合大型顯示器、環繞音響與多迴路情境燈控之完整娛樂空間。 | ![大理石客廳藍光情境](assets/04-smart-home/home_05_living_scene_blue.jpg)<br/>**22. 大理石客廳情境切換（酷藍模式）**：透過智慧調光系統切換整體接待空間色溫氛圍。 | ![大理石客廳暖光會客情境](assets/04-smart-home/home_06_living_scene_warm.jpg)<br/>**23. 大理石客廳情境切換（暖白會客模式）**：同一空間快速切換為明亮溫馨之日常會客照明。 |
| ![挑高客廳智慧照明](assets/04-smart-home/home_07_loft_living_lighting.jpg)<br/>**24. 挑高別墅客廳全域燈控**：軌道燈、嵌燈與間接照明分區編組調控，整合電動窗簾及門禁介面。 | ![超短焦雷射電視家庭劇院](assets/04-smart-home/home_08_laser_projector_theater.jpg)<br/>**25. 120 吋抗光幕家庭劇院系統**：整合超短焦雷射投影電視、電動滑軌自動收闔機構與紅外／網路聯動控制，實現場景化一鍵觀影體驗。 | ![開放式餐廚區智慧吊燈控電 1](assets/04-smart-home/home_09_loft_kitchen_1.jpg)<br/>**26. 中島餐廚空間分區燈光與家電整合**：於配線階段規劃智慧開關控制各組餐廚照明。 |
| ![開放式餐廚區夜間照明實景](assets/04-smart-home/home_10_loft_kitchen_2.jpg)<br/>**27. 餐桌線燈與庭院連動實景**：室內主照明與戶外庭院景觀燈具統一納入自動化排程控制。 | ![現代簡約客廳與大面開窗](assets/04-smart-home/home_11_modern_living_curtain.jpg)<br/>**28. 住宅客廳線性間接照明**：預先規劃雙層天花迴路與對外採光窗簾電動預留點位，現場整潔佈線。 | ![植生牆與休閒會客廳燈控實景](assets/04-smart-home/home_12_moss_wall_lounge.jpg)<br/>**29. 植生牆會客廳實績**：結合感應式門禁、自動換氣與重點投射照明之接待空間。 |

---

### 五、智慧透天宅與獨棟案場實景（8 項）

> 對應儲存庫：[smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) ｜ [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![透天智慧宅室內中控空間](assets/05-smart-residence/res_01_townhouse_stair_interior.jpg)<br/>**30. 透天智慧宅室內中控佈署空間**：全棟導入分區智慧照明與門口對講系統，於配線階段即完成弱電整合。 | ![獨棟透天智慧宅外觀](assets/05-smart-residence/res_02_townhouse_exterior.jpg)<br/>**31. 獨棟智慧宅案場外觀**：整合智慧車庫鐵捲門控制、門口對講終端與全戶自動化安防網路。 | ![客廳落地窗與中庭植栽場景](assets/05-smart-residence/res_03_courtyard_view_indoor.jpg)<br/>**32. 智慧宅天井中庭自動環境連動**：整合中庭景觀自動灌溉與定時夜景照明。 |
| ![二樓露台景觀綠化自動灑水實景](assets/05-smart-residence/res_04_balcony_garden_top.jpg)<br/>**33. 露台景觀自動灑水與外圍燈控案場**：戶外植栽區配置電磁閥定時澆灌與外圍照明連動機制。 | ![住宅門廳智慧燈控與門禁](assets/05-smart-residence/res_05_marble_lobby_lighting.jpg)<br/>**34. 住宅迎賓門廳智慧照明與門禁區**：於入口大廳配置分區照明群控與門禁集中管理架構。 | ![天井庭園植栽與自動夜間照明](assets/05-smart-residence/res_06_courtyard_garden_view.jpg)<br/>**35. 透天宅中庭景觀自動照明場景**：戶外景觀燈具依日落時程自動啟閉。 |
| ![頂樓露台景觀與夜景排程照明](assets/05-smart-residence/res_07_rooftop_terrace_pergola.jpg)<br/>**36. 頂樓露台戶外照明與排程控制區**：將頂樓休閒區燈光及感測設備納入全屋 Gateway 統一控管。 | ![現代獨棟智慧住宅案場外觀](assets/05-smart-residence/res_08_stone_facade_townhouse.jpg)<br/>**37. 獨棟智慧住宅社區案場外觀**：建置車庫電動門禁、戶外監視對講與跨樓層多路燈控／空調自動化系統。 | |

---

### 六、AI 自動化影音管線與頻道營運紀錄（7 項）

> 對應儲存庫：[ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio)

| | | |
| :---: | :---: | :---: |
| ![28 天流量數據總覽](assets/06-ai-youtube/ai_01_analytics_28d_overview.jpg)<br/>**38. 28 天流量總覽數據**：過去 28 天累計 **196,917 次觀看**、**1.1 萬觀看時數**、**+2,032 訂閱增長**。 | ![熱門內容前十名數據排行](assets/06-ai-youtube/ai_02_analytics_top_videos.jpg)<br/>**39. 熱門影片數據排行（前 10 名）**：單支自動化處理影片觀看次數最高達 **34,282 次**、平均觀看比例達 **30%–48%**。 | ![後台主頁數據快照（前期）](assets/06-ai-youtube/ai_03_studio_dashboard_phase1.jpg)<br/>**40. 後台數據快照（前期）**：頻道訂閱數達 **4,332 人**並具備會員營利資格；最新影片點閱率 **7.7%**、觀看 **1,508 次**。 |
| ![後台主頁成長對比快照](assets/06-ai-youtube/ai_04_studio_dashboard_phase2.jpg)<br/>**41. 後台成長對比快照**：兩日內訂閱人數成長至 **4,423 人**，單支影片觀看升至 **7,128 次**、平均觀看時間 **4:06**。 | ![頻道最新訂閱人數統計](assets/06-ai-youtube/ai_05_studio_dashboard_latest.jpg)<br/>**42. 頻道累計訂閱統計**：累計訂閱人數達 **4,538 人**，自動化雙語處理流程穩定運行於實際營運環境。 | ![頻道內容批次產出與營利狀態表](assets/06-ai-youtube/ai_06_videos_batch_production.jpg)<br/>**43. 批次上架清單與發布統計**：共累積 **97 支**處理完成之影音項目，多數維持 **100.0%** 喜歡比例。 |
| ![熱門影片觀看次數彙整](assets/06-ai-youtube/ai_07_channel_popular_stats.jpg)<br/>**44. 熱門影音長期觀看表現**：前五名長尾累計觀看數分別達 **4.5 萬、3.5 萬、3.4 萬、2.9 萬與 1.5 萬次**。 | | |
