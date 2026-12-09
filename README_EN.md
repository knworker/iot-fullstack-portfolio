# Field Electromechanical Integration, Retrofits & Embedded Hardware Portfolio

[繁體中文](README.md)

This repository indexes engineering work across field electrical installation, commercial equipment retrofits, 4-layer PCB layout, Embedded Linux BSP maintenance, and multi-protocol bridging, paired with photos from live sites, switchboards, and test benches.

---

## Scope

- **Power Wiring & Smart Device Installation**: Main switchboard busbars, single-phase RS-485 digital wattmeters, magnetic contactors, split-core CT clamps, and PoE/VLAN cabling.
- **Commercial Equipment Retrofits**: RS-232 bill acceptors, RFID top-up kiosks, commercial dryer timer controllers, motorized roller shutters, and solenoid-valve water lines.
- **4-Layer PCB & Embedded Linux**: 4-layer PCB layout with PoE power, isolated DC-DC conversion, and Ethernet (Gerber, BOM, CPL, 3D STEP), plus ARM926 7-inch touch panel Linux BSP maintenance.
- **Multi-Protocol Integration & Monitoring**: Modbus TCP/RTU, RS-485, bidirectional MQTT sync, HTTP webhook access events, and offline heartbeat alerts.

### Field Wiring & Multi-Protocol System Architecture

```mermaid
flowchart LR
    subgraph PWR_SUB["Switchboard & Power Metering"]
        direction TB
        PWR["Current Transformer (CT)"] -->|"AC Power & Load Sampling"| METER["RS-485 Digital Wattmeter"]
        RELAY["Relay Controller Module"] -->|"Coil Control Circuit"| MC["Magnetic Contactor (MC)"]
    end

    subgraph KIOSK_SUB["Self-Service Top-Up Kiosk"]
        direction TB
        BILL["Bill Acceptor"]
        RFID["RFID Card Reader"]
        LCD["12864 Dot-Matrix LCD (Gen 1)"]
        TOUCH["Touch Display (Gen 2)"]
    end

    subgraph SEC_SUB["Access, Security & PA Paging"]
        direction TB
        FACE["Facial-Recognition Access Terminal"]
        CAM["IP Security Camera"]
        SPK_SIP["SIP Softphone Client"] <-->|"VoIP / SIP"| SPK_GW["VoIP/SIP Audio Gateway"]
        SPK_GW -->|"3.5mm Line-Out"| SPK_AMP["PA Broadcast Speaker"]
    end

    METER -->|"RS-485 / Modbus RTU"| HOST["Embedded Linux Host (Multi-Protocol Bridge / MQTT Broker)"]
    RELAY <-->|"RS-485 / Modbus RTU"| HOST
    BILL <-->|"RS-232"| HOST
    RFID -->|"USB HID (evdev)"| HOST
    HOST -->|"SPI / GPIO"| LCD
    TOUCH <-->|"HDMI / USB Touch"| HOST
    FACE -->|"HTTP Webhook Events"| HOST
    CAM -->|"TCP Socket / SMTP / XML"| HOST
    SPK_GW <-->|"TCP/IP (VLAN)"| HOST

    subgraph NET_SUB["PoE Network, Intercom & Zigbee Mesh"]
        direction TB
        POE["PoE Network Switch (VLAN)"] <-->|"IEEE 802.3af/at (PoE)"| ZGW["PoE Zigbee Multi-Protocol Gateway"]
        ZGW <-->|"Zigbee Mesh (IEEE 802.15.4)"| ZDEV["Zigbee End Devices (Lighting / Switches / Access / Sensors / HVAC)"]
        POE <-->|"TCP/IP (PoE)"| INTER["Indoor Intercom Touch Panel"]
        POE <-->|"TCP/IP (PoE)"| OUTER["Outdoor Video Door Station"]
    end

    subgraph CLOUD_SUB["Cloud Relay, Ops & Control UI"]
        direction TB
        WEB["Web Control UI (smart-home-web-controller)"] <-->|"SQL"| DB[("Access Control Database")]
        GCP["Google Cloud Platform (Relay Endpoint)"] <-->|"HTTPS / WSS"| APP["User Application"]
        GCP <-->|"HTTPS / WSS / Heartbeat"| OPS["Admin Panel & Auto-Recovery Ops"]
    end

    HOST <-->|"TCP/IP (VLAN Trunk)"| POE
    HOST <-->|"MQTT / REST API / WebSocket"| WEB
    HOST <-->|"Private Encrypted Tunnel"| GCP
    HOST <-->|"REST API / OAuth2"| LOCK["Cloud Smart Locks & Appliances"]
```

