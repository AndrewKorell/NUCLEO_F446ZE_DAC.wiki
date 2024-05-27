This produces a wave form of 6KHz with distortion on the rising edge. 

The distortion was caused by an extra output between sample 31 and sample 0.
I changed that if from if(sample >= no_samples) to if(sample > no_samples)


Data from buffer at 10

00 - 2048
01 - 3251
02 - 3995
03 - 3996
![TEK0000](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/5e9907b1-65e7-4e39-810d-faa15abb7b32)

04 - 3253
05 - 3253
06 - 2051
07 - 847
08 - 101
09 - 98
10 - 839 


Data from buffer at 16 with corrected while loop 
I increased the sample count to something that would be divisible by 4 because we have 4 quadrants in the sinewave. 
That gives a wave form of 3.5kHz
![TEK0001](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/7631388e-512b-45c5-b9f3-3019745c34c2)

00 - 2048
01 - 2831
02 - 3495
03 - 3939
04 - 4095
05 - 3940 
06 - 3497
07 - 2834
08 - 2051
09 - 1267
10 - 602
11 - 157
12 - 0
13 - 153
14 - 595
15 - 1258

![TEK0002](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/62a2d517-639f-4a49-8ff8-492ab8ab3c08)
