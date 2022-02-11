Welcome to the test_esp32_timers wiki!

## Configuring the options.
As with the linux kernel! I love these NCURSES UIs! :)
And it feels exciting to discover the config options as it is and always was with the Linux kernel! :)
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/menuconfig.png)
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/menuconfig_2.png)
### This is amazing!
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/Screenshot_20220211_224338.png)

## Measuring
### Internal 8.5 MHz (>>8) oscillator clock - 2949177e424df3e1daedf184b72e0ab3c5f76b5f
Using the general purpose timer (old API - ESP-IDF 4.4), testing a stable timer with 80 uS of delay. 
The purple line is a change in a pin on a ISR (using timer_isr_callback_add), with an offset of 80uS from the previous change (which is used as a trigger for the scope). It shows a jitter of +/- 250nS. 
The yellow line it is an extra task (priority level 5) in a while loop, waiting for a binary semaphore to be released by the ISR. No delay on the loop (watchdog disabled to prevent crashes). It shows a latency of 3uS approx., and a jitter of -300/+800 nS.
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/SDS00012.png)
### Internal 150KHz oscillator clock - a8b9f5f775a6e014462d2674502d73d5b8ddbfec
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/menuconfig_150kHzRCOsc.png)
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/scope_rc150khz_clock_source.png)


