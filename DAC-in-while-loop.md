I used AN3126 as a reference. 

sudo code:
before while

1. set sample 1
2. precalculate sections of y-sin(x) calculation (see Application note)  temp_a=(2*Pi)/no_samples  and temp_b=(0xfff_1)/2
3. set first out value to 2048
4. set sample count to 32 

....

in while
1. Write output value
2. Start conversion.
3. wait 1 tick
4. if sample > no_samples set sample to 0
5. update out value  (sin(x*tempa)+1) * temp_b

...
this generates a 31.25Hz sinewave. 
time between dac chanches is 1ms

calculated out values - these were stored in a uint16_t buffer with 32 values, or the number of samples. 

* 00 - 2048
* 01 - 2447
* 02 - 2831
* 03 - 3185
* 04 - 3495 
* 05 - 3750
* 06 - 3939
* 07 - 4056
* 08 - 4095
* 09 - 4057
* 10 - 3940
* 11 - 3752
* 12 - 3497
* 13 - 3188
* 14 - 2834
* 15 - 2450
* 16 - 2051
* 17 - 1651
* 18 - 1267
* 19 - 913
* 20 - 602
* 21 - 347
* 22 - 157
* 23 - 40 
* 24 - 0
* 25 - 38
* 26 - 153
* 27 - 342
* 28 - 595
* 29 - 905
* 30 - 1258
* 31 - 1642 

![TEK0002](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/7dcdff03-6504-4d1f-ac5e-581672d2b659)


![TEK0001](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/4d920897-006f-442d-ab68-849ae74620a2)

