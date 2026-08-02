# 📡 Прошивка Meshtastic для tern-nRF52840 ProMicro

Плата **tern-nRF52840 ProMicro** полностью поддерживается альтернативной прошивкой [Meshtastic](https://meshtastic.org/) для построения децентрализованных LoRa-сетей.

Благодаря продуманному управлению питанием (LDO ME6217 для экрана и RT9080-33GJ5 для GPS) нода обеспечивает высокую автономию и поддержку всей необходимой периферии.

---

## 💾 Скачать готовую прошивку

Здесь вы можете скачать бинарные файлы с готовой конфигурацией пинов под плату **tern-nRF52840 ProMicro**:

| Версия прошивки | Формат | Описание / Ссылка |
| :--- | :--- | :--- |
| **Meshtastic v2.x (Latest)** | `.uf2` | 📥 **[Скачать firmware-tern-nRF52840-ProMicro.uf2](https://github.com/Ale-maker325/Tern/releases)** *(Быстрая прошивка через Flash-диск)* |
| **Meshtastic v2.x (Latest)** | `.hex` | 📥 **[Скачать firmware-tern-nRF52840-ProMicro.hex](https://github.com/Ale-maker325/Tern/releases)** *(Для прошивки через NRFUtil / DFU)* |

> ℹ️ *Файлы прошивок также доступны в разделе [Releases основного репозитория](https://github.com/Ale-maker325/Tern/releases).*

---

## ⚡ Инструкция по быстрой прошивке (UF2)

1. Подключите плату **tern-nRF52840 ProMicro** к компьютеру через USB-кабель.
2. Переведите плату в режим загрузчика (Bootloader), дважды быстро нажав кнопку **Reset** на плате микроконтроллера.
3. В системе появится новый съемный диск с именем **`NRF52BOOT`** или **`NICENANO`**.
4. Перетащите скачанный файл **`firmware-tern-nRF52840-ProMicro.uf2`** на этот диск.
5. После завершения копирования плата автоматически перезагрузится и запустит Meshtastic.

---

## ⚙️ Аппаратное соответствие пинов (Variant Configuration)

Если вы собираете прошивку самостоятельно из исходного кода Meshtastic, используйте следующие значения маппинга пинов (`variant.h`):

```cpp
// =============================================================================
// КОНФИГУРАЦИЯ ПИНОВ ДЛЯ MESHTASTIC (tern-nRF52840 ProMicro)
// =============================================================================

// --- Радиомодуль Ebyte LoRa (SX1262 / SX1268) ---
#define LORA_SCK        1.11  // SPI Clock
#define LORA_MISO       0.02  // SPI MISO
#define LORA_MOSI       1.15  // SPI MOSI
#define LORA_CS         1.13  // Chip Select
#define LORA_RESET      0.09  // Reset
#define LORA_DIO1       0.10  // Interrupt (IRQ)
#define LORA_BUSY       0.29  // Busy
#define LORA_RXEN       0.17  // RX Enable
// DIO2 внутри модуля используется для переключения TX (RF Switch)

// --- Дисплей OLED 0.96" (I2C) ---
#define I2C_SDA         1.04  // SDA
#define I2C_SCL         0.11  // SCL
#define Oled_Power_En   0.13  // Питание OLED (LDO ME6217): HIGH = On, LOW = Off

// --- Модуль GPS / Управляемая периферия ---
#define PIN_GPS_RX      0.20  // UART RX
#define PIN_GPS_TX      0.22  // UART TX
#define PIN_GPS_EN      0.24  // Питание GPS (LDO RT9080-33GJ5): HIGH = On, LOW = Off

// --- Силовые ключи MOSFET (J4) ---
#define PIN_MOSFET_1    1.06  // Канал 1 (Бузер / Вибро / SSR)
#define PIN_MOSFET_2    1.07  // Канал 2 (Индикация / Доп. нагрузки)

// --- Контроль заряда аккумулятора (ADC) ---
#define BATTERY_PIN     0.31  // АЦП вход делителя напряжения
#define ADC_CHANNEL     31

// --- Индикация ---
#define LED_PIN         0.15  // Синий пользовательский светодиод