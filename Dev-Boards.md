# Development Board Type C

## Quick resume:

* More about the [DevBoardC](resumen.md)
* ARM Chip: STM32F407. Similar to: Cortex™-M4 core.
* STMicrochips product information: https://www.st.com/en/microcontrollers-microprocessors/stm32f407-417.html
* **UserProgram.bin** was downloaded from RM official Site, By the name of *RoboMaster Development Board Type C Factory Program*.

    Note: There is a difference in uploading code and updating firmware for the DevBoard. Firmware is more like a a BIOS, it's a bootloader, the actual robot code is an application. 

## Update Board:
1. Download the User guide and read it. It's pretty helpful.
2. Download DfuSe USB from STM32. You can find it [here](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-programmers/stsw-stm32080.html?dl=u9SLTofB1p7OIsW9qyZu%2FA%3D%3D%2CeH28sFQA%2FrE7QayUKkzVBw4Un7FTyVFK%2Fnmd%2FML9SPP74GCo5eiPuKlnpuXTKIv69qqJySdETGnCyspixwSEQiEPdfLHv6VFDG0igHAacd8J5ld6Eji0IpOP3wCb0z7iJQO7uhKfPkzbJ0OvptJJyZsPJLDI%2FFUij8%2FU8FDXcf%2BXsyvYPwGXOu1DybE6FHlPjHRor%2BiycZ42%2B3hsHbAJ%2FkG0wTCj036eejMbDAUoOJiHfi21IQQa55vk2oywk4HEP24GePnP0iNr49QDWTNdIwxJ1dxp2HSJoWcUvn6FjX367ooRhr9Ens3Zy%2F5r1Bg1WJHPg6NilYwjJQ%2BNbdIZTw%3D%3D&uid=ga/fV0anQlqN73qmgbyCGh/D3B5p1C2X)
    * DFU will allow you to update the board's firmware. However, we didn't, since we needed a value in the memory to write the program. 
    * To know the version and product's info, connect to STM32CubeProgrammer.

3. Go to RM site
    * Look for your Devboard's site
    * Click on downloads
    * Download the factory program

4. With the help of a jumper, put the board on DFU mode
    * Check remaining instructions at manual.


## Upload code to the board

### Materials:

<img src="img/materials.jpeg"
     alt="Materials" />

* DevBoard
* ST-LINK/J-LINK debugger: 
    * It was recommended to use this one: https://www.amazon.com/-/es/gp/product/B07SFGSSG8/ref=ox_sc_act_title_1?smid=A2K5DI8VX12AN1&psc=1 
* SWD -> 4 pin cable
* Jumper
* USB cable (Micro/C)

Once you have all of the avobe, you can follow one of the two versions for uploading code.
* [Free](../../UpdloadCode_ARMToolChain.md)
* [uKeil](../../UpdloadCode_ARMToolChain.md)


#### Dependencies

