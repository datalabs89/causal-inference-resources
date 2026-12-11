# Referensi Kausal Inferensi

Direktori paket, repositori, dan blog untuk tiga metode kuasi-eksperimental yang paling sering dipakai dalam evaluasi dampak: **Difference-in-Differences (DiD)**, **Propensity Score Matching (PSM)**, dan **Synthetic Control Method (SCM)**.

**Buka halaman interaktif:** <https://datalabs89.github.io/causal-inference-resources/> · atau berkas [index.html](index.html) di repo ini (bisa dibuka langsung dari cakram, tanpa server).

## Cara membaca direktori ini

Setiap entri punya bahasa, jumlah bintang GitHub, tanggal commit terakhir, dan perintah pemasangan yang **disalin dari README resmi paketnya**, bukan dikarang. Angka bintang dan tanggal diambil dari GitHub API pada **11 Desember 2026**.

Tiga penanda yang perlu diperhatikan:

| Penanda | Arti |
|---|---|
| **CRAN** | Terpasang lewat `install.packages()` — ada di repositori resmi R |
| **GitHub-only** | Tidak ada di CRAN/PyPI; harus dipasang lewat `devtools::install_github()` atau `pip install git+...` |
| **Mati** | Repo tidak lagi dirawat secara aktif (commit terakhir > 2 tahun) |

Dua jebakan yang sering bikin orang tersandung:

1. **Estimand antar-paket tidak sebanding.** Dua paket yang sama-sama mengklaim "DiD dengan staggered adoption" bisa menargetkan parameter berbeda (ATT agregat vs. level-periode vs. grup-waktu), dan estimator yang sama bisa memberi angka berbeda antar-software. Pilih paket dari **desain dan target parameter**, bukan dari popularitas.
2. **`synthdid`, `augsynth`, dan `sdid` TIDAK ada di CRAN.** Ketiganya sering dikutip seolah paket CRAN, padahal pemasangannya lewat GitHub. Sudah saya verifikasi satu per satu.

---

## 1. Difference-in-Differences

### 1.1 Paket R

