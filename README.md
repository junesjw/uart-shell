# STM32 UART shell

A small serial console for the NUCLEO-F103RB. Use a terminal to inspect a pin or sample an ADC channel while the firmware is running.

## Try it

```sh
git clone https://github.com/junesjw/uart-shell.git
cd uart-shell
```

Import the project into STM32CubeIDE, build it and flash the board. Open the serial port connected to USART2 at **115200 baud, 8N1, no flow control**. Set the terminal to send a carriage return (CR) when you press Enter.

Start with these read-only commands.

```text
help
get_info
```

The version response in this build is `STM32 UART Shell v1.0`.

## Where to look

[Core/Src/main.c](Core/Src/main.c) receives a line over UART and dispatches each command. [Core/Src/usart.c](Core/Src/usart.c) sets the serial parameters. Check [Core/Src/gpio.c](Core/Src/gpio.c) and your wiring before changing any output.

| Command | Purpose |
| --- | --- |
| `help`, `clear`, `get_info` | List commands, clear the screen or print the shell version |
| `get_pin <pin>` | Read a configured GPIO pin |
| `set_pin <pin> <0 or 1>`, `toggle_pin <pin>` | Change a configured output |
| `read_adc <channel>` | Read a sample from ADC1 |
| `start_timer <period>`, `stop_timer` | Set the TIM2 reload period in timer ticks or stop the timer |

## Scope

This is a bench project. The pin parser currently reads a single digit after `PA`. It does not configure the pin mode or check your wiring. Timer duration depends on the peripheral clock and prescaler.

## License

This project is licensed under the MIT License.