* C/C++ compiler, depends on your OS.
    * Windows:
      * Install [mingw-w64](https://sourceforge.net/projects/mingw-w64/) paramerters from installer: https://stackoverflow.com/questions/29947302/meaning-of-options-in-mingw-w64-installer
      * Linux: 
* Arm Toolchain Compiler. [Download](https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/gnu-rm/downloads)
  
    * It's of my understanding that MDK-ARM V# downloads it, along with µKeil IDE.

* ST-LINK drivers (for the stick) and eventually upload code to the card
    * [Download](https://www.st.com/content/st_com/en/products/development-tools/software-development-tools/stm32-software-development-tools/stm32-utilities/stsw-link009.html?dl=U97wBPSuADPfvMbPmuPsgw%3D%3D%2Cpd4ctPjSTT%2FAQPd%2F1pTlnwB3h2%2BlWZJDglm0HPZSiwunBLHVBumTakYkDUJ7Q9Q59Bw%2BzkSTGKWdA7qTJtk9AO4cjRsJ3M7%2FEDPgz7sVre%2BE54%2BufDBAlAxhJJx0tfepas2OE0uq88vw9QZziJwSO5G9cXkdF3O6hzXscGvNn3t4O14%2BRWXd22Y6QM8DqILCDz%2FXAU4rTalknePsNbd748yivGyfG24cKIU8yzAKZDHjPl19v1YbzaTc6J4ys5mG4fF%2FF2jNt4I8KvQNog0eYOD2%2BmCxTfaYR1QyoJK30HtgMdB5Ia3UA4LcBAonpRIr&uid=ga/fV0anQlqN73qmgbyCGh/D3B5p1C2X)

* STM32CubeProgrammer
* STM32CubeMX aka STM32IDE (Can save you a lot of time when installing packages, as any good IDE, it provides a GUI for configuring pins, communication protocols and more) Mainly for STM32 boards

* Make sure the ST-Link/J-Link firmware is updated  (USB stick or box). 
    * Check for configuration settings: https://www.st.com/resource/en/user_manual/cd00262073-stm32-stlink-utility-software-description-stmicroelectronics.pdf
    * You'll probably get "DEV_USB_COMM_ERR" if not done
    * To update the firmware:
        * Make sure you have the latest drivers from ST-Link installed
        * Open STM32CubeProgrammer
        * Connect USB stick
        * Select ST-Link on the right panel
        * Click on update firmware
        * Don't worry if at the end, device connetion gets lost. It worked just fine to me :D
    * You'll now it's ready once you get the same result from connecting the board with a USB cable or through the debugger
<img src="img/cap4.png"
     alt="STM32CubeProgrammer view" />

* Firmware Package: TODO: research

# Resumen de como sirve el DevBoard tipo C

![img](img/boardimgtypec.png "Imagen del devboard")

### Tiene las siguientes conecciones (que considero importante):

1. `Power in`, tiene que venir del referee system, es el que esta grande (24 Volts)
1. `Power out` Son los que estan a un lado del power in, son 3, y don 24V, tambien hay uno de 5V abajo.
1. Los `pines` que estan a un lado del powerport, son pines que puedes tener como costum I/O
1. 7 `PWM`
1. `USB` para conectar perifericos
1. `SWD`, para actualizar firmware
1. Tiene 2 puertos de `CAN`, aunque parezcan 4, para que tengamos un ligar donde cerrar el CAN
1. Donde dice RST es para reiniciar el board
1. El boton `KEY` es para hacer costumizarion
1. En la parte de atras, tiene puerto para camara
1. RGB LED que podemos usar para lo que queramos

Guias bajo `Embedded Systems/DevBoards/Type C/RoboMaster Development Board Type C Schematic Diagram & Symbol Diagram` o en https://www.robomaster.com/en-US/products/components/general/development-board-type-c#downloads junto a FAQ

Deje el default program que proporciona Robomaster en la misma carpeta, se llama `user_program.bin`. Ese lo podemos usar para primeros auxilios y su primer flasheo. Si lo actualizan, estaran disponibles en la pg web anterior.

# CAN

El board tiene 2 tipos distintos de puertos CAN, uno es de 2 pines, y el otro es de 4, solo se usa uno

# Debugging y extras chidos

## RGB LED, boton costumizable y pines IO

### Pines

En el board, vienen 8 pines que se pueden usar para cosas diversas, recomiendan usar "for connecting an IIC or SPI device"

Los pines son estos:

1|2|3|4|5|6|7|8
:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:
SPI2_CS|GND|SPI2_CLK|3.3V|SPI2_MOSI|I2C2_SCL|SPI2_MISO|I2C2_SDA



El LED se encuentra en los pines PH10 (Blue),
PH11 (Green), and PH12 (Red). HIGH es prendido, LOW es apagado.


## Buzzer

El board tiene un buzzer interno, que se puede controlar por PWM. 

Creo que esta en `TIM4_CH3`

## Deteccion interna de voltaje

Se puede detectar internamente el nivel de voltaje que entra, checar el User Manual para mas info

## Giroscopio y Magnometro

El board tienen un Giroscopio de 6 axises (2 en cada direccion) y un sensor de tempetarura con un calentador electrico para su mejor operacion encontrados en puertos TIM10_CH1 (corresponding IO is PF6) of the STM32. 

Adicionalmente, el Magnometo contiene 3 direcciones (xyz) para detectar cambio en movimiento, encontrado en puerto STM32 and IST8310 (lo que sea que signifique)
