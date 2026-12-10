# Кастомная прошивка GRBL-Mega для лазерного станка (2 оси X/Y)

> **Авторский опыт:** Вадим + Qwen  
> **Оборудование:** Arduino Mega 2560 + RAMPS 1.4  
> **Софт управления:** MeerK40t (режим Grbl-Diode)  
> **Среда разработки:** VSCodium + PlatformIO  
> **Дата:** 10 декабря 2026 г.

---

## 🎯 Цель проекта

Создать стабильную прошивку GRBL для лазерного станка с **двумя осями (X, Y)**, где:
- Ось Z физически отсутствует (драйвер пустует на RAMPS)
- Хоминг работает только по X и Y
- Концевики установлены в "нулевом" углу (левый верхний для экранной системы координат)
- Мягкие лимиты работают корректно

---

## 🐛 Исходная проблема

При попытке хоминга (`$H`) станок выдавал:
```
ALARM:9 Homing fail. Could not find limit switch within search distances.
```
Координаты после хоминга были огромными отрицательными числами:
```
<Idle|WPos:-387.994,-347.999,15.000|...>
```
Причина: GRBL пытался хоминговать несуществующую ось Z, а после сбоя не применял смещение WCO.

---

## 🛠️ Решение: кастомная прошивка

### 1. Установка проекта в PlatformIO

```bash
mkdir ~/Документы/PlatformIO/Projects/grbl-mega-ramps
cd ~/Документы/PlatformIO/Projects/grbl-mega-ramps
git clone https://github.com/gnea/grbl-Mega.git
mkdir -p src include
cp -r grbl-Mega/grbl/* src/
```

### 2. Файл `platformio.ini`

```ini
[env:mega2560]
platform = atmelavr
board = megaatmega2560
monitor_speed = 115200
upload_speed = 115200
upload_port = /dev/ttyUSB0

build_flags =
    -I src
    -Os
    -DDEFAULTS_RAMPS_BOARD
    -DCPU_MAP_2560_RAMPS_BOARD
```

> ⚠️ **Важно:** `framework = arduino` НЕ НУЖЕН! GRBL работает как самостоятельный проект.

### 3. Ключевые изменения в `src/config.h`

```c
// Активируем профиль для RAMPS 1.4
#define DEFAULTS_RAMPS_BOARD
#define CPU_MAP_2560_RAMPS_BOARD

// Хоминг ТОЛЬКО по X и Y (ось Z отключена)
#ifdef DEFAULTS_RAMPS_BOARD
  #define HOMING_CYCLE_0 (1<<X_AXIS)   // Home X axis
  #define HOMING_CYCLE_1 (1<<Y_AXIS)   // Home Y axis
  // #define HOMING_CYCLE_2 (1<<Z_AXIS)   // Z отключена!
#endif

// КРИТИЧЕСКИ ВАЖНО для лазерных станков с концевиками в нуле
#define HOMING_FORCE_SET_ORIGIN
```

> 💡 **Почему `HOMING_FORCE_SET_ORIGIN`?**  
> По умолчанию GRBL считает, что после хоминга в минус всё поле — отрицательное.  
> Эта опция заставляет GRBL считать точку концевика истинным нулём (0,0),  
> а поле идёт в плюс. Это решает проблему координат `-388, -348`.

### 4. Настройка параметров в `src/defaults.h`

В блоке `#ifdef DEFAULTS_RAMPS_BOARD` прописываем реальные параметры станка:

```c
#ifdef DEFAULTS_RAMPS_BOARD
  #define DEFAULT_X_STEPS_PER_MM 77.929
  #define DEFAULT_Y_STEPS_PER_MM 77.848
  #define DEFAULT_Z_STEPS_PER_MM 80.0
  
  #define DEFAULT_X_MAX_RATE 20000.0
  #define DEFAULT_Y_MAX_RATE 20000.0
  #define DEFAULT_Z_MAX_RATE 500.0
  
  #define DEFAULT_X_ACCELERATION 400.0
  #define DEFAULT_Y_ACCELERATION 400.0
  #define DEFAULT_Z_ACCELERATION 100.0
  
  #define DEFAULT_X_MAX_TRAVEL 390.0
  #define DEFAULT_Y_MAX_TRAVEL 350.0
  #define DEFAULT_Z_MAX_TRAVEL 10.0
  
  #define DEFAULT_SPINDLE_RPM_MAX 1000.0
  #define DEFAULT_SPINDLE_RPM_MIN 0.0
  
  #define DEFAULT_STEP_PULSE_MICROSECONDS 10
  #define DEFAULT_STEPPING_INVERT_MASK 0
  #define DEFAULT_DIRECTION_INVERT_MASK 0
  #define DEFAULT_STEPPER_IDLE_LOCK_TIME 127
  
  #define DEFAULT_STATUS_REPORT_MASK 34
  #define DEFAULT_JUNCTION_DEVIATION 0.01
  #define DEFAULT_ARC_TOLERANCE 0.01
  #define DEFAULT_REPORT_INCHES 0
  
  #define DEFAULT_INVERT_ST_ENABLE 0
  #define DEFAULT_INVERT_LIMIT_PINS 1      // оптические концевики
  #define DEFAULT_SOFT_LIMIT_ENABLE 0      // включим позже через $20=1
  #define DEFAULT_HARD_LIMIT_ENABLE 1
  #define DEFAULT_INVERT_PROBE_PIN 0
  
  #define DEFAULT_LASER_MODE 1             // лазерный режим!
  
  #define DEFAULT_HOMING_ENABLE 1
  #define DEFAULT_HOMING_DIR_MASK 3        // X и Y в минус
  #define DEFAULT_HOMING_FEED_RATE 25.0
  #define DEFAULT_HOMING_SEEK_RATE 1000.0
  #define DEFAULT_HOMING_DEBOUNCE_DELAY 250
  #define DEFAULT_HOMING_PULLOFF 2.0
#endif
```

