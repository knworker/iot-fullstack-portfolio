# 現場配電整合、設備改裝與嵌入式硬體工程紀錄

[English Version](README_EN.md)

本專案集中管理現場配電施工、商用設備改裝、四層硬體電路設計、嵌入式 Linux 系統維護與跨協定通訊程式庫，並收錄各階段現場配電盤、測試平台與案場實裝照片。

---

## 涵蓋範圍

- **配電與智慧設備裝設**：配電總盤匯流排、單相 RS-485 數位電表、電磁開關、鉤式比流器 (CT) 與 PoE/VLAN 佈線。
- **商用設備改裝與控制**：RS-232 紙鈔接收器、RFID 儲值終端、商用烘乾設備計時控制盒、電動捲門與電磁閥排程。
- **四層 PCB 與嵌入式 Linux**：PoE/隔離電源與乙太網路四層板設計（含 Gerber、BOM、CPL、3D STEP），以及 ARM926 7 吋觸控面板 Linux BSP 維護。
- **多協定整合與異常通報**：Modbus TCP/RTU、RS-485、MQTT 雙向同步、HTTP Webhook 門禁事件與離線心跳告警。

### 現場接線與多協定系統架構

```mermaid
flowchart LR
    subgraph PWR_SUB["配電與電力監控盤"]
        direction TB
        PWR["比流器 (CT)"] -->|"AC 電力負載採樣"| METER["RS-485 數位瓦時計"]
        RELAY["繼電器控制模組"] -->|"線圈控制迴路"| MC["電磁開關 (MC)"]
    end

    subgraph KIOSK_SUB["自助儲值終端"]
        direction TB
        BILL["紙鈔接收器"]
        RFID["RFID 讀卡機"]
        LCD["12864 LCD (第一代)"]
        TOUCH["觸控螢幕 (第二代)"]
    end

    subgraph SEC_SUB["門禁、安防與廠區廣播"]
        direction TB
        FACE["人臉辨識門禁終端"]
        CAM["網路攝影機 (IP Cam)"]
        SPK_SIP["SIP 軟電話終端"] <-->|"VoIP / SIP"| SPK_GW["VoIP/SIP 語音閘道器"]
        SPK_GW -->|"3.5mm Line-Out"| SPK_AMP["廠區廣播喇叭"]
    end

    METER -->|"RS-485 / Modbus RTU"| HOST["嵌入式 Linux 主機 (多協定閘道 / MQTT Broker)"]
    RELAY <-->|"RS-485 / Modbus RTU"| HOST
    BILL <-->|"RS-232"| HOST
    RFID -->|"USB HID (evdev)"| HOST
    HOST -->|"SPI / GPIO"| LCD
    TOUCH <-->|"HDMI / USB Touch"| HOST
    FACE -->|"HTTP Webhook 事件"| HOST
    CAM -->|"TCP Socket / SMTP / XML"| HOST
    SPK_GW <-->|"TCP/IP (VLAN)"| HOST

    subgraph NET_SUB["PoE 網路、對講與 Zigbee 網狀網路"]
        direction TB
        POE["PoE 網路交換器 (VLAN)"] <-->|"IEEE 802.3af/at (PoE)"| ZGW["PoE Zigbee 多協定閘道器"]
        ZGW <-->|"Zigbee Mesh (IEEE 802.15.4)"| ZDEV["Zigbee 終端裝置 (照明 / 開關 / 門禁 / 感測 / 通風)"]
        POE <-->|"TCP/IP (PoE)"| INTER["室內對講控制平板"]
        POE <-->|"TCP/IP (PoE)"| OUTER["門口視訊對講機"]
    end

    subgraph CLOUD_SUB["雲端中繼、後台與控制介面"]
        direction TB
        WEB["Web 控制介面 (smart-home-web-controller)"] <-->|"SQL"| DB[("人員權限資料庫")]
        GCP["Google Cloud Platform (雲端中繼節點)"] <-->|"HTTPS / WSS"| APP["使用者應用程式 (User App)"]
        GCP <-->|"HTTPS / WSS / Heartbeat"| OPS["管理後台與可靠度監控 (Auto-Recovery)"]
    end

    HOST <-->|"TCP/IP (VLAN Trunk)"| POE
    HOST <-->|"MQTT / REST API / WebSocket"| WEB
    HOST <-->|"Private Encrypted Tunnel"| GCP
    HOST <-->|"REST API / OAuth2"| LOCK["雲端門鎖與智慧家電"]
```

