# 👷 Tiny Worker Clock — OLED ভার্সন (ESP32 DevKit V1)

[![YouTube](https://img.shields.io/badge/YouTube-Tech%20Raz%20Friday-red?logo=youtube&logoColor=white)](https://youtube.com/@razfriday) [![Facebook](https://img.shields.io/badge/Facebook-MD%20RAZ-1877F2?logo=facebook&logoColor=white)](https://www.facebook.com/mdraz1995)

**ESP32 DevKit V1** আর 0.96" OLED দিয়ে বানানো রেট্রো পিক্সেল স্টাইলের অ্যানিমেটেড ঘড়ি।

একজন ছোট্ট শ্রমিক প্রতি মিনিটে ঘুম থেকে উঠে মই বেয়ে ওঠে, হাতুড়ি পিটিয়ে নতুন সংখ্যা বসায়, ভাঙা টুকরো ঝাড়ু দেয়, গাছে পানি দেয়, তারপর আবার খাটে গিয়ে ঘুমিয়ে পড়ে। 😴

🎬 এই প্রজেক্টের ভিডিও দেখুন আমার ইউটিউব চ্যানেলে: **[Tech Raz Friday](https://youtube.com/@razfriday)**

👤 বানিয়েছেন: **[MD RAZ](https://www.facebook.com/mdraz1995)**

---

## ✨ ফিচার

- ইন্টারনেট (NTP) থেকে সঠিক সময় — বাংলাদেশ সময় (UTC+6)
- প্রতি মিনিটে শ্রমিকের অ্যানিমেশন: মই, হাতুড়ি, ভাঙা টুকরো, ঝাড়ু, গাছে পানি, ঘুম
- সারাদিন পানি পেয়ে গাছ বড় হয়, শেষে ফুল ফোটে
- অ্যালার্ম (ডিফল্ট সকাল **8:00**) — ফোনের ব্রাউজার থেকে বদলানো যায়
- ফোন দিয়ে WiFi সেটআপ — কোড এডিট করার দরকার নেই
- চালু হলেই ক্রেডিট ইন্ট্রো: *"Thanks for using my Project, For More Visit My YouTube Channel"*
- মোবাইলের সেটআপ পেজ আর অ্যালার্ম পেজে নির্মাতার ক্রেডিট ও লিংক
- রেট্রো পিক্সেল আর্ট, ৭-সেগমেন্ট বড় সংখ্যা
- উপরে দিন, তারিখ, অ্যালার্মের সময় আর WiFi সিগন্যাল

## 🛠️ যা যা লাগবে

- **ESP32 DevKit V1** (30-Pin বা 38-Pin যেকোনো স্ট্যান্ডার্ড ESP32 বোর্ড)
- 0.96" I2C OLED (SSD1306, 128×64)
- জাম্পার তার, ব্রেডবোর্ড, Micro-USB / USB-C কেবল
- (ঐচ্ছিক) Active buzzer

---

## 🔌 পিন ডায়াগ্রাম

### 0.96" OLED (SSD1306, I2C)

| OLED পিন | ESP32 DevKit V1 পিন |
|:---:|:---:|
| GND | GND |
| VDD | 3V3 |
| SCK / SCL | GPIO 22 |
| SDA | GPIO 21 |

```
   0.96" OLED              ESP32 DevKit V1
  ┌───────────┐
  │  GND  ●───┼──────────────── GND
  │  VDD  ●───┼──────────────── 3V3
  │  SCK  ●───┼──────────────── GPIO 22
  │  SDA  ●───┼──────────────── GPIO 21
  └───────────┘
```

> ⚠️ VDD অবশ্যই **3V3** এ দিন, 5V এ নয়।

> 💡 দুই রঙের OLED (উপরে হলুদ, নিচে নীল) হলে কোড ডিসপ্লে ১৮০° ঘুরিয়ে দেখায়, যাতে হলুদ অংশ নিচে থাকে। তাই মডিউলটা পিন নিচের দিকে রেখে বসান।

---

## ⚡ Bin ফাইল ফ্ল্যাশ করার নিয়ম

[Releases](../../releases) পেজ থেকে **`TinyWorkerClock_OLED.merged.bin`** ফাইলটা নামান।

এটা একটা **merged bin** (bootloader + partition + app একসাথে), তাই সবসময় **0x0** ঠিকানায় ফ্ল্যাশ করবেন।

> ⚠️ এই bin ফাইলটি **ESP32 DevKit V1 (ESP32-WROOM-32)** বোর্ডের জন্য বানানো।

### পদ্ধতি ১: ব্রাউজার দিয়ে (সবচেয়ে সহজ, কোনো সফটওয়্যার লাগবে না)

1. কম্পিউটারে **Google Chrome** বা **Microsoft Edge** খুলুন।
2. এই পেজে যান: **https://espressif.github.io/esptool-js/**
3. বোর্ডটা USB কেবল দিয়ে কম্পিউটারে লাগান।
4. **Baudrate** `921600` (অথবা `115200`) রেখে **Connect** চাপুন, তালিকা থেকে বোর্ডের COM পোর্ট বেছে নিন।
5. **Flash Address** এ লিখুন `0x0`, পাশে **Choose File** দিয়ে `TinyWorkerClock_OLED.merged.bin` বেছে নিন।
6. **Program** চাপুন। শেষ হলে বোর্ডের **EN** (Reset) বাটন চাপুন।

### পদ্ধতি ২: Flash Download Tool (Windows)

1. Espressif এর সাইট থেকে **Flash Download Tool** নামান:
   https://www.espressif.com/en/support/download/other-tools
2. চালু করে বেছে নিন: **ChipType: ESP32**, **WorkMode: Develop**, **LoadMode: UART** → OK
3. প্রথম লাইনে bin ফাইল বেছে নিন, ঠিকানা লিখুন `0x0`, বাঁ পাশে টিক দিন।
4. **SPI SPEED: 80MHz** (অথবা 40MHz), **SPI MODE: DIO**, ডানে **DoNotChgBin** টিক দিন।
5. নিচে **COM** পোর্ট বেছে নিন, **BAUD: 921600** → **START**
6. "FINISH" দেখালে বোর্ডের **EN** বাটন চাপুন।

### পদ্ধতি ৩: esptool কমান্ড দিয়ে

Python থাকলে:

```bash
pip install esptool
esptool.py --chip esp32 --port COM7 --baud 921600 write_flash 0x0 TinyWorkerClock_OLED.merged.bin
```

`COM7` এর জায়গায় আপনার পোর্ট দিন (Linux/Mac এ `/dev/ttyUSB0` বা `/dev/tty.usbserial-xxxx`)। esptool এর নতুন ভার্সনে কমান্ডটা `esptool --chip esp32 --port COM7 write-flash 0x0 TinyWorkerClock_OLED.merged.bin`।

### বোর্ড কানেক্ট না হলে

- **ডাউনলোড মোড:** অনেক ESP32 DevKit V1 বোর্ডে ফ্ল্যাশ শুরু হলে **BOOT** বাটন চেপে ধরে রাখতে হয়। "Connecting........" লেখা উঠলে বোর্ডের **BOOT** বাটন চেপে ধরুন, ফ্ল্যাশ শুরু হলে ছেড়ে দিন।
- **ড্রাইভার:** COM পোর্ট না দেখালে USB-Serial চিপের ড্রাইভার (**CP2102** বা **CH340**) ইনস্টল করুন।
- **কেবল:** কিছু USB কেবল শুধু চার্জ করে, ডেটা পাঠায় না। ভালো ডেটা কেবল দিয়ে চেষ্টা করুন।
- **সব মুছে নতুন করে:** অদ্ভুত আচরণ করলে আগে পুরো flash মুছে তারপর ফ্ল্যাশ করুন (সেভ করা WiFi আর অ্যালার্মও মুছে যাবে):
  ```bash
  esptool.py --chip esp32 --port COM7 erase_flash
  ```
  ব্রাউজার পদ্ধতিতে **Erase Flash** বাটনও আছে।

---

## 📶 প্রথমবার চালু করা (WiFi সেটআপ)

1. ফ্ল্যাশ করার পর ঘড়ি চালু করুন। প্রথমে ৪ সেকেন্ডের ক্রেডিট ইন্ট্রো দেখাবে, তারপর স্ক্রিনে **"WiFi SETUP"** লেখা আসবে।
2. ফোনের WiFi সেটিংসে গিয়ে **`WorkerClock-By-RAZ`** নেটওয়ার্কে যুক্ত হন (পাসওয়ার্ড লাগবে না)।
3. সেটআপ পেজ নিজে থেকেই খুলবে। না খুললে ব্রাউজারে লিখুন **`192.168.4.1`**
4. তালিকা থেকে আপনার WiFi বেছে নিন, পাসওয়ার্ড দিন → **সেভ করো**
5. ঘড়ি রিস্টার্ট হয়ে WiFi তে যুক্ত হবে আর সময় দেখাবে। 🎉

WiFi একবার সেভ হলে বিদ্যুৎ চলে গেলেও মনে থাকে। রাউটার দেরিতে চালু হলে ঘড়ি নিজেই কিছুক্ষণ পর পর আবার চেষ্টা করে।

## ⏰ অ্যালার্ম বদলানো

ডিফল্ট অ্যালার্ম **সকাল 8:00**।

1. ঘড়ি চালু হওয়ার সময় স্ক্রিনে একটা IP দেখায় (যেমন `192.168.0.105`)।
2. ফোন একই WiFi তে রেখে ব্রাউজারে সেই IP খুলুন। অনেক ফোনে **`http://workerclock.local`** লিখলেও খোলে।
3. সময় বেছে নিয়ে **সেভ করো** চাপুন।

এই পেজে **WiFi বদলাও** বাটনও আছে।

## 🔘 BOOT বাটন (GPIO 0)

| কাজ | ফলাফল |
|---|---|
| একবার চাপুন | অ্যালার্ম চালু / বন্ধ |
| অ্যালার্ম বাজার সময় চাপুন | অ্যালার্ম থামবে |
| ৫ সেকেন্ড চেপে ধরে রাখুন | সেভ করা WiFi মুছে আবার সেটআপ মোডে যাবে |

## 🔔 Buzzer (ঐচ্ছিক)

Active buzzer এর **+** পিন **GPIO 25** এ আর **−** পিন **GND** এ লাগান। চালু করতে কোডে `USE_BUZZER` কে `1` করে নিজে কম্পাইল করতে হবে।

---

## ❓ সমস্যা ও সমাধান

| সমস্যা | সমাধান |
|---|---|
| OLED এ কিছুই আসে না | তার আবার মিলিয়ে দেখুন (SDA → GPIO 21, SCL → GPIO 22)। VDD যেন 3V3 তে থাকে। কোড 0x3C আর 0x3D দুই ঠিকানাতেই খোঁজে। |
| লেখা উল্টো দেখায় | মডিউলটা ঘুরিয়ে বসান, অথবা কোডে `SCREEN_ROTATION` কে `0` করে কম্পাইল করুন। |
| সময় ভুল দেখায় | ঘড়ি বাংলাদেশ সময়ে (UTC+6) সেট করা। অন্য দেশের জন্য কোডে `TZ_INFO` বদলান। |
| "NO WIFI" দেখায় | BOOT ৫ সেকেন্ড চেপে রেখে WiFi আবার সেটআপ করুন। |

---

## 🧑‍💻 নিজে কোড থেকে bin বানাতে চাইলে

1. **Arduino IDE** তে **esp32 by Espressif** বোর্ড প্যাকেজ ইনস্টল করুন।
2. Library Manager থেকে এই লাইব্রেরিগুলো ইনস্টল করুন:
   - **Adafruit SSD1306 (by Adafruit)**
   - **Adafruit GFX Library (by Adafruit)**
3. `TinyWorkerClock_OLED/TinyWorkerClock_OLED.ino` ফাইলটা খুলুন।
4. Tools মেনু:
   - Board: **ESP32 Dev Module**
   - Upload Speed: **921600**
   - Flash Size: **4MB (32Mb)**
   - Partition Scheme: **Default 4MB with spiffs**
5. **Sketch → Export Compiled Binary** চাপুন।
6. `build/esp32.esp32.esp32/` ফোল্ডারে `TinyWorkerClock_OLED.ino.merged.bin` পাবেন। এটাই 0x0 ঠিকানায় ফ্ল্যাশ করার ফাইল।

## 📁 ফোল্ডার

```
├── README.md
└── TinyWorkerClock_OLED/
    └── TinyWorkerClock_OLED.ino
```

---

## 🙏 ক্রেডিট

**MD RAZ** — প্রজেক্ট, কোড ও ভিডিও

| | নাম | লিংক |
|---|---|---|
| ▶️ YouTube | **Tech Raz Friday** | [https://youtube.com/@razfriday](https://youtube.com/@razfriday) |
| 📘 Facebook | **MD RAZ** | [https://www.facebook.com/mdraz1995](https://www.facebook.com/mdraz1995) |

এই প্রজেক্টের পুরো ভিডিও আর এরকম আরও প্রজেক্ট দেখতে চ্যানেলটা **সাবস্ক্রাইব** করুন, আর ভালো লাগলে রিপোজিটরিতে একটা ⭐ দিন!

[![Subscribe](https://img.shields.io/badge/Subscribe-YouTube-red?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@razfriday?sub_confirmation=1) [![Follow](https://img.shields.io/badge/Follow-Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/mdraz1995)
