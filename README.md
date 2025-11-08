# Time Series Signal Denoising Techniques

This repository contains multiple **time series signal denoising techniques** implemented in Python.  
The notebook is organized to show **signal generation, application of different noise removal filters, visualization, and evaluation**.

---

## 🧰 Implemented Methods

| Method | Description |
|--------|-------------|
| **DC Noise Removal** | Subtracts baseline mean to remove DC offsets. |
| **Savitzky–Golay** | Polynomial smoothing preserving waveform shape. |
| **Wavelet Denoising** | Multi-scale denoising using wavelet decomposition and thresholding. |
| **Rolling Average** | Linear smoothing with moving average window. |
| **KNN Denoising** | Non-linear filter averaging k most similar samples in amplitude space. |

---


## 📏 Evaluation Metrics

The notebook includes **quality evaluation** of filtered signals:

- **RMS Reduction Ratio**: Overall energy reduction (<1 is good)  
- **High-Frequency Power Reduction (dB)**: Power in >50 Hz band; negative values indicate noise reduction  
- **Spectral Flatness**: Measures “noise-likeness” of signal; lower is more structured  
- **Smoothness Ratio**: Mean absolute difference ratio; <1 indicates smoother signal  
- **Autocorr Lag-1**: Measures temporal structure; higher means more coherent signal  

Metrics include **automatic qualitative assessment**: ✅ Good, ⚠️ Moderate, ❌ Poor.

---

## 🧪 Example Usage

```python
# Generate a noisy signal
clean_signal, noisy_signal, fs = generate_noisy_signal_for_knn()

# Apply a filter (e.g., KNN Denoising)
cleaned_signals = knn_filter(noisy_signal, k=5, search_radius=50)

# Visualize before vs after
plot_signal_comparison(noisy_signal, cleaned_signals, 0)

# Evaluate quality
evaluate_denoising_single(noisy_signal[0], cleaned_signals[0], fs, method_name="KNN Filter")
```
---
## 📊 Output Usage

<p align="center">
  <img src="figures/output.png" alt="Output Figure" style="max-width:100%; height:auto;"/>
</p>

---
## 📂 Notebook Structure

The notebook follows the following structure:

1. **Import Library**  
   Import all required Python packages for signal processing, filtering, and plotting.

2. **General Plot**  
   Utility functions for plotting signals before and after filtering.

3. **General Function**  
   Common helper functions, e.g., evaluation metrics and reusable code snippets.

4. **Signal Generation**  
   Functions to generate synthetic noisy signals with Gaussian noise, baseline drift, or impulsive noise.

5. **DC Noise Removal**  
   Simple mean subtraction for removing DC offsets or baseline shifts.

6. **Savitzky–Golay Smoothing**  
   Polynomial-based smoothing filter that preserves waveform features.

7. **Wavelet Denoising**  
   Multi-scale denoising using wavelet thresholding to remove high-frequency noise while preserving signal details.

8. **Rolling Average**  
   Simple moving average smoothing for baseline and high-frequency noise reduction.

9. **KNN Denoising**  
   Non-linear denoising using K-nearest neighbors in amplitude space, effective for impulsive noise.

10. **References**  
    Papers, articles, and resources referenced for implementing the noise removal techniques.

11. **End**  
    Final notes, conclusions, and potential improvements.

