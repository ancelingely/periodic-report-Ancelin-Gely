# Internship project
My internship project is part of the APPROCHE(-S) study (CHU Nîmes, department of physical medicine and rehabilitation). The objective of this study is to describe predictive factors for the success of rehabilitation programs in chronic low back pain (CLBP). The study is based on activity limitation and associated factors that can predict the success of rehabilitation programs (psychological, physical, social factors). Evaluation is based on questionnaires, 3D movement evaluation (gait, balance, trunk positioning, trunk flexion, lifting), and accelerometer data.

Within this study, my work focuses on the accelerometer data: an ActiGraph worn on the hip for 7 days. 

## Work steps
The work follows two successive steps:

1. **Detecting walking** : before analysing anything, we need to check that walking can be reliably detected from the hip-worn ActiGraph. Walking detection is validated against video annotations (BORIS) in a semi-ecological setting, and against the Qualisys laboratory for stride and cadence.
2. **Characterising walking and motor behaviour** : once walking periods are reliably identified, we can compute metrics to describe how the person walks (cadence, regularity, variability, complexity) and, more broadly, how he/she organises his/her motor behaviour over the week.

Step 1 is a prerequisite for step 2: gait metrics only make sense if they are computed on real walking periods.

#### Task list for the Master 2 internship work

1. Detection and validation of walking

1.1. General pipeline and quality control
* Develop a reproducible pipeline for reading and preprocessing gait-related .gt3x files.
* Develop and document a walking detector, explicitly handling short pauses, turns, and elementary walking bouts.
* Implement a quality-control (QC) system at the participant, day, bout, and metric levels.
* Provide complete documentation, including software versions, parameters, pseudocode or a pipeline diagram, and methodological decisions.

1.2. Validation against BORIS in a semi-ecological setting
* Produce a WALK/non-WALK validation report using a semi-ecological walking protocol, comparing the detector's classifications against annotations made in BORIS.

1.3. Validation against Qualisys
* Develop and document a stride/cycle detector, validated against Qualisys.
* Produce a validation report for cadence, mean stride time, and temporal variability.
* Make and document a justified decision regarding stride length and walking speed, based on their estimation accuracy and agreement with Qualisys.
* Document the validation results and any necessary adjustments to the processing pipeline.

2. Characterisation of walking and motor behaviour
* Implement the linear organization metrics: autocorrelation function (ACF) regularity, spectral power and spectral width, and harmonicity index (IH), depending on feasibility.
* Implement and assess the convergence of selected nonlinear metrics, with a particular focus on HKp using 50–150 strides.
* Assess the robustness of the metrics to sensor orientation and walking speed.
* Analyze the impact of timing errors on advanced gait metrics.


# 1 Detection and validation of walking
We have an ActiGraph worn on the hip for 7 days, but we first need to validate precisely what we are able to extract from it regarding walking episodes and some characteristics of this activity. The approach is a pilot phase (current work), followed by an independent validation on patients, using a filmed semi-ecological course (BORIS) and the Qualisys laboratory with force platforms as references.

## Data description 
Accelerometer ActiGraph wGT3X-BT : acceleration + gravitational component + noise.
Position : right hip, vertical axis (Y) aligned with gravity, horizontal axis aligned with the sagittal plane (to be checked).
Sampling frequency : 100 Hz.
Duration : 7 days.

### Extract raw acceleration data from ActiGraph files
The ActiGraph files are in .gt3x format, a proprietary binary format used by ActiGraph devices to store raw accelerometer data. Two strategies can be considered to extract the raw acceleration: using the ActiGraph software (ActiLife) to export the data in a readable format (e.g., CSV), or using open-source libraries such as **actipy**, **pygt3x** in Python or **GGIR** in R to directly read and process the .gt3x files. 

actipy and pygt3x don't work on my computer : pygt3x requires Python 3.10 and crashes on my computer. actipy requires Python 3.11 but took more than 28 min to read a 7-day file. GGIR seems to have the same problem. 

The data are therefore exported in CSV format with ActiLife, and then processed in Python.

