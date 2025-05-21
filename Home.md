## Welcome to the Nucleo-G071RB_STOP_Mode_UART_Wakeup wiki!

This project will show you how to use HAL_UARTEx_ReceiveToIdle_DMA to receive variable length commands and to queue each message for parsing in the polling routine. This will also show you how to configure the USART prior to entering STOP Mode, in order for the USART to wake up the STM32 when a new command is being received.


#### Changing USART2 Clock selection
By default, the `PCLK` is used for the clock source. In order for the STM32 to wake up from STOP Mode using USART interrupt, you must use `HSI` as the clock source.

![Image](https://github.com/user-attachments/assets/44b3477e-1188-4bd4-b7c4-7dc969db2d3d)

#### Docklight sequence file
I've included a Docklight file that has a handful of commands.

| Command | Description |
| --- | --- |
| `version` | retrieves a FW version
| `stop mode` | the STM32 will enter STOP Mode in 1 second
| `blink rate:x` | changes the blinking rate of the LED. Value used is in ms