### 5. Персонализация приветствия в `src/report.c`

```c
void report_init_message()
{
  printPgmString(PSTR("\r\nRecompiling with Qwen&Vadim\r\n"));
  printPgmString(PSTR("Grbl " GRBL_VERSION " ['$' for help]\r\n"));
}
```

> 💡 Используем `printPgmString(PSTR(...))`, а не `printString(...)` — строки хранятся во Flash, экономя ценную RAM (всего 8 KB у Mega2560).

---

## 🚀 Компиляция и прошивка

```bash
# Компиляция
pio run

# Прошивка (Mega2560 подключена по USB, основное питание ОТКЛЮЧЕНО!)
pio run --target upload

# Монитор порта
pio device monitor
```

---

## ⚙️ Настройка после прошивки

### Обязательный сброс EEPROM
```
$RST=*
```
Без этого старые настройки останутся в памяти, и новые параметры из `defaults.h` не применятся.

### Настройка направлений осей

Для лазерного станка с концевиками в левом верхнем углу (экранная система координат):

```
$3=0      // Моторы не инвертированы
$23=3     // Хоминг в минус (к концевикам)
```

После `$H` координаты будут `WPos:0.000,0.000,0.000` (с учётом `HOMING_FORCE_SET_ORIGIN`).

### Включение мягких лимитов
```
$20=1     // Включить soft limits
$H        // Обязательный хоминг!
```

Проверка: команда `G0 X400 Y10` должна выдать `ALARM:2` (выезд за пределы `$130=390`).

---

## 📋 Шпаргалка по ALARM

| ALARM | Причина | Позиция | Нужен `$H`? |
|-------|---------|---------|-------------|
| `ALARM:1` | Жёсткий лимит (концевик) | ❌ Потеряна | ✅ ДА |
| `ALARM:2` | Мягкий лимит (soft limit) | ✅ Сохранена | ❌ НЕТ |
| `ALARM:9` | Ошибка хоминга | ❌ Потеряна | ✅ ДА |
| После RESET | Сброс платы | ❌ Потеряна | ✅ ДА |
| После включения питания | — | ❌ Потеряна | ✅ ДА |

---

## 🔌 Распиновка RAMPS 1.4 (используемые пины)

| Ось | STEP | DIR | ENABLE | LIMIT MIN |
|-----|------|-----|--------|-----------|
| X | 54 (A0) | 55 (A1) | 38 | 3 |
| Y | 60 (A6) | 61 (A7) | 56 (A2) | 14 |
| Z | 46 | 48 | 62 (A8) | 18 |

**Лазер:** PWM на пине 8, Enable на пине 4.

---

## 🎓 Что мы усвоили

1. **GRBL по умолчанию — 3-осевой.** Для 2-осевых станков нужно либо отключать ось в `config.h`, либо игнорировать её.
2. **`HOMING_FORCE_SET_ORIGIN`** — ключевой параметр для лазерных станков с концевиками в "нулевом" углу.
3. **EEPROM не сбрасывается автоматически** при перепрошивке. Всегда делай `$RST=*` после смены прошивки.
4. **PlatformIO без `framework = arduino`** — правильный путь для GRBL. Иначе будут конфликты прерываний и точек входа.
5. **Мягкие лимиты работают только после хоминга.** После `ALARM:2` хоминг НЕ нужен — позиция сохраняется.

---

## 🙏 Благодарности

Спасибо Qwen за терпение и инженерный подход к решению задачи.  
Спасибо сообществу GRBL за открытую прошивку.

---

**Have a nice coding and teaching session!** 🚀
```

---

## 📦 Как опубликовать на GitHub

1. Создай новый репозиторий на GitHub (например, `grbl-mega-laser-2axis`)
2. В папке проекта выполни:
```bash
cd ~/Документы/PlatformIO/Projects/grbl-mega-ramps
git init
git add README.md
git commit -m "Initial commit: custom GRBL-Mega for 2-axis laser"
git branch -M main
git remote add origin https://github.com/ТВОЙ_ЛОГИН/grbl-mega-laser-2axis.git
git push -u origin main
```

---

## 💡 Дополнительные идеи для репозитория

Можешь добавить в будущем:
- **Папку `scripts/`** — твой bash-скрипт для обработки G-code (ты же его писал для CNC3018!)
- **Папку `docs/`** — скриншоты настроек MeerK40t
- **Файл `TROUBLESHOOTING.md`** — частые проблемы и решения
- **Файл `BACKUP_SETTINGS.txt`** — дамп `$$` рабочей конфигурации

---
🚀
