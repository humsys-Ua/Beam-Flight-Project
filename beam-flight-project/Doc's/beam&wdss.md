# TECHNICAL SPECIFICATION: COMMON-PATH DICHROIC BEAM GUIDANCE, WDSS & SOLAR SWARM POWER TRANSIT

**Document ID:** TS-BEAM-WDSS-2026-V3.2  
**Parent Blueprint:** MASTER-BLUEPRINT-2026-V3.1 / MASTER-ADDENDUM-2026-V3.2  
**Status:** Canonical Baseline Specification (PADL-BEAMFLIGHT-2026)  
**Author / Chief Conceptual Architect:** Oleksandr Anuchyn (`humsys-Ua`)  

---

## УКРАЇНСЬКА ВЕРСІЯ

### 1. ПРИНЦИП СПІЛЬНОГО ОПТИЧНОГО ТРАКТУ (COMMON-PATH DICHROIC INJECTION)

Для досягнення міліметрової точності наведення на дистанціях до 500 км та повної компенсації як атмосферної турбулентності, так і теплових мікродеформацій самих дзеркал, у системі реалізовано **єдиний суміщений оптичний тракт** для діагностичного лазера `WDSS` (532 нм) та силового ІЧ-лазера (1064 нм).

* **Дихроїчний змішувач (Dichroic Beam Combiner):** Встановлюється безпосередньо на виході з лазерних джерел (як у наземній шахті, так і в башті супутника 1200 кг). Дзеркало має багатошарове діелектричне покриття, яке **пропускає зелений промінь `WDSS` ($\lambda = 532	ext{ нм}$)** та **на 99.9% відбиває силовий інфрачервоний потік ($\lambda = 1064	ext{ нм}$)**, зводячи обидва пучки на одну фізичну оптичну вісь.
* **100% дзеркальний безтіньовий тракт (`OAP` + `ADAOS`):** Після дихроїчного змішувача суміщений промінь проходить крізь усі позаосьові параболічні дзеркала (`OAP`) та сегментоване деформівне дзеркало `ADAOS` із п'єзоактуаторами (5 кГц), не зустрічаючи жодної заломлюючої вихідної лінзи (Zero-Lens Optical Path).
* **Повна компенсація тракту (Closed-Loop Calibration):** Оскільки зворотний сигнал зеленого маяка (532 нм) від капсули чи супутника повертається у датчик хвильового фронту Шака-Гартмана (`WDSS`) **тими самими дзеркалами у зворотному напрямку**, контролер бачить і миттєво компенсує не лише викривлення атмосфери ($C_n^2$), а й будь-який тепловий або вібраційний дрифт власної оптики.

---

### 2. СТРУКТУРНЕ КРЕСЛЕННЯ ОПТИЧНОГО ТРАКТУ ТА БАШТИ СУПУТНИКА (1200 КГ)

#### 2.1. Схема суміщеного тракту «WDSS + Силовий лазер» (Земля / Супутник)

```text
  [ СИЛОВИЙ ІЧ-ЛАЗЕР (1064 нм) ]
  (Імпульсно-періодичний режим, Flat-Top)
                 │
                 ▼  (99.9% відбиття)
  [ ДАТЧИК WDSS ] ──► [ ДИХРОЇЧНИЙ ЗМІШУВАЧ ] ◄── [ ПІЛОТ-ЛАЗЕР WDSS (532 нм) ]
  (Шак-Гартман)         (Пропускає 532 нм,
   5 кГц / FPGA          відбиває 1064 нм)
                                │
                                ▼  (Єдина суміщена вісь: 532 нм + 1064 нм)
                      [ ДЗЕРКАЛА OAP (Позаосьові) ]
                      (Повна відсутність тіні та лінз)
                                │
                                ▼
                   [ СЕГМЕНТОВАНЕ ДЗЕРКАЛО ADAOS ]
                   (RB-SiC + 1024 п'єзоактуатори:
                    фокусування + корекція фронту 5 кГц)
                                │
                                ▼  (Вихідний суміщений пучок на ціль)
```

#### 2.2. Схема сферично-гранованої башти-приймача супутника (1200 кг) та антени «Оазис»

