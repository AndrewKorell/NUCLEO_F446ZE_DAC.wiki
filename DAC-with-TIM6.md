


# Research starts with AN4013 

"Basic timers are used either as the timebase timers or for triggering the DAC perifpheral. These timers do not have any input or output capabilities."

# Time Base Generator

Update_event = TIM_CLOK/((PSC+1)*(ARR+1)*(RCR+1))

where: TIM_CLK = timer clock input, PSC=16-bit prescaler register, ARR=16/32-bit Autoreload Register, RCR=16-bit repeition counter 

Example: TiM_CLK=72MHz, Prescaler=1, Autoreload=65535, RCR=0, Update Event = 549.3Hz (see appnote for details) 

# Hardware 

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/9b48c9b0-0b74-4b15-a11c-8c87a7d7e733)

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/58283e1c-ac4a-4bc4-b058-f6fd2240742f)


# Configuration in Stm32CubeMX

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/8d52373b-9eb6-4758-aa8a-91cb4cced484)

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/db711d5e-10d7-4420-bf10-7b3a021f9cbd)


Reference: https://deepbluembedded.com/stm32-dac-sine-wave-generation-stm32-dac-dma-timer-example/