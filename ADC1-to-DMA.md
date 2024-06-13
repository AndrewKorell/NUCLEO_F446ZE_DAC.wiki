My plan is to use the ADC1 take 1024 samples and then analyze them. 

I will feed the samples directly to DMA2 and use the DMA interrupt to indicate the transfer is complete  

# # Timing

PCLK2 divided by 4
Resolution 12 bits (15 ADC Clock cycles)

PCLK2 = 84MHz 

ADC_CLK = 84 / 4 = 21 MHz

ADC_Conv_Time = (15) * (1/21MHz) = 6.19us

Wave Example has 19 samples in a wave

Wave Period = 19 * 6.19us = 








![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/8e70dee1-4762-402d-b6d4-6aaa29487f6b)

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/84d27191-a49e-470c-b98b-ad5c9b86be3c)

![image](https://github.com/AndrewKorell/NUCLEO_F446ZE_DAC/assets/15695837/1c3b23e0-75d7-4bec-a85d-32cbdd4727ac)

