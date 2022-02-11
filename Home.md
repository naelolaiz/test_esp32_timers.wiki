Welcome to the test_esp32_timers wiki!

## Configuring the options.
As with the kernel linux! I love these NCURSES UIs! :)
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/menuconfig.png)
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/menuconfig_2.png)

## Measuring
Using the general purpose timer (old API - ESP-IDF 4.4), testing a stable timer with 80 uS of delay. 
The purple line is a change in a pin on a ISR (using timer_isr_callback_add), with an offset of 80uS from the previous change (which is used as a trigger for the scope). It shows a jitter of +/- 250nS. 
The yellow line it is an extra task (priority level 5) in a while loop, waiting for a binary semaphore to be released by the ISR. No delay on the loop (watchdog disabled to prevent crashes). It shows a latency of 3uS approx., and a jitter of -300/+800 nS.
![](https://github.com/naelolaiz/test_esp32_timers/blob/master/doc/SDS00012.png)