---

## 工程儲存庫

| 類別 | 儲存庫名稱 | 權限 | 內容說明 |
| :--- | :--- | :---: | :--- |
| **多協定閘道與設備改裝** | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | `Private` | 模組化多協定閘道服務：整合 RS-485 電表 (Modbus RTU/TCP)、RS-232 收鈔機 (9600 8E1 十六進位交握)、USB HID 讀卡機 (`evdev`)、TCP Socket 攝影機、本地 SMTP/XML 告警、12864 LCD (SPI/GPIO)、雲端門鎖與家電 (REST/OAuth2) 及 MQTT 雙向訊息匯流排 |
| **人臉辨識門禁與離線監控** | [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | `Private` | 門禁終端 HTTP Webhook 事件接收、設備離線心跳偵測、繼電器控制轉發與 WebSocket 即時狀態畫面 |
| **廠區語音與繼電器連動** | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast) | `Private` | 工廠 VoIP/SIP 自動接聽廣播、定時播音與來電門禁繼電器觸發系統 |
| **跨裝置控制網頁平台** | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | `Private` | 以動態 JSON 版面搭配 REST API 與 MQTT 驅動的跨裝置控制介面 |
| **硬體電路與製造輸出** | [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | `Private` | 80x80 mm 四層板 PCB 設計（PoE 供電、隔離 DC-DC 電源、乙太網路與無線模組），包含 Gerber、鑽孔檔、BOM、CPL 與 3D STEP |
| **嵌入式控制面板 BSP** | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | `Private` | 7 吋觸控控制面板嵌入式 Linux BSP，涵蓋 ARM926、32 MB SPI NOR 分割區配置、USB Gadget 與 Wi-Fi 熱點設定 |
| **自動化腳本與視覺流程** | [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio) | `Private` | Python 語音轉字幕、雙語翻譯與批次壓製腳本 |
| **影像幀率插值工具** | [fps-up-VapourSynth-RIFE](https://github.com/knworker/fps-up-VapourSynth-RIFE) | `Public` | 基於 AI 模型的即時影像補幀腳本 |

---

## 現場實裝與硬體工程紀錄

### 配電總盤、RS-485 電表與商用設備改裝

| | | |
| :---: | :---: | :---: |
| ![智慧電表集中箱配線實拍](assets/01-power-retrofit/rental_01_smart_meter_box.jpg)<br/>**單層電表與繼電器箱**：單相 RS-485 電表配高功率繼電器與無線模組，用來分房計費與超載斷電。 | ![多迴路遠端計費電表總盤](assets/01-power-retrofit/rental_02_smart_meter_panel_full.jpg)<br/>**多樓層配電總盤**：雙排集中電表總盤配匯流排與電磁開關。 | ![公共走廊全自動儲值機實裝](assets/01-power-retrofit/rental_03_kiosk_hallway_install.jpg)<br/>**走廊自助儲值機**：裝在出租套房梯廳，讓房客 24 小時自行儲值。 |
| ![全自動儲值機介面特寫](assets/01-power-retrofit/rental_04_auto_topup_kiosk.jpg)<br/>**RFID 紙鈔儲值終端**：整合紙鈔機、RFID 讀卡與 12864 點陣螢幕，提供房客儲值扣繳電費與烘衣費。 | ![全自動烘衣機智慧 RFID 計時模組](assets/01-power-retrofit/rental_05_dryer_iot_rfid_module.jpg)<br/>**烘衣機 RFID 計費模組**：RFID 控電與計時顯示模組，依實際運轉秒數扣款。 | ![商用自助烘衣機整合](assets/01-power-retrofit/rental_06_self_service_dryer.jpg)<br/>**商用烘衣機改裝上線**：在商用烘衣機頂部加裝連網計費盒並實際投入營運。 |

---

### 控制模組、感測器與測試平台

| | | |
| :---: | :---: | :---: |
| ![產品系統展示間總覽](assets/02-hardware-bench/hw_02_showroom_overview.jpg)<br/>**產品展示區**：展示間陳列的智慧室內機、門口機與各式 Zigbee 感測器。 | ![智慧室內機與門口對講終端](assets/02-hardware-bench/hw_03_intercom_panel_display.jpg)<br/>**對講與室內機測試區**：實接金屬按鍵門口機、壁掛觸控中控屏與聲光報警器。 | ![Zigbee 全系列產品線](assets/02-hardware-bench/hw_04_iot_product_lineup.jpg)<br/>**Zigbee 終端設備一覽**：情境開關、門磁、紅外線萬用遙控器、雙向繼電器與緊急按鈕。 |
| ![窗簾馬達與CT電力感測套件](assets/02-hardware-bench/hw_05_sensors_curtain_kit.jpg)<br/>**電動窗簾與電力感測套件**：電動開合簾馬達、比流器（CT）用電偵測與多路開關模組。 | | |

---

### 嵌入式控制面板、門禁設備與控制器

| | | |
| :---: | :---: | :---: |
| ![人臉辨識門禁終端機](assets/03-panels-actuators/panel_01_face_access_terminal.jpg)<br/>**人臉辨識門禁機安裝**：入口壁掛雙鏡頭人臉辨識機，顯示辨識畫面並連動開鎖。 | ![壁掛觸控中控與智慧遙控器](assets/03-panels-actuators/panel_02_wall_tablet_switches.jpg)<br/>**壁掛中控與遙控器**：壁掛觸控平板搭配無線情境遙控器。 | ![室內機即時監控攝影機畫面](assets/03-panels-actuators/panel_03_indoor_panel_camera_ui.jpg)<br/>**室內機即時監控畫面**：壁掛終端串流顯示車庫與出入口攝影機影像。 |
| ![智慧電子門鎖現場安裝](assets/03-panels-actuators/panel_04_smart_door_lock.jpg)<br/>**電子門鎖實裝**：支援指紋、感應卡、密碼，開關門事件透過 IoT 遠端回傳。 | ![電動鐵捲門智慧控制器](assets/03-panels-actuators/panel_05_roller_shutter_controller.jpg)<br/>**鐵捲門智慧控制盒**：雙組電動捲門機接上壁掛開關盒，可用 App 遠端控制並回報狀態。 | ![智慧宅觸控中控與對講機](assets/03-panels-actuators/panel_06_wall_touch_panel_intercom.jpg)<br/>**牆面觸控中控與對講機**：整合設備控制、安防警報與視訊對講的壁掛面板。 |
| ![智慧宅室內控制終端](assets/03-panels-actuators/panel_07_residential_wall_panel.jpg)<br/>**客廳控制面板**：裝在住宅起居空間，負責燈光和居家情境切換。 | | |

---

### 多樓層案場佈線與戶外排程整合

| | | |
| :---: | :---: | :---: |
| ![透天智慧宅室內中控空間](assets/04-field-sites/res_01_townhouse_stair_interior.jpg)<br/>**透天宅室內中控配置**：全棟分區燈控與門口對講系統。 | ![獨棟透天智慧宅外觀](assets/04-field-sites/res_02_townhouse_exterior.jpg)<br/>**獨棟別墅外觀**：整合車庫電動捲門、門口對講與全戶安防連線。 | ![客廳落地窗與中庭植栽場景](assets/04-field-sites/res_03_courtyard_view_indoor.jpg)<br/>**天井中庭自動灌溉與夜景燈**：中庭植栽定時自動澆水，並搭配夜間景觀燈排程。 |
| ![二樓露台景觀綠化自動灑水實景](assets/04-field-sites/res_04_balcony_garden_top.jpg)<br/>**露台自動灑水與外圍燈控**：花台裝設電磁閥定時澆灌，並與外圍燈光一起排程控制。 | ![住宅門廳智慧燈控與門禁](assets/04-field-sites/res_05_marble_lobby_lighting.jpg)<br/>**住宅大廳照明與門禁**：入口大廳分區群控燈光與門禁系統集中管理。 | ![天井庭園植栽與自動夜間照明](assets/04-field-sites/res_06_courtyard_garden_view.jpg)<br/>**庭園日落自動開燈**：戶外景觀燈依照日落時間自動啟閉。 |
| ![頂樓露台景觀與夜景排程照明](assets/04-field-sites/res_07_rooftop_terrace_pergola.jpg)<br/>**頂樓露台照明與感測**：頂樓休閒區燈光與外圍感測器接入全屋 Gateway 一起控管。 | ![現代獨棟智慧住宅案場外觀](assets/04-field-sites/res_08_stone_facade_townhouse.jpg)<br/>**獨棟住宅社區案場**：負責車庫電動門禁、戶外監視對講與跨樓層燈控／空調自動化。 | |

---

### 分區調光、影音系統與現場情境連動

| | | |
| :---: | :---: | :---: |
| ![RGB 雕花燈鏡玄關控制](assets/05-lighting-av/home_01_rgb_mirror_lighting.jpg)<br/>**玄關鏡框 RGB 燈控**：客製鏡框線性變色燈帶，搭配玄關感應與情境模式切換。 | ![視聽娛樂室七彩天花燈帶](assets/05-lighting-av/home_02_ktv_rgb_ceiling_1.jpg)<br/>**視聽室天花燈帶調光**：天花板 RGB DMX/PWM 調光整合，可一鍵切換觀影或聚會燈色。 | ![智慧家庭 App 手機情境切換](assets/05-lighting-av/home_03_mobile_scene_control_ui.jpg)<br/>**手機 App 一鍵切情境**：用手機介面直接切換全區電源、音響和「彩虹漸變燈」。 |
| ![視聽娛樂室影音劇院場景](assets/05-lighting-av/home_04_ktv_rgb_ceiling_2.jpg)<br/>**視聽娛樂室整合**：整合大型顯示器、環繞音響與多迴路燈光控制。 | ![大理石客廳藍光情境](assets/05-lighting-av/home_05_living_scene_blue.jpg)<br/>**大理石客廳（酷藍模式）**：切到偏冷藍調的會客燈光氛圍。 | ![大理石客廳暖光會客情境](assets/05-lighting-av/home_06_living_scene_warm.jpg)<br/>**大理石客廳（暖白模式）**：同一空間快速切換成明亮暖白的日常照明。 |
| ![挑高客廳智慧照明](assets/05-lighting-av/home_07_loft_living_lighting.jpg)<br/>**挑高客廳分區燈控**：軌道燈、嵌燈與間接照明分組調控，整合電動窗簾和門禁。 | ![超短焦雷射電視家庭劇院](assets/05-lighting-av/home_08_laser_projector_theater.jpg)<br/>**120 吋雷射電視家庭劇院**：超短焦雷射電視搭配電動滑軌自動伸縮機構，經紅外線與網路一鍵切換劇院模式。 | ![開放式餐廚區智慧吊燈控電 1](assets/05-lighting-av/home_09_loft_kitchen_1.jpg)<br/>**餐廚區燈光與家電控制**：在配線階段就規劃智慧開關，分別控制中島與餐桌燈具。 |
| ![開放式餐廚區夜間照明實景](assets/05-lighting-av/home_10_loft_kitchen_2.jpg)<br/>**餐桌與戶外庭院連動**：室內主燈和戶外庭院景觀燈一起排程開關。 | ![現代簡約客廳與大面開窗](assets/05-lighting-av/home_11_modern_living_curtain.jpg)<br/>**雙層間接照明與電動窗簾**：裝潢前預留雙層天花迴路和窗簾電源點位，現場配線乾淨俐落。 | ![植生牆與休閒會客廳燈控實景](assets/05-lighting-av/home_12_moss_wall_lounge.jpg)<br/>**植生牆會客廳實景**：整合進門感應、自動換氣與重點投射照明。 |

### 現場設備連動實測展示

[![智慧住宅情境連動實景演示預覽](assets/05-lighting-av/home_13_scene_automation_demo.gif)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4)

**會客廳全區情境與 RGB 影音連動**：植生牆會客廳案場實測，包含到家模式（手機／門禁連動開燈、冷氣、背景音樂與捲門）、劇院模式、音樂模式（RGB 燈條隨音樂律動與呼吸燈）、出門模式、迎賓模式（語音迎賓）以及開關一鍵切換跑馬燈燈效。
[下載影片](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4)