## Test protocol at the CHU (BORIS + ActiGraph)
To check that walking can be detected, we set up a semi-ecological course at the CHU. The subject wears the ActiGraph on the right hip and is filmed during the whole course. The video is then annotated in **BORIS** (each behaviour is coded as an event: walking, stop, turn, squat, stairs...), which gives us the reference WALK / non-WALK.

Two tests were recorded (pilot, one healthy subject) :

| Test | Duration | Content | Interest |
|---|---|---|---|
| **CHU test 1** | ~380 s | walking in straight line and curves, stairs (up/down), stops, sitting/standing, object handling, trunk rotations, centre-of-mass shifts, squats, turns, doors | many stops and varied non-walking activities → tests the **specificity** of the detector |
| **CHU test 2** | ~290 s | spontaneous, fast and slow walking, stops, doors, sit/stand + **heel pressure sensors** (Delsys Trigno) | different walking speeds → tests the **sensitivity**, in particular for slow walking ; heel strikes give a reference for steps and cadence |

Each test starts and ends with squats, which are used to synchronise the video with the accelerometer. The synchronisation (video, ActiGraph and pressure sensors) is done by cross-correlation and checked on both halves of each test: no clock drift was found.

## Walking detection with wavelets
After a review of the literature (PubMed / GitHub), we chose the walking recognition method of **Straczkiewicz et al. (14)**. It is open-source, validated at the waist/hip on 20 public datasets, and independent of sensor orientation (it uses the vector magnitude).

The method is based on three properties of walking, tested on each 1-s window :
* **Intensity** : the peak-to-peak amplitude of the acceleration norm must be ≥ 0.3 g.
* **Periodicity** : a **continuous wavelet transform** (Morse wavelet) gives, for each second, the strength of each frequency. The peak in the step-frequency band must dominate the spectrum (Eq. 1 of the paper, parameters α and β).
* **Duration** : at least 3 consecutive positive seconds.

The output is a walking / non-walking classification for each second, and the cadence (frequency of the step peak × 60).

**Adaptation** : with the published parameters, slow walking (~90 steps/min) was missed half of the time, because the step peak is too close to the lower limit of the step-frequency band (1.4 Hz). The lower limit was lowered to **1.2 Hz**, as Ray et al. (15) did for older adults. This choice is exploratory (one subject) and must be fixed and validated on new data.

**Results (pilot, CHU tests 1 + 2)** : second-by-second agreement with BORIS, 95% CI by block bootstrap.

| Version | Sensitivity | Specificity | Kappa |
|---|---|---|---|
| Original (f_min = 1.4 Hz) | 0.87 | 0.97 | 0.69 |
| Adapted (f_min = 1.2 Hz) | 0.97 | 0.92 | 0.88 |

With the adapted version, slow walking is fully detected, no static activity is mistaken for walking, and the cadence agrees with the heel sensors within 1 step/min. The remaining errors are mainly at transitions, turns and bouts shorter than 3 s.

The whole analysis (synchronisation, detector, statistics) is in the notebook **Test_CHU_1_2_walking.ipynb**.

## Next steps
* **February 2027** : the protocol will be deployed at a larger scale with **patients with chronic low back pain**, to validate the detector (with f_min fixed at 1.2 Hz) on independent data. Slow walking at imposed cadences, longer stops and turns should be added to the protocol, and the annotation guide must define how turns, doors and isolated steps are classified.
* Validation against **Qualisys** : stride detection, cadence, stride time and temporal variability.
* Quality control and complete documentation of the pipeline.


# 2 Characterisation of walking and motor behaviour
From raw accelerometer data over 7 days to a multi-scale characterisation of motor behaviour and walking in real-life settings.

## Reference framework 
**LBP and physical activity** : Physical activity is a key factor in the management of CLBP. A prospective study on a 71 600-subject cohort (UK Biobank) showed that moderate physical activity and a 60 min/day duration were associated with a lower risk of developing CLBP (1). However, little is known about the distribution of physical activity in patients with CLBP, nor about the way in which it is accumulated or fragmented.

**Problematic** : What can be described in a defensible way from 7 days of raw accelerometry at the hip?

