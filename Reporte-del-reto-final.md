###  Integrantes del equipo: Fredy Yahir Canseco Santos (A01735589) - Daniel Ruán Aguilar (A01731921) 

## Introducción: 

El bloque de: Diseño con lógica programable tiene como objetivo el diseñar un sistema ciberfísico, que puede ser definido como una combinación de software (ciber) y hardware que incluye dispositivos electrónicos configurables (FPGAs, Microcontroladores, Procesadores Digitales de Señales, etc.), que están conectados al mundo real a través de sensores y actuadores que además de estar conectados entre ellos, también pueden interactuar con un usuario o a otros sistemas como el internet.

En la siguiente publicación se describe la funcionalidad de la integración del reto final, que consta de una animación realizada en el entorno de processing, que mediante el protocolo de comunicación SPI y UART logra comunicar un periférico de salida (acelerómtero ADXL345) con el soft-core Picoblaze integrado en la tarjeta FPGA de Xilinx llamada "Arty", para así enviar los datos correspondientes a la computadora, y de la computadora al entorno de animación.


## Desarrollo: 

Comenzando con la elaboración del proyecto tuvimos que hacer un bosquejo de nuestro sistema, integrado mediante un diagrama de bloques (Observe la imágen de abajo), en los cuales se colocaron los componentes considerados como necesarios, tales como: el bloque de Picoblaze, el bloque del módulo UART, el bloque de módulo SPI, el bloque de registro de entrada y el bloque de multiplexor. 


![Diagrama de bloques](https://user-images.githubusercontent.com/100893800/158853794-1f24a041-ddab-4478-b5ee-a1426f47b523.png)


Una vez ya hecho el diagrama se procedió a hacer el proyecto en el entorno de Vivado, en dicho entorno de programación se cargaron los programas correspondientes (Los archivos se encuentran en el apartado de <Code> en este mismo repositorio de Git Hub) para la generación de nuestro "Top_Level" que al tratarse de un diseño de bloques es el bloque que mayor jerarquía posee. Posteriormente se declaró cada uno de los puertos necesarios dentro de nuestro "Top_Level" que pueden ser vistos en el fragmento de código de abajo.

```c 
   entity Top_Level is
     Port ( clk : in std_logic;
         rst : in std_logic;
         MISO : in std_logic;
         sclk : buffer std_logic; 
         ss_n : buffer std_logic_vector(0 downto 0);  
         MOSI : out std_logic;
         rx : in std_logic;
         tx : out std_logic );
   end Top_Level;

```


## Conclusión:

