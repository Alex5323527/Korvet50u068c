# Методика проверки/настройки, замена советских конденсаторов и возможности приборов (Корвет 50У-068С)

Notes by researcher. Every sourced fact has a URL. Items marked **[GENERIC]** are standard bench practice that I did not find a primary source for in this session. The report writer should present them as general guidance, not as cited facts. I found no Korvet 50У-068С service data (schematic, quiescent current, offset spec) in this session; see the Gaps.

## A. Методика неразрушающей проверки и настройки

### Takeaway
The safe order is: inspect, then power up through a series lamp (dim-bulb tester), then check the PSU rails, then check one channel at a time, then remove the lamp and set bias on a warmed-up amp, then check DC offset, then do dummy-load sine and square tests. Sources are mostly hobbyist forums plus one educational page and op-amp application notes. No authoritative standard was found. Specific Korvet bias and offset values must come from the factory manual.

### Cited Findings
**Dim-bulb tester (лампа последовательно в сеть)**
- The tester is an incandescent bulb wired in series between mains and the device under test. Use the lowest-wattage bulb that lets the device power up, then step up. — [applied-ee notebook: dim bulb tester](https://applied-ee.github.io/ee-notebook/docs/debugging/tools-and-fixtures/dim-bulb-tester)
- In 230/240 V countries, the same wattage passes half the current, so use bulbs rated for local mains. — [applied-ee notebook](https://applied-ee.github.io/ee-notebook/docs/debugging/tools-and-fixtures/dim-bulb-tester)
- Normal behaviour: a bright flash at switch-on (filter caps charging), then a dull glow or the bulb goes fully off. — [diyAudio "Light bulb tester" thread](https://www.diyaudio.com/community/threads/light-bulb-tester.167579/)
- A bulb that stays bright on first power-up "almost always" means shorted rectifier diodes or filter caps. Another forum suggestion: if it stays bright, remove the output transistors and look for dead shorts. — [diyAudio thread](https://www.diyaudio.com/community/threads/light-bulb-tester.167579/); [Audiokarma "The dim bulb"](https://audiokarma.org/forums/threads/the-dim-bulb.962295/)
- A bright bulb can also simply mean the bulb wattage is too low. — [diyAudio post](https://www.diyaudio.com/community/goto/post?id=3844370)
- With nothing plugged in, the bulb should not light at all. This is a check of the tester itself. — [diyAudio thread](https://www.diyaudio.com/community/threads/light-bulb-tester.167579/)
- The lamp limits current but gives no mains isolation. Forum users consider a variac the better single tool. — [Audiokarma "another dim bulb tester question"](https://audiokarma.org/forums/threads/another-dim-bulb-tester-question.1100648/)
- Suggested order: test the PSU through the bulb and confirm the voltages are as expected. Then attach one channel and test it through the bulb. If that looks good, adjust bias for that channel without the bulb. — [diyAudio Aleph J dim-bulb thread](https://www.diyaudio.com/community/threads/aleph-j-dim-bulb-tester-post.411599/)
- Class-A amplifiers need a very large bulb. — [diyAudio thread](https://www.diyaudio.com/community/threads/light-bulb-tester.167579/)
- I found no source giving an exact lamp wattage for a 100–250 W class-AB amp. **[GENERIC]** Common practice on 230 V is to start at 40–60 W and go up to 100 W. Set bias only after removing the lamp, because the lamp sags the rails.

**Bias (quiescent current) and DC offset**
- Typical method: turn the bias pot until the required voltage appears across the emitter (source) resistors. One example is 22 mV across 0.22 Ω (≈100 mA). Then adjust DC offset. — [diyAudio post](https://www.diyaudio.com/community/goto/post?id=4236659) (summary in search results; thread is about a specific amp)
- Bias drifts up as the amp warms and settles after about 45–60 min. DC offset changes along with it, so re-check both after warm-up. — [diyAudio post](https://www.diyaudio.com/community/goto/post?id=3320274) (forum, anecdotal)
- Offset benchmarks: 3.1–3.3 mV at the speaker terminals was taken as acceptable in one thread. A commercial design spec quotes <10 mV untrimmed and <1 mV trimmed. — [diyAudio Pioneer SA-8500 offset thread](https://www.diyaudio.com/community/threads/pioneer-sa-8500-voltage-dc-offset-issue.285780/page-11); [Silicon Chip Ultra-LD Mk.4](https://www.siliconchip.com.au/Issue/2015/August/Ultra-LD+Mk.4+200W+RMS+Power+Amplifier%2C+Pt.1)
- **[GENERIC]** Widely used rule: under about 50 mV of offset is harmless to speakers, and under about 10–20 mV is good. Protection boards in amps of this kind typically trip at hundreds of mV to about 1–2 V DC. Confirm the trip level from the Korvet schematic.
- **[GENERIC]** Measure bias with the inputs shorted or terminated, no load (or a dummy load), and no signal. Set it at the low end of the factory range on a cold amp, then re-check after 30–60 min of warm-up, and after playing at moderate power and returning to idle. A rising value that does not settle means thermal runaway. Check that the bias transistor has good thermal contact with the heatsink.

**Square-wave, capacitive-load and stability tests**
- The usual load for square-wave stability tests is 8 Ω in parallel with 2 µF. Sweep other values too: in one report 0.1 µF caused more problems than 2 µF, and oscillation was sometimes seen with 0.01 µF. "Check in between." — [diyAudio "square wave testing cap value"](https://www.diyaudio.com/community/threads/square-wave-testing-cap-value.62143)
- The output RL network (Zobel/Thiele coil) will cause ringing into a capacitive load. Ringing on the load side of the series inductor does not show the stability margin. — [diyAudio "about power amp step response"](https://www.diyaudio.com/community/threads/about-power-amp-step-response-etc.139091/)
- Test stability at the amplifier output itself, not at the load. — [Analog Devices, Ask the Application Engineer-32](https://www.analog.com/en/resources/analog-dialogue/articles/techniques-to-avoid-instability-capacitive-loading.html)
- **[GENERIC]** Use square waves at 1 kHz and 10 kHz, at low level (≈1–2 Vpp output first). Look for overshoot or ringing that decays in a few cycles (acceptable), sustained oscillation (fault), and tilt (LF roll-off or HF roll-off). Use a non-inductive dummy load (thick-film or bundled carbon/metal-film, or wirewound with care). It should handle at least the expected continuous test power; short bursts can exceed the resistor rating if it is heatsinked. For power measurement: P = Vrms² / R at the first visible clipping on the scope. Check that clipping is symmetric. Both channels driven for the stereo rating.

**Electrolytic reforming (формовка)**
- A Nichicon-type application guideline says leakage may rise in parts stored more than 2 years, and recommends a "voltage treatment" through a 1 kΩ resistor. The document is a Scribd copy titled e-al-gui. Its Nichicon origin is not verified. — [Scribd e-al-gui](https://www.scribd.com/document/562457610/e-al-gui)
- Leakage rises with temperature and depends on time, applied voltage and temperature. — [Nichicon technical note (TTI mirror)](https://www.ttiinc.com/content/dam/ttiinc/manufacturers/nichicon/doc/nichicon-aluminium-electrolytic-capacitors-technical-note.pdf)
- Russian forum and PDF: Soviet caps need reforming most often after long storage. During forming the leakage current falls and the voltage across the cap rises. Forming at full rated voltage can take several hours, monitored with a DVM. — [ldsound.club, "формовка эл-х конд-ов" (PDF)](https://ldsound.club/attachments/formovka-el-kh-kond-ov-pdf.174953/)
- Discharge through about 1 kΩ for 10–20 s before shorting. — [habr.com article](https://habr.com/en/articles/144431) (search-snippet level)
- **[GENERIC]** Procedure with the SPPS3010: put a series resistor in line (1–10 kΩ for small caps; for large filter caps use the PSU current limit set to a few mA). Raise the voltage in steps to rated voltage. Watch the voltage across the resistor, or the PSU current, until leakage falls below the usual datasheet limit (I ≈ 0.01·C·V or 3 µA, whichever is larger, after 2–5 min, per typical modern datasheets). For capacitors rated above 30 V, the PSU (max 30 V) can only partly reform them. Use the PSU for low-voltage rail caps and the dim-bulb or variac method for the main filter. Reforming is pointless when the cap is bulged or leaking electrolyte, its ESR is far above the typical table, its capacitance is far low (for example under 70–80 % of nominal), or its leakage does not fall. Replace it instead.

**ESR assessment**
- Rod Elliott's table of typical worst-case ESR for new standard electrolytics (Ω, columns 10/16/25/35/63/160/250 V). The extracted table was partly garbled, so column alignment is uncertain for short rows. Reliable rows: 100 µF ≈ 0.9/0.7/0.5/0.5/0.3/0.5/1.0 Ω; 220 µF ≈ 0.3/0.4/0.4/0.2/0.15/0.25/0.5; 470 µF ≈ 0.25/0.2/0.12/0.1/0.1/0.2/0.3; 22 µF ≈ 5/3/2/1/0.8/1.6/3; 47 µF ≈ 3/2/1/1/0.6/1/2. ESR "significantly exceeding" the table means replace. Example: for 2.2 µF 25 V, 3 Ω is acceptable and ≥10 Ω is "past its use-by date". A cap can be failing well before it bulges. ESR meters typically test at 100 kHz. — [ESP, "Measuring ESR"](https://sound-au.com/articles/esr.htm)
- Acceptable ESR depends on capacitance and should be compared with a table or a new part. — [Wikipedia: ESR meter](https://en.wikipedia.org/wiki/ESR_meter)
- Datasheet ESR is specified at 120 Hz / 20 °C. Readings at 100 kHz are usually lower. Compare like with like. — [applied-ee notebook: ESR meter](https://applied-ee.github.io/ee-notebook/docs/measurement/test-instruments/esr-meter)
- In-circuit use: lower test levels (0.1/0.3 V) are better in circuit because 0.6 V can forward-bias junctions (LC1020E review). — [Elektor LC1020E review](https://www.elektormagazine.com/review/fnirsi-lc1020e-lcr-meter-review)
- **[GENERIC]** In-circuit ESR is a valid screen, because a parallel low-impedance path only makes the reading lower and so cannot hide a high-ESR cap except where caps sit in parallel. Capacitance in circuit is unreliable, so lift one leg to confirm. Always discharge before connecting the LCR meter. Film caps (К73) rarely fail compared with electrolytics. Check them only if there is suspicion, such as cracked or charred cases or ones near hot parts.

**Contacts and solder joints**
- No source was fetched in this session. **[GENERIC]** Clean switches, pots and stepped attenuators with DeoxIT D5 (cleaner) followed by F5/G5 (lubricant/protector), and exercise each 10–20 times. Avoid WD-40 and lubricant sprays with residue on carbon tracks. Inspect for ring cracks at heavy parts: output-transistor pins, transformer and relay pins, connectors, large caps, power resistors. Reflow suspect joints. Check relay contacts (protection relay) for pitting or resistance with mV drop at known current, using the PSU and UT61E+.

### Inferences
- A dim-bulb start is mandatory for this amp because of decades-old К50 filter caps. The protection relay keeps speakers disconnected during the test, so watch the relay switch-on delay as a sign of health.
- The protection board and the stabilised low-voltage rails can be powered first from the SPPS3010, with the current limit set to tens of mA. This is safer than full mains, but it needs the schematic to know rail voltages. Main ± rails above 30 V cannot be fully emulated with one 0–30 V PSU.

### Gaps
- No Korvet-specific bias, offset or protection-threshold values were found ([search](https://dnaop.com/html/77714_11.html) returned nothing relevant). They need the factory manual or schematic.
- ESP's dedicated articles on lamp limiters, amp testing and reforming returned 404 at the URLs I tried (sound-au.com/articles/dimbulb.htm, testing.htm, reforming.htm). The ESP site map lists "Amplifier Troubleshooting" and "Amplifier Protection" pages that I did not read.
- No authoritative lamp-wattage table, and no source for the 0.01·C·V leakage formula in this session (it is standard in Panasonic, Nichicon and Chemi-Con datasheets, but I did not fetch it).

## B. Замена советских конденсаторов

### Takeaway
Soviet К50-xx are aluminium oxide-electrolytic, К53-xx are tantalum oxide-semiconductor, and К73-xx are metallised polyethylene terephthalate (PET/Mylar) film. Replace with modern 105 °C low-ESR aluminium caps (e.g. Panasonic FC/FR, Nichicon). Replace К53 with aluminium or tantalum as appropriate. К73-17 is directly equivalent to WIMA MKS / Epcos B3259x / Panasonic ECQE and usually does not need replacing. Only partial primary sourcing was found for the type definitions.

### Cited Findings
- К50-35 (same family as К50-17, К50-104) are aluminium oxide-electrolytic capacitors for DC, pulsating and pulse circuits. — [Elecond (manufacturer) K50-35 page](https://elecond.ru/?p=8287)
- К50-24 are polar low-voltage oxide (electrolytic) capacitors in an aluminium case. Order designation example: "К50-24-63В-1000 мкФ". — [chipdip datasheet](https://static.chipdip.ru/lib/488/DOC016488199.pdf)
- К50-24 lifetime is 10,000 h and shelf life 12 years, with ТУ ОЖ0.464.137ТУ (consumer) and ОЖ0.464.161ТУ (ВП). — search-result summary of a chipdip datasheet; treat as moderately reliable, [chipdip](https://static.chipdip.ru/lib/488/DOC016488199.pdf)
- К53 series = tantalum oxide-semiconductor (solid) capacitors, polar. — [Elecond K53-69 datasheet](https://elecond.ru/pdf/k53-69.pdf). К53-1/К53-1А are described by the manufacturer as oxide-semiconductor tantalum caps for DC and pulsating circuits. — [Elecond](https://elecond.ru/?p=5831)
- К73-16 is a metallised polyethylene-terephthalate film capacitor, so the К73 group is PET film. — [Elecond / search summary](https://elecond.ru/?p=12844)
- The К73-17 equivalent sold by JB Capacitors is stated as equivalent to Epcos B32591…B32594, Vishay MKT 368, Panasonic ECQE and WIMA MKS (metallised film). — [vseinstrumenti.ru JB K73-17 0.47 µF 250 V, pitch 15 mm](https://www.vseinstrumenti.ru/product/metalloplenochnyj-kondensator-jb-capacitors-k73-17-cl21-0-47mkf-250v-17h6h11-p-15-mm-474k-2e-jfb02e474k150000b-122-11501930/) (examples: 0.47 µF 250 V is 17×6×11 mm with 15 mm pitch; 1 µF 250 V is 23×7×13 mm with 20 mm pitch, [link](https://www.vseinstrumenti.ru/product/metalloplenochnyj-kondensator-jb-capacitors-k73-17-cl21-1mkf-250v-23h7h13-p-20-mm-105k-2e-jfb02e105k200000b-123-11501990/))
- Ceramic caps belong to group 10 (К10-xx) per ГОСТ Р 57440-2017. — [meganorm GOST R 57440-2017](https://meganorm.ru/mega_doc/norm/gost-r_gosudarstvennyj-standart/13/gost_r_57440-2017_natsionalnyy_standart_rossiyskoy.html)
- Panasonic FC (radial, EEU-FC): 105 °C, low impedance. Endurance depends on case size: φ4–6.3 = 1000 h, φ8 = 2000 h, φ10 = 3000 h, φ12.5–18 = 5000 h. — [Panasonic FC Type A datasheet via Digikey](https://www.digikey.at/de/htmldatasheets/production/1989976/0/0/1/fc-series-type-a.html); [Panasonic NA FC series](https://na.industrial.panasonic.com/products/capacitors/aluminum-electrolytic-capacitors/aluminum-electrolytic-capacitors-radial-lead-type/series/83482). Panasonic EU lists FC-A as 105 °C 3000–5000 h, 6.3–100 V, 2.2–15,000 µF, 4×7–18×40 mm. — [Panasonic EU](https://industry.panasonic.eu/products/components/capacitors/electrolytic-capacitors/aluminum-electrolytic-capacitors-radial-lead-type)
- Panasonic FR datasheet (lower-impedance sibling of FC). — [CERN mirror FR-A](https://sy-dep-epc-lpc.web.cern.ch/components/datasheets/epc-lpc%20(converters)/FR-A-Electrolytic-Capacitor-(PANASONIC).pdf)
- Nichicon general guideline: do not use standard aluminium electrolytics in circuits with rapid, very frequent charge/discharge. For conductive-polymer types, do not exceed 10 A rush current. — [Nichicon GXC guidelines (Mouser)](https://www.mouser.lt/pdfDocs/nichicon-gxc-app-guidelines.pdf)
- A CyberLeninka article argues that many equipment failures stem from incorrect choice of electrolytics, not only from ageing. — [CyberLeninka](https://cyberleninka.ru/article/n/elektroliticheskie-kondensatory-konstruktivnye-osobennosti-i-problemy-vybora)

### Inferences / [GENERIC] guidance (not sourced in this session)
- **Mapping:**
  - К50-35 (radial aluminium) is replaced by radial 105 °C caps such as Panasonic FC/FR, Nichicon PW/HE, Rubycon YXF/ZLH, Elna RE3, or budget Jamicon/Samwha from authorised distributors.
  - К50-16 and К50-24 (axial or radial aluminium in metal cans in many units) are replaced by radial parts, or axial Vishay/BC 021/138 types where the board layout needs axial.
  - К50-32 is reported as snap-in/screw-terminal large filter, but I could not verify this, so check the actual part in the unit. Replace with snap-in 85/105 °C, e.g. Nichicon LGU/LGN, Panasonic TS-UQ/UP, Kemet ALS.
  - К53-1/К53-4 tantalum: replace with an aluminium electrolytic of the same or higher capacitance (a good low-risk choice in audio coupling and decoupling positions), or a modern tantalum with ≥2× voltage derating.
  - КТ-1 (ceramic tubular) and К10-xx: replace with C0G/NP0 ceramic for small pF values in the HF compensation path. This is critical for stability, so do not substitute X7R there.
  - К31-11 (mica, per the Soviet group number system; not verified this session): replace with silver mica or C0G.
  - К73-9/К73-17/К73-24 (PET film): replace with WIMA MKS2/MKS4 or Epcos B3252x/B3259x if needed. They are usually reliable.
- **Voltage margin:** at least 20–25 % above the measured unloaded rail at high mains (≈250 V). For example, ±40 V rails need ≥50 V caps, preferably 63 V. Keep the voltage the same or higher.
- **Filter capacitance:** a moderate increase (e.g. +50–100 %) is generally fine. Large increases raise inrush, rectifier peak current and fuse stress, and may need a slow-blow fuse or soft-start.
- **Coupling caps:** the same value or slightly larger.
- **Counterfeits:** buy from authorised distributors (Mouser, Digikey, Farnell, chipdip, ЭЛИТАН). Avoid "Nichicon/Rubycon" sold on marketplaces at unrealistic prices, and check sleeve print and weight.

### Gaps
- No primary source fetched for К50-16, К50-32, К31-11, К73-9/-24, or КТ-1 (dielectric, temperature range, construction). The Karelia lecture PDF containing the designation table could not be parsed. Ideal source: Четвертков И.И., «Справочник по конденсаторам» / ОСТ 11 0442 / ГОСТ 2.728. No source was fetched for the 85 °C vs 105 °C rating of each Soviet type (К50-35 is commonly cited as −40…+85 °C, but this is not verified here).

## C. Возможности и ограничения приборов

### Takeaway
The kit is enough for a full DC and functional check-up: rails, bias in mV, offset, ESR, leakage, waveforms, clipping power, coarse frequency response, crosstalk. It cannot measure hi-fi-grade THD (<0.1 %) or noise below about 1 mV. Main limiters are the scope's 8-bit ADC (≈50–60 dB FFT dynamic range), the UT61E+ 10 kHz AC bandwidth, the clamp meter's 10 mA resolution, and the low-fidelity AVR R2R DDS generator.

### Cited Findings
**Rigol DS1102Z-E**
- 2 channels, 100 MHz bandwidth, 1 GSa/s, up to 24 Mpts memory. One reseller says 24 Mpts single-channel / 12 Mpts dual-channel. Waveform rate 30,000 wfm/s. FFT is included with Rectangle, Hanning, Blackman, Hamming, Flat Top and Triangle windows. Standard RS232/I²C/SPI decode. Ships with 2× PVP3150 probes (150 MHz, 10:1/1:1). — [Batronix DS1102Z-E](https://www.batronix.com/shop/oscilloscopes/Rigol-DS1102Z-E.html); [Rigol DS1000Z-E page](https://www.rigol.com/intl/products/oscilloscope/DS1000Z-E.html); [DS1000Z-E datasheet (Scribd)](https://www.scribd.com/document/535406807/DS1000Z-E-DataSheet-EN)
- Memory-depth wording conflicts: Rigol says "standard 24M" and a distributor table says "24 Mpts (Option)". — [Batronix](https://www.batronix.com/shop/oscilloscopes/Rigol-DS1102Z-E.html)
- FFT dynamic range of 8-bit scopes: about 50 dB single-tone dynamic range is expected from 8 bits, or about 80 dB with long FFT and good setup. For the cheapest Rigol, SFDR is about 60 dB. — [EEVblog Siglent SDS1204X-E thread](https://eevblog.com/forum/testgear/siglent-sds1204x-e-released-for-domestic-markets-in-china/msg2454000); [EEVblog Hameg vs Rigol FFT](https://eevblog.com/forum/reviews/fft-high-precision-mode-with-hameg-hmo-vs-rigol-ds2000-scopes/25). The DS1000Z FFT was improved by firmware. — [EEVblog #845 FFT comparison](https://www.eevblog.com/forum/blog/eevblog-845-oscilloscope-fft-comparison/)
- I did not get the datasheet's vertical specs (8-bit resolution, 1 mV–10 V/div, 1 MΩ, max input). The datasheet PDF could not be parsed. These are widely known for the DS1000Z family but are **not verified in this session**.

**UNI-T UT61E+**
- 22,000 counts, True RMS. DCV up to 1000 V ±(0.05 %+5). ACV up to 1000 V ±(0.8 %+10). AC bandwidth 40 Hz–10 kHz. DCA ±(0.5 %+10), ACA ±(0.8 %+10). Resistance to 220 MΩ ±(0.5 %+10). Capacitance to 220 mF ±(3 %+5). Frequency to 220 MHz ±(0.01 %+5). Duty cycle 0.1–99.9 %. Diode and continuity. LPF ACV, LoZ, ACV+DCV, hFE, peak hold (column assignment unclear on the page). — [UNI-T UT61+ series page](https://meters.uni-trend.com/?p=6373)
- One reviewer gives ACV ±(0.8 %+10) to 1 kHz and ±(1.2 %+50) to 10 kHz. Note that this may refer to the older UT61E. — [Mark Hennessy UT61E review](https://markhennessy.co.uk/budget_multimeters/unit_ut61e.htm)
- The 220 mV DC range resolution (expected 0.01 mV), diode test voltage, input impedance and CAT rating are **not on the page**. Check the manual.

**FNIRSI LC1020E**
- Test frequencies 100 Hz, 120 Hz, 1 kHz, 10 kHz and 100 kHz. Test level 0.1, 0.3 or 0.6 V (lower levels for in-circuit use). Optional 0.5 V DC bias for electrolytics. Secondary readings: ESR, X, D, Q, phase. Kelvin clips included. Stated basic accuracy 0.3 % applies only to some ranges at 1 kHz. The reviewer measured 0.3–0.4 % deviation on most parts, about 2 % on large electrolytics, and 0.05 Ω error with standard leads at low resistance (so use Kelvin clips). — [Elektor LC1020E review](https://www.elektormagazine.com/review/fnirsi-lc1020e-lcr-meter-review)
- Accuracy claims conflict: the manufacturer says up to ±0.05 %, while Elektor's table gives 1 kHz/10 kHz 2 %±5 digits and 100 kHz 5 %±5 digits. — [FNIRSI LC1020E](https://www.fnirsi.com/products/lc1020e); [Elektor](https://www.elektormagazine.com/review/fnirsi-lc1020e-lcr-meter-review)
- Input protection and discharge guidance were not covered in the review. **[GENERIC]** Always discharge caps fully, because LCR meters are not protected against charged filter caps. Check the manual: [manuals.plus LC1020E](https://manuals.plus/fnirsi/lc1020e-high-precision-handheld-lcr-meter-manual).

**FNIRSI DMC-100 (clamp)**
- AC and DC current 0.01–600 A. Retailer specs: DCA ranges 99.99 A / 600.0 A ±(2.5 %+10). 10,000 counts, True RMS, 25 mm jaw. Capacitance 1 nF–100 mF. — [Core Electronics](https://core-electronics.com.au/fnirsi-dmc-100-dc-ac-clamp-digital-multimeter.html.md); [search summary of retailer listing](https://www.lowes.com/pd/FNIRSI-DMC-100-Digital-Clamp-Meter-9999-Counts-TRMS-600A-NCV-AC-DC-Voltage-Current-Capacitance-Diode-Resistance-Temperature/8934746)
- Zero DC before each measurement (short press of the power button). Moving the meter on the bench shifts the zero. — [Elektor DMC-100 review](https://www.elektormagazine.com/review/fnirsi-dmc-100-current-clamp-multimeter-review)
- One retailer page carries a warning about extra-low-voltage use only, which conflicts with the 750 VAC / 1000 VDC ranges. Check the manual. — [Core Electronics](https://core-electronics.com.au/fnirsi-dmc-100-dc-ac-clamp-digital-multimeter.html.md)
- Inference: with 10 mA resolution and ±(2.5 %+10 digits), the error is about ±0.1 A or more. This is not usable for setting bias (tens of mA per device; use mV across emitter resistors instead). It is marginally usable for the mains idle current (≈0.1–0.5 A, clamp on one conductor only). It is fine for full-power mains current.

**SPPS3010 lab PSU**
- No datasheet found. The closest match is SPPS-S3010R/B (30 V 10 A, 10 mV / 1 mA resolution, "low ripple", no figure). Comparable 30 V/10 A switch-mode units specify ≤30 mVrms / ≤20 mArms ripple. — [Newegg SPPS listing](https://www.newegg.com/p/30N-00HB-00003); [ELE-PSU3010B](https://eleshop.eu/test-measure/power-supplies/all-power-supplies/ele-psu3010b-30v-10a-lab-power-supply.html)
- **[GENERIC]** Switch-mode CV/CC supplies have output caps that can dump current into a load at connection, before the CC limit acts. Connect with the output off, set the limit (e.g. 20–100 mA), then turn the output on. One unit gives one polarity up to 30 V. For ± rails you need a second supply or a resistor-divider/split arrangement.

**DDS generator 1 Hz–65534 Hz**
- The 1 Hz–65534 Hz range matches the AVR DDS signal generator V2.0 family (Scienceprog / Jesper's algorithm). It uses an ATmega16 with 16 MHz crystal, an R2R resistor DAC, an LM358 for amplitude and offset, a 16×2 LCD, and a separate "HS" square output from OC1A at 1/2/4/8 MHz. — [Radiolocman AVR DDS V2.0](https://www.radiolocman.com/shem/schematics.html?di=69926); [YO4HFU ATMEGA DDS](https://www.qsl.net/yo4hfu/ATMEGA_DDS.html); [electronics-lab DDS](https://electronics-lab.com/project/dds-function-generator)
- The SainSmart kit with this range lists sine, square, saw, reverse saw, triangle, ECG and noise. Amplitude 0.5–14 Vpp and offset adjusted by pots. Discontinued. — [SainSmart](https://www.sainsmart.com/collections/analyzers-and-signal-generators/products/sainsmart-dds-function-signal-generator-module-sine-square-sawtooth-triangle-wave-kit)
- A reviewer of a similar module found it could drive only about 700 mV RMS sine into 50 Ω before distortion. — [epanorama](http://www.epanorama.net/blog/?p=185764) (search snippet; page not fetched)
- It is not the AD9833 or XR2206 type. No THD figure was found. Inference: an 8-bit R2R DAC sine through an LM358 (slew about 0.3–0.5 V/µs, crossover distortion) has distortion and stepping far above amplifier THD (likely ≥0.5–1 %, not measured), plus spurs. Use it for level, frequency-response, clipping-symmetry and square-wave tests, not distortion. Its square wave rise time is limited by the LM358. Use the HS output (TTL) or a scope-calibrator signal if fast edges are needed, with care about level.

### Inferences — what can and cannot be measured
- **Can measure:**
  - Rails, regulator outputs, bias (mV across emitter resistors with UT61E+ on 220 mV DC), offset (mV).
  - Relay delay and trip (scope single-shot).
  - Mains current at power-up and full power (clamp).
  - Electrolytic C/ESR (LC1020E at 100/120 Hz for C and 100 kHz for ESR), leakage (PSU + UT61E+ µA or mV across a resistor).
  - Clipping power into a dummy load (scope Vpp, or UT61E+ ACV up to 10 kHz).
  - Frequency response 20 Hz–65 kHz (scope, using the generator output as reference), channel balance, crosstalk to about −50…−60 dB (scope with averaging and FFT).
  - Square-wave stability and gross hum (FFT at 50/100 Hz).
- **Cannot measure:**
  - THD or IMD below about 0.3–1 %, limited by the scope's ≈50–60 dB dynamic range and the generator's own distortion.
  - Noise below about 1 mV (scope noise floor, and the UT61E+ ACV floor and 40 Hz–10 kHz bandwidth).
  - Bias by clamp (too coarse).
  - Ultrasonic response above 10 kHz with the DMM.
- A PC sound card with REW/ARTA would close the THD and noise gap. This is outside the given kit.
- **Scope safety [GENERIC]:** the scope probe ground is earthed. In bridged or floating-ground situations, measure differentially with two channels (CH1−CH2 math). Never connect the probe ground to an output that is not at ground.

### Gaps
- DS1102Z-E vertical resolution, V/div range, max input voltage and FFT point count: the official datasheet PDF was not parseable here.
- UT61E+ manual details (220 mV range resolution, µA range, input impedance, CAT) were not fetched.
- SPPS3010 has no manufacturer specification found online. Its current-limit transient behaviour is unknown.
- The DDS generator's actual output impedance and THD have no published figures. It must be measured (scope FFT gives a rough look at harmonics only).
