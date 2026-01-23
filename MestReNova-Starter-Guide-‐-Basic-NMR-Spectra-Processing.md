## What is MestReNova?

MestReNova, also abbreviated as MNova, is a comprehensive NMR spectra processing tool. 
It allows its users to view, process, analyze, and compare NMR spectroscopy data, including 2D NMR spectra.
In this guide, you will information on performing preliminary steps of 1D NMR spectra processing, such as:

- Phase correction;
- Baseline correction;
- Manual peak picking.


## Why Visualize, "Clean Up" and Plot NMR Spectral Data? 

### Summary

Presenting NMR data in the graphical format allows for more hands-on, intuitive understanding of the contents of the analyte.
Assigning NMR peak shifts helps determine chemical structure(s) and composition of the analyzed mixture. Furthermore, presenting NMR spectra in the graphical format is a common practice in modern scientific publications.
Proper baseline and phase correction greatly improves accuracy for peak picking and further 

### Detailed Overview

Collecting and analyzing NMR data is a standard means of characterization of novel and known compounds, as well as crude reaction mixtures.
NMR spectroscopy is an irreplaceable tool in organic and organometallic chemistry.
Phase correction and baseline correction improves integration efficiency and coupling constant determination. Peak picking allows for detection of functional groups in a molecule, providing a direct view of the structure. 
A full-length chemistry research paper may contain over a hundred plotted NMR spectra.  



### Example

An NMR spectrum pre-processed in MestReNova after performing phase correction, baseline correction, and peak picking.

![Illustration1.](https://github.com/elapsheva/tech_writing/blob/main/Illustration1.jpg)
**Figure 1.** Raw NMR spectrum after performing phase correction, baseline correction, and manual peak picking.


## How to Use MestReNova for Routine NMR Analysis

### Table of Contents

1. [Phase Correction](#phase-correction)
2. [Baseline Correction](#baseline-correction)
3. [Manual Peak Picking](#manual-peak-picking)

### Phase Correction

Removes phase inconsistencies and ensures the signal is absorption-only, permitting accurate chemical shift determination and integration.

#### Prerequisites

Raw NMR data must undergo Fourier transformation first. The NMR spectrum must be loaded into the main window of MestReNova.

#### Steps

1. Go to **Processing** in the **General Toolbar**.
2. Select **Phase Correction**.
3. Left click inside the phase correction window and drag the cursor until the peaks on the NMR screen look symmetrical for zero-phase correction.
Right click inside the phase correction window and drag the cursor until the peaks on the NMR screen look symmetrical for first order phase correction.


![Illustration2.](https://github.com/elapsheva/tech_writing/blob/main/Illustration%202.jpg)
**Figure 2.** Phase Correction window.


4. Close the **Phase Correction** window.

The resulting NMR spectrum will have the phase corrected and peak lines not reaching below the baseline.

### Baseline Correction

Subtracts noise from the baseline to ensure more accurate integration.

#### Prerequisites

It is generally recommended to perform phase correction before baseline correction.

#### Steps

1. Go to **Processing** in the **General Toolbar**.
2. Select **Baseline**.
3. Select **Baseline Correction** from the drop-down menu.
4. Select the desired Method in the **Method** tab. Polynomial fit is the most frequently used one.


![Illustration3.](https://github.com/elapsheva/tech_writing/blob/main/Illustration3.jpg)
**Figure 3.** Baseline Correction window.


5. Click **OK** to apply changes.
6. Close the **Baseline Correction** window.

The resulting NMR spectrum will have a smooth baseline.

### Manual Peak Picking

Helps you manually assign a chemical shift to each peak of interest and display it on the spectrum.

1. Go to the **Analysis** menu in the **General Toolbar**.
2. From the drop-down menu, select **Peak Picking**.
3. Select **Peak by Peak**.


![Illustration4.](https://github.com/elapsheva/tech_writing/blob/main/Illustration%204.jpg)
**Figure 4.** Manual peak picking menu.


4. Move the crosshair over the top of the peak of interest and left click. The chemical shift value in ppm will appear over the peak.
5. Repeat the procedure for all the peaks on the spectrum.

The resulting NMR spectrum will have all the peaks assigned with chemical shifts.

After following the steps of this guide, you will have your NMR spectrum ready for integration, quantitative analysis, and creating a publication-ready figure.

## Reference: NMR Shifts of Commonly Used Solvents


| Solvent | ¹H (ppm) | ¹³C (ppm) |
--- | --- | ---
| C₆D₆ (Benzene‑d₆) | 7.16 | 128.06 |
| CDCl₃ (Chloroform‑d) | 7.26 | 77.16 |
| CD₂Cl₂ (Dichloromethane‑d₂) | 5.32 | 53.84 |
| THF‑d₈ (Tetrahydrofuran‑d₈) | 1.72, 3.58 | 25.31, 67.21 |
| Toluene‑d₈ | 2.09 (CH₃), 7.00 (Ar-H) | 20.43 (CH₃), 125.75, 128.83, 137.46 (Ar) |


