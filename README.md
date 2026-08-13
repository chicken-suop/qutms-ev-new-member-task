# PWM buzzer tone

## Pin-to-component mapping

- Button (BTN1) -> PB5
- Buzzer (uses TIM1_CH1) -> PA8
- LED (LED1) -> PA10

## What each stage does

1. init variables scoped to work in the main loop
    - getting TIM1's clock frequency was a little complicated, so I built a reusable function `GetTimerClockFreq`
2. start PWM signal generation
    - initial pulse_width is set to 0 (see `sConfigOC.Pulse = 0;`)
3. steps following this are all in the main loop
4. read current hardware button (BTN1) state
    - this is debounced so that flickers caused by metal contacts bouncing don't cause fluctuations in buzzer output, and we can get a simple bool
5. write LED1 based on that same reading — solidly on while BTN1 is held, off otherwise
6. if the button was just pressed (was released last check, is pressed now):
7. get an element from the desired frequency array
    - desired frequencies are just some predefined Hz values in the human-hearable range that I thought would sound different enough
8. calculate the pulse_width to produce the desired frequency
9. write the calculated pulse_width to hardware timer 1 (TIM1) channel 1's (CH1) compare register
    - that updates the live PWM output
    - duty cycle constant of 50% so the output is a simple square wave
10. start a 200ms timer (record the current tick)
11. use mod to make sure the chosen frequency index always stays within the available options
12. once 200ms has passed since the pulse_width was written:
13. reset pulse_width to 0, effectively silencing the buzzer

## Any issues you ran into and how you solved them

### CubeMX hanging on "New Project"
- timed out trying to reach ST's update servers
- just disabled the auto update checks (handled via paru anyway)

### Wrong source for timer clock frequency
- was using 170mhz, but realised that a constant is undesireable for a number of reasons
- found "HAL_RCC_GetSysClockFreq()" myself, but it was obviously wrong after checking the comments there
- found a [forum post](https://community.st.com/stm32-mcus-products-25/function-to-return-value-of-apb1-apb2-timer-clocks-72660) explaining the correct way is to use HAL_RCC_GetPCLK2Freq()
- confirmed TIM1 is on APB2, by searching and finding __HAL_RCC_TIM1_CLK_ENABLE() macro

## Your answer to the Stage 5 "why interrupts/timers" question

- *HAL_Delay()* is a blocking process, so CPU can't do anything else why it's waiting for that timeout
- obviously we need to be able to do several things at once
- *polling* wastes cycles on something that hasn't changed
- e.g. most of the time a button wont be pressed, so polling to check if it is, is super wasteful
- also polling could miss an event
- using TM1 means we've offloaded work from the CPU onto dedicated hardware
- keeping CPU cycles free for more important work
- the cpu gets an event when it needs to work


