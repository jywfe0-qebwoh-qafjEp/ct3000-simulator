<p align="center"><img src="assets/emblem-small.png" width="140" alt="Project emblem"></p>

# CT-3000 Trainer Simulator · محاكي مدرب الاتصالات CT-3000

3D interactive simulator of an analog & digital communication trainer. Students place plug-in modules on ports 1–6, wire them from a single +5 V source, and measure on a two-channel oscilloscope and a spectrum analyzer. Signals are computed sample by sample from the wires the student actually connects.

محاكي ثلاثي الأبعاد لمدرب اتصالات تمثيلية ورقمية. يضع الطالب القطع في المنافذ 1–6 ويوصل الأسلاك من مصدر +5V واحد، ثم يقيس بأوسلسكوب بقناتين ومحلل طيف. تُحسب الإشارات من التوصيل الفعلي.

**Run / التشغيل:** open `index.html` in any modern browser. No install, no server. / افتح الملف في المتصفح.

## Experiments · التجارب
| # | Experiment | Modules (port) |
|---|---|---|
| 01 | ASK/PSK demodulation | DGM (2), A/PSKM (5), Demodulator (6) |
| 02 | FSK modulation | DGM (1), FSKM (2) |
| 03 | FSK demodulation | DGM (1), FSKM (2), FSKD (6) |
| 04 | ASK/PSK modulation | DGM (2), A/PSKM (5) |

## Features · المزايا
- Photo-based 3D panel, drag modules to their port, banana-plug wires, orbit/zoom.
- Step checklist, hints, "solve" button, error detection (wrong port, no power, +5 V–GND short, two outputs on one wire).
- Controls: data bits, RF 50/100/200 kHz, AF 500 Hz/1 kHz, clock, FSK f1/f0, channel noise, carrier phase error, PSK/ASK jumper.
- Oscilloscope (Volts/Div, Position, Time/Div, trigger, AUTO) and FFT spectrum analyzer.
- Arabic RTL interface, works on phones.

## Limitations · حدود
Behavioural models; FSK 1200/2400 Hz, RF 100 kHz and +5 V-only supply are assumptions not yet checked against the real trainer. See [NOTICE.md](NOTICE.md).

## Roadmap · التطوير
1. Calibrate against lab measurements. 2. Real photos for A/PSKM and Demodulator and the remaining modules. 3. Save student results (errors, time) for grading. 4. QPSK, QAM, AM, FM, PCM. 5. Add other trainers (contributions welcome).

## Run it · التشغيل
Download `index.html` and open it in any browser. No installation or internet is needed. To host it free, enable GitHub Pages (Settings → Pages → Branch: main) and share the link.
نزّل `index.html` وافتحه في أي متصفح دون تثبيت أو إنترنت. وللنشر المجاني فعّل GitHub Pages من Settings ثم Pages ثم Branch: main.

## Author · المؤلف
Ahmed Ali Mohsen Hassouni Al-Saadi — Electronics and Communications Engineering, College of Engineering, Uruk University.

<p><img src="assets/logo-small.png" width="320" alt="Author logo"></p>

Free to use and redistribute unmodified; no modification, no resale (see `LICENSE`). Logos: all rights reserved. · مجاني للاستعمال وإعادة التوزيع دون تعديل، ولا يجوز التعديل أو البيع (راجع `LICENSE`).

Contact · للتواصل: 12manmen112@gmail.com