```text
               Вхідні лазерні промені ISLPL від сусідніх ШСЗ (360°)
                        \           │           /
                         ▼          ▼          ▼
                     ┌─────────────────────────────┐
                     │   СФЕРИЧНО-ГРАНОВАНИЙ КУПОЛ │ ◄── Сегменти InGaAs на RB-SiC
                     │   ПРИЙМАЧА БАШТИ (360°×180°) │     + дихроїчні вікна маяків
                     │   ┌───┐   ┌───┐   ┌───┐     │     532 нм у центрі кожної грані
                     │   │ ☼ │   │ ☼ │   │ ☼ │     │
                     │   └───┘   └───┘   └───┘     │
                     └──────────────┬──────────────┘
                                    │ Постійний струм (DC)
        ┌───────────────────────────┼───────────────────────────┐
        ▼                           ▼                           ▼
 [ СОНЯЧНІ КРИЛА ]      [ КОМПАКТНИЙ БУФЕР SCES ]      [ ПОВОРОТНА ОПТИКА OAP ]
 (Генерація ШСЗ)        (Згладжування піків мкс)       (Передача ISLPL на 360°
                                                        або вниз на капсулу)
        │                           │                           │
        └───────────────────────────┼───────────────────────────┘
                                    ▼
  ═══════════════════════════════════════════════════════════════════════════
   [ НИЖНЯ НАДІРНА ПЛОЩИНА КОРПУСУ ШСЗ (1200 кг) — ЗАВЖДИ ДИВИТЬСЯ НА ЗЕМЛЮ ]
     ├──► Плоска ФАР-антена 5.8 ГГц (Скид надлишків енергії на станції «Оазис»)
     └──► Нижнє вихідне вікно OAP (Розгін 12–115 км та гальмування капсул UABC)
  ═══════════════════════════════════════════════════════════════════════════
```

---

### 3. ПРОТОКОЛ НАВЕДЕННЯ, ЗАХИСТУ МАЯКІВ ТА «М'ЯКОГО СТАРТУ» (SOFT-RAMP)

1. **Запит на енергію (Активація сегмента купола):**
   * Коли супутник-диспетчер формує силовий промінь на капсулу (до 250 МВт для важких класів Beta/Gamma або 15 МВт для Alpha), його комп'ютер визначає, які грані сферичного купола башти повернуті в бік супутників-донорів на освітленій дузі орбіти.
   * У центрі відповідного шестикутного сегмента вмикається твердотільний **зелений маяк ($\lambda = 532	ext{ нм}$)**.
2. **Захист маяка від згоряння (Дихроїчне мікро-вікно + профіль `Flat-Top`):**
   * Оптичне вікно маяка в центрі кожного сегмента закрите **дихроїчним фільтром**, який вільно випускає зелений промінь 532 нм назовні, але **відбиває 99.9% вхідного силового ІЧ-потоку (1064 нм)**, повністю захищаючи кристал маяка від руйнування.
   * Додатково система `ADAOS` випромінювача формує пучок із профілем **«Flat-Top» (плоска вершина)** замість гострого Гауссового піку — це рівномірно розподіляє енергію по всій площі фотоелектричного сегмента `InGaAs` на підкладці `RB-SiC` без локального перегріву центральної зони.
   * На капсулі UABC в гіперзвуковому потоці (до 15 Мах) перед увімкненням маяка 532 нм у носову точку впорскується електронегативний газ ($SF_6$), який зв'язує вільні електрони плазми та відкриває прозоре оптичне вікно.
3. **Амортизація удару та телеметрія зворотного зв'язку (`Soft-Ramp` + `5 кГц`):**
   * **Крок 1 (Холостий захват 0–20 мс):** Супутник-донор (або наземна станція) бачить зелений маяк, наводить туди свій суміщений тракт `OAP/ADAOS` з урахуванням кута випередження ($	heta_{	ext{lead}} pprox 42.5\ \mu	ext{рад}$) і подає стартовий імпульс мінімальної потужності (1–2%).
   * **Крок 2 (Цифрове підтвердження по маяку):** Приймач модулює власний зелений маяк із частотою 5 кГц, передаючи телеметрію зворотного зв'язку: *«Промінь у межах апертури, охолодження в нормі — дозвіл на повну потужність»*.
   * **Крок 3 (Плавне нарощування та аварійна відсічка):** Випромінювач плавно піднімає потужність до робочого рівня (`Soft-Ramp`), виключаючи тепловий шок. У разі будь-якого зміщення променя за межі сегмента сигнал підтвердження обривається, і силовий лазер відключається апаратно за **$\le 0.1	ext{ мс}$**.

---

### 4. ІМПУЛЬСНО-ПЕРІОДИЧНИЙ РЕЖИМ ТА ЕЛЕКТРОМАГНІТНА СУМІСНІСТЬ (5.8 ГГЦ)

