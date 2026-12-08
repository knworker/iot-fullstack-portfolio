# IoT 系統整合、嵌入式硬體與自動化專案紀錄

[English Version](README_EN.md)

這裡整理了過去經手的 IoT 系統、嵌入式硬體／BSP、通訊閘道與影音自動化專案，以及現場實拍、系統畫面和情境連動實測影片。

---

## 專案儲存庫

| 類別 | 儲存庫 | 內容說明 |
| :--- | :--- | :--- |
| **IoT 硬體與 BSP** | [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | 80×80 mm 四層板 PCB（TPS2376 PoE PD、F0505S 隔離電源、ESP32 + CC2652P Zigbee、LAN8720A RMII），含 Gerber、BOM、CPL 與 STEP 檔 |
| **IoT 硬體與 BSP** | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | 嵌入式 Linux 7 吋智慧室內機 BSP（Nuvoton N32926 ARM926、32 MB SPI NOR 分割區、USB Gadget 與 Wi-Fi 熱點設定） |
| **多協定閘道與控制** | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | 用 Node-RED 串接 Modbus TCP／RTU、RS-485 智慧電表、USB HID 儲值機、TCP、SMTP 與 MQTT 裝置狀態同步 |
| **門禁與語音系統** | [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | 接收門禁機 HTTP Webhook 事件、偵測設備離線心跳、轉發 MQTT 與 WebSocket 即時監控 |
| **門禁與語音系統** | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast) | Node-RED + PJSUA 工廠 VoIP／SIP 自動接聽廣播、定時播音與來電開門繼電器控制 |
| **網頁中控系統** | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | 以動態 JSON 設定版面的智慧家庭網頁控制台，透過 REST API 與 MQTT 雙向控制設備 |
| **AI 與自動化工具** | [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio) | Python 語音轉字幕、專有名詞雙語詞庫翻譯、語意剪輯分析、振假名（Furigana）與 ASS/FFmpeg 壓片工具 |
| **影音處理（開源）** | [fps-up-VapourSynth-RIFE](https://github.com/knworker/fps-up-VapourSynth-RIFE) | 基於 VapourSynth 與 RIFE 光流補幀的 Windows 即時高幀率播放腳本 |

---

## 現場實拍與系統畫面

### 一、IoT 終端設備與展示架

> 相關專案：[poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) ｜ [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![產品系統展示間總覽](assets/01-hardware/hw_02_showroom_overview.jpg)<br/>**產品展示牆總覽**：展示間陳列的智慧室內機、門口機與各式 Zigbee 感測器。 | ![智慧室內機與門口對講終端](assets/01-hardware/hw_03_intercom_panel_display.jpg)<br/>**對講與室內機測試牆**：實接金屬按鍵門口機、壁掛觸控中控屏與聲光報警器。 | ![Zigbee 全系列產品線](assets/01-hardware/hw_04_iot_product_lineup.jpg)<br/>**Zigbee 終端設備一覽**：情境開關、門磁、紅外線萬用遙控器、雙向繼電器與緊急按鈕。 |
| ![窗簾馬達與CT電力感測套件](assets/01-hardware/hw_05_sensors_curtain_kit.jpg)<br/>**電動窗簾與電力感測套件**：電動開合簾馬達、比流器（CT）用電偵測與多路開關模組。 | | |

---

### 二、智慧門禁、嵌入式室內機與鐵捲門

> 相關專案：[face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) ｜ [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) ｜ [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast)

| | | |
| :---: | :---: | :---: |
| ![人臉辨識門禁終端機](assets/02-access-panel/panel_01_face_access_terminal.jpg)<br/>**人臉辨識門禁機安裝**：入口壁掛雙鏡頭人臉辨識機，顯示辨識畫面並連動開鎖。 | ![壁掛觸控中控與智慧遙控器](assets/02-access-panel/panel_02_wall_tablet_switches.jpg)<br/>**壁掛中控與遙控器**：壁掛觸控平板搭配無線情境遙控器。 | ![室內機即時監控攝影機畫面](assets/02-access-panel/panel_03_indoor_panel_camera_ui.jpg)<br/>**室內機即時監控畫面**：壁掛終端串流顯示車庫與出入口攝影機影像。 |
| ![智慧電子門鎖現場安裝](assets/02-access-panel/panel_04_smart_door_lock.jpg)<br/>**電子門鎖實裝**：支援指紋、感應卡、密碼，開關門事件透過 IoT 遠端回傳。 | ![電動鐵捲門智慧控制器](assets/02-access-panel/panel_05_roller_shutter_controller.jpg)<br/>**鐵捲門智慧控制盒**：雙組電動捲門機接上壁掛開關盒，可用 App 遠端控制並回報狀態。 | ![智慧宅觸控中控與對講機](assets/02-access-panel/panel_06_wall_touch_panel_intercom.jpg)<br/>**牆面觸控中控與對講機**：整合設備控制、安防警報與視訊對講的壁掛面板。 |
| ![智慧宅室內控制終端](assets/02-access-panel/panel_07_residential_wall_panel.jpg)<br/>**客廳控制面板**：裝在住宅起居空間，負責燈光和居家情境切換。 | | |

---

### 三、智慧出租套房：RS-485 電表、儲值機與自助烘衣

> 相關專案：[smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) ｜ [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller)

| | | |
| :---: | :---: | :---: |
| ![智慧電表集中箱配線實拍](assets/03-smart-rental/rental_01_smart_meter_box.jpg)<br/>**單層電表與繼電器箱**：6 顆單相 RS-485 電表配高功率繼電器與無線模組，用來分房計費與超載斷電。 | ![多迴路遠端計費電表總盤](assets/03-smart-rental/rental_02_smart_meter_panel_full.jpg)<br/>**多樓層配電總盤**：雙排集中電表總盤配匯流排與電磁開關，總用電與各戶讀數經 MQTT 送上雲端。 | ![公共走廊全自動儲值機實裝](assets/03-smart-rental/rental_03_kiosk_hallway_install.jpg)<br/>**走廊自助儲值機**：裝在出租套房梯廳，讓房客 24 小時自行儲值。 |
| ![全自動儲值機介面特寫](assets/03-smart-rental/rental_04_auto_topup_kiosk.jpg)<br/>**RFID 紙鈔儲值終端**：整合紙鈔機、RFID 讀卡與 12864 點陣螢幕，提供房客儲值扣繳電費與烘衣費。 | ![全自動烘衣機智慧 RFID 計時模組](assets/03-smart-rental/rental_05_dryer_iot_rfid_module.jpg)<br/>**烘衣機 RFID 計費模組**：自己做的 RFID 控電與計時顯示模組，依實際運轉秒數扣款。 | ![商用自助烘衣機整合](assets/03-smart-rental/rental_06_self_service_dryer.jpg)<br/>**商用烘衣機改裝上線**：在商用烘衣機頂部加裝連網計費盒並實際投入營運。 |

---

### 四、智慧住宅燈光情境與影音連動

> 相關專案：[smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) ｜ [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![RGB 雕花燈鏡玄關控制](assets/04-smart-home/home_01_rgb_mirror_lighting.jpg)<br/>**玄關鏡框 RGB 燈控**：客製鏡框線性變色燈帶，搭配玄關感應與情境模式切換。 | ![視聽娛樂室七彩天花燈帶](assets/04-smart-home/home_02_ktv_rgb_ceiling_1.jpg)<br/>**視聽室天花燈帶調光**：天花板 RGB DMX/PWM 調光整合，可一鍵切換觀影或聚會燈色。 | ![智慧家庭 App 手機情境切換](assets/04-smart-home/home_03_mobile_scene_control_ui.jpg)<br/>**手機 App 一鍵切情境**：用手機介面直接切換全區電源、音響和「彩虹漸變燈」。 |
| ![視聽娛樂室影音劇院場景](assets/04-smart-home/home_04_ktv_rgb_ceiling_2.jpg)<br/>**視聽娛樂室整合**：整合大型顯示器、環繞音響與多迴路燈光控制。 | ![大理石客廳藍光情境](assets/04-smart-home/home_05_living_scene_blue.jpg)<br/>**大理石客廳（酷藍模式）**：切到偏冷藍調的會客燈光氛圍。 | ![大理石客廳暖光會客情境](assets/04-smart-home/home_06_living_scene_warm.jpg)<br/>**大理石客廳（暖白模式）**：同一空間快速切換成明亮暖白的日常照明。 |
| ![挑高客廳智慧照明](assets/04-smart-home/home_07_loft_living_lighting.jpg)<br/>**挑高客廳分區燈控**：軌道燈、嵌燈與間接照明分組調控，整合電動窗簾和門禁。 | ![超短焦雷射電視家庭劇院](assets/04-smart-home/home_08_laser_projector_theater.jpg)<br/>**120 吋雷射電視家庭劇院**：超短焦雷射電視搭配電動滑軌自動伸縮機構，經紅外線與網路一鍵切換劇院模式。 | ![開放式餐廚區智慧吊燈控電 1](assets/04-smart-home/home_09_loft_kitchen_1.jpg)<br/>**餐廚區燈光與家電控制**：在配線階段就規劃智慧開關，分別控制中島與餐桌燈具。 |
| ![開放式餐廚區夜間照明實景](assets/04-smart-home/home_10_loft_kitchen_2.jpg)<br/>**餐桌與戶外庭院連動**：室內主燈和戶外庭院景觀燈一起排程開關。 | ![現代簡約客廳與大面開窗](assets/04-smart-home/home_11_modern_living_curtain.jpg)<br/>**雙層間接照明與電動窗簾**：裝潢前預留雙層天花迴路和窗簾電源點位，現場配線乾淨俐落。 | ![植生牆與休閒會客廳燈控實景](assets/04-smart-home/home_12_moss_wall_lounge.jpg)<br/>**植生牆會客廳實景**：整合進門感應、自動換氣與重點投射照明。 |

#### 實景情境連動實測影片

| | |
| :---: | :---: |
| [![智慧住宅情境連動實景演示預覽](assets/04-smart-home/home_13_scene_automation_demo.gif)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4)<br/>**會客廳全區情境與 RGB 影音連動（4 分 31 秒 / 1080p）**<br/>植生牆會客廳案場實測，包含到家模式（手機／門禁連動開燈、冷氣、背景音樂與捲門）、劇院模式、音樂模式（RGB 燈條隨音樂律動與呼吸燈）、出門模式、迎賓模式（語音迎賓）以及開關一鍵切換跑馬燈燈效。<br/>[▶ 下載／觀看完整 1080p 影片（MP4, 91.8 MB）](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4) | [![智慧宅展示中心聲控與情境連動演示預覽](assets/04-smart-home/home_14_showroom_voice_automation_demo.gif)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-showroom-voice-automation-demo.mp4)<br/>**展示中心聲控、感應與鬧鐘連動（2 分 20 秒 / 720p）**<br/>展示中心實測畫面，包含到家自動模式（開燈、開電扇、關窗簾）、語音控制冷氣與電視、人體感應自動開燈、睡眠模式、起床模式（手機鬧鐘響自動開窗簾並關閉冷氣與電扇）及出門模式全區關閉。<br/>[▶ 下載／觀看完整 720p 影片（MP4, 22.5 MB）](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-showroom-voice-automation-demo.mp4) |

---

### 五、透天宅與獨棟案場實景

> 相關專案：[smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) ｜ [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![透天智慧宅室內中控空間](assets/05-smart-residence/res_01_townhouse_stair_interior.jpg)<br/>**透天宅室內中控配置**：全棟分區燈控與門口對講系統，從粗胚弱電階段就進場整合。 | ![獨棟透天智慧宅外觀](assets/05-smart-residence/res_02_townhouse_exterior.jpg)<br/>**獨棟別墅外觀**：整合車庫電動捲門、門口對講與全戶安防連線。 | ![客廳落地窗與中庭植栽場景](assets/05-smart-residence/res_03_courtyard_view_indoor.jpg)<br/>**天井中庭自動灌溉與夜景燈**：中庭植栽定時自動澆水，並搭配夜間景觀燈排程。 |
| ![二樓露台景觀綠化自動灑水實景](assets/05-smart-residence/res_04_balcony_garden_top.jpg)<br/>**露台自動灑水與外圍燈控**：花台裝設電磁閥定時澆灌，並與外圍燈光一起排程控制。 | ![住宅門廳智慧燈控與門禁](assets/05-smart-residence/res_05_marble_lobby_lighting.jpg)<br/>**住宅大廳照明與門禁**：入口大廳分區群控燈光與門禁系統集中管理。 | ![天井庭園植栽與自動夜間照明](assets/05-smart-residence/res_06_courtyard_garden_view.jpg)<br/>**庭園日落自動開燈**：戶外景觀燈依照日落時間自動啟閉。 |
| ![頂樓露台景觀與夜景排程照明](assets/05-smart-residence/res_07_rooftop_terrace_pergola.jpg)<br/>**頂樓露台照明與感測**：頂樓休閒區燈光與外圍感測器接入全屋 Gateway 一起控管。 | ![現代獨棟智慧住宅案場外觀](assets/05-smart-residence/res_08_stone_facade_townhouse.jpg)<br/>**獨棟住宅社區案場**：負責車庫電動門禁、戶外監視對講與跨樓層燈控／空調自動化。 | |

---

### 六、AI 影音字幕自動化與頻道營運紀錄

> 相關專案：[ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio)

| | | |
| :---: | :---: | :---: |
| ![28 天流量數據總覽](assets/06-ai-youtube/ai_01_analytics_28d_overview.jpg)<br/>**28 天流量總覽**：28 天內累計 196,917 次觀看、1.1 萬小時觀看時數、新增 2,032 人訂閱。 | ![熱門內容前十名數據排行](assets/06-ai-youtube/ai_02_analytics_top_videos.jpg)<br/>**熱門影片排行（前 10 名）**：單支自動化處理影片最高達 34,282 次觀看，平均觀看比例約 30%–48%。 | ![後台主頁數據快照（前期）](assets/06-ai-youtube/ai_03_studio_dashboard_phase1.jpg)<br/>**後台快照（前期）**：訂閱數 4,332 人並開通會員功能，最新影片點閱率 7.7%、觀看 1,508 次。 |
| ![後台主頁成長對比快照](assets/06-ai-youtube/ai_04_studio_dashboard_phase2.jpg)<br/>**後台成長快照**：兩天後訂閱增至 4,423 人，該支影片觀看升到 7,128 次、平均觀看時間 4:06。 | ![頻道最新訂閱人數統計](assets/06-ai-youtube/ai_05_studio_dashboard_latest.jpg)<br/>**訂閱人數紀錄**：雙語字幕產線持續上片，頻道累計達 4,538 人訂閱。 | ![頻道內容批次產出與營利狀態表](assets/06-ai-youtube/ai_06_videos_batch_production.jpg)<br/>**批次上架列表**：累計產出並發布 97 支影片，多數維持 100.0% 喜歡比例。 |
| ![熱門影片觀看次數彙整](assets/06-ai-youtube/ai_07_channel_popular_stats.jpg)<br/>**熱門影片累計觀看**：前五名累積觀看分別為 4.5 萬、3.5 萬、3.4 萬、2.9 萬與 1.5 萬次。 | | |
