# Stegoscan Benchmark and Evaluation Results

## 1. Test Environment & Dataset Configuration

- **Image Dimensions**: 2048 x 2048 pixels (8-bit)
- **Total Images Evaluated**: 30 (6 Clean Covers, 24 Stego Variants)
- **Payload Rates**: 0.00 (clean), 0.10 (10%), 0.25 (25%), 0.50 (50%), 1.00 (100%)
- **Patterns**: Gradient, Checkerboard, Uniform-Sum Noise
- **Formats**: 8-bit Grayscale (1 channel, 4.19 MB) and 8-bit RGB (3 channels, 12.58 MB)
- **Build Configuration**: C++17 Release (`-O3`), OpenMP 4.5, GCC 13.3.0 on Linux x86_64

## 2. Dataset Classification & Accuracy Metrics

| Threshold ($P$) | Total Images | True Positives (TP) | True Negatives (TN) | False Positives (FP) | False Negatives (FN) | Accuracy | False Positive Rate | Precision | Recall |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 0.95 | 30 | 1 | 6 | 0 | 23 | 0.2333 (23.33%) | 0.0000 (0.00%) | 1.0000 (100.0%) | 0.0417 (4.17%) |
| 0.70 | 30 | 3 | 6 | 0 | 21 | 0.3000 (30.00%) | 0.0000 (0.00%) | 1.0000 (100.0%) | 0.1250 (12.50%) |
| 0.50 | 30 | 5 | 6 | 0 | 19 | 0.3667 (36.67%) | 0.0000 (0.00%) | 1.0000 (100.0%) | 0.2083 (20.83%) |

## 3. Parallel Speedup & Execution Time Summary

| Category | Channels | Memory Buffer | Mean Seq Time | Mean Par Time (2T) | Mean Speedup (2T) | Mean Par Time (4T) | Mean Speedup (4T) | Max Speedup |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Grayscale | 1 | 4.19 MB | 0.001525s | 0.001635s | 0.97x | 0.001212s | 1.33x | 2.23x |
| RGB | 3 | 12.58 MB | 0.004150s | 0.002445s | 1.71x | 0.002286s | 2.09x | 3.47x |

## 4. Per-Image Execution Times, Speedup, and Correctness

