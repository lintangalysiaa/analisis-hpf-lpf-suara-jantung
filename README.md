# Analisis Perbandingan Kinerja Digital High Pass Filter dan Low Pass Filter terhadap Kualitas Sinyal Suara Jantung

Proyek akhir (UAS) mata kuliah **Pengolahan Sinyal Digital**, Program Studi S1 Sains Data, Universitas Negeri Surabaya.

| | |
|---|---|
| **Kelompok** | 6 (Kelas 2025G) |
| **Anggota** | Nadhila Alya Azzahra (25031554051), Lintang Alysia Gantari (25031554097) |
| **Dosen pengampu** | Dr. Atik Wintarti, M.Kom. |

## Deskripsi

Rekaman suara jantung (fonokardiogram) mudah terganggu noise, misalnya *baseline wander* (frekuensi sangat rendah) dan *white noise* (tersebar di banyak frekuensi). Proyek ini membandingkan kinerja **High Pass Filter (HPF)** dan **Low Pass Filter (LPF)** digital bertipe FIR pada rekaman suara jantung yang diberi noise buatan, dengan mengacu pada artikel Rohman dkk. (2022).

Yang dikerjakan:

- Merancang HPF (20 Hz) dan LPF (95 Hz) FIR *window* Hamming orde 400 dengan `scipy.signal.firwin`, lalu menerapkannya dengan konvolusi (`mode='same'`).
- Menguji tiga skenario noise pada 10 rekaman (5 normal dan 5 abnormal): *baseline wander*, *white noise*, dan campuran.
- Mengukur kualitas sinyal dengan SNR, NMSE, dan koefisien korelasi terhadap rekaman asli.
- Membandingkan rekaman normal dan abnormal, menganalisis pengaruh frekuensi *cutoff* dan orde, serta membandingkan FIR dengan Butterworth (IIR).

## Struktur Repositori

Susunan yang disarankan (sesuaikan dengan isi repositori kalian):

```
.
├── README.md
├── PROJEK_AKHIR_UAS_PSD.ipynb        # notebook utama (kode dan output)
├── Laporan_Akhir_Projek_PSD.docx     # laporan akhir
├── hasil/
│   ├── hasil_lengkap_per_rekaman.csv
│   ├── hasil_ringkas_mean_std.csv
│   └── hasil_asli_vs_filter_10_rekaman.csv
└── requirements.txt
```

## Dataset

Data yang dipakai adalah *validation set* **PhysioNet/Computing in Cardiology Challenge 2016**: 301 rekaman suara jantung berformat WAV dengan frekuensi sampling 2000 Hz, beserta `REFERENCE.csv` (kode `-1` = normal, selain itu abnormal).

- Unduh dari: https://physionet.org/content/challenge-2016/1.0.0/ (berkas `validation.zip`)
- Dataset tidak disertakan di repositori ini. Dari 301 rekaman dipilih 10 rekaman secara acak (*seed* 42).

## Cara Menjalankan

**Di Google Colab (disarankan, sesuai notebook)**

1. Buka `PROJEK_AKHIR_UAS_PSD.ipynb` di Colab: [https://colab.research.google.com/drive/18hZvb7ySGICWaajr9WCKqTqdlVkVXA4w?usp=sharing]
2. Jalankan sel dari atas ke bawah.
3. Saat diminta, unggah `validation.zip`. Notebook mengekstraknya ke folder `dataset/validation/`.

**Di komputer sendiri**

```bash
git clone [https://colab.research.google.com/drive/18hZvb7ySGICWaajr9WCKqTqdlVkVXA4w?usp=sharing]
cd [analisis-hpf-lpf-suara-jantung]
pip install -r requirements.txt
jupyter notebook PROJEK_AKHIR_UAS_PSD.ipynb
```

Letakkan rekaman WAV dan `REFERENCE.csv` di `dataset/validation/`. Bagian unggah berkas yang memakai `google.colab` perlu dilewati atau disesuaikan.

`requirements.txt` yang diperlukan:

```
numpy
scipy
pandas
matplotlib
soundfile
ipython
```

## Parameter Filter

| Parameter | HPF | LPF |
|---|---|---|
| Jenis | FIR, *window* Hamming | FIR, *window* Hamming |
| Frekuensi sampling | 2000 Hz | 2000 Hz |
| Orde / panjang h[n] | 400 / 401 | 400 / 401 |
| Frekuensi *cutoff* | 20 Hz | 95 Hz |

Filter pembanding: Butterworth orde 4 (`sosfiltfilt`, dua arah) dengan *cutoff* yang sama.

## Hasil Utama

Perbaikan SNR rata-rata pada 10 rekaman (SNR keluaran dikurangi SNR sebelum filter):

| Skenario noise | HPF (dB) | LPF (dB) |
|---|---|---|
| *Baseline wander* | **+6,58** | −0,10 |
| *White noise* | −2,65 | **+8,21** |
| Campuran | **+2,07** | +0,88 |

Temuan lain:

- HPF efektif untuk *baseline wander*, LPF efektif untuk *white noise*. Pada skenario campuran hasilnya bergantung pada proporsi noise.
- Kinerja HPF sangat bervariasi antar rekaman. Pada b0035, b0034, dan b0197 HPF hanya menyisakan 9,5% sampai 23,9% energi sinyal, sedangkan LPF mempertahankan sekitar 97% energi.
- Selisih kinerja antara rekaman normal dan abnormal kecil (paling besar 0,64 dB pada HPF) dan belum cukup untuk disimpulkan karena tiap kelompok hanya 5 rekaman.
- HPF dengan *cutoff* 10 Hz dan orde minimal 400 memberi perbaikan sekitar 15,5 dB pada *baseline wander*, lebih baik daripada *cutoff* 20 Hz.
- Butterworth orde 4 memberi kinerja yang mirip dengan FIR orde 400 (HPF 6,55 vs 6,58 dB; LPF 8,64 vs 8,17 dB).

Penjelasan lengkap ada di laporan akhir.

## Keterbatasan

- Sinyal acuan adalah rekaman asli yang sudah mengandung sedikit noise, sehingga metrik mengukur kemiripan dengan rekaman asli.
- Noise dibuat buatan (sinus sederhana dan Gaussian).
- Hanya 10 dari 301 rekaman yang dievaluasi, dengan satu *seed* noise.
- Penelitian tidak mencakup klasifikasi normal/abnormal.

## Referensi

- Rohman, A. F., Mak'ruf, M. R., Triwiyanto, T., Lamidi, L., & Huynh, P.-H. (2022). Analysis of the effectiveness of using digital filters in electronic stethoscopes. *Journal of Electronics, Electromedical Engineering, and Medical Informatics, 4*(4). https://doi.org/10.35882/jeeemi.v4i4.256
- Liu, C., Springer, D., Li, Q., Moody, B., Juan, R. A., Chorro, F. J., … Clifford, G. D. (2016). An open access database for the evaluation of heart sound algorithms. *Physiological Measurement, 37*(12), 2181–2213. https://doi.org/10.1088/0967-3334/37/12/2181
- Virtanen, P., dkk. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods, 17*(3), 261–272. https://doi.org/10.1038/s41592-019-0686-2