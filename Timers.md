# Que son los timers?
Los timers ayudan a contar eventos, delays (tiempo que el micro no hace "nada"), medir tiempo

Como los temporizadores de cocina estos basicamente son contadores que cada pulso aumentan o reducen su valor

![image](https://github.com/user-attachments/assets/3e098f76-a433-44b4-bea3-75d8e8598370)
![image](https://github.com/user-attachments/assets/59641797-58c3-46c4-a6e4-3eb97e9c45b5)

Literalmente un reloj jajaja

# Elementos de los timers

## System tick timer

El reloj mama, papa, abuelo, el principal contador de todos 
Formalmente: Permite que el sistema inicie una acción de forma periódica. Esta acción se realiza internamente a un ritmo fijo sin señal externa.

![image](https://github.com/user-attachments/assets/15eb3ef6-1de8-4c5c-923c-90a6214ed496)
$System Clock Frequency \div StreLoadMax = Counter Frequency$

$Segundos * System Clock Frequency = Periodo en segundos$

## Prescaler

Supongamos que 75 gigahertz es demasiado para un led, si queremos evitar que reviente (literalmente) los micros vienen con un divisor llamado prescaler, formalmente: Actúa como un divisor de frecuencia que reduce la frecuencia del reloj de entrada al temporizador.

![image](https://github.com/user-attachments/assets/4cb4b4f7-c0f3-48c3-9dc2-a827ad77f2e1)

![image](https://github.com/user-attachments/assets/947c900b-5782-4387-9e32-b8144734ff35)




