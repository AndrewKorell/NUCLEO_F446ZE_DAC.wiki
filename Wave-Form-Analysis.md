## Introduction ##

Grabbing data from the ADC and peering at in memory feels to much like a Hello World program to me. It was a nice next step to producing a wave form over the DAC. 

I think the next step is being able to do something with the sine wave. As someone with a career in motion control my first thought was get the RMS, and frequency from that thing. Do this without HAL libraries or middleware.

## Root Means Square ##

Wiki probably over explains it. 
[wiki: Root Mean Square](https://en.wikipedia.org/wiki/Root_mean_square) 

### improve sampling quality ###
The RMS of a pure sinewave will be the **Peak_to_Peak Voltage * 0.707**. So it's tempting to simply grab the min/max and apply this simple formula. 

One thing that needs to be done is to ensure that we are sampling a symetrical collection of sine waves. If we have 1 and 1/4 of a sine wave it will skew the Mean. 

Instead of just grabbing the whole buffer, we will start samping the buffer on the same edge the data ends. 

### Samples ###

| Description | Max | Min | Mean | RMS  | Start | Stop |
--------------|-----|-----|------|------|-------|------|
| Whole Wave  | 4020| 62  | 1461 | 2446 | 0     | 125  |
| 2 Waves     | 4020| 62  | 2136 | 2682 | 11    | 67   |
| 1 Wave      | 4020| 62  | 2151 | 2592 | 29    | 67   |
| First Edge  | 4020| 62  | 2109 | 2552 | 11    | 123  |

If this was a perfect sinewave we would have an RMS of (4020-62)*.707 = 2798 

From these values you can see that simply grabbing the RMS of the dataset yields poor results. Individual waves and groups of waves yield better results. It may be more performative to collect 3 to 5 full waves in a sample instead of the 6 we have in this particular data set. 

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/c6cca3f0-3cfd-4a26-b072-13dd06629356)


### establishing edge trigger ###

If you know oscillocopes the trigger is the voltage level where we begin sampling, or where time = 0. 

Example: [ 86, 512, 605, 1254, 2049, 2799, 3428, 3662, 4004, 4013, 4014, 3532, 2903, 2306, 2072, 1017, 624, 189, 68, 91, 566, 1133, 1256, 2039, 2825 ]

The end of wave form is [ 1256, 2039, 2825 ] and from this data we can establish that we have a rising edge. If we don't have a contiguous rise or fall we will go backward until we find one.  

The trigger point of the wave form is 2049 of [ 1254, 2049, 2799 ] and I've determined my threshold is 1250 

1. Compare the two contiguous values to determine if we're on a rising or falling edge. 
2. Is data[i] between data[i-1] and data[i+1] 
3. if this is a trigger point is i greater than previous trigger i + 1 (buffer out double triggers)

Because we are sampling at a fairly low resolution it will can't rely on having a consistent spread of values. For instance from our first endge [ 1254, 2049, 2799 ] the 2799 value will also fall within our sample range of 1256 to 2825 from [1256, 2039, 2825 ].

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/c9b8ec3a-4d28-4571-a5df-68eba19b3d29)


 
## On the Todo List ##

1. What if we have garbage or not a sine wave?
2. What if we actually had a perfect sine wave?
3. How do we avoid grabbing noise as the first last edge?
4. Calculate Period and Frequency













