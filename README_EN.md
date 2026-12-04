# Full-Stack IoT, Embedded Hardware & AI Automation Engineering Archive

> **繁體中文版**：**[切換至繁體中文專案紀錄（`README.md`）->](README.md)**

This archive indexes engineering repositories spanning full-stack IoT architecture, embedded hardware/BSP, multi-protocol gateways, and automated AI media processing pipelines, alongside **44** hardware, field-deployment, smart-residence, and analytics records.

---

## Project Repositories

| Category | Repository | Technical Scope & Architecture |
| :--- | :--- | :--- |
| **IoT Hardware & BSP** | [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | 4-layer 80x80 mm PCB design (TPS2376 PoE PD, F0505S isolation, ESP32 + CC2652P Zigbee, LAN8720A RMII) with complete Gerber, Excellon drill, BOM, CPL, and STEP/GLB manufacturing outputs |
| **IoT Hardware & BSP** | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | Embedded Linux 7-inch smart indoor panel BSP (Nuvoton N32926 ARM926, 32 MB SPI NOR partition configuration, USB Gadget, and Wi-Fi AP provisioning) |
| **Multi-Protocol Gateways** | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | Multi-protocol Node-RED IoT bridge unifying Modbus TCP/RTU, RS-485 energy meters, USB HID top-up kiosks, TCP, SMTP, and MQTT state synchronization |
| **Access & VoIP Systems** | [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | Embedded access terminal HTTP webhook receiver, offline heartbeat detection, MQTT event forwarding, and WebSocket real-time monitoring dashboard |
| **Access & VoIP Systems** | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast) | Node-RED + PJSUA automated VoIP/SIP intercom answering, scheduled announcements, and incoming-call gate relay control |
| **Full-Stack Web Platform** | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | Dynamic JSON-layout smart-home web control portal driven by REST APIs and bidirectional MQTT telemetry synchronization |
| **AI & Automation** | [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio) | Python AI ASR transcription, domain-glossary bilingual translation, highlight scoring, Furigana ruby annotation, and ASS/FFmpeg rendering suite |
| **Open Source Utility** | [PrivacyShield-windows](https://github.com/knworker/PrivacyShield-windows) | Lightweight real-time Windows screen privacy overlay utility |
| **Video Processing (OSS)** | [fps-up-VapourSynth-RIFE](https://github.com/knworker/fps-up-VapourSynth-RIFE) | Real-time Windows frame-interpolation script powered by VapourSynth and RIFE optical flow |

---

## Engineering Projects & Field Records (44 Items)

The following **44** visual records cover hardware product showcases, field deployments, smart residences, and production metrics across six domains:

### 1. IoT End-Device Ecosystem & Architecture Showcase (4 Items)

> Repositories: [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![IoT Product Showroom Overview](assets/01-hardware/hw_02_showroom_overview.jpg)<br/>**1. Smart-Home System Showroom**: Complete lineup of whole-home touch control panels, outdoor intercoms, and Zigbee end sensors. | ![Indoor Control Panel & Intercom Display](assets/01-hardware/hw_03_intercom_panel_display.jpg)<br/>**2. Intercom & Indoor Panel Testbed**: Integrated wall-mounted indoor touch panel, metal keypad door station, and visual/audible alarm linkage. | ![Zigbee End-Device Matrix](assets/01-hardware/hw_04_iot_product_lineup.jpg)<br/>**3. IoT End-Device Product Lineup**: Includes scene switches, contact sensors, universal IR controllers, dual-way relays, and emergency SOS buttons. |
| ![Curtain Motor & CT Clamp Kit](assets/01-hardware/hw_05_sensors_curtain_kit.jpg)<br/>**4. Actuation & Sensing Kit**: Motorized curtain track drives, current-transformer (CT) power sensing clamps, and multi-gang smart switches. | | |

---

### 2. Access Control, Embedded Indoor Panels & Motorized Gate Integration (7 Items)

> Repositories: [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast)

| | | |
| :---: | :---: | :---: |
| ![Facial Recognition Access Terminal](assets/02-access-panel/panel_01_face_access_terminal.jpg)<br/>**5. Facial-Recognition Access Deployment**: Wall-mounted dual-camera facial recognition terminal at an entry gate with live status display and lock relay integration. | ![Wall Tablet & Smart Remote Control](assets/02-access-panel/panel_02_wall_tablet_switches.jpg)<br/>**6. Indoor Panel & Smart Remote Integration**: Wall-mounted control tablet paired with smart remote controls. | ![Indoor Panel Live Camera Feed](assets/02-access-panel/panel_03_indoor_panel_camera_ui.jpg)<br/>**7. Indoor Panel Live Camera View**: Wall terminal streaming live video from garage and entrance security cameras. |
| ![Smart Door Lock Installation](assets/02-access-panel/panel_04_smart_door_lock.jpg)<br/>**8. Smart Keypad & Fingerprint Door Lock**: Installed entryway security lock supporting fingerprint, RFID card, PIN, and remote IoT event reporting. | ![Motorized Roller Shutter IoT Controller](assets/02-access-panel/panel_05_roller_shutter_controller.jpg)<br/>**9. Motorized Roller Shutter IoT Module**: Dual motorized roller-shutter controller bridged to a wall-mounted smart relay switch with remote status feedback. | ![Smart-Home Touch Panel & Intercom](assets/02-access-panel/panel_06_wall_touch_panel_intercom.jpg)<br/>**10. Smart-Home Control Panel & Intercom**: Wall-mounted touch terminal unifying home appliance control, security alerts, and video intercom. |
| ![Residential Wall Control Terminal](assets/02-access-panel/panel_07_residential_wall_panel.jpg)<br/>**11. Residential Scene Control Endpoint**: Wall-mounted living-area control terminal integrating lighting and whole-home scene presets. | | |

---

### 3. Smart Rental Automation: RS-485 Meters, Auto Top-Up & Dryer Billing (6 Items)

> Repositories: [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller)

| | | |
| :---: | :---: | :---: |
| ![Single-Floor Smart Meter & Relay Box](assets/03-smart-rental/rental_01_smart_meter_box.jpg)<br/>**12. Sub-Meter & High-Power Relay Enclosure**: Six single-phase RS-485 digital energy meters paired with high-power relays and wireless switches for per-unit billing and overload cut-off. | ![Multi-Floor Main Metering Switchboard](assets/03-smart-rental/rental_02_smart_meter_panel_full.jpg)<br/>**13. Multi-Floor Centralized Metering Panel**: Dual-row distribution enclosure with contactors telemetry-bridged over MQTT for real-time tenant load tracking. | ![Corridor Self-Service Top-Up Kiosk](assets/03-smart-rental/rental_03_kiosk_hallway_install.jpg)<br/>**14. Hallway Self-Service Top-Up Kiosk**: Recessed automated payment terminal installed in a residential rental corridor for 24/7 self-service billing. |
| ![RFID & Bill-Acceptor Top-Up Terminal](assets/03-smart-rental/rental_04_auto_topup_kiosk.jpg)<br/>**15. Automated RFID & Cash Top-Up Terminal**: Integrates a banknote validator, RFID reader, and 12864 dot-matrix LCD for tenant rent, electricity, and dryer balance top-ups. | ![Smart Dryer RFID Timer Module](assets/03-smart-rental/rental_05_dryer_iot_rfid_module.jpg)<br/>**16. Dryer IoT RFID Metering Module**: Custom-engineered RFID power controller and timer LCD unit deducting balance automatically by actual runtime seconds. | ![Commercial Dryer IoT Retrofit](assets/03-smart-rental/rental_06_self_service_dryer.jpg)<br/>**17. Commercial Dryer Networked Retrofit**: Deployed top-mounted networked billing module retrofitted onto commercial tumble dryers in live service. |

---

### 4. Smart Residence Scene Lighting & Home Theater Integration (12 Items)

> Repositories: [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![RGB Mirror Accent Lighting](assets/04-smart-home/home_01_rgb_mirror_lighting.jpg)<br/>**18. Entryway RGB Mirror Accent Control**: Custom mirror frame linear color transitions linked to entryway occupancy triggers and scene presets. | ![Home Lounge RGB Ceiling Strips](assets/04-smart-home/home_02_ktv_rgb_ceiling_1.jpg)<br/>**19. Private Media Room RGB Ceiling Dimming**: DMX/PWM ceiling cove color mixing supporting instant theater and gathering presets. | ![Mobile App Live Scene Control](assets/04-smart-home/home_03_mobile_scene_control_ui.jpg)<br/>**20. Mobile Control Interface Scene Switching**: Live handheld UI toggling room power zones, audio racks, and rainbow gradient lighting presets. |
| ![Complete Media & Audio Room](assets/04-smart-home/home_04_ktv_rgb_ceiling_2.jpg)<br/>**21. Integrated AV Theater & Lighting Room**: Coordinated control over display walls, surround audio hardware, and multi-circuit ambient illumination. | ![Marble Living Room Blue Scene](assets/04-smart-home/home_05_living_scene_blue.jpg)<br/>**22. Reception Living Room (Cool Blue Scene)**: Instant color-temperature and dimming transition across main ceiling fixtures. | ![Marble Living Room Warm Reception Scene](assets/04-smart-home/home_06_living_scene_warm.jpg)<br/>**23. Reception Living Room (Warm White Scene)**: Rapid one-tap switch to bright, warm illumination for daily hosting. |
| ![Double-Height Loft Living Lighting](assets/04-smart-home/home_07_loft_living_lighting.jpg)<br/>**24. Villa Living Room Zoned Illumination**: Grouped control across track lights, downlights, cove fixtures, motorized curtains, and entry interlocks. | ![Motorized Rail Ultra-Short-Throw Theater](assets/04-smart-home/home_08_laser_projector_theater.jpg)<br/>**25. 120-Inch ALR Screen Home Theater**: Integrates an ultra-short-throw laser TV on a motorized automatic retractable sliding rail with IR and network one-tap theater presets. | ![Open-Plan Kitchen Island Lighting](assets/04-smart-home/home_09_loft_kitchen_1.jpg)<br/>**26. Kitchen Island Zoned Lighting & Appliance Control**: Pre-wired smart switches controlling multi-circuit dining and pendant fixtures. |
| ![Kitchen & Courtyard Night Lighting](assets/04-smart-home/home_10_loft_kitchen_2.jpg)<br/>**27. Dining & Outdoor Garden Linked Lighting**: Indoor primary pendants and exterior courtyard fixtures unified under automated scheduling. | ![Modern Living Room Linear Cove Lighting](assets/04-smart-home/home_11_modern_living_curtain.jpg)<br/>**28. Residential Dual-Layer Indirect Lighting**: Pre-planned recessed ceiling circuits and motorized curtain power points for clean field execution. | ![Moss Wall Lounge Lighting & Ventilation](assets/04-smart-home/home_12_moss_wall_lounge.jpg)<br/>**29. Reception Lounge Automation**: Integrates proximity access, silent automated ventilation, and focused accent lighting. |

---

### 5. Smart Townhouse & Detached Villa Field Sites (8 Items)

> Repositories: [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![Townhouse Interior Automation Space](assets/05-smart-residence/res_01_townhouse_stair_interior.jpg)<br/>**30. Smart Townhouse Interior Deployment**: Whole-building zoned smart lighting and video intercom integrated from the low-voltage rough-in stage. | ![Detached Smart Residence Exterior](assets/05-smart-residence/res_02_townhouse_exterior.jpg)<br/>**31. Detached Smart Villa Site Exterior**: Equipped with motorized garage gate automation, outdoor intercom stations, and whole-home security telemetry. | ![Courtyard Automatic Irrigation & Lighting](assets/05-smart-residence/res_03_courtyard_view_indoor.jpg)<br/>**32. Courtyard Environmental Automation**: Integrates automatic landscape irrigation with scheduled night lighting. |
| ![Balcony Landscape Irrigation & Perimeter Lights](assets/05-smart-residence/res_04_balcony_garden_top.jpg)<br/>**33. Terrace Automated Irrigation & Perimeter Lighting**: Solenoid-valve scheduled planter watering paired with perimeter lighting controls. | ![Residential Lobby Lighting & Access Zone](assets/05-smart-residence/res_05_marble_lobby_lighting.jpg)<br/>**34. Entrance Lobby Lighting & Access Zone**: Features grouped zoned lobby illumination and centralized entrance access management. | ![Courtyard Garden Sunset Lighting](assets/05-smart-residence/res_06_courtyard_garden_view.jpg)<br/>**35. Courtyard Sunset Lighting Automation**: Exterior landscape fixtures automatically turn on and off on a sunset schedule. |
| ![Rooftop Terrace Scheduled Outdoor Lighting](assets/05-smart-residence/res_07_rooftop_terrace_pergola.jpg)<br/>**36. Rooftop Terrace Scheduled Lighting**: Rooftop leisure lighting and perimeter sensors managed centrally through the whole-home gateway. | ![Modern Detached Smart Residence Community](assets/05-smart-residence/res_08_stone_facade_townhouse.jpg)<br/>**37. Detached Smart Residential Site Exterior**: Integrates garage gate access, outdoor video intercom, and multi-floor lighting/HVAC automation. | |

---

### 6. AI Automated Video Pipeline & Channel Operations Records (7 Items)

> Repository: [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio)

| | | |
| :---: | :---: | :---: |
| ![28-Day Traffic Overview Metrics](assets/06-ai-youtube/ai_01_analytics_28d_overview.jpg)<br/>**38. 28-Day Traffic Overview**: Recorded **196,917 views**, **11,000+ watch hours**, and **+2,032 net subscribers** over a 28-day window. | ![Top 10 Content Performance Table](assets/06-ai-youtube/ai_02_analytics_top_videos.jpg)<br/>**39. Top 10 Video Metrics Ranking**: Single automated pipeline outputs reached up to **34,282 views** with **30%–48%** average percentage viewed. | ![Studio Dashboard Baseline Snapshot](assets/06-ai-youtube/ai_03_studio_dashboard_phase1.jpg)<br/>**40. Studio Dashboard Snapshot (Baseline)**: Reached **4,332 subscribers** with membership monetization unlocked; latest video achieved **7.7% CTR** and **1,508 views**. |
| ![Studio Dashboard Growth Snapshot](assets/06-ai-youtube/ai_04_studio_dashboard_phase2.jpg)<br/>**41. Studio Growth Comparison Snapshot**: Subscriber count climbed to **4,423** within two days, while recent upload views grew to **7,128** (**4:06** avg duration). | ![Cumulative Subscriber Count Card](assets/06-ai-youtube/ai_05_studio_dashboard_latest.jpg)<br/>**42. Cumulative Subscriber Milestone**: Reached **4,538 subscribers** under sustained automated bilingual subtitle production. | ![Batch Video Publishing & Status List](assets/06-ai-youtube/ai_06_videos_batch_production.jpg)<br/>**43. Batch Production & Publishing Log**: Accumulated **97** processed video releases, maintaining **100.0%** like ratios across listed uploads. |
| ![Top Performing Long-Tail View Counts](assets/06-ai-youtube/ai_07_channel_popular_stats.jpg)<br/>**44. Long-Tail Popular Video Performance**: Top five automated releases achieved cumulative counts of **45K, 35K, 34K, 29K, and 15K views**. | | |
