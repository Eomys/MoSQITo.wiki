The objective of this page is to discuss the implementation of the hearing model according to ECMA 418-2:2020

# Ear filtering 

Outer and middle/inner ear filtering is described in section 5.1.2 of the standard. In the figure below the frequency response of the filter implemented in MOSQITO (blue curve) is compared with the one of frequency response from the Figure 3 of the standard (orange curve). To check the application of the filter, some sine wave signals at various frequencies are filtered the difference between the amplitude of the original and the filtered signals is plotted in green dot.

![](https://github.com/Eomys/MoSQITo/blob/master/validations/loudness_ecma/output/validation_ear_filter_design.png)

The figure above can be obtained by running the script: [hearing_model_validation](https://github.com/Eomys/MoSQITo/blob/master/validations/loudness_ecma/hearing_model_validation.py).

# Auditory filters

The implementation of the auditory filter bank is discussed in section 5.1.3 of the standard. In the figure below, different steps of the implementation of the filter for the critical band 18 (with centre frequency around 1027 Hz) are shown. 

In blue is the frequency response of the low-pass filter obtained with the real-valued coefficients of Formula (11) and (12) of the standard. 

In orange is the frequency response of the filter obtained with the coefficients of Formula (13) and (14) of the standard (obtained by multiplying the previous coeeficient by a compex exponential exp(-j...) ). According to the standard, this filter is supposed to be band-pass. However, if the coefficient are calculated by multiplying the previous coefficient by a complex exponential exp(+j...), the band-pass filter in green is obtained. 

![](https://github.com/Eomys/MoSQITo/blob/master/validations/loudness_ecma/output/validation_auditory_filter.png)

This last filter is pretty similar to the corresponding gammatone filter from the scipy.signal library. 

![](https://github.com/Eomys/MoSQITo/blob/master/validations/loudness_ecma/output/comparison_auditory_filter.png)

The figures above can be obtained by running the script: [valid_gammatone](https://github.com/Eomys/MoSQITo/blob/master/validations/loudness_ecma/valid_gammatone.py).

The filter coefficients obtained from MOSQITO implementation for the critical band 18 (with centre frequency around 1027 Hz) are given in the table below.

| Coeff  | am & bm  | a'm & b'm with exp(+j...) |
|--------|-------------|--------------------|
| a0  | 1  | 1 |
| a1  | -4.86081444  | -4.81695492-0.65150774j  |
| a2  | 9.4510068  | 9.11143693+2.51062675j  |
| a3  | -9.18791807  | -8.45073763-3.60594951j  |
| a4  | 4.46607648  | 3.83575181+2.28754173j  |
| a5  | -0.86835076  | -0.6794517 -0.54072029j  |
| b0  | 0  | 0 |
| b1  | 7.26488913e-10 |  7.19933745e-10+9.73732198e-11j |
| b2  | 7.76892115e-09  | 7.48978776e-09+2.06378660e-09j  |
| b3  | 7.55265682e-09  | 6.94667941e-09+2.96416435e-09j  |
| b4  | 6.67492061e-10  | 5.73284827e-10+3.41892027e-10j  |