**Objective** : Describe the way in which activity is accumulated or fragmented, its temporal organisation during the day and the week, and eventually the complexity/variability of activity sequences.

**2 ways** : 

Whole-week movement behaviour : 
        Question : How does the person organise his/her whole motor behaviour over the week?
        Analysis level : subject / day / sequences of states
        Outputs : volume, intensity, accumulation, fragmentation, temporality, repertoire/complexity, data-driven states

Free-living gait : 
        Question : When does the person walk, how much, in which contexts, and how is his/her gait organised?
        Analysis level : subject / day / walking bout / stride   
        Outputs : walking bouts, cadence, stride timing, macro-gait, regularity/spectral, SampEn, RQA, HKp, LDS/ACI, conditional DFA.

The free-living gait analysis directly relies on the walking detector validated in part 1.

## Preprocessing 
The processing of raw accelerometer data follows several main steps. 

First, the raw triaxial acceleration signals (X, Y and Z) are extracted from the ActiGraph files and checked for data quality and non-wear periods. The signals are then calibrated to correct for potential measurement biases and, if required, filtered (not for ENMO and MAD (6)) and resampled according to the selected processing pipeline. 

Two open-source approaches can be considered for the preprocessing: **actipy**, a Python toolbox that provides gravity-based calibration and signal processing, and **GGIR** (7), an R package widely used for processing raw accelerometer data and implementing automatic calibration.

Epochs : 5 / 30 / 60 s ? (to be tested)

## Wearable-specific indicators of PA behaviour (WIPAB)
Counts are the most commonly used metric. They are derived from the raw acceleration signal using a proprietary algorithm (2), which makes them dependent on the ActiGraph algorithm. Raw data potentially allow extracting richer and more comparable metrics. 

According to Backes et al. (4), physical activity behaviour can be characterised through three complementary dimensions: **activity intensity distribution**, **activity accumulation over time**, and **temporal organisation** (correlation and regularity of activity patterns). Together, these dimensions provide a comprehensive understanding of an individual's physical activity behaviour. 

Example : 
| Participant | Typical activity pattern | Activity intensity distribution | Activity accumulation | Temporal correlation |
|---|---|---|---|---|
| **Older active adult** | Very active throughout the day, with many low-intensity movements and short trips | **More concentrated at low intensities** — potentially a more negative IG | **Highly fragmented** — many short bouts and relatively few long bouts | **Potentially stronger short-term correlations** if similar activity levels tend to follow one another |
| **30-year-old office worker** | Mostly sedentary during working hours, followed by ~2 h of vigorous exercise | **More spread toward higher intensities** — potentially a less negative IG | **More concentrated** — long sedentary periods and potentially long exercise bouts | **Strong temporal structure at specific time scales** — prolonged sedentary work periods followed by exercise |
| **Delivery worker** | Frequent transitions, walking, carrying parcels and short periods of faster movement | **Broad distribution of intensities** — activity spread across low-to-high intensities | **Fragmented but active** — many relatively short activity bouts and frequent transitions | **Potentially weaker/complex short-term regularity** because activity fluctuates frequently throughout the day |

The three dimensions are developed below (A, B, C).

### A. Activity accumulation

**ENMO : Euclidean Norm Minus One (6)** 
A measure of acceleration intensity derived from raw triaxial accelerometer data. It is calculated by taking the square root of the sum of the squares of the three axes, subtracting 1 g (the gravitational component), and setting negative values to zero. ENMO provides a continuous measure of movement intensity throughout the day. 

$$
ENMO = \max(\sqrt{x^2 + y^2 + z^2} - 1g, 0)
$$

Results are expressed in milligravity (mg), where 1 mg = 0.001 g.

For the main analysis, ENMO is implemented directly in **Python** to keep control and transparency over each step of the computation. ENMO values are then averaged over an epoch (e.g., 1 s, 1 min) to facilitate the analysis and interpretation of physical activity patterns, and can be used to classify activity into intensity levels (sedentary, light, moderate, vigorous) based on established cut-points.

