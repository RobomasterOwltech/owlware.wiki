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

## AutoReloadPeriod

Como sabe el micro que ya llego a cierto tiempo y necesita resetear su estado? necesitaremos un autoreload period Formalmente es valor que se carga automáticamente en el contador después de alcanzar un límite predefinido. 
![image](https://github.com/user-attachments/assets/631b1063-b5bf-4585-a8eb-a673d7287496)


## PWM
Tenemos un valor fijo de voltaje, suponga usted de 3V como podriamos hacer que un led tenga diferentes niveles de brillos? Una genial idea que no se a quien se le ocurrio fue dividir la salida del voltaje del micro, es decir si podemos controlar que de un pulso solo 10% este prendido tendriamos un brillo bajo, esto se le conoce PWM mejor conocido como Pulse Width Modulation, basicamente modificamos el porcentaje de señal mandada por un pulso para regular la potencia de un micro.

![image](https://github.com/user-attachments/assets/c63ce496-9a8c-4a53-9a5e-9b50177c929d)