* **Захист атмосфери та дзеркал:** На всіх рівнях потужності (1.5 МВт на стенді `Easy Test`, 15 МВт для `Alpha` та 250 МВт для важких капсул) лазер працює в **імпульсно-періодичному режимі** ($	au < 10^{-9}	ext{ с}$). Це усуває конвективне термічне лінзування атмосфери на ділянці 0–12 км та знижує теплове навантаження на оптичні покриття.
* **Сумісність із даунлінком «Оазис» (5.8 ГГц):** Плоска фазована НВЧ-антена **5.8 ГГц** ($\lambda = 5.17	ext{ см}$) розміщена на нижній (надірній) площині корпусу супутника, тоді як лазерна башта-приймач охоплює верхню та бічну напівсферу на 360°. Завдяки різниці довжин хвиль у 5 порядків та просторовому рознесенню, НВЧ-випромінювання не створює жодних оптичних чи теплових перешкод роботі лазерних каналів.

---

## ENGLISH VERSION

### 1. COMMON-PATH DICHROIC INJECTION ARCHITECTURE

To achieve millimeter-level pointing accuracy across distances up to 500 km while compensating for both atmospheric turbulence and structural thermal drift of the mirrors themselves, the system integrates a **single common-path optical train** for the `WDSS` diagnostic laser (532 nm) and the high-power IR propulsion laser (1064 nm).

* **Dichroic Beam Combiner:** Positioned directly at the output of the laser sources (both in subterranean shafts and inside the 1,200 kg satellite turret). Its multi-layer dielectric coating **transmits the green `WDSS` pilot beam ($\lambda = 532	ext{ nm}$)** while **reflecting 99.9% of the high-power infrared beam ($\lambda = 1064	ext{ nm}$)**, merging both onto a single coaxial optical axis.
* **100% Reflective Non-Obscuring Train (`OAP` + `ADAOS`):** Downstream of the dichroic combiner, the coaxial beam traverses exclusively Off-Axis Parabolic (`OAP`) mirrors and the segmented `ADAOS` piezo-deformable mirror (5 kHz), completely eliminating refractive exit lenses (*Zero-Lens Optical Path*).
* **End-to-End Closed-Loop Calibration:** Because the return beacon signal (532 nm) from the target capsule or receiver satellite travels back into the `WDSS` Shack-Hartmann sensor **along the exact same mirror chain in reverse**, the FPGA controller measures and neutralizes both atmospheric distortion ($C_n^2$) and internal thermal/mechanical mirror deformations in real time.

---

### 2. RECEIVER TURRET, BEACON PROTECTION & SOFT-RAMP PROTOCOL

* **Spherical-Faceted Receiver Dome (360°×180°):** The outer shell of the 1,200 kg satellite turret is constructed as a geodesic dome of flat hexagonal segments (`InGaAs` photovoltaic cells bonded to liquid-cooled `RB-SiC` substrates). Every segment converts incoming `ISLPL` laser flux from sunlit constellation nodes directly into DC power fed to the turret bus.
* **Dichroic Beacon Windows & Flat-Top Beam Shaping:** Each hexagonal segment houses a central **532 nm green beacon** protected by a **dichroic micro-window** (transmitting 532 nm outward while reflecting 99.9% of incoming 1064 nm power). Furthermore, the emitter's `ADAOS` matrix shapes the beam into a **Flat-Top intensity profile** rather than a sharp Gaussian peak, distributing thermal load evenly across the receiver segment without burning the center.
* **Optical Shock Amortization (`Soft-Ramp` + 5 kHz Telemetry):** Power transfer initiates at 1–2% pilot power upon locking onto the 532 nm beacon (accounting for the ballistic lead angle $	heta_{	ext{lead}} pprox 42.5\ \mu	ext{rad}$). The receiver modulates its 532 nm beacon at 5 kHz to confirm centering and thermal margin before the emitter executes a smooth `Soft-Ramp` to full power. Any off-axis drift interrupts the optical handshake, triggering hardware laser cutoff in **$\le 0.1	ext{ ms}$**.
* **Compatibility with 5.8 GHz Oasis Downlink:** The planar 5.8 GHz phased-array antenna is mounted on the nadir-facing bottom deck of the 1,200 kg satellite, physically separated from the upper/lateral 360° laser turret. Separated by five orders of magnitude in wavelength, microwave downlinks cause zero interference with optical tracking or power transit.

---

### ⚠️ SOVEREIGN SUNDRY & PROPRIETARY NOTICE / СУВЕРЕННЕ ЗАСТЕРЕЖЕННЯ
This architecture is the personal private property of Oleksandr Anuchyn (`humsys-Ua`). Published under Strict Custom Proprietary Public Disclosure License (`PADL-BEAMFLIGHT-2026`). Commercial replication or utilization without a signed bilateral agreement is strictly prohibited.