**MAD : Mean Amplitude Deviation (6)** 
A measure of the variability of the acceleration signal: the mean absolute difference between each data point and the mean of the epoch. MAD provides insight into the variability of movement intensity over time.

$$
MAD = \frac{1}{n} \sum_{i=1}^{n} \left|x_i - \bar{x}\right|
$$

MAD also needs an epoch to be specified. A 5-s epoch can be considered adequate for reporting different activities (6). 

**Thresholds** : Several ENMO thresholds have been proposed to classify physical activity intensity. For example, Hildebrand et al. (2016) identified thresholds for sedentary, light, moderate and vigorous activity using raw acceleration data collected with an ActiGraph worn at the hip in adults (9). These thresholds are needed to define bouts. 

##### Bouts
Continuous periods of activity or inactivity, defined by a threshold of movement intensity (e.g., ENMO). Bouts require computing ENMO first, then defining a threshold to classify each epoch. For example, a bout of moderate-to-vigorous physical activity (MVPA) can be defined as a continuous period of at least 10 minutes with ENMO values above a given threshold (e.g., 100 mg). The duration, frequency and distribution of bouts throughout the day give insight into how physical activity is accumulated or fragmented.

### B. Temporal correlation and regularity
The objective of this part is to determine how many different states are used, how they follow each other, when activity occurs, and how stable the profile is from one day to another.

#### B.1. Sequence maps (barcoding)
Each day is coded as a sequence of states, like a **barcode**: each epoch receives a state defined by its intensity and by the duration of the bout it belongs to. The sequence of states, displayed over time, gives a visual representation of the transitions between states, called a sequence map (10).

Chinapaw et al. (10) used accelerometer counts to define intensity (SB, LPA, MPA and VPA) and duration (sporadic accumulation or bouts of different durations) to code activity into a sequence of states. The sequence maps can then be compared with **hierarchical cluster analysis**, using different distance measures (Hamming, optimal matching, dynamic time warping), to identify patterns and similarities between sequences (12).

The method is available on GitHub (11).

Example (from Chinapaw et al., 2019) :

![sequence_map.png](Images/sequence_map.PNG)


#### B.2. Dynamic Time Warping (DTW)
DTW aligns two sequences by minimising the total distance between them, allowing non-linear alignments. It is particularly useful for comparing time series in which the timing of events matters but is not perfectly synchronised (for example, the same activity pattern starting at 8:00 one day and at 8:30 the next). It can be combined with a Sakoe–Chiba band, which limits the warping path to a given window (e.g., 30 min) and prevents excessive warping.

Example from Guo et al. 2023 (13) :

![DTW.png](Images/DTW.PNG)


#### B.3. Other indicators to explore
* **Sequence descriptors** : occupancy (time spent in each state), entropies, Lempel-Ziv complexity, transitions between states, data-driven states (HSMM).
* **Temporal profiles** : hourly profiles, inter-day variability, weekday vs weekend, similarity between daily profiles.

### C. Activity intensity distribution
**Intensity gradient (8)** :
A measure that describes the distribution of physical activity intensity, i.e. how much time is spent at each intensity. It requires a continuous measure of intensity such as ENMO. The intensity of each epoch is calculated and the time spent in each intensity bin is determined. The intensity gradient is then derived from the regression of the time accumulated in each bin against the corresponding intensity (log-log scale). 
    
The gradient (slope) of this regression describes the distribution of activity intensity: a more negative gradient indicates that time is more strongly concentrated at low intensities, whereas a less negative gradient indicates a more even distribution of time across the intensity spectrum. 

Rather than classifying physical activity with predefined intensity cut-points, the intensity gradient describes the continuous relationship between activity intensity and the time accumulated at each intensity.


## References 
1. Zhu Y, Liu D, Yin X, Wang J, Zhang TJ, Wu N. Accelerometer-measured intensity-specific physical activity, genetic susceptibility, and back pain risk: a UK Biobank cohort study. Spine J. juin 2026;26(6):1070‑82. doi:10.1016/j.spinee.2025.10.021 PubMed PMID: 41106605.

