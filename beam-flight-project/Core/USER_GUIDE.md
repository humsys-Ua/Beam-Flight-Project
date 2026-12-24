# USER GUIDE: BEAM-FLIGHT CORE SIMULATION ENVIRONMENT (v3.2)

**Document ID:** UG-BEAMFLIGHT-2026-V3.2  
**Target Folder:** `/beam-flight-project/Core`  
**Status:** Conceptual Telemetry Mockups (`PADL-BEAMFLIGHT-2026`)  

> **📌 Note on Simulation Scripts:**  
> All scripts inside `/Core` are **Conceptual Telemetry Mockups (Демонстраційні макети телеметрії)** designed to illustrate flight stages, 0.000s Make-Before-Break handovers, counter-laser plasma channel piercing (1.5 MW), and Solar Swarm power routing (unified 1,200 kg relay satellites + 5.8 GHz Oasis downlink).

---

## 1. SOFTWARE ARCHITECTURE OVERVIEW

The `Core` directory contains the Python and Rust conceptual telemetry suite for the **Beam-Flight System (v3.2)**. It models suborbital ascent profiles, Low Earth Orbit (LEO) Solar Swarm energy routing, emergency regenerative glide safety envelopes, and Oasis agro-voltaic power distribution.

### 1.1. Script Interdependency Matrix
*   `slo_grid.py`: **Orbital Power-Net Telemetry.** Simulates the 90-satellite constellation (unified **1,200 kg** battery-free relay nodes across 500 / 510 / 520+ km altitude shells), tracking orbital laser reverse braking (110 km → 12 km) and stationary subterranean shaft MHD energy recovery (4.5 T `ReBCO` coils, 24.5 MW return).
*   `beam-flight-project.py`: **Two-Stage Ascent Telemetry.** Simulates vertical tropospheric breakthrough (0–12 km via terrestrial laser + onboard `LTHE` at $I_{\text{sp}} \ge 1200\text{ s}$) and `0.000 s` Make-Before-Break handover to orbital relay nodes up to 115 km (configured for Beta-class 1,200 kg freight capsules).
*   `beam_flight_complete_mission.py`: **Integrated Mission & Counter-Laser Simulator.** Models `ADAOS` beam jitter, activation of the capsule's **1.5 MW counter-laser leader beam** (piercing the hypersonic bow-shock plasma sheath above Mach 5 to prevent optical breakdown from the 250 MW main beam), and automatic fallback to 5.8 GHz Oasis microwave downlinks.
*   `beam_max_passenger_core.py`: **Passenger `LSM` Safety & Deceleration Controller.** Models emergency ejection and aerodynamic recovery for the 5.5-ton Gamma-class passenger capsule, enforcing G-force smoothing (`1.5G – 4.0G`) and Life Support Module (`LSM`) failsafes.
*   `beam-flight+oasis_project.py`: **Oasis Grid Linker.** Models surplus orbital power redirection via nadir 5.8 GHz phased-array antennas to terrestrial agro-voltaic rectennas (up to 2.5 GW baseload export per hub and -12°C to -15°C sand cooling).
*   `SurPowDiver.rs`: **Bare-Metal Rust Power Balancer (`#![no_std]`).** Deterministic real-time allocator splitting incoming Solar Swarm DC bus power between active capsule propulsion/braking (`250 MW` ceiling) and surplus export to Oasis stations.

---

## 2. INSTALLATION & ENVIRONMENT SETUP

The Python telemetry mockups run on Python 3.8+ with minimal dependencies for numerical math and plotting.

```bash
# 1. Clone the repository
git clone https://github.com/humsys-Ua/beam-flight-project.git

# 2. Navigate to the Core directory
cd beam-flight-project/Core

# 3. Install required visualization and math packages
pip install -r ../requirements.txt
```

---

## 3. EXECUTION COMMANDS & SIMULATION RUNS

Execute the scripts directly from your terminal to inspect telemetry logs and phase transitions.

### 3.1. Running the Two-Stage Ascent & Handover Simulation
```bash
python beam-flight-project.py
```
*Expected Output:* Telemetry log tracking mass flow, `LTHE` thrust, `0.000 s` handover at 12 km, thermospheric climb to 115 km, and subterranean MHD recovery.

### 3.2. Running the Integrated Counter-Laser & Oasis Mission Simulator
```bash
python beam_flight_complete_mission.py
```
*Expected Output:* Real-time telemetry showing atmospheric attenuation, 1.5 MW counter-laser plasma channel piercing above Mach 5, `ADAOS` loop efficiency, and 5.8 GHz Oasis downlink restoration.

### 3.3. Running the Passenger `LSM` Emergency Recovery Telemetry
```bash
python beam_max_passenger_core.py
```
*Expected Output:* Matplotlib telemetry plots illustrating altitude descent, Mach profile, and passenger G-force limits ($\le 4.0\text{ G}$).

### 3.4. Running the Orbital Grid (`SLO`) Energy Audit
```bash
python slo_grid.py
```
*Expected Output:* Energy balance audit across the 90-satellite relay ring, orbital laser reverse braking, and 24.5 MW ground MHD regeneration.

---
---

