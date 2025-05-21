## Welcome to the Nucleo-G071RB_STOP_Mode_UART_Wakeup wiki!

This project will show you how to use HAL_UARTEx_ReceiveToIdle_DMA to receive variable length commands and to queue each message for parsing in the polling routine. This will also show you how to configure the USART prior to entering STOP Mode, in order for the USART to wake up the STM32 when a new command is being received.


#### Hardware and Software
[NUCLEO-G071RB](https://amzn.to/43CfAc6)<br>
[Docklight or Docklight Scripting](https://docklight.de/downloads/)<br>
[STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html)

1. Install the `STM32CubeIDE` and `Docklight` programs on your computer.
2. Clone this project from `https://github.com/karlyamashita/Nucleo-G071RB_STOP_Mode_UART_Wakeup`



#### Importing this project into STM32CubeIDE
1. Start STM32CubeIDE
2. From the Menu bar, click File>Import.
3. Then select `Existing Projects into Workspace`
4. Browse to the location where you cloned this project and select the folder `Nucleo-G071RB_STOP_Mode_UART_Wakeup`, then click `Finish`

#### Changing USART2 Clock selection
Lets make sure the USART is using the correct clock source. By default, the `PCLK` is used for the clock source. In order for the STM32 to wake up from STOP Mode using USART interrupt, you must use `HSI` as the clock source. So make sure the radial button for `HSI` is selected.
1. In the Project Explorer, expand the project tree. From there double click `Nucleo-G071RB_STOP_Mode_UART_Wakeup.ioc` file to open it.
2. Click the `Clock Configuration` tab.
3. Near the right side of the diagram, find the `USART2 Clock Mux` and verify `HSI` is selected. 
4. If nothing needs to be changed, then you can close the IOC file.
5. If something was changed, then do a `Alt + K` to generate code.

![Image](https://github.com/user-attachments/assets/44b3477e-1188-4bd4-b7c4-7dc969db2d3d)


***

#### Project Files description
| File | Description |
| --- | --- |
| `PollingRoutine.c/h` | This has most of the code which is called from the main while loop. This was to avoid having a bunch of code mixed with ST's code to make it less cluttered. 
| `RingBuffer.c/h` | This is a helper to point to the queue buffer and DMA data buffer.
| `UART_DMA_Idle_Circular_Drv_STM32.c/h` | This is the UART DMA queue message buffer driver. This also buffers the DMA data in a larger circular buffer which complements the DMA circular buffer. 
| `TimerCallback.c/h` | If you want more information, you can see this video on how useful this [TimerCallback](https://www.youtube.com/watch?v=o0qhmXR5LD0) can be
| `IRQ_Handler.c` | This has the `HAL_UARTEx_RxEventCallback` and `HAL_UART_TxCpltCallback` callbacks.
| `ErrorStatus.c/h` | This is used to report any errors with short description
| `StringManip.c/h` | Removes spaces and lower case strings.
| `stm32g0xx_it.c` | There is a call from the `SysTick_Handler` to `TimerCallbackTick`. Without this call, the LED won't blink!


#### Docklight sequence file
I've included a Docklight file that has a handful of commands that works with this project.
1. In Docklight, do `File>Open Project` and select the `STM32_STOP_Mode.ptp` file that's included in the project's root directory.
2. Select from the menu `Tools>Project Settings`. Select the COM port that the NUCLEO-G071RB comes up as. You should see something like `STMicroelectonics STLink Virtual COM Port` with the actual COM port preceding it.
3. The rest should be default `115200, None, 8, 1`

| Command | Description |
| --- | --- |
| `version` | retrieves a FW version
| `stop mode` | the STM32 will enter STOP Mode in 1 second
| `blink rate:x` | changes the blinking rate of the LED. Value used is in ms

1. Pressing `version` button should return a version string.
2. The 3 different `blink rate` buttons will change the blinking rate of the LED. Try it.
3. Pressing the `stop mode` will will return `OK` and 1 second later the STM32 will be put into STOP mode. You should see the LED stop blinking and may be in the `Off` or `On` state. 
4. Pressing `version` or a `blink rate` will wake up the STM32 and the `HAL_UARTEx_RxEventCallback` callback will copy the string command into a queue which will be parsed in the polling routine. 