2. Neishabouri A, Nguyen J, Samuelsson J, Guthrie T, Biggs M, Wyatt J, et al. Quantification of acceleration as activity counts in ActiGraph wearable. Sci Rep. 13 juill 2022;12(1):11958. doi:10.1038/s41598-022-16003-x PubMed PMID: 35831446; PubMed Central PMCID: PMC9279376.

3. Sadeghi Janbahan K, Espin-Garcia O. Methods for classifying physical activities using accelerometer data: a scoping review. NPJ Digit Med. 6 mai 2026;9(1):534. doi:10.1038/s41746-026-02694-3 PubMed PMID: 42091626; PubMed Central PMCID: PMC13357583.

4. Backes A, Gupta T, Schmitz S, Fagherazzi G, van Hees V, Malisoux L. Advanced analytical methods to assess physical activity behavior using accelerometer time series: A scoping review. Scand J Med Sci Sports. janv 2022;32(1):18‑44. doi:10.1111/sms.14085 PubMed PMID: 34695249; PubMed Central PMCID: PMC9298329.

5. van Hees VT, Gorzelniak L, Dean León EC, Eder M, Pias M, Taherian S, et al. Separating movement and gravity components in an acceleration signal and implications for the assessment of human daily physical activity. PLoS One. 2013;8(4):e61691. doi:10.1371/journal.pone.0061691 PubMed PMID: 23626718; PubMed Central PMCID: PMC3634007.

6. Bakrania K, Yates T, Rowlands AV, Esliger DW, Bunnewell S, Sanders J, et al. Intensity Thresholds on Raw Acceleration Data: Euclidean Norm Minus One (ENMO) and Mean Amplitude Deviation (MAD) Approaches. PLoS One. 2016;11(10):e0164045. doi:10.1371/journal.pone.0164045 PubMed PMID: 27706241; PubMed Central PMCID: PMC5051724.

7. van Hees VT, Fang Z, Langford J, Assah F, Mohammad A, da Silva ICM, et al. Autocalibration of accelerometer data for free-living physical activity assessment using local gravity and temperature: an evaluation on four continents. J Appl Physiol (1985). 1 oct 2014;117(7):738‑44. doi:10.1152/japplphysiol.00421.2014 PubMed PMID: 25103964; PubMed Central PMCID: PMC4187052.

8. Rowlands AV, Edwardson CL, Davies MJ, Khunti K, Harrington DM, Yates T. Beyond Cut Points: Accelerometer Metrics that Capture the Physical Activity Profile. Medicine & Science in Sports & Exercise. juin 2018;50(6):1323‑32. doi:10.1249/MSS.0000000000001561

9. https://www.maths.bris.ac.uk/R/web/packages/GGIR/vignettes/CutPoints.html?utm_source 

10. Chinapaw MJ, Wang X, Andersen LB, Altenburg TM. From Total Volume to Sequence Maps: Sophisticated Accelerometer Data Analysis. Med Sci Sports Exerc. avr 2019;51(4):814‑20. doi:10.1249/MSS.0000000000001849 PubMed PMID: 30882752.

11. https://github.com/wadpac/movement-sequence-mapping/blob/master/main_script.R 

12. Analysis of Variance based on the Hamming Distance BY HILDETE PRISCO PINHEIRO

13. Guo J, Gelfand SB, Hennessy E, Aqeel MM, Eicher-Miller HA, Richards EA, et al. Cluster Analysis to Find Temporal Physical Activity Patterns Among US Adults. 2023. doi:10.1101/2023.01.23.23284777 PubMed PMID: 36747782; PubMed Central PMCID: PMC9901066.

14. Straczkiewicz M, Huang EJ, Onnela JP. A "one-size-fits-most" walking recognition method for smartphones, smartwatches, and wearable accelerometers. NPJ Digit Med. 2023;6:29. doi:10.1038/s41746-022-00745-z

15. Ray SJ, Koh JI, Liberty AM, Hammond TA, Shireman PK. Designing a Gait Recognition Algorithm for Older Adults Using Mobility Aids: Prospective Cohort Study. JMIR Form Res. 2025;9:e68669. doi:10.2196/68669