| Image Path | Type | Pattern | Rate | Seq Time | Par (2T) | Speedup (2T) | Eff (2T) | Par (4T) | Speedup (4T) | Eff (4T) | Bins Identical |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `clean/gradient_gray.png` | Grayscale | gradient | 0.00 | 0.001743s | 0.001778s | 0.98x | 49.0% | 0.001221s | 1.24x | 31.1% | Yes |
| `stego/gradient_gray_lsb_0p1.png` | Grayscale | gradient | 0.10 | 0.002157s | 0.001163s | 1.85x | 92.7% | 0.001522s | 1.26x | 31.4% | Yes |
| `stego/gradient_gray_lsb_0p25.png` | Grayscale | gradient | 0.25 | 0.001301s | 0.001908s | 0.68x | 34.1% | 0.001189s | 1.15x | 28.7% | Yes |
| `stego/gradient_gray_lsb_0p5.png` | Grayscale | gradient | 0.50 | 0.001236s | 0.001541s | 0.80x | 40.1% | 0.000927s | 1.38x | 34.6% | Yes |
| `stego/gradient_gray_lsb_1.png` | Grayscale | gradient | 1.00 | 0.001248s | 0.001558s | 0.80x | 40.1% | 0.001123s | 1.12x | 28.0% | Yes |
| `clean/gradient_rgb.png` | RGB | gradient | 0.00 | 0.005506s | 0.002662s | 2.07x | 103.4% | 0.001616s | 3.47x | 86.9% | Yes |
| `stego/gradient_rgb_lsb_0p1.png` | RGB | gradient | 0.10 | 0.004911s | 0.002458s | 2.00x | 99.9% | 0.001456s | 3.36x | 84.0% | Yes |
| `stego/gradient_rgb_lsb_0p25.png` | RGB | gradient | 0.25 | 0.005519s | 0.002393s | 2.31x | 115.3% | 0.004643s | 0.81x | 20.2% | Yes |
| `stego/gradient_rgb_lsb_0p5.png` | RGB | gradient | 0.50 | 0.004101s | 0.002829s | 1.45x | 72.5% | 0.002420s | 1.98x | 49.5% | Yes |
| `stego/gradient_rgb_lsb_1.png` | RGB | gradient | 1.00 | 0.004473s | 0.002307s | 1.94x | 96.9% | 0.002317s | 1.49x | 37.3% | Yes |
| `clean/checker_gray.png` | Grayscale | checker | 0.00 | 0.001270s | 0.001441s | 0.88x | 44.0% | 0.000925s | 1.38x | 34.4% | Yes |
| `stego/checker_gray_lsb_0p1.png` | Grayscale | checker | 0.10 | 0.001231s | 0.001506s | 0.82x | 40.9% | 0.001172s | 2.23x | 55.8% | Yes |
| `stego/checker_gray_lsb_0p25.png` | Grayscale | checker | 0.25 | 0.002879s | 0.002102s | 1.37x | 68.5% | 0.002159s | 1.33x | 33.1% | Yes |
| `stego/checker_gray_lsb_0p5.png` | Grayscale | checker | 0.50 | 0.002093s | 0.002007s | 1.04x | 52.1% | 0.000890s | 1.41x | 35.3% | Yes |
| `stego/checker_gray_lsb_1.png` | Grayscale | checker | 1.00 | 0.001164s | 0.001513s | 0.77x | 38.5% | 0.001073s | 1.17x | 29.2% | Yes |
| `clean/checker_rgb.png` | RGB | checker | 0.00 | 0.004144s | 0.002355s | 1.76x | 88.0% | 0.001866s | 2.24x | 56.1% | Yes |
| `stego/checker_rgb_lsb_0p1.png` | RGB | checker | 0.10 | 0.003501s | 0.002307s | 1.52x | 75.9% | 0.003940s | 0.98x | 24.5% | Yes |
| `stego/checker_rgb_lsb_0p25.png` | RGB | checker | 0.25 | 0.003690s | 0.002176s | 1.70x | 84.8% | 0.002091s | 1.69x | 42.3% | Yes |
| `stego/checker_rgb_lsb_0p5.png` | RGB | checker | 0.50 | 0.003929s | 0.002689s | 1.46x | 73.0% | 0.003952s | 0.98x | 24.6% | Yes |
| `stego/checker_rgb_lsb_1.png` | RGB | checker | 1.00 | 0.004067s | 0.002361s | 1.72x | 86.1% | 0.001534s | 2.43x | 60.7% | Yes |
| `clean/noise_gray.png` | Grayscale | noise | 0.00 | 0.001258s | 0.001642s | 0.77x | 38.3% | 0.001052s | 1.19x | 29.6% | Yes |
| `stego/noise_gray_lsb_0p1.png` | Grayscale | noise | 0.10 | 0.001290s | 0.000822s | 1.57x | 78.5% | 0.000945s | 1.31x | 32.8% | Yes |
| `stego/noise_gray_lsb_0p25.png` | Grayscale | noise | 0.25 | 0.001518s | 0.001655s | 0.92x | 45.9% | 0.001012s | 1.77x | 44.3% | Yes |
| `stego/noise_gray_lsb_0p5.png` | Grayscale | noise | 0.50 | 0.001170s | 0.001555s | 0.75x | 37.6% | 0.001380s | 0.97x | 24.2% | Yes |
| `stego/noise_gray_lsb_1.png` | Grayscale | noise | 1.00 | 0.001319s | 0.002332s | 0.57x | 28.3% | 0.001584s | 1.11x | 27.8% | Yes |
| `clean/noise_rgb.png` | RGB | noise | 0.00 | 0.003577s | 0.002447s | 1.46x | 73.1% | 0.002359s | 2.20x | 55.0% | Yes |
| `stego/noise_rgb_lsb_0p1.png` | RGB | noise | 0.10 | 0.003382s | 0.002779s | 1.22x | 60.8% | 0.001929s | 1.83x | 45.7% | Yes |
| `stego/noise_rgb_lsb_0p25.png` | RGB | noise | 0.25 | 0.004197s | 0.002238s | 1.88x | 93.8% | 0.001303s | 3.13x | 78.3% | Yes |
| `stego/noise_rgb_lsb_0p5.png` | RGB | noise | 0.50 | 0.003504s | 0.002349s | 1.49x | 74.6% | 0.001357s | 2.50x | 62.4% | Yes |
| `stego/noise_rgb_lsb_1.png` | RGB | noise | 1.00 | 0.003748s | 0.002322s | 1.61x | 80.7% | 0.001513s | 2.32x | 57.9% | Yes |