| Paket | ★ | Commit terakhir | Pemasangan | Keterangan |
|---|---|---|---|---|
| [bcallaway11/did](https://github.com/bcallaway11/did) | 430 | 2026-10-30 | `install.packages("did")` | Callaway–Sant'Anna (2021). Paket acuan untuk staggered adoption + covariates. **CRAN** |
| [asheshrambachan/HonestDiD](https://github.com/asheshrambachan/HonestDiD) | 262 | 2026-04-12 | `install.packages("HonestDiD")` | Sensitivity analysis Rambachan–Roth untuk pelanggaran parallel trends. **CRAN** |
| [kylebutts/did2s](https://github.com/kylebutts/did2s) | 113 | 2026-09-20 | `install.packages("did2s")` | Two-stage DiD (Gardner 2021), cepat untuk data besar. **CRAN** |
| [pedrohcgs/DRDID](https://github.com/pedrohcgs/DRDID) | 106 | 2026-11-07 | `remotes::install_github("pedrohcgs/DRDID")` | DiD 2×2 dengan conditional parallel trends, doubly robust. **GitHub-only** |
| [xuyiqing/fect](https://github.com/xuyiqing/fect) | 87 | 2026-12-07 | `install.packages("fect")` | Interactive fixed effects / counterfactual estimation. **CRAN** |
| [setzler/DiDforBigData](https://github.com/setzler/DiDforBigData) | 8 | 2024-06-16 | GitHub | Hemat memori untuk panel besar |
| [gregorsteiner/StaggeredSynthDiD](https://github.com/gregorsteiner/StaggeredSynthDiD) | 5 | 2025-06-11 | GitHub | Synthetic DiD pada staggered adoption |
| [pedrohcgs/contdid](https://github.com/pedrohcgs/contdid) | 4 | 2025-05-29 | GitHub | DiD dengan treatment kontinu (Callaway–Goodman-Bacon–Sant'Anna) |
| [JoshuaAmmons/didgpu](https://github.com/JoshuaAmmons/didgpu) | 3 | 2026-10-30 | GitHub | GPU-accelerated: CS, did_multiplegt_dyn, fect, HonestDiD |

Paket R pendukung yang hampir selalu dipakai bersama: [`fixest`](https://cran.r-project.org/web/packages/fixest/index.html) (event study), [`bacondecomp`](https://cran.r-project.org/web/packages/bacondecomp/index.html) (dekomposisi Goodman-Bacon), [`didimputation`](https://cran.r-project.org/web/packages/didimputation/index.html), [`panelView`](https://github.com/xuyiqing/panelView) (53★, visualisasi struktur panel — sangat membantu sebelum estimasi).

### 1.2 Paket Python

| Paket | ★ | Commit terakhir | Pemasangan | Keterangan |
|---|---|---|---|---|
| [igerber/diff-diff](https://github.com/igerber/diff-diff) | 418 | 2026-12-07 | `pip install diff-diff` | Callaway–Sant'Anna, Synthetic DiD, Honest DiD, event study. API ala sklearn, divalidasi terhadap R |
| [brycewang-stanford/StatsPAI](https://github.com/brycewang-stanford/StatsPAI) | 398 | 2026-12-10 | — | Ekonometri kausal "agent-native": API terpadu, schema machine-readable, MCP server, paritas R/Stata |
| [py-econometrics/pyfixest](https://github.com/py-econometrics/pyfixest) | 373 | 2026-12-08 | `pip install pyfixest` | Fixest-syntax di Python. Jembatan utama untuk event study di Python |
| [bernardodionisi/differences](https://github.com/bernardodionisi/differences) | 117 | 2026-04-12 | — | DiD murni Python, dependensi minimal |
| [szfzainab/causal-inference-toolkit](https://github.com/szfzainab/causal-inference-toolkit) | 0 | 2026-11-29 | — | DiD, event study, IV, RD, SCM dari nol; divalidasi lewat simulasi terhadap efek sebenarnya |

### 1.3 Paket Stata (`ssc install`)

Semua di bawah ini terpasang lewat SSC. Saya tidak mencantumkan tautan unduhan langsung karena arsip Boston College tidak bisa saya verifikasi dari sini — nama paket sudah cukup, `ssc install` akan menemukannya.

| Paket | Untuk apa |
|---|---|
| `csdid`, `csdid2` | Callaway–Sant'Anna di Stata |
| `did_imputation` | Borusyak–Jaravel–Spiess (kode di [borusyak/did_imputation](https://github.com/borusyak/did_imputation), 205★) |
| `did_multiplegt_dyn` | de Chaisemartin–D'Haultfœuille, mendukung treatment on/off |
| `did2s` | Two-stage DiD (versi Stata dari paket Kyle Butts) |
| `eventstudyinteract` | Sun–Abraham (2021) interaction-weighted |
| `xtevent` | Event study untuk panel dengan banyak periode |
| `sdid`, `hdidregress` | Synthetic DiD, Honest DiD |
| `staggered` | Roth–Sant'Anna (2023), treatment timing acak |
| `stackedev` | Stacked event study |
| `jwdid`, `wooldid`, `lpdid` | Estimator heterogeneity-robust alternatif |
| `bacondecomp` | Dekomposisi Goodman-Bacon — diagnostik wajib sebelum percaya TWFE |
| `drdid` | Versi Stata DRDID |
| `fect` | Interactive fixed effects |
| `psmatch2` | PSM klasik (juga dipakai di konteks DiD) |

### 1.4 Kode dan replikasi

| Repo | ★ | Isi |
|---|---|---|
| [andrewchbaker/DiD_Codes](https://github.com/andrewchbaker/DiD_Codes) | 51 | Kode untuk Baker, Larcker, Wang — "How Much Should We Trust Staggered DiD Estimates?" |
| [MemeMedianMode/Staggered-Difference-in-Differences-Example](https://github.com/MemeMedianMode/Staggered-Difference-in-Differences-Example) | 19 | Data + kode contoh estimator heterogeneity-robust |
| [thegland/wooldid](https://github.com/thegland/wooldid) | 22 | `wooldid` — masih aktif dirawat (commit Des 2026) |
| [pwya/staggered-did](https://github.com/pwya/staggered-did) | 17 | 8 estimator + diagnostik lewat satu perintah |
| [raos-projects/causal-inference-workshop-2024](https://github.com/raos-projects/causal-inference-workshop-2024) | 11 | Slide, rekaman video, latihan lokakarya Northwestern 2024 |
| [ccfang2/fdid](https://github.com/ccfang2/fdid) | 6 | "Making Event Study Plots Honest" — pendekatan functional data |

---

## 2. Propensity Score Matching

### 2.1 Paket R

| Paket | ★ | Commit terakhir | Pemasangan | Keterangan |
|---|---|---|---|---|
| [kosukeimai/MatchIt](https://github.com/kosukeimai/MatchIt) | 241 | 2026-10-31 | `install.packages("MatchIt")` | Standar emas PSM di R: nearest-neighbor, optimal, full, CEM, subclassification. **CRAN** |
| [ngreifer/WeightIt](https://github.com/ngreifer/WeightIt) | 136 | 2026-12-08 | `install.packages("WeightIt")` | Weighting: IPTW, overlap weights, entropy balancing. Pelengkap MatchIt. **CRAN** |
| [ngreifer/cobalt](https://github.com/ngreifer/cobalt) | 86 | 2026-11-24 | `install.packages("cobalt")` | Diagnostik keseimbangan (love plot, SMD) untuk MatchIt/WeightIt. **CRAN** |
| [wxwx1993/GPSmatching](https://github.com/wxwx1993/GPSmatching) | 34 | 2025-02-21 | GitHub | Generalized propensity score untuk exposure kontinu |
| [shuyang-stat/multilevelMatching](https://github.com/shuyang-stat/multilevelMatching) | 22 | 2019-12-01 | GitHub | Matching + subclassification, 3+ grup treatment. **Mati** |
| [jbryer/TriMatch](https://github.com/jbryer/TriMatch) | 12 | 2026-04-28 | GitHub | PSM untuk treatment non-biner |
| [gpapadog/DAPSm](https://github.com/gpapadog/DAPSm) | 9 | 2019-05-16 | GitHub | Distance-adjusted PSM. **Mati** |
| [cran/PSweight](https://github.com/cran/PSweight) | 1 | 2025-07-22 | `install.packages("PSweight")` | Propensity score weighting, termasuk overlap weights. **CRAN** |

Trio **MatchIt + WeightIt + cobalt** menutup hampir semua kebutuhan PSM di R — semuanya CRAN, semuanya aktif, dan ketiganya dirancang untuk dipakai bersama.

### 2.2 Paket Python

Pilihan Python untuk matching jauh lebih lemah daripada R. Tidak ada padanan MatchIt.

| Paket | ★ | Commit terakhir | Pemasangan | Keterangan |
|---|---|---|---|---|
| [miaohancheng/pysmatch](https://github.com/miaohancheng/pysmatch) | 120 | 2026-11-12 | `pip install pysmatch` | PSM paling lengkap di Python: tuning Optuna, CatBoost, visualisasi keseimbangan |
| [adriennekline/psmpy](https://github.com/adriennekline/psmpy) | 62 | 2025-11-12 | `pip install psmpy` | API ala sklearn, ringkas |
| [kellieotto/pscore_match](https://github.com/kellieotto/pscore_match) | 56 | 2021-09-20 | **GitHub-only** | Fungsional tapi tidak dirawat sejak 2021. **Tidak ada di PyPI** — jangan `pip install pscore-match`, akan gagal |
| [py-econometrics/fastmatch](https://github.com/py-econometrics/fastmatch) | 8 | 2025-11-07 | `pip install git+https://github.com/py-econometrics/fastmatch.git` | Matching estimator cepat (NN, Mahalanobis), ada dukungan GPU. **GitHub-only** |

[thomasgstewart/propensity-score-matching-in-stata](https://github.com/thomasgstewart/propensity-score-matching-in-stata) (10★) berisi notebook contoh PSM di Stata, tapi terakhir disentuh 2016.

---

## 3. Synthetic Control Method

### 3.1 Paket R

| Paket | ★ | Commit terakhir | Pemasangan | Keterangan |
|---|---|---|---|---|
| [synth-inference/synthdid](https://github.com/synth-inference/synthdid) | 319 | 2024-01-15 | `devtools::install_github("synth-inference/synthdid")` | Synthetic DiD (Arkhangelsky dkk. 2021). **GitHub-only — tidak di CRAN** |
| [facebookincubator/GeoLift-Legacy](https://github.com/facebookincubator/GeoLift-Legacy) | 272 | 2026-12-02 | GitHub | SCM untuk geo-lift eksperimen iklan (Meta) |
| [ebenmichael/augsynth](https://github.com/ebenmichael/augsynth) | 182 | 2026-09-04 | `devtools::install_github("ebenmichael/augsynth")` | Augmented SCM (Ben-Michael dkk.), termasuk staggered. **GitHub-only — tidak di CRAN** |
| [xuyiqing/gsynth](https://github.com/xuyiqing/gsynth) | 156 | 2026-10-26 | `install.packages("gsynth")` | Generalized SCM (Xu 2017), banyak unit terawasi. **CRAN** |
| [edunford/tidysynth](https://github.com/edunford/tidysynth) | 122 | 2023-05-20 | `install.packages("tidysynth")` | SCM bergaya tidyverse. **CRAN** |
| [nppackages/scpi](https://github.com/nppackages/scpi) | 45 | 2026-10-30 | `install.packages("scpi")` | SCM + inference (Cattaneo dkk.), interval prediksi. **CRAN**, juga ada versi Python & Stata |
| [google/CausalImpact](https://github.com/google/CausalImpact) | 1869 | 2026-03-31 | `install.packages("CausalImpact")` | Nenek moyang SCM terapan di industri (BSTS). **CRAN** |
| [cran/Synth](https://github.com/cran/Synth) | 12 | 2026-04-29 | `install.packages("Synth")` | Paket asli Abadie–Diamond–Hainmueller. **CRAN** |
| [yo5uke/coresynth](https://github.com/yo5uke/coresynth) | 4 | 2026-11-23 | GitHub | Satu formula interface untuk SCM, SDID, GSC, MC, TASC, SI |

### 3.2 Paket Python

| Paket | ★ | Commit terakhir | Pemasangan | Keterangan |
|---|---|---|---|---|
| [pymc-labs/CausalPy](https://github.com/pymc-labs/CausalPy) | 1222 | 2026-12-07 | `pip install CausalPy` | Bayesian quasi-experiment: SCM + DiD + Interrupted Time Series. Paling aktif dirawat |
| [OscarEngelbrektson/SyntheticControlMethods](https://github.com/OscarEngelbrektson/SyntheticControlMethods) | 197 | 2024-01-25 | `pip install SyntheticControlMethods` | SCM dengan inference (placebo test, ratio test) |
| [sdfordham/pysyncon](https://github.com/sdfordham/pysyncon) | 85 | 2026-12-06 | `python -m pip install pysyncon` | Abadie + augmented + diagonal SCM |
| [d2cml-ai/synthdid.py](https://github.com/d2cml-ai/synthdid.py) | 26 | 2026-03-25 | `pip install synthdid` | Port synthdid ke Python, block & staggered, visualisasi bobot |
| [py-econometrics/synthlearners](https://github.com/py-econometrics/synthlearners) | 24 | 2026-03-22 | `uv add synthlearners` | Estimator SCM cepat untuk panel |
| [JBris/synthetic-control-pymc](https://github.com/JBris/synthetic-control-pymc) | 6 | 2024-02-03 | — | Notebook tutorial SCM dengan PyMC |

### 3.3 Julia

[nilshg/SynthControl.jl](https://github.com/nilshg/SynthControl.jl) (39★, commit Okt 2025) — SCM di Julia.

---

## 4. Blog dan sumber belajar

### 4.1 Titik masuk terbaik (kalau hanya boleh buka satu)

| Sumber | Isi | Kenapa penting |
|---|---|---|
| **[Asjad Naqvi — The DiD Repository](https://asjadnaqvi.github.io/DiD/)** | Hub software DiD: halaman terpisah untuk paket Stata, R, Python, Julia, plus halaman kode dengan contoh. Ada esai "The DiD renaissance" dan panduan memilih estimator | Terlengkap yang ada. Metadata paket ditinjau setiap kali registry berubah; terakhir dicek 6 Des 2026 |
| **[Pedro Sant'Anna — DiD Resources](https://psantanna.com/did-resources/)** | Kursus 14 kuliah lengkap + *JEL Practitioner's Guide* "Difference-in-Differences Designs" dengan workflow R dan Stata serta code appendix | Satu-satunya materi yang menutup DiD modern dari 2×2 sampai treatment on/off secara sistematis |
| **[Scott Cunningham — Causal Inference: The Mixtape (edisi 2)](https://mixtape.scunning.com/)** | Bab 9 DiD fundamentals, Bab 10 complex DiD designs, Bab 11 synthetic control. Kode R **dan** Stata | Rujukan standar; edisi 2 masih dalam perbaikan, edisi 1 ada di situs terpisah |
| **[Matheus Facure — Causal Inference for the Brave and True](https://matheusfacure.github.io/python-causality-handbook/landing-page.html)** | Bab 10 matching, 11 propensity score, 13 DiD, 15 synthetic control, 24 "The DiD Saga", 25 synthetic DiD. Semua Python | Satu-satunya buku yang menutup ketiga metode dengan rapi dalam Python |
| **[Nick Huntington-Klein — The Effect](https://theeffectbook.net/)** | Bab 14 matching, Bab 18 difference-in-differences | Fokus desain riset dan DAG, bukan software |

Rincian kursus 14 kuliah Sant'Anna, kalau perlu memilih bagian tertentu: (1) pengantar, (2) setup 2×2 klasik, (3) isu clustering, (4) parallel trends dan bentuk fungsional, (5) covariates dan conditional parallel trends, (6) machine learning / post-LASSO, (7) repeated cross-section, (8) event study dan treatment dynamics, (9) TWFE multi-periode, (10) pre-tests, (11) masalah TWFE pada staggered adoption, (12) estimator yang reliable, (13) treatment yang menyala-mati, (14) random treatment timing.

### 4.2 Blog yang lebih spesifik

| Blog | Yang relevan di sana |
|---|---|
| [Kyle Butts](https://kylebutts.com/blog/) | "Placebo treatment distributions in DiD and synthetic control" (Nov 2026), "Factor Models and Synthetic Control" (Jul 2023), "DiD: Unit vs Group FEs", "Non-traditional Diff-in-Diff", "A note on did2s syntax" |
| [Brantly Callaway](https://bcallaway11.github.io/) | Slide mini-course "DiD with a Continuous Treatment", kode, paper soal bad controls dan parallel trends |
| [Andrew Heiss](https://www.andrewheiss.com/blog/) | Tutorial Bayesian propensity score dan IPW (Des 2021), IPW untuk treatment kontinu, marginal structural models, diagnostik TWFE ala Pamela Jakiela |
| [Jonathan Roth](https://www.jonathandroth.com/) | Makalah dan kode soal pre-trends, HonestDiD, random treatment timing |
| [Fernando Rios-Avila — Playing with Stata](https://friosavila.github.io/playingwithstata/) | Stata: trik implementasi DiD dan panel |
| [World Bank DIME Wiki](https://dimewiki.worldbank.org/Difference-in-Differences) | Halaman bergaya checklist operasional untuk [DiD](https://dimewiki.worldbank.org/Difference-in-Differences), [PSM](https://dimewiki.worldbank.org/Propensity_Score_Matching), [SCM](https://dimewiki.worldbank.org/Synthetic_Control) |
| [World Bank Development Impact](https://blogs.worldbank.org/impactevaluations) | Diskusi terapan evaluasi dampak |
| [Scott Cunningham — newsletter](https://causalinf.substack.com/) | Ekonometri kausal + alur kerja AI untuk riset (~29k pelanggan) |
| [R-bloggers](https://www.r-bloggers.com/) | Agregator; cari "difference-in-differences", "MatchIt", "synthdid" untuk tutorial komunitas |

### 4.3 Daftar paket resmi

| Sumber | Isi |
|---|---|
| [CRAN Task View: Causal Inference](https://cran.r-project.org/web/views/CausalInference.html) | Daftar paket R kausal inferensi yang dikurasi CRAN, diperbarui berkala |
| [CRAN Task View: Econometrics](https://cran.r-project.org/web/views/Econometrics.html) | Paket ekonometri R secara umum |
| [Mastering Metrics](https://jrnold.github.io/masteringmetrics/) | Kode R untuk Angrist & Pischke |

---

## 5. Repositori payung dan bahan ajar

| Repo | ★ | Bahasa | Isi |
|---|---|---|---|
| [py-why/dowhy](https://github.com/py-why/dowhy) | 8435 | Python | Grafik kausal + estimasi efek, bahasa terpadu untuk asumsi kausal |
| [py-why/EconML](https://github.com/py-why/EconML) | 4871 | Python | Microsoft Research: double machine learning dan estimasi efek heterogen |
| [rguo12/awesome-causality-algorithms](https://github.com/rguo12/awesome-causality-algorithms) | 3310 | — | Indeks algoritma pembelajaran kausalitas dari data |
| [paulgp/applied-methods-phd](https://github.com/paulgp/applied-methods-phd) | 2277 | TeX | Kursus Yale Applied Empirical Methods |
| [hanlulong/awesome-ai-for-economists](https://github.com/hanlulong/awesome-ai-for-economists) | 744 | — | Tools dan skill AI untuk riset ekonomi |
| [scunning1975/mixtape](https://github.com/scunning1975/mixtape) | 486 | TeX | Data dan program untuk *Causal Inference: The Mixtape* |
| [Mixtape-Sessions/Causal-Inference-1](https://github.com/Mixtape-Sessions/Causal-Inference-1) | 348 | TeX | Sesi Mixtape Causal Inference 1 |
| [Mixtape-Sessions/Advanced-DID](https://github.com/Mixtape-Sessions/Advanced-DID) | 199 | HTML | Sesi Mixtape Advanced DiD |
| [jrnold/masteringmetrics](https://github.com/jrnold/masteringmetrics) | 80 | R | Kode R Mastering Metrics |
| [Jill0099/causal-inference-mixtape](https://github.com/Jill0099/causal-inference-mixtape) | 18 | Python | Skill Claude Code untuk DiD/RDD/IV/SCM/matching, template Python+R+Stata |

---

## Catatan

- **Angka bintang dan tanggal commit** diambil 11 Desember 2026 dan tidak diperbarui otomatis. Kalau repo sudah lama tidak disentuh, cek tanggalnya sebelum dipakai untuk pekerjaan produksi.
- **Empat repo yang saya tandai "Mati"** (`multilevelMatching`, `DAPSm`, `pscore_match`, `thomasgstewart/propensity-score-matching-in-stata`) masih berfungsi, tapi jangan berharap perbaikan bug. Untuk `pscore_match` khususnya, tidak ada rilis di PyPI sama sekali.
- **Situs DIME Wiki memblokir akses otomatis** (HTTP 403 ke `curl` dan alat pengambil halaman). Normal di peramban, tapi jangan jadikan target scraping.
- **Arsip SSC Boston College tidak bisa diverifikasi** dari lingkungan tempat daftar ini disusun, jadi paket Stata dicantumkan berdasarkan nama. Semuanya terpasang normal lewat `ssc install <nama>`.
- **Estimand tidak sebanding antar-paket.** Ini poin yang paling sering diabaikan. Sebelum membandingkan hasil dua paket, pastikan keduanya menargetkan parameter yang sama.

## Lisensi

Bebas dipakai dan diubah untuk keperluan belajar dan riset.
