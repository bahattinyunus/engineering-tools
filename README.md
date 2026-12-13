# 🛠️ Engineering Tools (Mühendislik Araçları ve Standartları)

![Engineering Tools Banner](assets/banner.jpg)

![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)
![Python: 3.9+](https://img.shields.io/badge/Python-3.9%2B-blue.svg)
![Tests: 40 Passed](https://img.shields.io/badge/Tests-40%20Passed-brightgreen.svg)
![Maintained: Yes](https://img.shields.io/badge/Maintained-Yes-green.svg)
![Contributions: Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen.svg)
![Dependencies: None](https://img.shields.io/badge/Dependencies-Standard%20Library%20Only-orange.svg)
![Platform: Windows%20%7C%20Linux%20%7C%20macOS](https://img.shields.io/badge/Platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey.svg)

Bu depo; yazılım mimarisi, mekatronik, endüstriyel robotik, yapı statiği, ileri termodinamik, kimyasal prosesler, aerodinamik, akustik-titreşim, mühendislik ekonomisi, yalın altı sigma kalitesi ve yenilenebilir enerji disiplinlerinde kullanılan temel algoritmalar, matematiksel denklemler ve endüstri standartlarının kapsamlı bir referans kütüphanesi; **20 adet interaktif CLI aracı** ve **1 adet sıfır bağımlılıklı yerel Web Dashboard'dan oluşan** profesyonel mühendislik platformudur.

Çok disiplinli projeler yürüten mühendisler, araştırmacılar, teknik liderler ve akademisyenler için herhangi bir harici kütüphane kurulumu gerektirmeyen (Zero-Dependency), taşınabilir ve saf Python standart kütüphanesine dayalı bir hesaplama motorudur.

---

## 📌 İçindekiler
1. [Sistem Mimarisi ve Çok Disiplinli Tasarım](#-sistem-mimarisi-ve-çok-disiplinli-tasarım)
2. [Hızlı Başlangıç ve Komut Satırı Arayüzü](#-hızlı-başlangıç-ve-komut-satırı-arayüzü)
3. [Görsel Mühendislik Modelleri ve Teknik İncelemeler](#-görsel-mühendislik-modelleri-ve-teknik-incelemeler)
    - [1. Çok Disiplinli Sistem Mimarisi](#1-çok-disiplinli-sistem-mimarisi)
    - [2. Aerodinamik Kanat Profili ve Kuvvet Vektörleri](#2-aerodinamik-kanat-profili-ve-kuvvet-vektörleri)
    - [3. Robotik Kol İleri/Ters Kinematiği ve Çalışma Uzayı](#3-robotik-kol-ileriters-kinematiği-ve-çalışma-uzayı)
    - [4. Yapı Statiği: Euler-Bernoulli Kiriş Eğilme ve Sehimi](#4-yapı-statiği-euler-bernoulli-kiriş-eğilme-ve-sehimi)
    - [5. Termodinamik Çevrimler ve PV/TS Diyagramı](#5-termodinamik-çevrimler-ve-pvts-diyagramı)
4. [Mühendislik Alıntıları ve Derinlemesine Analizler](#-mühendislik-alıntıları-ve-derinlemesine-analizler)
5. [Mühendislik Branşları ve 21 İnteraktif Araç Kataloğu](#-mühendislik-branşları-ve-21-i̇nteraktif-araç-kataloğu)
6. [Sıfır Bağımlılıklı Yerel Web Dashboard](#-sıfır-bağımlılıklı-yerel-web-dashboard-zero-dependency-web-gui)
7. [Otomatik Test Paketi (40/40 Passed & CI/CD)](#-otomatik-test-paketi-4040-passed--cicd)
8. [Proje Klasör Hiyerarşisi](#-proje-klasör-hiyerarşisi)
9. [Kurulum ve Çalıştırma Rehberi](#-kurulum-ve-çalıştırma-rehberi)
10. [Katkıda Bulunma İlkeleri (Contributing)](#-katkıda-bulunma-i̇lkeleri)
11. [Resmi Standartlar ve Akademik Kaynakça](#-resmi-standartlar-ve-akademik-kaynakça)
12. [Lisans](#-lisans)

---

## 🏛️ Sistem Mimarisi ve Çok Disiplinli Tasarım

Modern mühendislik çözümleri izole branşların ötesine geçmiştir; bir robotik manipulasyon sistemi aynı anda kinematik analiz, motor akımı gerilim düşümü (IEC), yapısal mukavemet ve gömülü kontrol algoritmalarını birlikte gerektirir. Deponun tasarım mimarisi üç ana sütun üzerine inşa edilmiştir:

1.  **Standart Kütüphane Bağımsızlığı (Zero External Dependencies):** Dış paket kurulumu (`pip install ...`), versiyon uyuşmazlığı veya sanal ortam yönetimi gerektirmez. Herhangi bir Python 3.9+ ortamında klonlandığı anda tek bir dosya ile çalışmaya hazırdır.
2.  **Modüler & İki Yönlü Arayüz:** Tüm algoritmalar hem bağımsız fonksiyonlar olarak projelere import edilebilir (`from automation_electronics.circuit_design.electrical_calculator import calculate_voltage_drop`) hem de renkli interaktif terminal arayüzünden adım adım kullanılabilir.
3.  **Kesin Analitik Modeller:** Ampirik kabullere dayanmak yerine ICAO, ISO, IEC, Darcy-Haaland, Euler-Bernoulli ve Denavit-Hartenberg matematiksel denklemleriyle hesaplama yapar.

---

## 🚀 Hızlı Başlangıç ve Komut Satırı Arayüzü

Depo kökünde yer alan `run_tools.py`, tüm modülleri yöneten merkezi komut satırı yönlendiricisidir:

```bash
# Sıfır Bağımlılıklı Yerel Web Dashboard'u Başlat (Tarayıcıda Çalıştır)
python run_tools.py --web
# veya doğrudan: python web_dashboard.py -> http://localhost:8080

# İnteraktif Renkli Konsol Menüsünü Başlat
python run_tools.py

# Tüm 21 Mühendislik Modülünü ve Aracını Tablo Halinde Listele
python run_tools.py --list

# 40 Otomatik Birim Testini Çalıştır ve Doğrula
python run_tools.py --test

# Yardım Mesajını Görüntüle
python run_tools.py --help
```

---

## 🖼️ Görsel Mühendislik Modelleri ve Teknik İncelemeler

Aşağıdaki 5 teknik diyagram, projenin temel mühendislik branşlarında gerçekleştirdiği analitik hesaplamaları ve teorik modelleri görselleştirmektedir.

### 1. Çok Disiplinli Sistem Mimarisi
![Sistem Mimarisi](assets/architecture_diagram.png)
> **Şekil 1:** *Merkezi CLI yönlendiricisi ve 9 ana disipline ayrılmış 18 aktif hesaplama aracının entegrasyon şeması. Kod tabanı tamamen saf Python standart kütüphanesiyle çalışmakta ve GitHub Actions CI/CD üzerinde Python 3.9 ile 3.13 arasındaki tüm sürümlerde doğrulanmaktadır.*

---

### 2. Aerodinamik Kanat Profili ve Kuvvet Vektörleri
![Aerodinamik Kanat Profili](assets/aerodynamics_airfoil.png)
> **Şekil 2:** *NACA 2412 profili üzerinde kosinüs aralıklı veter ağı, üst/alt yüzey koordinatları ve ortalama kamburluk çizgisi (Camber Line). Serbest akış hücum açısına ($\alpha$) bağlı olarak Kaldırma Kuvveti ($L$) ve Sürükleme Kuvveti ($D$) vektörlerinin Prandtl Taşıma Çizgisi Teorisi ile modellenmesi.*

---

### 3. Robotik Kol İleri/Ters Kinematiği ve Çalışma Uzayı
![Robotik Kinematik](assets/robotics_kinematics.png)
> **Şekil 3:** *2-Serbestlik Dereceli (2R) manipülatörde aynı hedef uç noktaya ($X_{ee}, Y_{ee}$) ulaşabilen Dirsek Aşağı (Elbow Down) ve Dirsek Yukarı (Elbow Up) konfigürasyonları. Dış çember maksimum erişim sınırını ($R_{max} = L_1 + L_2$), iç çember ise manipülatörün bükülme limitini ($R_{min} = |L_1 - L_2|$) temsil eder.*

---

### 4. Yapı Statiği: Euler-Bernoulli Kiriş Eğilme ve Sehimi
![Yapı Statiği ve Kiriş Mukavemeti](assets/structural_beam_stress.png)
> **Şekil 4:** *Basit mesnetli bir kirişte ortadan tekil yük ($F$) altında oluşan üçgen Eğilme Momenti Diyagramı ($M_{max} = F \cdot L / 4$) ve kiriş boyunca meydana gelen 3. derece elastik sehim eğrisi ($\delta(x)$). İnşaat ve makine standartlarında izin verilen $\delta \le L/300$ rijitlik kriterinin analitik kontrolü.*

---

### 5. Termodinamik Çevrimler ve PV/TS Diyagramı
![Termodinamik Çevrimler](assets/thermodynamic_cycles.png)
> **Şekil 5:** *Sol panelde açık/kapalı çevrim Brayton Gaz Türbini P-v durum diyagramı (izantropik sıkıştırma, sabit basınçta yanma, izantropik türbin genleşmesi, sabit basınçta egzoz). Sağ panelde Carnot ideal tavan verimi, Otto buji motoru ve Brayton gaz türbininin sıkıştırma/basınç oranına bağlı termal verim ($\eta$) karşılaştırması.*

---

## 📜 Mühendislik Alıntıları ve Derinlemesine Analizler

Mühendislik salt matematiksel denklemlerden ibaret olmayıp, insanlığın fizik yasalarıyla girdiği rasyonel bir diyalogdur. Depoda uygulanan algoritmaların felsefi ve kuramsal arka planı:

### 1. Yazılım ve Bilgi Teorisi
> 💬 *"First, solve the problem. Then, write the code."* — **John Johnson**  
> 💬 *"Talk is cheap. Show me the code."* — **Linus Torvalds**  
> 💬 *"Premature optimization is the root of all evil."* — **Donald Knuth**  
> 💬 *"We can only see a short distance ahead, but we can see plenty there that needs to be done."* — **Alan Turing**  
> 💬 *"Simplicity is prerequisite for reliability."* — **Edsger W. Dijkstra**

*   **Mühendislik Analizi:** Johnson ve Dijkstra'nın vurguladığı gibi, kodlama algoritmanın başlangıcı değil, zihinsel olarak çözülmüş bir problemin matematiksel tescilidir. Knuth'un erken optimizasyon uyarısı, projemizin Big-O benchmark analizöründe görüldüğü üzere, öncelikle asimptotik karmaşıklığın ($O(N \log N)$ vs $O(N^2)$) doğru seçilmesi gerektiğine işaret eder.

### 2. Otomasyon, Elektrik ve Mekatronik
> 💬 *"The present is theirs; the future, for which I really worked, is mine."* — **Nikola Tesla**  
> 💬 *"Automation is good, so long as you know exactly where to put the machine."* — **Eliyahu M. Goldratt**  
> 💬 *"Information is the resolution of uncertainty."* — **Claude E. Shannon**  
> 💬 *"We are not the stuff that abides, but patterns that perpetuate themselves."* — **Norbert Wiener (Sibernetiğin Kurucusu)**

*   **Mühendislik Analizi:** Goldratt'ın Kısıtlar Teorisi (TOC), bir üretim hattında darboğaz olmayan istasyonları otomatize etmenin yalnızca stok birikmesine ve israfa yol açacağını hatırlatır. Modbus ve PLC modülümüz, hat hızlarını ve proses sıcaklıklarını PID geri besleme çevrimleriyle dengeleyerek bu kısıtları optimize eder.

### 3. Yapı Mekaniği, Malzeme ve Tasarım
> 💬 *"Scientists study the world as it is; engineers create the world that has never been."* — **Theodore von Kármán**  
> 💬 *"Design is not just what it looks like and feels like. Design is how it works."* — **Steve Jobs**  
> 💬 *"Measure what is measurable, and make measurable what is not so."* — **Galileo Galilei**  
> 💬 *"Strength does not come from physical capacity. It comes from an indomitable will."* — **Stephen Timoshenko (Mukavemet Teorisinin Babası)**

*   **Mühendislik Analizi:** Von Kármán'ın ünlü ayrımı, mühendisi pasif bir doğa gözlemcisinden ziyade yeni fiziksel gerçeklikler inşa eden bir mimar olarak tanımlar. Kiriş gerilme ve atalet momenti hesaplayıcımız, malzemenin akma sınırını ($S_y$) aşmadan en hafif profil geometrisini ($W_x$) bularak bu yaratıcı sentezi uygular.

### 4. Termodinamik ve Isı Transferi
> 💬 *"Thermodynamics is the only physical theory of universal content which I am convinced will never be overthrown."* — **Albert Einstein**  
> 💬 *"The production of motion in steam-engines is always accompanied by a circumstance on which we should fix our attention... the re-establishment of equilibrium in the caloric."* — **Nicolas Léonard Sadi Carnot (1824)**  
> 💬 *"Energy can neither be created nor destroyed; it can only be transformed from one form to another."* — **Rudolf Clausius**

*   **Mühendislik Analizi:** Carnot ve Clausius'un ortaya koyduğu Termodinamiğin 2. Yasası, evrende hiçbir ısı makinesinin $\eta = 1 - T_C/T_H$ verimini aşamayacağını kesinleştirir. Depomuzdaki güç döngüleri hesaplayıcısı, türbin giriş sıcaklığını ($T_3$) artırırken metalurjik sınırlar ve kompresörün geri iş oranını (BWR) gözeterek en yüksek ekserji verimini arar.

### 5. Akışkanlar Dinamiği, Havacılık ve Uzay
> 💬 *"The desire to fly is an idea handed down to us by our ancestors who looked enviously on the birds soaring freely through space..."* — **Wilbur Wright**  
> 💬 *"It is difficult to say what is impossible, for the dream of yesterday is the hope of today and the reality of tomorrow."* — **Robert H. Goddard (Modern Roketçiliğin Babası)**  
> 💬 *"The Earth is the cradle of humanity, but mankind cannot stay in the cradle forever."* — **Konstantin Tsiolkovsky**

*   **Mühendislik Analizi:** Wright Kardeşler ve Goddard'ın vizyonu, Newton yasaları ve Bernoulli prensibinin birleşimidir. Uluslararası Standart Atmosfer (ISA) ve NACA modülümüz, irtifaya bağlı yoğunluk değişimini ($\rho(h)$) ve Reynolds sayısını hesaplayarak aerodinamik sürüklemeyi minimize eden taşıma yüzeyleri boyutlandırır.

### 6. Kalite, Yalın Üretim ve Sürdürülebilirlik
> 💬 *"Without data, you're just another person with an opinion."* — **W. Edwards Deming**  
> 💬 *"Quality is not an act, it is a habit."* — **Aristoteles**  
> 💬 *"Do it right the first time."* — **Philip Crosby**  
> 💬 *"We do not inherit the Earth from our ancestors; we borrow it from our children."* — **Kızılderili Atasözü**  
> 💬 *"The greatest threat to our planet is the belief that someone else will save it."* — **Robert Swan**

*   **Mühendislik Analizi:** Deming'in veri odaklı kalite anlayışı Altı Sigma ve OEE modülümüzün merkezindedir. Süreçlerdeki varyasyon yok edilmeden kalite kontrolün sonradan yapılamayacağı (Crosby'nin Sıfır Hata ilkesi) gerçeği, GHG Kapsam 1-2-3 karbon ayak izi hesaplayıcımız ile birleşerek endüstriyel sürdürülebilirliğe zemin hazırlar.

---

## ⚙️ Mühendislik Branşları ve 21 İnteraktif Araç Kataloğu

Aşağıdaki tabloda projedeki tüm modüller, çalıştırılabilir dosyaları ve işlevsel yetenekleri özetlenmiştir:

| No | Disiplin | Modül / Araç | Dosya Yolu | Temel Matematiksel Formül / Standart |
| :-: | :--- | :--- | :--- | :--- |
| **1** | Yazılım & İstatistik | **Veri Analizi & Regresyon** | `software/python/data_analyzer.py` | $\bar{x}, s^2, \sigma, y = mx+c, y = ax^2+bx+c$ |
| **2** | Yazılım & Veritabanı | **Mühendislik Malzeme DB** | `software/databases/db_manager.py` | SQLite3 CRUD, Ashby Endeksleri ($\sigma_y/\rho, E/\rho$) |
| **3** | Bulut & DevOps | **Bulut TCO & Altyapı Maliyeti** | `software/cloud/cloud_cost_calculator.py` | AWS/Azure/GCP On-Demand vs Rezerv, PUE Karbon Hesabı |
| **4** | Algoritma & Benchmark | **Big-O Karmaşıklık Analizörü** | `software/algorithms/complexity_benchmarker.py` | $\ln T = \beta \ln N + \alpha \implies O(N), O(N\log N), O(N^2)$ |
| **5** | Otomasyon & SCADA | **PLC Modbus & PID Simülatörü** | `automation-electronics/plc-scada/modbus_simulator.py` | IEC 61131-3, Coils, Registers, $u(t)=K_p e + K_i \int e + K_d \dot{e}$ |
| **6** | Elektrik & Tesisat | **Kablo Kesiti & Gerilim Düşümü** | `automation-electronics/circuit-design/electrical_calculator.py` | IEC 60364-5-52, $\Delta U = \frac{\sqrt{3} L I \cos\varphi}{\kappa S}$, RLC Rezonans |
| **7** | Robotik & Mekatronik | **2R Manipülatör Kinematiği** | `automation-electronics/robotics/kinematics_calculator.py` | İleri/Ters Kinematik, Jakobiyen $\det(J) = L_1 L_2 \sin\theta_2$ |
| **8** | CAD / CAM | **CNC G-Kodu Jeneratörü** | `mechanical-civil/cad-cam/gcode_generator.py` | NIST RS274NGC, G21, G90, G01/G02 Dairesel İnterpolasyon |
| **9** | Proje Yönetimi | **Kritik Yol Metodu (CPM & PERT)** | `mechanical-civil/project-management/cpm_calculator.py` | $T_e = \frac{o+4m+p}{6}, \sigma^2 = (\frac{p-o}{6})^2$, İleri/Geri Geçiş Slack |
| **10** | Yapı Mekaniği | **Kiriş Eğilme & Sehim Analizi** | `mechanical-civil/structural-mechanics/beam_stress_calculator.py` | Euler-Bernoulli, $\sigma = \frac{M}{W_x}$, $\delta_{max} = \frac{F L^3}{48 E I}$ |
| **11** | Güç Döngüleri | **Termodinamik Çevrim Verimleri** | `mechanical-civil/thermodynamics/cycle_calculator.py` | $\eta_{carnot}=1-\frac{T_C}{T_H}, \eta_{brayton}=1-\frac{1}{r_p^{(\gamma-1)/\gamma}}$ |
| **12** | Kimya & Proses | **Boru Basınç Kaybı & Reynolds** | `chemical-process/process-engineering/fluid_thermal_calculator.py` | $Re = \frac{\rho v D}{\mu}$, Darcy-Weisbach $\Delta P = f \frac{L}{D} \frac{\rho v^2}{2}$, Haaland |
| **13** | Isı Değiştiriciler | **Eşanjör LMTD & Boyutlandırma** | `chemical-process/process-engineering/fluid_thermal_calculator.py` | $\Delta T_{lm} = \frac{\Delta T_1 - \Delta T_2}{\ln(\Delta T_1 / \Delta T_2)}, A = \frac{Q}{U \Delta T_{lm}}$ |
| **14** | Havacılık & Uzay | **ISA Atmosfer & Mach Modeli** | `aerospace-engineering/aerodynamics/airfoil_analyzer.py` | ICAO Doc 7488, $T(h)=T_0 - Lh, P(h)=P_0(T/T_0)^{g/RL}, M=v/a$ |
| **15** | Aerodinamik | **NACA Kanat Profili & Taşıma** | `aerospace-engineering/aerodynamics/airfoil_analyzer.py` | NACA 4-digit Camber/Thickness, $C_L = 2\pi\alpha, C_{Di} = \frac{C_L^2}{\pi AR e}$ |
| **16** | Yalın & Altı Sigma | **OEE & DPMO Hata Hesaplayıcı** | `industrial-engineering/lean-six-sigma/oee_sigma_calculator.py` | $OEE = A \times P \times Q$, Probit Ters Normal Dağılım $1.5\sigma$ Shift |
| **17** | Kalite & Güvenlik | **ISO 9001/22000/14001 Tetkik** | `quality-standards/iso-standards/audit_checklist.py` | QMS, HACCP Kritik Kontrol Noktaları (KKN), Çevre Boyut Tetkiki |
| **18** | Çevre & Enerji | **Sera Gazı (GHG) & BESS Depolama** | `energy-engineering/storage-grid/bess_storage_calculator.py` | Kapsam 1-2-3 $tCO_2e$, Batarya DoD/Ah Hesabı, LCOS ($/kWh) |
| **19** | Titreşim & Akustik | **SDOF Rezonans & Endüstriyel dB** | `mechanical-civil/acoustics-vibration/vibration_analyzer.py` | $\omega_n=\sqrt{k/m}, \zeta=\frac{c}{C_c}, DMF=\frac{1}{\sqrt{(1-r^2)^2+(2\zeta r)^2}}, L=10\log_{10}\sum 10^{L_i/10}$ |
| **20** | Finans & Fizibilite | **Sermaye Bütçelemesi (NPV & IRR)** | `industrial-engineering/engineering-economics/capital_budgeting.py` | $NPV = \sum \frac{CF_t}{(1+r)^t} - C_0$, Newton-Raphson IRR, İskontolu Payback |
| **21** | Web & Görselleştirme | **Sıfır Bağımlılıklı Web Dashboard** | `web_dashboard.py` | Saf `http.server`, CSS Grid UI, Dinamik SVG Sehim Eğrisi Çizimi, REST API |

---

## 🌐 Sıfır Bağımlılıklı Yerel Web Dashboard (Zero-Dependency Web GUI)

Mühendislik hesaplamalarını görsel ve etkileşimli bir web panelinde çalıştırmak için **hiçbir harici npm paketi, Node.js veya Flask/Django kurmanıza gerek yoktur**. Yalnızca saf Python `http.server` ve modern CSS/SVG motoru kullanılarak inşa edilmiştir:

```bash
python run_tools.py --web
# Veya:
python web_dashboard.py
```

Tarayıcınızda otomatik olarak açılır (`http://localhost:8080`):
*   **Kiriş Eğilme ve Gerilme Analizi:** Kiriş tipi, yük, açıklık ve profil parametrelerini anlık değiştirin; gerilme ve sehim sonuçları ile birlikte **dinamik SVG sehim deformasyon eğrisini** izleyin.
*   **Aerodinamik NACA Kanat Simülatörü:** Hücum açısı ($\alpha$), kanat açıklığı ve hıza göre Taşıma Kuvveti (Lift), Sürükleme (Drag) ve L/D oranını hesaplayın.
*   **Kablo Kesiti ve Gerilim Düşümü (IEC):** Akım, hat mesafesi, cosφ ve iletken kesitine göre yüzdesel gerilim düşümünü ($\% \Delta U$) anında denetleyin.
*   **Boru Akışı ve Basınç Kaybı (Darcy):** Akışkan debisi, boru çapı ve pürüzlülüğe göre Reynolds sayısını ve basınç kaybını ($\Delta P$) hesaplayın.
*   **BESS Batarya Depolama ve LCOS:** Günlük tüketim, otonomi günü ve kimyaya göre batarya kapasitesini ve seviyelendirilmiş depolama maliyetini bulun.
*   **Sermaye Bütçelemesi (NPV & IRR):** Başlangıç yatırımı ve yıllık nakit akışlarına göre Net Bugünkü Değer ve Newton-Raphson ile İç Karlılık Oranını hesaplayın.
*   **Akustik ve Titreşim:** Kütle-yay sönüm sisteminin doğal frekansını ve endüstriyel çoklu gürültü kaynaklarının desibel toplamını bulun.
*   **REST API:** Tüm hesaplama uç noktaları (`/api/beam`, `/api/aero`, `/api/electrical`, `/api/pipe`, `/api/bess`, `/api/economics`, `/api/vibration`) harici otomasyon script'leri tarafından standart JSON formatında sorgulanabilir.

---

## 🧪 Otomatik Test Paketi (40/40 Passed & CI/CD)

Projenin güvenilirliğini garanti altına almak amacıyla **40 adet saf Python birim testi** geliştirilmiştir. Test paketi harici `pytest` gerektirmeksizin `unittest` üzerinden milisaniyeler içinde çalışır:

```bash
python tests/test_engineering_tools.py
```

Test çıktısı:
```text
........................................
----------------------------------------------------------------------
Ran 40 tests in 0.002s

OK
```

GitHub Actions iş akışımız (`.github/workflows/ci.yml`), depoya gönderilen her commit'i **Ubuntu** ve **Windows** üzerinde **Python 3.9, 3.10, 3.11, 3.12 ve 3.13** ortamlarında eşzamanlı olarak denetler.

---

## 📂 Proje Klasör Hiyerarşisi

```text
engineering-tools/
│
├── run_tools.py                            # Merkezi CLI Launcher ve Test Yönlendiricisi
├── web_dashboard.py                        # Sıfır Bağımlılıklı Yerel Web Dashboard & REST API
├── README.md                               # Kapsamlı Proje Dokümantasyonu
├── LICENSE                                 # MIT Lisansı
├── .gitignore                              # Git Harici Tutma Kuralları
│
├── .github/
│   └── workflows/
│       └── ci.yml                          # GitHub Actions CI/CD Çoklu Platform Testleri
│
├── assets/
│   ├── banner.jpg                          # Depo Başlık Banner Görseli
│   ├── architecture_diagram.png            # Sistem Mimarisi Şeması
│   ├── aerodynamics_airfoil.png            # NACA Kanat Profili & Aerodinamik
│   ├── robotics_kinematics.png             # Robotik Kol Çalışma Alanı & Kinematik
│   ├── structural_beam_stress.png          # Kiriş Eğilme Momenti & Sehim Diyagramı
│   └── thermodynamic_cycles.png            # Termodinamik Brayton/Carnot/Otto Diyagramı
│
├── tests/
│   └── test_engineering_tools.py          # Saf Python 39 Otomatik Birim Test Suite'i
│
├── software/
│   ├── python/                             # İstatistik, Regresyon ve Birim Dönüştürücü
│   ├── databases/                          # SQLite Mühendislik Malzeme DB Yöneticisi
│   ├── cloud/                              # Bulut TCO & Kapasite Hesaplayıcı, DevOps Rehberi
│   └── algorithms/                         # Big-O Karmaşıklık & Sıralama Benchmark Analizörü
│
├── automation-electronics/
│   ├── plc-scada/                          # PLC Modbus & PID Regülasyon Simülatörü
│   ├── circuit-design/                     # Kablo Kesiti, Gerilim Düşümü (IEC) & Filtre Analizi
│   └── robotics/                           # 2R Robot Kolu İleri/Ters Kinematik & Jakobiyen
│
├── mechanical-civil/
│   ├── cad-cam/                            # CNC G-Kodu Üreteci (CAD/CAM)
│   ├── project-management/                 # CPM (Kritik Yol) & PERT Proje Planlayıcı
│   ├── structural-mechanics/               # Kiriş Atalet Momenti, Mukavemet & Sehim Analizi
│   ├── thermodynamics/                     # Carnot, Brayton, Otto & Diesel Güç Çevrimleri
│   └── acoustics-vibration/                # SDOF Rezonans, Titreşim & Desibel Zayıflaması
│
├── chemical-process/
│   └── process-engineering/                # Darcy-Weisbach Boru Basınç Kaybı, LMTD Eşanjör, Seyreltme
│
├── aerospace-engineering/
│   └── aerodynamics/                       # Standart Atmosfer (ISA), NACA Kanat Profili & Taşıma
│
├── industrial-engineering/
│   ├── lean-six-sigma/                     # OEE, DPMO & Altı Sigma Hesaplayıcı, Yalın Üretim
│   └── engineering-economics/              # Net Bugünkü Değer (NPV), IRR & Geri Ödeme Analizi
│
├── quality-standards/
│   └── iso-standards/                      # ISO 9001, ISO 22000 (HACCP) & ISO 14001 Denetim Aracı
│
├── environment/
│   └── sustainability-reports/             # Kapsam 1-2-3 Sera Gazı (GHG) Ayak İzi & ESG
│
└── energy-engineering/
    ├── renewables/                         # Güneş PV ve Rüzgar Türbini Güç Hesaplayıcı
    └── storage-grid/                       # BESS Batarya Depolama Boyutlandırma & LCOS Analizi
```

---

## 🛠 Kurulum ve Çalıştırma Rehberi

1. Depoyu klonlayın:
   ```bash
   git clone https://github.com/bahattinyunus/engineering-tools.git
   ```
2. Depo dizinine geçin:
   ```bash
   cd engineering-tools
   ```
3. Merkezi kontrol konsolunu çalıştırın:
   ```bash
   python run_tools.py
   ```

---

## 🤝 Katkıda Bulunma İlkeleri

Depoya yeni mühendislik modülleri ve teorik hesaplayıcılar eklemekten memnuniyet duyarız:

1. Bu depoyu forklayın (`Fork`).
2. Özellik dalınızı oluşturun (`git checkout -b feature/YeniMuhendislikAraci`).
3. Saf Python standart kütüphanesi prensibine bağlı kalarak kodunuzu ve `tests/test_engineering_tools.py` içerisine testlerinizi yazın.
4. Tüm testlerin başarıyla geçtiğini teyit edin (`python run_tools.py --test`).
5. Değişikliklerinizi commit edin ve dalınızı itin (`git push origin feature/YeniMuhendislikAraci`).
6. Kapsamlı bir Çekme İsteği (Pull Request) açın.

---

## 📚 Resmi Standartlar ve Akademik Kaynakça

Projedeki algoritmaların doğrulanmasında aşağıdaki uluslararası standartlar ve akademik kaynaklar esas alınmıştır:

1.  **Havacılık ve Aerodinamik:**
    *   *ICAO Doc 7488/3: Manual of the ICAO Standard Atmosphere (extended to 80 kilometres / 262 500 feet)*, International Civil Aviation Organization.
    *   Abbott, I. H., & Von Doenhoff, A. E. (1959). *Theory of Wing Sections: Including a Summary of Airfoil Data*. Dover Publications.
    *   Anderson, J. D. (2016). *Fundamentals of Aerodynamics* (6th ed.). McGraw-Hill Education.
2.  **Robotik ve Manipülatör Mekaniği:**
    *   Craig, J. J. (2005). *Introduction to Robotics: Mechanics and Control* (3rd ed.). Pearson Prentice Hall.
    *   Denavit, J., & Hartenberg, R. S. (1955). *A kinematic notation for lower-pair mechanisms based on matrices*. ASME Journal of Applied Mechanics, 22, 215-221.
3.  **Mühendislik Termodinamiği:**
    *   Moran, M. J., Shapiro, H. N., Boettner, D. D., & Bailey, M. B. (2018). *Fundamentals of Engineering Thermodynamics*. John Wiley & Sons.
    *   Çengel, Y. A., & Boles, M. A. (2015). *Thermodynamics: An Engineering Approach*. McGraw-Hill Education.
4.  **Elektrik Tesisatı ve Dağıtımı:**
    *   *IEC 60364-5-52: Low-voltage electrical installations - Part 5-52: Selection and erection of electrical equipment - Wiring systems*, International Electrotechnical Commission.
5.  **Akışkanlar Mekaniği ve Boru Hatları:**
    *   Darcy, H. (1857). *Recherches expérimentales relatives au mouvement de l'eau dans les tuyaux*. Mallet-Bachelier, Paris.
    *   Haaland, S. E. (1983). *Simple and Explicit Formulas for the Friction Factor in Turbulent Pipe Flow*. Journal of Fluids Engineering, 105(1): 89-90.
6.  **Mukavemet ve Yapı Mekaniği:**
    *   Timoshenko, S., & Gere, J. M. (1972). *Mechanics of Materials*. Van Nostrand Reinhold Co.
    *   Beer, F. P., Johnston, E. R., DeWolf, J. T., & Mazurek, D. F. (2020). *Mechanics of Materials*. McGraw-Hill.
7.  **Enerji Depolama ve Şebeke Sistemleri:**
    *   IRENA (2020). *Electricity Storage Valuation Framework: Assessing system value and LCOS*. International Renewable Energy Agency, Abu Dhabi.
8.  **Otomasyon ve Endüstriyel İletişim:**
    *   *Modbus Application Protocol Specification V1.1b3*, Modbus Organization.
    *   *IEC 61131-3: Programmable controllers - Part 3: Programming languages*.
9.  **Sayısal Kontrol ve İmalat:**
    *   *NIST RS274NGC Standard (Version 3): The NIST RS274NGC Interpreter*, National Institute of Standards and Technology.
10. **Proje Yönetimi ve Yöneylem:**
    *   Project Management Institute. (2021). *A Guide to the Project Management Body of Knowledge (PMBOK Guide)* (7th ed.).
11. **Toplam Verimli Bakım ve Kalite:**
    *   Nakajima, S. (1988). *Introduction to TPM: Total Productive Maintenance*. Productivity Press.
    *   Deming, W. E. (1986). *Out of the Crisis*. MIT Center for Advanced Educational Services.
    *   Pyzdek, T., & Keller, P. A. (2014). *The Six Sigma Handbook* (4th ed.). McGraw-Hill Education.
12. **Sera Gazı Protokolü ve Sürdürülebilirlik:**
    *   World Resources Institute & World Business Council for Sustainable Development. (2004). *The Greenhouse Gas Protocol: A Corporate Accounting and Reporting Standard*.
13. **Uluslararası Kalite ve Güvenlik Standartları:**
    *   *ISO 9001:2015 - Quality Management Systems - Requirements*.
    *   *ISO 22000:2018 - Food Safety Management Systems - Requirements for any organization in the food chain*.
    *   *ISO 14001:2015 - Environmental Management Systems - Requirements with guidance for use*.
14. **Titreşim ve Akustik:**
    *   Inman, D. J. (2014). *Engineering Vibration* (4th ed.). Pearson.
    *   Beranek, L. L., & Mellow, T. (2012). *Acoustics: Sound Fields and Transducers*. Academic Press.
15. **Mühendislik Ekonomisi ve Yatırım Analizi:**
    *   Blank, L., & Tarquin, A. (2018). *Engineering Economy* (8th ed.). McGraw-Hill Education.
    *   Park, C. S. (2016). *Contemporary Engineering Economics* (6th ed.). Pearson.

---

## 📜 Lisans

Bu proje **[MIT Lisansı](file:///g:/Diğer%20bilgisayarlar/Dizüstü%20Bilgisayarım/github%20repolarım/engineering-tools/LICENSE)** ile lisanslanmıştır. Açık kaynak kodlu olup eğitim, araştırma ve ticari projelerde serbestçe kullanılabilir, değiştirilebilir ve dağıtılabilir.

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">

<h3>🛠️ Engineering Tools (Mühendislik Araçları ve Standartları) — YAZILIM MİMARİSİ</h3>

<p>
  <i>Sağlam, ölçeklenebilir ve geleceğe hazır yazılım mimarisi için geliştirildi.</i>
</p>

<p>
  <a href="https://github.com/ARAT-DYNAMICS">
    <img src="https://img.shields.io/badge/ARAT_DYNAMICS-ENGINEERING-0B1F3A?style=for-the-badge" alt="Arat Dynamics Engineering" />
  </a>
  <a href="https://github.com/bahattinyunus/engineering-tools#readme">
    <img src="https://img.shields.io/badge/PROJECT%20FOCUS-YAZILIM%20M%C4%B0MAR%C4%B0S%C4%B0-C8102E?style=for-the-badge" alt="PROJECT FOCUS: YAZILIM MİMARİSİ" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/OPEN_SOURCE-ARAT_DYNAMICS-1E293B?style=for-the-badge" alt="Open source by Arat Dynamics" />
  </a>
</p>

<p>
  <strong>Building What Comes Next</strong><br/>
  <sub>Tasarım &amp; Mühendislik: <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> &nbsp;·&nbsp; <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a></sub>
</p>

<p>
  <sub><a href="https://github.com/bahattinyunus/engineering-tools#readme">↑ Başa Dön</a></sub>
</p>

</div>
<!-- /ARAT-DYNAMICS-BRAND -->
