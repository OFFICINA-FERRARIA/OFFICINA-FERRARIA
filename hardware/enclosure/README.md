# 🇺🇸 / 🇵🇱 C5ISR Tactical Node — Mechanical Enclosure (Rev 1.2)

This directory contains production-ready 2D CAM laser cutting vector profiles and mechanical specifications for the ruggedized, outdoor C5ISR acoustic/optical observation node enclosure, and prospectively — after power consumption verification and measurements — WiGLE radio scanning as well.

👉 **[REGISTRATION](https://officina-ferraria.github.io/OFFICINA-FERRARIA/#Rejestracja)**

<details>
<summary>🇵🇱 [Kliknij Trójkąt Po Lewej Stronie Aby Rozwinąć Opis w Języku Polskim]</summary>

# 🇵🇱 Węzeł Taktyczny C5ISR — Obudowa Mechaniczna (Rev 1.2)

Ten katalog zawiera gotowe do produkcji profile wektorowe CAM 2D do cięcia laserowego oraz specyfikacje mechaniczne dla wzmocnionej, zewnętrznej obudowy węzła obserwacji akustyczno-optycznej C5ISR, a docelowo — po zweryfikowaniu i pomiarach zużycia energii — również skanowanie radiowe WiGLE.

👉 **[REJESTRACJA](https://officina-ferraria.github.io/OFFICINA-FERRARIA/#Rejestracja)**

</details>

---

## 🇺🇸 / 🇵🇱 Hardware Components & Financial Transparency / Zamówione Podzespoły i Transparentność Finansowa

The core hardware components for this node have been successfully ordered and paid for. For full transparency, the raw PDF confirmations are available directly in this repository:
- 📄 [Kamami_2026-11-07.pdf](./Kamami_2026-11-07.pdf) - Order confirmation.
- 📄 [statement_202631200044149.pdf](./statement_202631200044149.pdf) - Paysafecard payment statement.

The mechanical enclosure components have been quoted and fabricated by PlasticExpress. For full financial transparency, the manufacturing and transaction documents are available below:
- 📄 [wycena10382.pdf](./wycena10382.pdf) - Laser cutting quote.
- 📄 [FSPE202611266.pdf](./FSPE202611266.pdf) - VAT Invoice from Contra Sp. z o.o.
- 📄 [statement_202631300096025.pdf](./statement_202631300096025.pdf) - Paysafecard payment statement.

### 🛒 How to order

To automatically add the quoted enclosure components to your cart, click the **ORDER** link below (you must be logged into the PlasticExpress platform first).

👉 **[ORDER ENCLOSURE](https://plasticexpress.pl/wycena/Qb2gM/a)**

> **⚠️ IMPORTANT ORDER NOTE:**
> In the order notes section on the website, you **must** include the link to the updated SVG file:
> 🔗 
>
>```
>https://github.com/OFFICINA-FERRARIA/OFFICINA-FERRARIA/blob/main/hardware/enclosure/C5ISR_Node_Enclosure_FlatPattern_PMMA-4mm_Rev1.2.svg
>```
>
> **Why is this important?**
> - The servo cutout was shifted by 10 mm to align the MG996R drive axis with the M8 axis/threaded tube in the F608 bearing, and 4× M3 servo mounting holes (`49.5 × 10 mm` pitch) were added.
> - Added 4× M3 corner holes to the rear optical wall, enlarged and offset the bottom PG-13.5 gland cutout (`Ø22 mm`), and relocated the upper ePTFE acoustic membrane cutout to the left side wall (`175 mm` from bottom / `85 mm` from top, `cx = 185, cy = 290` in SVG, aligned with the top microphone height of the Galaxy XCover 5).
> - **Keep offcuts:** Do not discard cutouts from the servo slot (2× U-shaped smartphone retention clips), heatsink window (12× `15 × 15 mm` mandatory structural bonding blocks), or the `120 × 8 mm` strip below the servo shelf (8× `15 × 8 mm` spacer blocks).

**Project Bill of Materials (BOM) & Costs** (Exchange rates via NBP, 2026-11-23: 1 USD = 4.06 PLN | 1 EUR = 4.46 PLN)

| Qty | Component | Unit Price (PLN) | Total (PLN) | Total (USD) | Total (EUR) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [Servo MG996R](https://kamami.pl/serwa-giant/204180-servo-mg996r-5906623440627.html) | 19.54 zł | 19.54 zł | $4.81 | €4.38 |
| 1 | [XIAO ESP32S3 & Wio-SX1262 Kit (Meshtastic/LoRa)](https://kamami.pl/meshtastic/1194474-xiao-esp32s3-wio-sx1262-kit-zestaw-z-modulem-esp32s3-i-komunikacja-lora.html) | 62.16 zł | 62.16 zł | $15.31 | €13.94 |
| 2 | USB-A to USB-C Cable (1m, Black) | 5.08 zł | 10.16 zł | $2.50 | €2.28 |
| 1 | USB-C Adapter M-F (Angled, Side) | 9.16 zł | 9.16 zł | $2.26 | €2.05 |
| 1 | [Laser-cut PMMA Enclosure (PlasticExpress)](https://plasticexpress.pl/wycena/Qb2gM/a) | 71.34 zł | 71.34 zł | $17.57 | €16.00 |
| - | Shipping (Kamami - InPost Paczkomat) | - | 13.90 zł | $3.42 | €3.12 |
| - | Shipping (PlasticExpress - GLS) | - | 20.00 zł | $4.93 | €4.48 |
| **-** | **SUBTOTAL (ELECTRONICS & ENCLOSURE)** | **-** | **206.26 zł** | **$50.80** | **€46.25** |

**Hardware, Fasteners & Assembly Consumables (Castorama — 2026-11-18 & Workshop Stock)**

| Qty | Item | Unit Price (PLN) | Total (PLN) | Total (USD) | Total (EUR) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | M8 Threaded Tube (for 24h rotational/fixed/PV nodes; routes flexible silicone wires along the axis — workshop stock) | 0.00 zł | 0.00 zł | $0.00 | €0.00 |
| 1 | M8 Zinc-Plated Threaded Rod (AZME — optional for bottom powerbank-fed short field deployments) | 4.98 zł | 4.98 zł | $1.23 | €1.12 |
| 2 | M8 Self-Locking Hex Nut (DIN 985) | 0.68 zł | 1.36 zł | $0.33 | €0.30 |
| 1 | Cable Gland PG-13.5 (IP68) | 3.98 zł | 3.98 zł | $0.98 | €0.89 |
| 1 | Dragon IPA Cleaner Spray (Isopropanol) | 21.98 zł | 21.98 zł | $5.41 | €4.93 |
| 1 | Dragon Distal 5-min Epoxy Adhesive (6 ml) | 5.00 zł | 5.00 zł | $1.23 | €1.12 |
| 1 | Painter's Masking Tape (24 mm × 50 m, joint alignment) | 4.98 zł | 4.98 zł | $1.23 | €1.12 |
| 1 set | M3 Brass Hex Standoff Kit (`Aoqdqdqd 120 pcs`: `M3×20+6`, `M3×15+6`, `M3×10`, `M3×20`, `M3×6` screws — workshop stock) | 0.00 zł | 0.00 zł | $0.00 | €0.00 |
| 6 pcs | Steel Nails from Fiber-Optic Cable Clips (for 6-arm servo horn → M8 axis/nut coupler — workshop stock) | 0.00 zł | 0.00 zł | $0.00 | €0.00 |
| **-** | **SUBTOTAL (HARDWARE & CONSUMABLES)** | **-** | **42.28 zł** | **$10.41** | **€9.48** |
| **-** | **GRAND TOTAL PAID** | **-** | **248.54 zł** | **$61.21** | **€55.73** |

*(Note: The `1S6P` 21700 cell holders, `Akyga AKY2185` / `INR21700-60M` 6000 mAh cells, and `XTAR UC6` charger referenced in Section 4b represent the next-stage power upgrade path and are not included in the initial prototype BOM above.)*

<details>
<summary>🇵🇱 [Kliknij Trójkąt Po Lewej Stronie Aby Rozwinąć Opis w Języku Polskim]</summary>
<br>

Kluczowe podzespoły sprzętowe dla tego węzła zostały pomyślnie zamówione i opłacone. W ramach pełnej transparentności finansowej projektu, surowe pliki PDF potwierdzające transakcję i wydatki zostały opublikowane bezpośrednio w tym repozytorium:
- 📄 [Kamami_2026-11-07.pdf](./Kamami_2026-11-07.pdf) - Potwierdzenie zamówienia.
- 📄 [statement_202631200044149.pdf](./statement_202631200044149.pdf) - Wyciąg płatności z konta Paysafecard.

Elementy mechaniczne obudowy zostały wycenione i wyprodukowane przez PlasticExpress. W ramach pełnej transparentności finansowej, dokumenty produkcyjne i transakcyjne są dostępne poniżej:
- 📄 [wycena10382.pdf](./wycena10382.pdf) - Oferta cięcia laserowego.
- 📄 [FSPE202611266.pdf](./FSPE202611266.pdf) - Faktura VAT (Contra Sp. z o.o.).
- 📄 [statement_202631300096025.pdf](./statement_202631300096025.pdf) - Wyciąg płatności Paysafecard.

### 🛒 Jak zamówić

Aby automatycznie dodać wycenione elementy obudowy do koszyka, kliknij poniższy przycisk **ZAMÓW** (wymagane jest wcześniejsze zalogowanie na platformie PlasticExpress).

👉 **[ZAMÓW OBUDOWĘ](https://plasticexpress.pl/wycena/Qb2gM/a)**

> **⚠️ WAŻNA UWAGA DO ZAMÓWIENIA:**
> W polu uwag do zamówienia na stronie należy **bezwzględnie załączyć link** do zaktualizowanego pliku SVG:
> 🔗 
>
>```
>https://github.com/OFFICINA-FERRARIA/OFFICINA-FERRARIA/blob/main/hardware/enclosure/C5ISR_Node_Enclosure_FlatPattern_PMMA-4mm_Rev1.2.svg
>```
>
> **Dlaczego to ważne?**
> - Otwór na serwo MG996R został przesunięty o 10 mm, aby oś napędu idealnie zgadzała się z osią M8 / rurką gwintowaną w łożysku F608, oraz dodano 4 otwory montażowe M3 (`49,5 × 10 mm`).
> - Dodano 4 narożne otwory M3 w tylnej ściance optycznej, powiększono i przesunięto otwór dławnicy PG-13,5 (`Ø22 mm`) pod przednią ściankę oraz przeniesiono górną membranę akustyczną ePTFE na lewą ściankę boczną (`175 mm` od dołu / `85 mm` od góry, `cx = 185, cy = 290` w SVG, na wysokości górnego mikrofonu Galaxy XCover 5).
> - **Zachowanie odpadów:** Prośba o niewyrzucanie wyciętych elementów z otworu serwa (2× chwytak U pod smartfon), okna radiatora (12× obowiązkowe kostki konstrukcyjne `15 × 15 mm`) oraz paska `120 × 8 mm` spod półki (8× klocek dystansowy `15 × 8 mm`).

**Zestawienie kosztów podzespołów** (Średni kurs NBP z dn. 2026-11-23: 1 USD = 4,06 PLN | 1 EUR = 4,46 PLN)

| Ilość | Podzespół | Cena jedn. (PLN) | Suma (PLN) | Suma (USD) | Suma (EUR) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | [Serwo MG996R](https://kamami.pl/serwa-giant/204180-servo-mg996r-5906623440627.html) | 19,54 zł | 19,54 zł | $4.81 | €4.38 |
| 1 | [Zestaw XIAO ESP32S3 & Wio-SX1262 Kit (Meshtastic/LoRa)](https://kamami.pl/meshtastic/1194474-xiao-esp32s3-wio-sx1262-kit-zestaw-z-modulem-esp32s3-i-komunikacja-lora.html) | 62,16 zł | 62,16 zł | $15.31 | €13.94 |
| 2 | Przewód USB typ A - USB typ C (1m, czarny) | 5,08 zł | 10,16 zł | $2.50 | €2.28 |
| 1 | Adapter USB typu C M-F (kątowy boczny) | 9,16 zł | 9,16 zł | $2.26 | €2.05 |
| 1 | [Obudowa PMMA cięta laserowo (PlasticExpress)](https://plasticexpress.pl/wycena/Qb2gM/a) | 71,34 zł | 71,34 zł | $17.57 | €16.00 |
| - | Wysyłka (Kamami - Paczkomat InPost) | - | 13,90 zł | $3.42 | €3.12 |
| - | Wysyłka (PlasticExpress - Kurier GLS) | - | 20,00 zł | $4.93 | €4.48 |
| **-** | **SUMA CZĘŚCIOWA (ELEKTRONIKA I OBUDOWA)** | **-** | **206,26 zł** | **$50.80** | **€46.25** |

**Elementy złączne i chemia montażowa (Castorama — 2026-11-18 oraz zapas warsztatowy)**

| Ilość | Pozycja | Cena jedn. (PLN) | Suma (PLN) | Suma (USD) | Suma (EUR) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | Rurka gwintowana M8 (do węzłów 24h z rotacją / zasilaniem stałym / PV; przepust na giętkie przewody silikonowe w osi — zapas własny) | 0,00 zł | 0,00 zł | $0.00 | €0.00 |
| 1 | Pręt gwintowany ocynkowany M8 (AZME — opcjonalnie pod dolne zasilanie z powerbanku na krótsze akcje w terenie) | 4,98 zł | 4,98 zł | $1.23 | €1.12 |
| 2 | Nakrętka sześciokątna M8 samohamowna (DIN 985) | 0,68 zł | 1,36 zł | $0.33 | €0.30 |
| 1 | Dławik kablowy z gwintem PG-13,5 (IP68) | 3,98 zł | 3,98 zł | $0.98 | €0.89 |
| 1 | Dragon IPA Cleaner Spray (izopropanol do odtłuszczania) | 21,98 zł | 21,98 zł | $5.41 | €4.93 |
| 1 | Klej epoksydowy Dragon Distal 5 min (6 ml) | 5,00 zł | 5,00 zł | $1.23 | €1.12 |
| 1 | Taśma malarska 24 mm × 50 m (pozycjonowanie ścianek) | 4,98 zł | 4,98 zł | $1.23 | €1.12 |
| 1 kpl. | Zestaw mosiężnych tulei dystansowych M3 (`Aoqdqdqd 120 szt.`: `M3×20+6`, `M3×15+6`, `M3×10`, `M3×20`, śruby `M3×6` — zapas własny) | 0,00 zł | 0,00 zł | $0.00 | €0.00 |
| 6 szt. | Gwoździki z uchwytów do przewodów światłowodowych (blokada nakrętki M8 w 6-ramiennym orczyku — zapas własny) | 0,00 zł | 0,00 zł | $0.00 | €0.00 |
| **-** | **SUMA CZĘŚCIOWA (ELEMENTY ZŁĄCZNE I CHEMIA)** | **-** | **42,28 zł** | **$10.41** | **€9.48** |
| **-** | **ZAPŁACONO W SUMIE** | **-** | **248,54 zł** | **$61.21** | **€55.73** |

*(Uwaga: Koszyki na ogniwa 21700 pod układ `1S6P`, ogniwa `Akyga AKY2185` / `INR21700-60M` 6000 mAh oraz ładowarka `XTAR UC6` opisane w sekcji 4b stanowią kolejny etap rozbudowy toru zasilania i nie są ujęte w powyższym zestawieniu prototypu wstępnego.)*

</details>

---

## 🇺🇸 / 🇵🇱 1. Manufacturing Profile Overview / Przegląd Profilu Produkcyjnego

![Enclosure Vector Layout](C5ISR_Node_Enclosure_FlatPattern_PMMA-4mm_Rev1.2.svg)

-   **Source File:** `C5ISR_Node_Enclosure_FlatPattern_PMMA-4mm_Rev1.2.svg`
-   **Scale:** 1:1 (True Metric, Millimeters)
-   **Cutting Process:** Industrial CO2 / Fiber Laser CNC
-   **Target Hardware Compatibility:** Samsung Galaxy XCover 5 (Strict tolerance for dual-camera optical shroud alignment, top microphone acoustic port, and 10 mm slide-in retention clips; adaptable via vertical standoffs and foam shims to `Redmi Note 12` and `Galaxy S` series)

<details>
<summary>🇵🇱 [Kliknij Trójkąt Po Lewej Stronie Aby Rozwinąć Opis w Języku Polskim]</summary>
<br>

-   **Plik Źródłowy:** `C5ISR_Node_Enclosure_FlatPattern_PMMA-4mm_Rev1.2.svg`
-   **Skala:** 1:1 (Rzeczywiste wymiary metryczne, milimetry)
-   **Proces Cięcia:** Przemysłowy laser CNC CO2 / Fiber
-   **Kompatybilność Sprzętowa:** Samsung Galaxy XCover 5 (Ścisła tolerancja dla osłony optycznej podwójnego aparatu, portu akustycznego górnego mikrofonu oraz wsuwanych uchwytów 10 mm; możliwość adaptacji dzięki pionowym dystansom i piankom pod `Redmi Note 12` oraz serię `Galaxy S`)

</details>

---

## 🇺🇸 / 🇵🇱 2. Material Specifications & Fabrication Notes / Specyfikacja Materiałowa

| Parameter | Specification | Notes |
| :--- | :--- | :--- |
| **Material** | PMMA GS (Cast Acrylic / Plexiglas) | **Cast only.** Do not substitute with extruded (XT) acrylic due to chemical solvent crazing and thermal stress cracking. |
| **Sheet Thickness** | 4.0 mm ($\pm 0.3$ mm tolerance) | Structural walls, top/bottom bulkheads, shortened servo partition shelf (for 4 mm side walls), and laser-cut offcut clips/blocks. |
| **Color / Finish** | Optically clear (high transmission) | Ensures unhindered optical path for primary (East-facing) and front (West-facing) image sensors. |
| **Kerf Compensation** | Nominal: 0.15 – 0.20 mm | Integrated in vector stroke paths; smartphone retention clips include +0.8 mm nominal clearance (10.0 mm slot for 9.2 mm device thickness). |

<details>
<summary>🇵🇱 [Kliknij Trójkąt Po Lewej Stronie Aby Rozwinąć Opis w Języku Polskim]</summary>
<br>

| Parametr | Specyfikacja | Uwagi |
| :--- | :--- | :--- |
| **Materiał** | PMMA GS (Szkło akrylowe wylewane / Plexiglas) | **Tylko wylewane.** Nie zastępować akrylem wytłaczanym (XT) ze względu na ryzyko mikropęknięć od rozpuszczalników i naprężeń termicznych. |
| **Grubość Arkusza** | 4,0 mm (tolerancja $\pm 0,3$ mm) | Ściany konstrukcyjne, górne/dolne grodzie, skrócona wewnętrzna półka na serwo (pod ścianki 4 mm) oraz chwytaki i klocki wycinane z odpadów. |
| **Kolor / Wykończenie** | Optycznie przezroczysty (wysoka transmisja) | Zapewnia niezakłóconą ścieżkę optyczną dla głównego aparatu (sektor wschodni) oraz przedniej kamery (sektor zachodni). |
| **Kompensacja Rzazu** | Nominalnie: 0,15 – 0,20 mm | Zintegrowana w ścieżkach wektorowych; chwytaki smartfona uwzględniają +0,8 mm luzu nominalnego (szczelina 10,0 mm dla grubości telefonu 9,2 mm). |

</details>

---

## 🇺🇸 / 🇵🇱 3. Mechanical Interface & Features / Interfejs Mechaniczny

-   **Primary Suspension & Axis Options (Top Plate):** Center cut-out (`Ø22 mm`) for an integrated F608 flanged bearing carrying either an **M8 threaded tube** (routes flexible silicone wires along the axis to relieve servo stress and simplify pack swaps for 24h rotational/fixed/PV nodes) or an **optional solid M8 threaded rod** (retained for bottom powerbank-fed setups on shorter field deployments). *(Note: During initial bench prototyping prior to F608 bearing delivery, IP68 cable glands served strictly as temporary axial alignment guides.)*
-   **Zero-Backlash Servo-to-Axis Shaft Coupling (6-Arm Horn + Hex Nut):** The MG996R servo uses its standard **6-arm horn** paired directly with a standard **M8 hex nut** (6 flat faces) locked on the M8 axis/tube. Six steel nails salvaged from fiber-optic cable clips are press-fitted tightly into the inner holes of all 6 horn arms — each nail braces flush against one of the 6 flat faces of the M8 nut, forming a rigid, zero-backlash mechanical torque coupler without requiring a custom machined adapter.
-   **Internal Drive Partition, Vertical Standoffs & Smartphone Retention:** Shortened partition shelf accommodating 4 mm side walls with redesigned vertical standoff positions on the lids and shelf for shelf-height adjustment across EUD form factors (`Galaxy XCover 5`, `Redmi Note 12`, and `Galaxy S` series with foam shims). Includes direct cut-out for MG996R metal-gear servo (nominal 180° positional travel at ~500–2500 µs PWM) and 4× M3 mounting holes (`49.5 × 10 mm` pitch). Two U-shaped retention clips (`20 × 20.5 mm`, `10 × 13.5 mm` slot) cut from the servo slot offcut are positioned under the servo body to slide onto the top edge of the smartphone.

![MG996R](9ME4004_D.webp)

-   **Thermal Management:** Right side wall cut-out (`100 × 40 mm`) sized for a passively cooled, finned extruded aluminum heatsink interface.
-   **Acoustic & Environmental Ports:**
  -   **Bottom ePTFE membrane (`Ø10 mm`):** Offset pressure-equalization and vapor-permeable vent on the bottom bulkhead (`cx = 214, cy = 34` in SVG).
  -   **Upper ePTFE acoustic port (`Ø10 mm`):** Centered along the 80 mm width of the left side wall (`175 mm` from bottom / `85 mm` from top, `cx = 185, cy = 290` in SVG, aligned with the Galaxy XCover 5 top microphone height in the assembled/mounted node orientation) for omnidirectional East/West acoustic detection while shielding against frontal wind noise.
  -   **Bottom USB-C Pedestal, LoRa Bay & PG-13.5 Cable Gland (`Ø22 mm`):** The `Ø22 mm` disc offcut from the F608 bearing hole is mounted centrally (`214, 54`) on the bottom bulkhead as a rigid pedestal for the side-angled USB-C adapter, while the `PG-13.5` IP68 cable gland port is offset toward the front edge (`cx = 214, cy = 79.5`, `r = 11 mm` in SVG) for strain-relieved umbilical routing. The `XIAO ESP32S3 & Wio-SX1262` kit sits on a foam vibration isolator in the lower-left bay with its antenna routed along the inner left wall, clear of the optical path.
-   **Center-of-Gravity (CoG) Ballast & Lower Rigging:** Dual bottom-corner anchor points for M4/M5 eye bolts and carabiner rigging remain retained to carry an external counterweight tactical pouch with a powerbank.

<details>
<summary>🇵🇱 [Kliknij Trójkąt Po Lewej Stronie Aby Rozwinąć Opis w Języku Polskim]</summary>
<br>

-   **Główne Zawieszenie i Warianty Osi (Górna Płyta):** Środkowe wycięcie (`Ø22 mm`) pod zintegrowane łożysko kołnierzowe F608 prowadzące **rurkę gwintowaną M8** (osiowe prowadzenie giętkich przewodów silikonowych odciążające mechanizm serwa i ułatwiające wymianę pakietów w węzłach 24h / stałych / PV) albo **opcjonalny pełny pręt gwintowany M8** (pozostawiony pod dolne zasilanie z powerbanku przy krótszych operacjach w terenie). *(Uwaga prototypowa: na etapie montażu wstępnego — w oczekiwaniu na dostawę docelowego łożyska F608 — dławiki kablowe pełniły wyłącznie rolę tymczasowych prowadnic osi.)*
-   **Bezluzowe Sprzęgło Serwo → Oś M8 (Orczyk 6-ramienny + Nakrętka M8):** Na serwie MG996R zastosowano standardowy **orczyk sześcioramienny** współpracujący bezpośrednio z **nakrętką sześciokątną M8** (6 płaskich ścianek) skontrowaną na osi/rurce M8. W wewnętrzne otwory wszystkich 6 ramion orczyka wciśnięto na ciasno stalowe gwoździki pozyskane z uchwytów do przewodów światłowodowych — każdy z 6 gwoździków opiera się płasko o jedną z 6 ścianek nakrętki M8, tworząc sztywne, bezluzowe sprzęgło kształtowe bez konieczności dorabiania toczonych redukcji.
-   **Wewnętrzna Przegroda Napędowa, Dystanse Pionowe i Chwytaki Smartfona:** Skrócona półka nośna dopasowana pod ścianki 4 mm z przeprojektowanymi punktami pod dystanse pionowe na deklach i półce do regulacji wysokości półki pod różne smartfony/EUD (`Galaxy XCover 5`, `Redmi Note 12` oraz seria `Galaxy S` z piankami). Wycięcie pod serwo MG996R z metalową przekładnią (zakres pozycyjny nominalnie 180° przy impulsie PWM ~500–2500 µs) oraz 4 otwory montażowe M3 (`49,5 × 10 mm`). Z odpadu wyciętego z gniazda serwa powstają dwa chwytaki w kształcie litery U (`20 × 20,5 mm`, szczelina `10 × 13,5 mm`), osadzane pod spodem serwa i wsuwane od góry na krawędź smartfona.

![MG996R](9ME4004_D.webp)

-   **Zarządzanie Termiczne:** Wycięcie w prawej bocznej ściance (`100 × 40 mm`) dostosowane pod pasywnie chłodzony radiator z tłoczonego aluminium.
-   **Porty Akustyczne i Środowiskowe:**
  -   **Dolna membrana ePTFE (`Ø10 mm`):** Asymetryczny zawór wyrównujący ciśnienie i przepuszczający parę wodną w dolnym deklu (`cx = 214, cy = 34` w SVG).
  -   **Górny port akustyczny ePTFE (`Ø10 mm`):** Umieszczony centralnie w osi szerokości 80 mm lewej ścianki bocznej (`175 mm` od dołu / `85 mm` od góry, `cx = 185, cy = 290` w SVG, na wysokości górnego mikrofonu Galaxy XCover 5 w docelowej orientacji węzła) — zapewnia równomierny nasłuch w sektorze wschodnim i zachodnim przy jednoczesnej ochronie przed szumem czołowego wiatru.
  -   **Dolna baza USB-C, wnęka LoRa i dławnica PG-13,5 (`Ø22 mm`):** Wycięty krążek `Ø22 mm` z otworu pod łożysko F608 jest osadzony centralnie (`214, 54`) w dolnym deklu jako podstawa pod kątowy adapter USB-C, natomiast otwór dławnicy kablowej `PG-13,5` (IP68) znajduje się pod współrzędnymi `cx = 214, cy = 79.5` (`r = 11 mm` w SVG). Zestaw `XIAO ESP32S3 & Wio-SX1262` osadzono na piance wibroizolacyjnej w lewym dolnym narożniku z anteną prowadzoną wzdłuż lewej ścianki, poza polem widzenia kamer.
-   **Balast Środka Ciężkości (CoG) i Dolne zawiesia:** Dolne zawiesia / punkty kotwiczące pod woreczek taktyczny z powerbankiem pozostają zachowane.

</details>

---

## 🇺🇸 / 🇵🇱 4. Assembly & Joining Procedures / Procedury Montażu

1.  **Edge Preparation:** Remove protective masking along joint interfaces. Degrease all bonding faces with isopropanol (`Dragon IPA Cleaner Spray`) and pre-align perpendicular walls using 24 mm painter's masking tape.
2.  **Mandatory Offcut Bonding Blocks (6 Top + 6 Bottom):** All 12× laser-cut PMMA squares (`15 × 15 mm` from the heatsink window) are mandatory structural elements. Bond them in sets of **6 on the top lid** and **6 on the bottom lid** (3 evenly spaced along each long edge) using 2-component 5-minute epoxy adhesive (`Dragon Distal`). These blocks increase the epoxy joint surface area and create rigid mechanical seats against which the corner standoffs brace.
3.  **Internal M3 Brass Standoff Frame (80 mm Span):** Assemble the 4 corner tie-rods using standard **M3 brass hex standoffs (`Aoqdqdqd 120 pcs` kit)** stacked in series to match the **80 mm** internal width of the side walls (e.g., `2× M3×20+6 mm` + `2× M3×15+6 mm` + `1× M3×10 mm` = `80 mm` per corner, or `3× M3×20+6 mm` + `1× M3×20 mm`), secured at both ends with **8× M3×6 mm screws**. Resting directly against the `15 × 15 mm` lid blocks, this internal frame squares the enclosure during curing and allows tool-assisted removal of the front service hatch and rear optical wall. *(The 8× `15 × 8 mm` offcut blocks below the servo shelf remain available as optional internal spacers.)*
4.  **Adjustable Shelf on Vertical Standoffs & Foam Shims:** Do not permanently glue the servo shelf or serviceable assemblies; keep adhesive restricted to standoff supports and anchor blocks. Vertical standoffs allow shelf height adjustment across `EUD` form factors (`80 mm` interior, `10 mm` gripper slot) with foam shims (no cases): `XCover 5` fits directly; taller, thinner `Redmi Note 12` uses raised shelf height with foam shims; in the Galaxy S series, base models (`S23`–`S25`) match `XCover 5` height, `Plus` (`S23+`–`S25+`) use raised shelf height, and `Ultra` sits at the `80 mm` width limit with shelf height adjustment and foam shims as needed. `6 ml` of `Dragon Distal` (after IPA degreasing) proved sufficient for the enclosure build.

<details>
<summary>🇵🇱 [Kliknij Trójkąt Po Lewej Stronie Aby Rozwinąć Opis w Języku Polskim]</summary>
<br>

1.  **Przygotowanie Krawędzi:** Usuń folię ochronną wzdłuż powierzchni łączeń. Odtłuść wszystkie powierzchnie klejenia izopropanolem (`Dragon IPA Cleaner Spray`) i spozycjonuj prostopadłe ścianki za pomocą taśmy malarskiej 24 mm.
2.  **Obowiązkowe Klocki Wiążące z Odpadów (6 Góra + 6 Dół):** Wszystkie 12× wyciętych kwadratów PMMA (`15 × 15 mm` z okna radiatora) stanowi obowiązkowy element konstrukcyjny. Należy je wkleić po **6 sztuk na górnym deklu** i **6 sztuk na dolnym deklu** (po 3 równomiernie rozłożone wzdłuż dłuższych krawędzi) za pomocą dwuskładnikowego kleju epoksydowego 5 min (`Dragon Distal`). Klocki te zwiększają powierzchnię spoiny klejowej oraz tworzą sztywne punkty oporu dla narożnych dystansów.
3.  **Wewnętrzny Szkielet z Mosiężnych Dystansów M3 (rozstaw 80 mm):** Skręć 4 narożne przeloty z **mosiężnych tulei dystansowych M3 (zestaw `Aoqdqdqd 120 szt.`)**, łącząc je szeregowo na **80 mm** (np. `2× M3×20+6 mm` + `2× M3×15+6 mm` + `1× M3×10 mm` = `80 mm` na narożnik lub `3× M3×20+6 mm` + `1× M3×20 mm`) i domykając z obu stron **8× śrubami M3×6 mm**. Dystanse zapierają się o klocki `15 × 15 mm`, tworząc szkielet na czas wiązania kleju i umożliwiając demontaż przedniej klapy rewizyjnej oraz tylnej ścianki optycznej. *(Dodatkowe 8× klocków `15 × 8 mm` spod półki serwa służy jako opcjonalne dystanse wewnętrzne.)*
4.  **Regulacja półki na pionowych dystansach i pianki:** Nie kleimy na stałe samej półki serwa ani elementów serwisowych — żywicę ograniczamy do wsparć dystansów i gniazd oporowych. Pionowe dystanse pozwalają regulować wysokość półki pod różne urządzenia `EUD` (wnętrze `80 mm`, chwytaki `10 mm`) z użyciem pianek (bez etui): `XCover 5` wchodzi bez zmian; wyższy i cieńszy `Redmi Note 12` wymaga podniesienia półki oraz pianek; w serii Galaxy S bazowe (`S23`–`S25`) pokrywają się wysokością z `XCover 5`, `Plus` (`S23+`–`S25+`) wymagają podniesienia półki, a `Ultra` jest na granicy szerokości `80 mm` z korektą wysokości półki i piankami w razie potrzeby. W praktyce `6 ml` kleju `Dragon Distal` (po odtłuszczeniu IPA) wystarczyło do sklejenia obudowy.

</details>

---

## 🇺🇸 / 🇵🇱 4b. 24h Power Budget, Top Mount & Control Software / Bilans Zasilania 24h, Montaż Górny i Oprogramowanie Obsługi

-   **Endurance Measurements (`16,000 mAh` Combined Powerbanks -> `12h`) & `1S6P` Parallel 21700 Architecture:** Following recent measurements on combined powerbank capacity of `16,000 mAh` (`4000 mAh` node/LoRa rail and a `12,000 mAh` powerbank supporting `Galaxy XCover 5`), we reached `12h` — driving prototyping toward a `1S6P` configuration (6 parallel 21700 cells on a single series voltage stage: single-cell Li-ion nominal voltage ~3.6–3.7 V with summed capacity of all 6 cells, wired parallel `+` to `+` and `-` to `-`, e.g., `Akyga AKY2185` / `INR21700-60M` 6000 mAh cells in modular 21700 holders) powering the node (24h cell rotation with the capsule mounted next to the top plate, stationary single-site operation beyond `24h` via cell rotation, fixed power, or `PV` on an M8 threaded tube routing a flexible silicone cable for rotation up to `180°`, `XTAR UC6` charger vs. optional solid M8 rod + lower rigging for a tactical pouch with a powerbank on shorter field runs).
-   **Control & Telemetry Software (`BLOX-TAK-RTOS-ALERT` over ADB / WireGuard):** Combines power and `O-F_ed88` (`ed:89`) BLE link monitoring (`dumpsys battery` + `logcat`, `45 s` poll, `600 s` cooldown, `90 s` grace -> `eas_alert.wav`) with multi-target audio capture over `10.0.0.x:5555` via `scrcpy` (`--audio-source=mic`, `opus 32K`, `~14 MB/h` = `336 MB` / `24 h` -> `.mka`).

<details>
<summary>🇵🇱 [Kliknij Trójkąt Po Lewej Stronie Aby Rozwinąć Opis w Języku Polskim]</summary>
<br>

-   **Pomiary endurance (`16 000 mAh` z powerbanków -> `12h`) i architektura równoległa `1S6P` (21700):** Po ostatnich pomiarach na zasilaniu z powerbanków o łącznej pojemności `16 000 mAh` (`4000 mAh` na tor węzła/LoRa oraz powerbank `12 000 mAh` wspierający `Galaxy XCover 5`) osiągnęliśmy `12h` — stąd kierunek prototypowania pod układ `1S6P` (6 ogniw 21700 spiętych równolegle na jednym stopniu napięciowym: napięcie pojedynczego ogniwa Li-ion ~3,6–3,7 V i sumowana pojemność wszystkich 6 ogniw, przy połączeniu równoległym `+` do `+` oraz `-` do `-`, m.in. ogniwa `Akyga AKY2185` / `INR21700-60M` 6000 mAh w modułowych koszykach 21700) zasilający węzeł (szybka rotacja ogniw co 24h przy mocowaniu kapsuły obok płytki stropowej, praca stacjonarna w jednym miejscu powyżej `24h` na bazie rotacji ogniw, zasilania stałego lub `PV` na rurce gwintowanej M8 z giętkim przewodem silikonowym pod obrót do `180°`, ładowarka `XTAR UC6` vs opcjonalny pełny pręt M8 z dolnymi zawiesiami pod woreczek taktyczny z powerbankiem na krótsze wyjścia).
-   **Oprogramowanie obsługi (`BLOX-TAK-RTOS-ALERT` po ADB / WireGuard):** Łączy nadzór zasilania i linku BLE z `O-F_ed88` (`ed:89`) (`dumpsys battery` + `logcat`, odpytywanie `45 s`, cooldown `600 s`, okno `90 s` -> `eas_alert.wav`) z wielopunktowym zrzutem/nasłuchem audio po `10.0.0.x:5555` przez `scrcpy` (`--audio-source=mic`, `opus 32K`, `~14 MB/h` = `336 MB` / `24 h` -> `.mka`).

</details>

---

## 🇺🇸 / 🇵🇱 5. Raw Vector Data (`.svg`)

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="600mm" height="400mm" viewBox="0 0 600 400">
  <g stroke="#dc143c" stroke-width="0.5" fill="none">
    
    <!-- 1. DEKIEL GÓRNY (128x88 mm) -->
    <rect x="10" y="10" width="128" height="88" />
    <circle cx="74" cy="54" r="11" stroke="#dc143c" /> <!-- Otwór na łożysko F608 -->

    <circle cx="34" cy="32" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia LG -->
    <circle cx="114" cy="32" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia PG -->
    <circle cx="34" cy="76" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia LD -->
    <circle cx="114" cy="76" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia PD -->

    <!-- 2. DEKIEL DOLNY (128x88 mm) -->
    <rect x="150" y="10" width="128" height="88" />
    <circle cx="174" cy="54" r="2" stroke="#dc143c" /> <!-- Lewy otwór na hak M4 -->
    <circle cx="254" cy="54" r="2" stroke="#dc143c" /> <!-- Prawy otwór na hak M4 -->
    <circle cx="214" cy="34" r="5" stroke="#dc143c" /> <!-- Dolna membrana ePTFE -->
    <circle cx="214" cy="79.5" r="11" stroke="#dc143c" /> <!-- Przepust kablowy / Dławnica PG-13,5 -->

    <circle cx="174" cy="32" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia LG -->
    <circle cx="254" cy="32" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia PG -->
    <circle cx="174" cy="76" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia LD -->
    <circle cx="254" cy="76" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia PD -->

    <!-- 3. WEWNĘTRZNA PÓŁKA NOŚNA NA SERWO (120x80 mm) -->
    <rect x="290" y="10" width="120" height="80" />
    <rect x="319.5" y="40" width="41" height="20" stroke="#dc143c" /> <!-- Wycięcie na serwo MG996R -->
    <circle cx="315.25" cy="45" r="1.75" stroke="#dc143c" /> <!-- Otwory M3 pod serwo (rozstaw 49.5 x 10 mm) -->
    <circle cx="315.25" cy="55" r="1.75" stroke="#dc143c" />
    <circle cx="364.75" cy="45" r="1.75" stroke="#dc143c" />
    <circle cx="364.75" cy="55" r="1.75" stroke="#dc143c" />
    <!-- UWAGA: Szerokość szczeliny chwytaków (obecnie 10 mm dla Samsung Galaxy XCover 5 o grubości 9,2 mm) jest
    zależna od wybranego modelu smartfona i jego grubości (zalecany luz montażowy +0,8 do +1,0 mm) -->
    <line x1="340" y1="40" x2="340" y2="60" stroke="#dc143c" /> <!-- Podział odpadu na 2 chwytaki (20x20.5 mm) -->
    <path d="M 319.5 45 L 333 45 L 333 55 L 319.5 55" stroke="#dc143c" /> <!-- Chwytak lewy (obrócony 90°): szczelina 10x13.5 mm -->
    <path d="M 360.5 45 L 347 45 L 347 55 L 360.5 55" stroke="#dc143c" /> <!-- Chwytak prawy (obrócony 90°): szczelina 10x13.5 mm -->

    <circle cx="310" cy="28" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia LG -->
    <circle cx="390" cy="28" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia PG -->
    <circle cx="310" cy="72" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia LD -->
    <circle cx="390" cy="72" r="1.75" stroke="#dc143c" /> <!-- Pionowy dystans zawiesia PD -->

    <!-- Pasek 120x8 mm pod półką (8 klocków 15x8 mm, wspólne linie cięcia, odsunięty po 6 mm od półki i pleców) -->
    <line x1="305" y1="96" x2="305" y2="104" stroke="#dc143c" />
    <line x1="320" y1="96" x2="320" y2="104" stroke="#dc143c" />
    <line x1="335" y1="96" x2="335" y2="104" stroke="#dc143c" />
    <line x1="350" y1="96" x2="350" y2="104" stroke="#dc143c" />
    <line x1="365" y1="96" x2="365" y2="104" stroke="#dc143c" />
    <line x1="380" y1="96" x2="380" y2="104" stroke="#dc143c" />
    <line x1="395" y1="96" x2="395" y2="104" stroke="#dc143c" />
    <rect x="290" y="96" width="120" height="8" stroke="#dc143c" />

    <!-- 4. FASADA FRONTOWA / KLAPA REWIZYJNA (260x128 mm) -->
    <rect x="10" y="110" width="260" height="128" />
    <circle cx="16" cy="116" r="1.75" stroke="#dc143c" /> <!-- Otwory M3 -->
    <circle cx="264" cy="116" r="1.75" stroke="#dc143c" />
    <circle cx="16" cy="232" r="1.75" stroke="#dc143c" />
    <circle cx="264" cy="232" r="1.75" stroke="#dc143c" />

    <!-- 5. ŚCIANKA TYLNA (260x128 mm) -->
    <rect x="290" y="110" width="260" height="128" />
    <circle cx="296" cy="116" r="1.75" stroke="#dc143c" /> <!-- Otwory M3 -->
    <circle cx="544" cy="116" r="1.75" stroke="#dc143c" />
    <circle cx="296" cy="232" r="1.75" stroke="#dc143c" />
    <circle cx="544" cy="232" r="1.75" stroke="#dc143c" />

    <!-- 6. ŚCIANKA BOCZNA LEWA Z MEMBRANĄ ePTFE (260x80 mm) -->
    <rect x="10" y="250" width="260" height="80" />
    <circle cx="185" cy="290" r="5" stroke="#dc143c" /> <!-- Górna membrana ePTFE (175 mm od dołu / 85 mm od góry, centralnie w osi ścianki — na wysokości górnego mikrofonu XCover 5) -->

    <!-- 7. ŚCIANKA BOCZNA PRAWA Z RADIATOREM (260x80 mm) -->
    <rect x="290" y="250" width="260" height="80" />
    <rect x="370" y="270" width="100" height="40" stroke="#dc143c" /> <!-- Wycięcie na radiator -->
    <!-- Siatka 6x2 = 12 kwadracików 15x15 mm (wspólne linie cięcia, ramka 5 mm) -->
    <line x1="390" y1="275" x2="390" y2="305" stroke="#dc143c" />
    <line x1="405" y1="275" x2="405" y2="305" stroke="#dc143c" />
    <line x1="420" y1="275" x2="420" y2="305" stroke="#dc143c" />
    <line x1="435" y1="275" x2="435" y2="305" stroke="#dc143c" />
    <line x1="450" y1="275" x2="450" y2="305" stroke="#dc143c" />
    <line x1="375" y1="290" x2="465" y2="290" stroke="#dc143c" />
    <rect x="375" y="275" width="90" height="30" stroke="#dc143c" />

  </g>
</svg>