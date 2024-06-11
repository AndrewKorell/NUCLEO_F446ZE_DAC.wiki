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

### establishing edge trigger ###

If you know oscillocopes the trigger is the voltage level where we begin sampling, or where time = 0. 

Example: [ 86, 512, 605, 1254, 2049, 2799, 3428, 3662, 4004, 4013, 4014, 3532, 2903, 2306, 2072, 1017, 624, 189, 68, 91, 566, 1133, 1256, 2039, 2825 ]

The end of wave form is [ 1256, 2039, 2825 ] and from this data we can establish that we have a rising edge. If we don't have a contiguous rise or fall we will go backward until we find one.  

The beginning of the wave form is [1254, 2049, 2799 ] and I am looking to thrigger between [ 2039, 2839 ] and [ 2049, 2799 ] 

Let's consider [ a, b, c ]

`if ( a < b < c ) rising edge, threshold_lo = c - ( c - b), threshold_hi = c + ( c - b )`

`if ( a > b > c ) faling edge, threshold_lo = c - ( b - c), threshold_hi = c + ( b - c )`

*raw values provide the convenience of not worrying about signed values.



Code Examples:


`for(x = 0; x < size - 1; x++)`

` c = data[x]`

 `b = data[x-1]`

`if ( rising edge ) `

  `if(c > threshold_hi and b < threshold_lo) then index = x`

`if ( falling edge ) `

   `if(c < threshold_lo and b > threshold_hi) then index = x`

 













