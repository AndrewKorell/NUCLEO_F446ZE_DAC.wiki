Research starts with AN4013 

"Basic timers are used either as the timebase timers or for triggering the DAC perifpheral. These timers do not have any input or output capabilities."

Time Base Generator

Update_event = TIM_CLOK/((PSC+1)*(ARR+1)*(RCR+1))

where: TIM_CLK = timer clock input, PSC=16-bit prescaler register, ARR=16/32-bit Autoreload Register, RCR=16-bit repeition counter 

Example: TiM_CLK=72MHz, Prescaler=1, Autoreload=65535, RCR=0, Update Event = 549.3Hz (see appnote for details) 

