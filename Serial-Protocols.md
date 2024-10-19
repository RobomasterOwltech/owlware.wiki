# Signal Types
## Analog vs Digital

| Analog | Digital | 
|--------|---------|
| Es como los números reales, pueden ser un entero, o fraccionales | Es una muestra de la analoga |
| Sus voltajes son de {-∞,+∞} | La escala se limita a lo que el chip puede procesar  |
| Continua | Tratan de representar de manera finita los valores analógicos |
| ![analogSig](https://github.com/user-attachments/assets/f41b16b6-59ff-49c2-a49a-7bfe8d0a4fc9) | ![digSignal](https://github.com/user-attachments/assets/94b4cdb0-e404-4675-845e-4720123fdbe5) | 


## Serial
* The value is encoded 
* The complete signal varies on the protocol 


| Good | Bad | 
|------|-----|
|![image](https://github.com/user-attachments/assets/a1064cc8-0511-4da4-84bb-d4f5e8e032f9) | ![image](https://github.com/user-attachments/assets/3dc5e35f-bacc-4c69-8cc6-57b1b9ee2191)|


--------
# OSI Model, and Network Layers

![image](https://github.com/user-attachments/assets/88a70216-cd8f-4738-b05c-d87c886763db)

**When working with embedded systems, we mainly work with the physical, data link**

## Physical

## Data link


--------
# Fetching types 

## Polling 

* Software implemented
* Continuously checks the value of the pin 
* The state changes on the loop/flag reading
* Can block the processor from doing other things
* Easy to set up 
![polling](https://github.com/user-attachments/assets/7cee618b-113a-4c54-b74a-30da2fe42b82)


## Interrupt 

* Hardware implemented 
* ISR - Interrupt Service Routine
* IRQ - Interrupt Request
* Try to not do something computationally complex

![image](https://github.com/user-attachments/assets/556af6a5-ba6a-4813-bcf2-523671ef6b44)
![supermeme_7h53_54](https://github.com/user-attachments/assets/f595be41-ba88-40f6-8010-f84815d51667)


## DMA - Direct Memory Access
* Can handle data transfers without the processor intervention.
* Needs special hardware
* Peripheral to memory or Memory to peripheral
* Typically uses interrupts to notify when transfer has started/completed 

![image](https://github.com/user-attachments/assets/7f5488b7-eaa1-47c5-b926-d23dfe6e38b5)

https://wiki.st.com/stm32mcu/wiki/Getting_started_with_DMA

# Packages 

![image](https://github.com/user-attachments/assets/ebf27c74-8cb9-4adb-b642-9eb49d64d349)


# SBUS - signal inverted

# References 
* https://embetronicx.com/tutorials/microcontrollers/stm32/stm32-dma-tutorial-part-1/
* https://digilent.com/blog/interrupts-vs-polling-whats-the-dif-interrupt-ference/
* https://forum.allaboutcircuits.com/threads/difference-between-polling-dma-and-interrupt.152493/