## 5. Per-Image Detection Results, p-Values, and Classifications

| Image Path | Label | Rate | Channel 0 p-Val | Channel 1 p-Val | Channel 2 p-Val | Status (P=0.95) | Status (P=0.70) | Status (P=0.50) |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| `clean/gradient_gray.png` | clean | 0.00 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_gray_lsb_0p1.png` | stego | 0.10 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_gray_lsb_0p25.png` | stego | 0.25 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_gray_lsb_0p5.png` | stego | 0.50 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_gray_lsb_1.png` | stego | 1.00 | 0.7273 | - | - | NoEvidenceDetected | PotentialLsbEvidence | PotentialLsbEvidence |
| `clean/gradient_rgb.png` | clean | 0.00 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_rgb_lsb_0p1.png` | stego | 0.10 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_rgb_lsb_0p25.png` | stego | 0.25 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_rgb_lsb_0p5.png` | stego | 0.50 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/gradient_rgb_lsb_1.png` | stego | 1.00 | 0.2745 | 0.8416 | 0.8510 | NoEvidenceDetected | PotentialLsbEvidence | PotentialLsbEvidence |
| `clean/checker_gray.png` | clean | 0.00 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_gray_lsb_0p1.png` | stego | 0.10 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_gray_lsb_0p25.png` | stego | 0.25 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_gray_lsb_0p5.png` | stego | 0.50 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_gray_lsb_1.png` | stego | 1.00 | 0.0540 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `clean/checker_rgb.png` | clean | 0.00 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_rgb_lsb_0p1.png` | stego | 0.10 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_rgb_lsb_0p25.png` | stego | 0.25 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_rgb_lsb_0p5.png` | stego | 0.50 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/checker_rgb_lsb_1.png` | stego | 1.00 | 0.3247 | 0.9643 | 0.3805 | PotentialLsbEvidence | PotentialLsbEvidence | PotentialLsbEvidence |
| `clean/noise_gray.png` | clean | 0.00 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_gray_lsb_0p1.png` | stego | 0.10 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_gray_lsb_0p25.png` | stego | 0.25 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_gray_lsb_0p5.png` | stego | 0.50 | 0.0000 | - | - | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_gray_lsb_1.png` | stego | 1.00 | 0.5450 | - | - | NoEvidenceDetected | NoEvidenceDetected | PotentialLsbEvidence |
| `clean/noise_rgb.png` | clean | 0.00 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_rgb_lsb_0p1.png` | stego | 0.10 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_rgb_lsb_0p25.png` | stego | 0.25 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_rgb_lsb_0p5.png` | stego | 0.50 | 0.0000 | 0.0000 | 0.0000 | NoEvidenceDetected | NoEvidenceDetected | NoEvidenceDetected |
| `stego/noise_rgb_lsb_1.png` | stego | 1.00 | 0.6479 | 0.6289 | 0.6941 | NoEvidenceDetected | NoEvidenceDetected | PotentialLsbEvidence |