---

## Engineering Repositories

| Category | Repository | Visibility | Scope |
| :--- | :--- | :---: | :--- |
| **Protocol Bridging & Retrofits** | [smart-home-mqtt-gateway](https://github.com/knworker/smart-home-mqtt-gateway) | `Private` | Modular multi-protocol bridge unifying RS-485 digital wattmeters (Modbus RTU/TCP), RS-232 bill acceptors (9600 8E1 hex handshake), USB HID card readers (Linux evdev), TCP IP camera sockets, local SMTP/XML alarm server, 12864 LCD display (SPI/GPIO), cloud smart locks/appliances (REST/OAuth2), and bidirectional MQTT bus |
| **Facial-Recognition Access & Monitoring** | [face-access-mqtt-gateway](https://github.com/knworker/face-access-mqtt-gateway) | `Private` | HTTP webhook ingestion for access terminals, automated offline heartbeat alerts, relay event forwarding, and WebSocket live status |
| **Factory VoIP & Relay Control** | [factory-sip-broadcast](https://github.com/knworker/factory-sip-broadcast) | `Private` | Automated factory VoIP/SIP paging, scheduled broadcasts, and incoming-call gate relay actuation |
| **Web Control Console** | [smart-home-web-controller](https://github.com/knworker/smart-home-web-controller) | `Private` | Dynamic JSON layout engine and REST API / MQTT control interface across mobile and desktop screens |
| **PCB Hardware & Manufacturing** | [poe-zigbee-gateway-hw](https://github.com/knworker/poe-zigbee-gateway-hw) | `Private` | 80x80 mm 4-layer PCB layout with PoE power, isolated DC-DC conversion, Ethernet interface, and dual wireless modules, plus Gerber, drill, BOM, CPL, and 3D STEP files |
| **Embedded Linux BSP** | [embedded-panel-bsp](https://github.com/knworker/embedded-panel-bsp) | `Private` | Embedded Linux BSP for 7-inch touch panels (ARM926 processor, 32 MB SPI NOR partition layout, USB Gadget, and Wi-Fi AP setup) |
| **Automation Scripting & Vision** | [ai-subtitle-video-studio](https://github.com/knworker/ai-subtitle-video-studio) | `Private` | Python speech-to-subtitle, bilingual translation, and batch rendering scripts |
| **Video Frame Processing** | [fps-up-VapourSynth-RIFE](https://github.com/knworker/fps-up-VapourSynth-RIFE) | `Public` | Real-time AI model frame-interpolation script for Windows |

---

## Field Installations & Hardware Records

### Main Switchboards, RS-485 Meters & Commercial Retrofits

| | | |
| :---: | :---: | :---: |
| ![Single-Floor Smart Meter & Relay Box](assets/01-power-retrofit/rental_01_smart_meter_box.jpg)<br/>**Single-Floor Meter & Relay Box**: Single-phase RS-485 meters with high-power relays and wireless modules for room billing and overload cutoff. | ![Multi-Floor Main Metering Switchboard](assets/01-power-retrofit/rental_02_smart_meter_panel_full.jpg)<br/>**Multi-Floor Main Distribution Panel**: Dual-row meter switchboard with busbars and contactors. | ![Corridor Self-Service Top-Up Kiosk](assets/01-power-retrofit/rental_03_kiosk_hallway_install.jpg)<br/>**Corridor Top-Up Kiosk**: Recessed self-service payment kiosk installed in a rental apartment hallway for 24/7 tenant top-ups. |
| ![RFID & Bill-Acceptor Top-Up Terminal](assets/01-power-retrofit/rental_04_auto_topup_kiosk.jpg)<br/>**RFID & Cash Top-Up Terminal**: Combines a bill acceptor, RFID reader, and 12864 dot-matrix LCD for electricity and dryer balance top-ups. | ![Smart Dryer RFID Timer Module](assets/01-power-retrofit/rental_05_dryer_iot_rfid_module.jpg)<br/>**Dryer RFID Timer Module**: RFID power controller and countdown display deducting balance by actual runtime seconds. | ![Commercial Dryer IoT Retrofit](assets/01-power-retrofit/rental_06_self_service_dryer.jpg)<br/>**Commercial Dryer Retrofit**: Networked billing box mounted on top of commercial tumble dryers in actual operation. |

---

### Control Modules, Sensors & Test Benches

| | | |
| :---: | :---: | :---: |
| ![IoT Product Showroom Overview](assets/02-hardware-bench/hw_02_showroom_overview.jpg)<br/>**Product Showroom Area**: Whole-home touch control panels, outdoor door stations, and Zigbee sensors on display. | ![Indoor Control Panel & Intercom Display](assets/02-hardware-bench/hw_03_intercom_panel_display.jpg)<br/>**Intercom & Indoor Panel Test Area**: Wired metal keypad door station, wall-mounted touch screen, and audible/visual alarm unit. | ![Zigbee End-Device Matrix](assets/02-hardware-bench/hw_04_iot_product_lineup.jpg)<br/>**Zigbee Device Lineup**: Scene switches, door/window contacts, universal IR blasters, dual-way relays, and SOS buttons. |
| ![Curtain Motor & CT Clamp Kit](assets/02-hardware-bench/hw_05_sensors_curtain_kit.jpg)<br/>**Curtain Motor & Power Sensing Kit**: Motorized curtain track drives, current-transformer (CT) clamps, and multi-gang smart switches. | | |

---

### Embedded Control Panels, Access Devices & Controllers

| | | |
| :---: | :---: | :---: |
| ![Facial Recognition Access Terminal](assets/03-panels-actuators/panel_01_face_access_terminal.jpg)<br/>**Facial-Recognition Terminal**: Wall-mounted dual-camera terminal at an entryway showing live recognition status and unlocking the door relay. | ![Wall Tablet & Smart Remote Control](assets/03-panels-actuators/panel_02_wall_tablet_switches.jpg)<br/>**Wall Tablet & Wireless Remote**: Wall-mounted control tablet paired with wireless scene remotes. | ![Indoor Panel Live Camera Feed](assets/03-panels-actuators/panel_03_indoor_panel_camera_ui.jpg)<br/>**Indoor Panel Camera Feed**: Wall panel streaming live video from garage and entrance cameras. |
| ![Smart Door Lock Installation](assets/03-panels-actuators/panel_04_smart_door_lock.jpg)<br/>**Smart Door Lock**: Installed entryway lock supporting fingerprint, RFID card, PIN, and remote IoT event logging. | ![Motorized Roller Shutter IoT Controller](assets/03-panels-actuators/panel_05_roller_shutter_controller.jpg)<br/>**Roller Shutter IoT Controller**: Dual motorized roller shutters wired to a wall smart relay box with app control and status feedback. | ![Smart-Home Touch Panel & Intercom](assets/03-panels-actuators/panel_06_wall_touch_panel_intercom.jpg)<br/>**Touch Control Panel & Intercom**: Wall-mounted touch screen for device control, security alerts, and video intercom. |
| ![Residential Wall Control Terminal](assets/03-panels-actuators/panel_07_residential_wall_panel.jpg)<br/>**Living Area Wall Panel**: Installed in the living space for lighting and scene switching. | | |

---

### Multi-Floor Rough-In Wiring & Outdoor Scheduling

| | | |
| :---: | :---: | :---: |
| ![Townhouse Interior Automation Space](assets/04-field-sites/res_01_townhouse_stair_interior.jpg)<br/>**Townhouse Interior Deployment**: Whole-house zoned lighting and video intercom. | ![Detached Smart Residence Exterior](assets/04-field-sites/res_02_townhouse_exterior.jpg)<br/>**Detached Villa Exterior**: Motorized garage gate control, outdoor door station, and whole-house security network. | ![Courtyard Automatic Irrigation & Lighting](assets/04-field-sites/res_03_courtyard_view_indoor.jpg)<br/>**Courtyard Irrigation & Night Lights**: Automatic garden watering paired with scheduled exterior lighting. |
| ![Balcony Landscape Irrigation & Perimeter Lights](assets/04-field-sites/res_04_balcony_garden_top.jpg)<br/>**Terrace Irrigation & Perimeter Lights**: Solenoid-valve planter watering on a timer alongside perimeter light schedules. | ![Residential Lobby Lighting & Access Zone](assets/04-field-sites/res_05_marble_lobby_lighting.jpg)<br/>**Entrance Lobby Lighting & Access**: Grouped lobby lighting zones and centralized door access control. | ![Courtyard Garden Sunset Lighting](assets/04-field-sites/res_06_courtyard_garden_view.jpg)<br/>**Courtyard Sunset Lighting**: Exterior landscape lights turn on and off automatically based on sunset times. |
| ![Rooftop Terrace Scheduled Outdoor Lighting](assets/04-field-sites/res_07_rooftop_terrace_pergola.jpg)<br/>**Rooftop Terrace Lighting & Sensors**: Rooftop lighting and perimeter sensors managed through the home gateway. | ![Modern Detached Smart Residence Community](assets/04-field-sites/res_08_stone_facade_townhouse.jpg)<br/>**Detached Residence Community Site**: Garage gate access, outdoor video intercom, and multi-floor lighting/HVAC automation. | |

---

### Zoned Lighting, AV Systems & Scene Integration

| | | |
| :---: | :---: | :---: |
| ![RGB Mirror Accent Lighting](assets/05-lighting-av/home_01_rgb_mirror_lighting.jpg)<br/>**Entryway RGB Mirror**: Custom mirror frame with linear RGB color transitions triggered by entry sensors and scene presets. | ![Home Lounge RGB Ceiling Strips](assets/05-lighting-av/home_02_ktv_rgb_ceiling_1.jpg)<br/>**Media Room Ceiling Strips**: Ceiling cove RGB DMX/PWM dimming for one-tap movie or party lighting. | ![Mobile App Live Scene Control](assets/05-lighting-av/home_03_mobile_scene_control_ui.jpg)<br/>**Mobile Scene Switching**: Handheld UI toggling power zones, audio racks, and rainbow gradient lighting presets. |
| ![Complete Media & Audio Room](assets/05-lighting-av/home_04_ktv_rgb_ceiling_2.jpg)<br/>**AV Theater & Lighting Room**: Combined control of large displays, surround sound, and multi-circuit ambient lights. | ![Marble Living Room Blue Scene](assets/05-lighting-av/home_05_living_scene_blue.jpg)<br/>**Marble Living Room (Cool Blue)**: Switched to cool blue lighting for reception mood. | ![Marble Living Room Warm Reception Scene](assets/05-lighting-av/home_06_living_scene_warm.jpg)<br/>**Marble Living Room (Warm White)**: Switched to bright warm-white lighting for everyday hosting. |
| ![Double-Height Loft Living Lighting](assets/05-lighting-av/home_07_loft_living_lighting.jpg)<br/>**Villa Living Room Lighting**: Grouped track lights, downlights, cove strips, motorized curtains, and door intercom. | ![Motorized Rail Ultra-Short-Throw Theater](assets/05-lighting-av/home_08_laser_projector_theater.jpg)<br/>**120-Inch Laser TV Theater**: Ultra-short-throw laser TV on a motorized sliding rail controlled via IR and network presets for one-tap movie mode. | ![Open-Plan Kitchen Island Lighting](assets/05-lighting-av/home_09_loft_kitchen_1.jpg)<br/>**Kitchen Island Lighting & Power**: Smart switches planned during rough-in to control dining and island pendant circuits. |
| ![Kitchen & Courtyard Night Lighting](assets/05-lighting-av/home_10_loft_kitchen_2.jpg)<br/>**Dining & Courtyard Lighting**: Indoor main fixtures and outdoor garden lights linked on the same schedule. | ![Modern Living Room Linear Cove Lighting](assets/05-lighting-av/home_11_modern_living_curtain.jpg)<br/>**Dual-Layer Cove Lighting & Curtains**: Double-layer ceiling circuits and motorized curtain power points planned before drywall, with neat field wiring. | ![Moss Wall Lounge Lighting & Ventilation](assets/05-lighting-av/home_12_moss_wall_lounge.jpg)<br/>**Moss Wall Reception Lounge**: Proximity entry triggers, quiet automated ventilation, and accent lighting. |

### Live Scene & Actuator Integration Demo

[![Smart Residence Scene Automation Demo Preview](assets/05-lighting-av/home_13_scene_automation_demo.gif)](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4)

**Reception Lounge Whole-Space & RGB AV Scenes**: Recorded in the moss wall reception lounge, showing Arrival Mode (lights, HVAC, BGM, motorized shutter), Theater Mode, Music Mode (audio-reactive RGB strips and breathing light), Departure Mode, Welcome Mode (voice greeting), and one-tap RGB marquee presets.
[Download Video](https://github.com/knworker/iot-fullstack-portfolio/releases/download/media-v1/smart-home-scene-automation-demo.mp4)