# ІНСТРУКЦІЯ КОРИСТУВАЧА: СЕРЕДОВИЩЕ СИМУЛЯЦІЇ ПРОЄКТУ BEAM-FLIGHT (v3.2)

**Document ID:** UG-BEAMFLIGHT-2026-V3.2  
**Цільова папка:** `/beam-flight-project/Core`  
**Статус:** Демонстраційні макети телеметрії (`PADL-BEAMFLIGHT-2026`)  

> **📌 Примітка щодо симуляційних скриптів:**  
> Усі скрипти в папці `/Core` є **демонстраційними макетами телеметрії (Conceptual Telemetry Mockups)**, створеними для візуалізації етапів польоту, безрозривного хендловеру (`0.000 с`), роботи зустрічного променя захисту від плазмового удару (1.5 МВт) та маршрутизації ройової енергії Solar Swarm (уніфіковані супутники-ретранслятори 1200 кг + даунлінк 5.8 ГГц на «Оазис»).

---

## 1. СТРУКТУРА ПРОГРАМНОГО КОМПЛЕКСУ

Папка `Core` містить демонстраційні модулі на мовах Python та Rust для моделювання логіки польоту капсули `UABC`, балансування енергії в орбітальній мережі та аварійних протоколів безпеки.

### 1.1. Опис архітектурних модулів (Скриптів)
*   `slo_grid.py`: **Аудит орбітальної мережі «Power-Net».** Моделює енергобаланс угруповання з 90 уніфікованих супутників-ретрансляторів масою **1200 кг** (без важких батарей, ешелони 500 / 510 / 520+ км), орбітальне лазерне гальмування (110 км → 12 км) та підземну МГД-рекуперацію в шахті (котушки `ReBCO` 4.5 Тл, повернення 24.5 МВт).
*   `beam-flight-project.py`: **Симулятор двоступеневого підйому.** Моделює вертикальний прорив тропосфери (0–12 км на наземному лазері та двигуні `LTHE` із $I_{\text{sp}} \ge 1200\text{ с}$), безрозривний хендловер (`0.000 с`) на висоті 12 км та розгін у термосфері до 115 км (налаштовано під вантажну капсулу класу Beta, 1200 кг).
*   `beam_flight_complete_mission.py`: **Інтегрований симулятор місії та зустрічного лазера.** Моделює тремтіння дзеркал `ADAOS`, увімкнення **зустрічного коаксіального променя капсули (1.5 МВт)** на швидкості понад 5 Мах (для пробиття ударної плазми та захисту від плазмового удару основного потоку 250 МВт) і повернення до трансляції 5.8 ГГц на «Оазис».
*   `beam_max_passenger_core.py`: **Контролер безпеки пасажирського модуля `LSM`.** Моделює аварійний відстріл та спуск 5.5-тонної капсули класу Gamma з утриманням цивільних перевантажень у межах `1.5G – 4.0G`.
*   `beam-flight+oasis_project.py`: **Інтеграційний модуль «Оазис».** Моделює перенаправлення надлишків орбітальної енергії через надірну ФАР-антену 5.8 ГГц на наземні ректени (до 2.5 ГВт на хаб та охолодження піску на 12–15°C).
*   `SurPowDiver.rs`: **Bare-metal балансувальник потужності на Rust (`#![no_std]`).** Детермінований розподільник струму на шині супутника між розгоном/гальмуванням капсули (ліміт `250 МВт`) та скиданням надлишків на станції «Оазис».

---

## 2. ВСТАНОВЛЕННЯ ТА ПІДГОТОВКА СЕРЕДОВИЩА

Скрипти працюють на базі Python 3.8+ і потребують стандартних бібліотек для чисельних розрахунків та побудови графіків.

```bash
# 1. Клонування репозиторію
git clone https://github.com/humsys-Ua/beam-flight-project.git

# 2. Перехід до папки Core
cd beam-flight-project/Core

# 3. Встановлення залежностей
pip install -r ../requirements.txt
```

---

## 3. КОМАНДИ ЗАПУСКУ ТА ЗНЯТТЯ ТЕЛЕМЕТРІЇ

Усі сценарії запускаються безпосередньо з термінала:

### 3.1. Запуск симуляції двоступеневого підйому та хендловеру
```bash
python beam-flight-project.py
```
*Результат:* Лог телеметрії витрати водню $LH_2$, роботи `LTHE`, хендловеру на 12 км, набору висоти 115 км та підземної МГД-рекуперації.

### 3.2. Запуск симуляції зустрічного променя захисту (1.5 МВт) та «Оазису»
```bash
python beam_flight_complete_mission.py
```
*Результат:* Розрахунок атмосферного згасання, пробиття плазмового фронту зустрічним променем 1.5 МВт після 5 Мах, ККД контуру `ADAOS` та скидання 5.8 ГГц на «Оазис».

### 3.3. Візуалізація аварійного спуску пасажирської капсули (`LSM`)
```bash
python beam_max_passenger_core.py
```
*Результат:* Побудова синхронізованих графіків висоти, числа Маху та перевантажень ($\le 4.0\text{ G}$).

### 3.4. Енергетичний аудит орбітальної мережі (`SLO`)
```bash
python slo_grid.py
```
*Результат:* Розрахунок генерації кільця, лазерного гальмування капсули та рекуперації 24.5 МВт у підземній шахті.
