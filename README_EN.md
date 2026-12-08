# IoT Systems, Embedded Hardware & Automation Portfolio

[繁體中文](README.md)

This repository indexes my IoT, embedded hardware/BSP, gateway, and media automation projects, along with field photos, system screenshots, and live scene-automation demo videos.

---

## Project Repositories

| Category | Repository | Description |
| :--- | :--- | :--- |
| **IoT Hardware & BSP** | [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | 4-layer 80x80 mm PCB design (TPS2376 PoE PD, F0505S isolated DC-DC, ESP32 + CC2652P Zigbee, LAN8720A RMII) with Gerber, drill, BOM, CPL, and STEP/GLB files |
| **IoT Hardware & BSP** | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | Embedded Linux 7-inch indoor panel BSP (Nuvoton N32926 ARM926, 32 MB SPI NOR partition layout, USB Gadget, and Wi-Fi AP setup) |
| **Multi-Protocol Gateways** | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | Node-RED IoT bridge connecting Modbus TCP/RTU, RS-485 energy meters, USB HID top-up kiosks, TCP, SMTP, and MQTT state sync |
| **Access & VoIP Systems** | [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | HTTP webhook receiver for facial-recognition terminals, offline heartbeat monitoring, MQTT event forwarding, and WebSocket live view |
| **Access & VoIP Systems** | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast) | Node-RED + PJSUA factory VoIP/SIP auto-answer paging, scheduled broadcasts, and incoming-call gate relay control |
| **Web Control Portal** | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | Smart-home web controller using dynamic JSON layouts, REST APIs, and two-way MQTT status sync |
| **AI & Automation** | [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio) | Python ASR transcription, domain-glossary bilingual translation, highlight scoring, Furigana ruby annotation, and ASS/FFmpeg rendering scripts |
| **Video Processing (OSS)** | [fps-up-VapourSynth-RIFE](https://github.com/knworker/fps-up-VapourSynth-RIFE) | Real-time Windows frame-interpolation script using VapourSynth and RIFE optical flow |

---

## Field Photos & System Records

### 1. IoT Devices & Showroom Wall

> Repositories: [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![IoT Product Showroom Overview](assets/01-hardware/hw_02_showroom_overview.jpg)<br/>**Product Showroom Wall**: Whole-home touch control panels, outdoor door stations, and Zigbee sensors on display. | ![Indoor Control Panel & Intercom Display](assets/01-hardware/hw_03_intercom_panel_display.jpg)<br/>**Intercom & Indoor Panel Test Wall**: Wired metal keypad door station, wall-mounted touch screen, and audible/visual alarm unit. | ![Zigbee End-Device Matrix](assets/01-hardware/hw_04_iot_product_lineup.jpg)<br/>**Zigbee Device Lineup**: Scene switches, door/window contacts, universal IR blasters, dual-way relays, and SOS buttons. |
| ![Curtain Motor & CT Clamp Kit](assets/01-hardware/hw_05_sensors_curtain_kit.jpg)<br/>**Curtain Motor & Power Sensing Kit**: Motorized curtain track drives, current-transformer (CT) clamps, and multi-gang smart switches. | | |

---

### 2. Access Control, Indoor Panels & Motorized Shutters

> Repositories: [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast)

| | | |
| :---: | :---: | :---: |
| ![Facial Recognition Access Terminal](assets/02-access-panel/panel_01_face_access_terminal.jpg)<br/>**Facial-Recognition Terminal**: Wall-mounted dual-camera terminal at an entryway showing live recognition status and unlocking the door relay. | ![Wall Tablet & Smart Remote Control](assets/02-access-panel/panel_02_wall_tablet_switches.jpg)<br/>**Wall Tablet & Wireless Remote**: Wall-mounted control tablet paired with wireless scene remotes. | ![Indoor Panel Live Camera Feed](assets/02-access-panel/panel_03_indoor_panel_camera_ui.jpg)<br/>**Indoor Panel Camera Feed**: Wall panel streaming live video from garage and entrance cameras. |
| ![Smart Door Lock Installation](assets/02-access-panel/panel_04_smart_door_lock.jpg)<br/>**Smart Door Lock**: Installed entryway lock supporting fingerprint, RFID card, PIN, and remote IoT event logging. | ![Motorized Roller Shutter IoT Controller](assets/02-access-panel/panel_05_roller_shutter_controller.jpg)<br/>**Roller Shutter IoT Controller**: Dual motorized roller shutters wired to a wall smart relay box with app control and status feedback. | ![Smart-Home Touch Panel & Intercom](assets/02-access-panel/panel_06_wall_touch_panel_intercom.jpg)<br/>**Touch Control Panel & Intercom**: Wall-mounted touch screen for device control, security alerts, and video intercom. |
| ![Residential Wall Control Terminal](assets/02-access-panel/panel_07_residential_wall_panel.jpg)<br/>**Living Area Wall Panel**: Installed in the living space for lighting and scene switching. | | |

---

### 3. Smart Rental Automation: RS-485 Meters, Top-Up Kiosk & Dryers

> Repositories: [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller)

| | | |
| :---: | :---: | :---: |
| ![Single-Floor Smart Meter & Relay Box](assets/03-smart-rental/rental_01_smart_meter_box.jpg)<br/>**Single-Floor Meter & Relay Box**: Six single-phase RS-485 meters with high-power relays and wireless modules for room billing and overload cutoff. | ![Multi-Floor Main Metering Switchboard](assets/03-smart-rental/rental_02_smart_meter_panel_full.jpg)<br/>**Multi-Floor Main Distribution Panel**: Dual-row meter switchboard with busbars and contactors sending total load and tenant readings to the cloud via MQTT. | ![Corridor Self-Service Top-Up Kiosk](assets/03-smart-rental/rental_03_kiosk_hallway_install.jpg)<br/>**Corridor Top-Up Kiosk**: Recessed self-service payment kiosk installed in a rental apartment hallway for 24/7 tenant top-ups. |
| ![RFID & Bill-Acceptor Top-Up Terminal](assets/03-smart-rental/rental_04_auto_topup_kiosk.jpg)<br/>**RFID & Cash Top-Up Terminal**: Combines a bill acceptor, RFID reader, and 12864 dot-matrix LCD for electricity and dryer balance top-ups. | ![Smart Dryer RFID Timer Module](assets/03-smart-rental/rental_05_dryer_iot_rfid_module.jpg)<br/>**Dryer RFID Timer Module**: Custom-built RFID power controller and countdown display deducting balance by actual runtime seconds. | ![Commercial Dryer IoT Retrofit](assets/03-smart-rental/rental_06_self_service_dryer.jpg)<br/>**Commercial Dryer Retrofit**: Networked billing box mounted on top of commercial tumble dryers in actual operation. |

---

### 4. Smart Residence Lighting & AV Integration

> Repositories: [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![RGB Mirror Accent Lighting](assets/04-smart-home/home_01_rgb_mirror_lighting.jpg)<br/>**Entryway RGB Mirror**: Custom mirror frame with linear RGB color transitions triggered by entry sensors and scene presets. | ![Home Lounge RGB Ceiling Strips](assets/04-smart-home/home_02_ktv_rgb_ceiling_1.jpg)<br/>**Media Room Ceiling Strips**: Ceiling cove RGB DMX/PWM dimming for one-tap movie or party lighting. | ![Mobile App Live Scene Control](assets/04-smart-home/home_03_mobile_scene_control_ui.jpg)<br/>**Mobile Scene Switching**: Handheld UI toggling power zones, audio racks, and rainbow gradient lighting presets. |
| ![Complete Media & Audio Room](assets/04-smart-home/home_04_ktv_rgb_ceiling_2.jpg)<br/>**AV Theater & Lighting Room**: Combined control of large displays, surround sound, and multi-circuit ambient lights. | ![Marble Living Room Blue Scene](assets/04-smart-home/home_05_living_scene_blue.jpg)<br/>**Marble Living Room (Cool Blue)**: Switched to cool blue lighting for reception mood. | ![Marble Living Room Warm Reception Scene](assets/04-smart-home/home_06_living_scene_warm.jpg)<br/>**Marble Living Room (Warm White)**: Switched to bright warm-white lighting for everyday hosting. |
| ![Double-Height Loft Living Lighting](assets/04-smart-home/home_07_loft_living_lighting.jpg)<br/>**Villa Living Room Lighting**: Grouped track lights, downlights, cove strips, motorized curtains, and door intercom. | ![Motorized Rail Ultra-Short-Throw Theater](assets/04-smart-home/home_08_laser_projector_theater.jpg)<br/>**120-Inch Laser TV Theater**: Ultra-short-throw laser TV on a motorized sliding rail controlled via IR and network presets for one-tap movie mode. | ![Open-Plan Kitchen Island Lighting](assets/04-smart-home/home_09_loft_kitchen_1.jpg)<br/>**Kitchen Island Lighting & Power**: Smart switches planned during rough-in to control dining and island pendant circuits. |
| ![Kitchen & Courtyard Night Lighting](assets/04-smart-home/home_10_loft_kitchen_2.jpg)<br/>**Dining & Courtyard Lighting**: Indoor main fixtures and outdoor garden lights linked on the same schedule. | ![Modern Living Room Linear Cove Lighting](assets/04-smart-home/home_11_modern_living_curtain.jpg)<br/>**Dual-Layer Cove Lighting & Curtains**: Double-layer ceiling circuits and motorized curtain power points planned before drywall, with neat field wiring. | ![Moss Wall Lounge Lighting & Ventilation](assets/04-smart-home/home_12_moss_wall_lounge.jpg)<br/>**Moss Wall Reception Lounge**: Proximity entry triggers, quiet automated ventilation, and accent lighting. |

#### Live Scene-Automation Demo Videos

| | |
| :---: | :---: |
| [![Smart Residence Scene Automation Demo Preview](assets/04-smart-home/home_13_scene_automation_demo.gif)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4)<br/>**Reception Lounge Whole-Space & RGB AV Scenes (4m 31s / 1080p)**<br/>Recorded in the moss wall reception lounge, showing Arrival Mode (lights, HVAC, BGM, motorized shutter), Theater Mode, Music Mode (audio-reactive RGB strips and breathing light), Departure Mode, Welcome Mode (voice greeting), and one-tap RGB marquee presets.<br/>[▶ Download / Watch Full 1080p Video (MP4, 91.8 MB)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4) | [![Smart-Home Showroom Voice & Sensor Automation Demo Preview](assets/04-smart-home/home_14_showroom_voice_automation_demo.gif)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-showroom-voice-automation-demo.mp4)<br/>**Showroom Voice, Occupancy & Alarm-Linked Scenes (2m 20s / 720p)**<br/>Showroom demo covering Arrival Auto Mode (lights/fan on, motorized curtains closed), voice control (AC and TV/music), occupancy-triggered lighting, Sleep Mode, Wake-Up Mode (phone alarm opens curtains and turns off AC/fan), and Departure Mode.<br/>[▶ Download / Watch Full 720p Video (MP4, 22.5 MB)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-showroom-voice-automation-demo.mp4) |

---

### 5. Townhouse & Detached Villa Field Sites

> Repositories: [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway)

| | | |
| :---: | :---: | :---: |
| ![Townhouse Interior Automation Space](assets/05-smart-residence/res_01_townhouse_stair_interior.jpg)<br/>**Townhouse Interior Deployment**: Whole-house zoned lighting and video intercom integrated starting from low-voltage rough-in. | ![Detached Smart Residence Exterior](assets/05-smart-residence/res_02_townhouse_exterior.jpg)<br/>**Detached Villa Exterior**: Motorized garage gate control, outdoor door station, and whole-house security network. | ![Courtyard Automatic Irrigation & Lighting](assets/05-smart-residence/res_03_courtyard_view_indoor.jpg)<br/>**Courtyard Irrigation & Night Lights**: Automatic garden watering paired with scheduled exterior lighting. |
| ![Balcony Landscape Irrigation & Perimeter Lights](assets/05-smart-residence/res_04_balcony_garden_top.jpg)<br/>**Terrace Irrigation & Perimeter Lights**: Solenoid-valve planter watering on a timer alongside perimeter light schedules. | ![Residential Lobby Lighting & Access Zone](assets/05-smart-residence/res_05_marble_lobby_lighting.jpg)<br/>**Entrance Lobby Lighting & Access**: Grouped lobby lighting zones and centralized door access control. | ![Courtyard Garden Sunset Lighting](assets/05-smart-residence/res_06_courtyard_garden_view.jpg)<br/>**Courtyard Sunset Lighting**: Exterior landscape lights turn on and off automatically based on sunset times. |
| ![Rooftop Terrace Scheduled Outdoor Lighting](assets/05-smart-residence/res_07_rooftop_terrace_pergola.jpg)<br/>**Rooftop Terrace Lighting & Sensors**: Rooftop lighting and perimeter sensors managed through the home gateway. | ![Modern Detached Smart Residence Community](assets/05-smart-residence/res_08_stone_facade_townhouse.jpg)<br/>**Detached Residence Community Site**: Garage gate access, outdoor video intercom, and multi-floor lighting/HVAC automation. | |

---

### 6. AI Subtitle Pipeline & Channel Metrics

> Repository: [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio)

| | | |
| :---: | :---: | :---: |
| ![28-Day Traffic Overview Metrics](assets/06-ai-youtube/ai_01_analytics_28d_overview.jpg)<br/>**28-Day Traffic Overview**: 196,917 views, 11,000+ watch hours, and +2,032 subscribers over 28 days. | ![Top 10 Content Performance Table](assets/06-ai-youtube/ai_02_analytics_top_videos.jpg)<br/>**Top 10 Videos**: Automated pipeline outputs reached up to 34,282 views with 30%–48% average percentage viewed. | ![Studio Dashboard Baseline Snapshot](assets/06-ai-youtube/ai_03_studio_dashboard_phase1.jpg)<br/>**Studio Dashboard (Earlier)**: 4,332 subscribers with memberships enabled; latest video hit 7.7% CTR and 1,508 views. |
| ![Studio Dashboard Growth Snapshot](assets/06-ai-youtube/ai_04_studio_dashboard_phase2.jpg)<br/>**Studio Growth Snapshot**: Subscribers rose to 4,423 in two days, with recent video views climbing to 7,128 (4:06 avg duration). | ![Cumulative Subscriber Count Card](assets/06-ai-youtube/ai_05_studio_dashboard_latest.jpg)<br/>**Subscriber Count**: Reached 4,538 subscribers running the automated bilingual subtitle workflow. | ![Batch Video Publishing & Status List](assets/06-ai-youtube/ai_06_videos_batch_production.jpg)<br/>**Batch Publishing List**: 97 processed videos published, mostly maintaining 100.0% like ratios. |
| ![Top Performing Long-Tail View Counts](assets/06-ai-youtube/ai_07_channel_popular_stats.jpg)<br/>**Top Video View Counts**: Top five videos reached 45K, 35K, 34K, 29K, and 15K cumulative views. | | |
