


# Research starts with AN4013 

"Basic timers are used either as the timebase timers or for triggering the DAC perifpheral. These timers do not have any input or output capabilities."

# Time Base Generator

Update_event = TIM_CLOK/((PSC+1)*(ARR+1)*(RCR+1))

_where: TIM_CLK = timer clock input, PSC=16-bit prescaler register, ARR=16/32-bit Autoreload Register, RCR=16-bit repeition counter _

_Example: TiM_CLK=72MHz, Prescaler=1, Autoreload=65535, RCR=0, Update Event = 549.3Hz (see appnote for details) _


In this case the TIM_CLOK is 84MHz, PSC is 0, and RCR is 0. 

The number of samples 16 (will probably be increased at some point). 
 
If ARR is set to 3000. The result is a 1.75KHz wave form. If ARR is set to 261 we get 20 KHz

Note: ARR is htmi6.Init.Period in c code. 

![TEK0001](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/bd2d117e-c115-4248-bee4-99f0dcc6b8bd)

![TEK0002](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/81b03b6a-fb20-44a7-969c-5fdbfa29c32c)


![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/a1b59278-a9f5-40b3-b081-51171e8aa057)


# Hardware 

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/9b48c9b0-0b74-4b15-a11c-8c87a7d7e733)

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/58283e1c-ac4a-4bc4-b058-f6fd2240742f)


# Configuration in Stm32CubeMX

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/8d52373b-9eb6-4758-aa8a-91cb4cced484)

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/db711d5e-10d7-4420-bf10-7b3a021f9cbd)


# Example #

I generated  10KHz wave form from the DAC using a 32Bit wave form buffer and set the period to 261. (TODO add real math)


![TEK0007](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/2c24cba1-7b51-4df4-97ba-e2753aa7915b)


ADC Timing Values 
| Prescale | PCLK2    |  ADC Conv Time | ADC Conv Cycles | Samples Per Period | Calc Period | Calc Frequency |
|----------|----------|----------------|-----------------|--------------------|-------------|----------------|
|   4      | 84000000 |   714.285ns    |      15         |  140 (from data)   |    100us    |    10KHz       |

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/584f8e86-6d40-4b6d-b370-3160278bac90)





Reference: https://deepbluembedded.com/stm32-dac-sine-wave-generation-stm32-dac-dma-timer-example/