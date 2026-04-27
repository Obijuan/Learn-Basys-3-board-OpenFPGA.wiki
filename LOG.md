# Introducción

Para el curso que estoy haciendo sobre procesaores RISC-V en FPGA (HADES-V), se utiliza la placa [Basys-3](https://digilent.com/reference/programmable-logic/basys-3/start?srsltid=AfmBOopm2s6e-PT00emG_DCzj06FlZ6-VP3BdduoA-c7_8ic5gSE5jEC)  

Mi intención es poner en marcha esta placa, así como el procesador HADES-V, utilizando únicamente herramientas libres

# Viernes, 24-Abril-2026

Hoy he recibido mi placa Basys-3. Al final me he comprado una, en vez de utilizar las que hay disponibles en la Uni. Me gusta tener mis propias placas para poder disponer de ellas cuando quiera, sin tener que pedirlas ni dar explicaciones

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-24-img01-bays3.png)  

He encontrado este repositorio: https://github.com/openXC7/demo-projects/tree/main/blinky-digilent-basys-3
En él hay un ejemplo para la placa Basys-3. Así que el primer paso es clonarlo y probarlo!

La síntesis con yosys ha funcionado, la estoy haciendo así (a través de apio):

```bash
apio raw -- yosys -p "synth_xilinx -flatten -abc9  \
              -arch xc7 -top blinky; write_json blinky.json" \
              blinky.v
```

Para el siguiente comando necesito pypy3. Se puede instalar con: `sudo snap install pypy3 --classic`  

Este es el error que sale:

```bash
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$ make
pypy3 /snap/openxc7/current/opt/nextpnr-xilinx/python/bbaexport.py --device xc7a35tcpg236-1 --bba xc7a35tcpg236.bba
/snap/pypy3/136/bin/pypy3: can't open file /snap/openxc7/current/opt/nextpnr-xilinx/python/bbaexport.py: [Errno 2] No such file or directory
make: *** [../openXC7.mk:41: ../chipdb//xc7a35tcpg236.bin] Error 2
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$ 
```

Parece que es un script python que viene con nextpnr-xilinx. Pero el nextpnr-xilinx NO está instalado en apio. Voy a ver si está en las oss-cad-suite... ups... no está... la trama se complica

El proyecto es openXC7: https://github.com/openXC7

Voy a buscar información ahí, a ver si tengo que compilarlo o ya hay algo empaquetado

Parece que hay un paquete snap:  https://github.com/openXC7/openXC7-snap

De momento lo he instalado con 
```
obijuan@JANEL:~/Downloads$ sudo snap install --dangerous --classic openxc7_0.8.2_amd64.snap 
openxc7 0.8.2 installed
```
Se ha instalado en `/snap/openxc7/`

El make ha avanzado un poco, hasta el siguiente error:

```bash
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$ make
pypy3 /snap/openxc7/current/opt/nextpnr-xilinx/python/bbaexport.py --device xc7a35tcpg236-1 --bba xc7a35tcpg236.bba
Exporting tile and site type data...
Exporting nodes...
Exporting tile and site instances...
bbasm -l xc7a35tcpg236.bba ../chipdb//xc7a35tcpg236.bin
make: bbasm: No such file or directory
make: *** [../openXC7.mk:42: ../chipdb//xc7a35tcpg236.bin] Error 127
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$
```

Lo que falta es el comando `bbasm`, que no se lo que es...
¡Bien!. Está dentro de openxc7, y se ejecuta con openxc7.bbasm

Así es como queda la salida del make:

```bash
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$ make
pypy3 /snap/openxc7/current/opt/nextpnr-xilinx/python/bbaexport.py --device xc7a35tcpg236-1 --bba xc7a35tcpg236.bba
Exporting tile and site type data...
Exporting nodes...
Exporting tile and site instances...
openxc7.bbasm -l xc7a35tcpg236.bba ../chipdb//xc7a35tcpg236.bin
rm -f xc7a35tcpg236.bba
nextpnr-xilinx --chipdb ../chipdb//xc7a35tcpg236.bin --xdc blinky.xdc --json blinky.json --fasm blinky.fasm  
make: nextpnr-xilinx: No such file or directory
make: *** [../openXC7.mk:46: blinky.fasm] Error 127
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$
```

ya se ha generado el bitstream!!! Sólo he tenido que poner el prefijo openxc7 delante. Estos son los ficheros que aparecen tras ejecutar make:

```bash
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$ ls
blinky.bit   blinky.frames  blinky.v    Makefile
blinky.fasm  blinky.json    blinky.xdc
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$
```

Ahí está el flamante blinky.bit!!!

Para programarlo hay que ejecutar `make program`:

```bash
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$ make program
apio raw -- openFPGALoader --board basys3 --bitstream blinky.bit
empty
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Open file DONE
Parse file DONE
load program
Load SRAM: [==================================================] 100.00%
Done
Shift IR 35
ir: 1 isc_done 1 isc_ena 0 init 1 done 1
(apio) obijuan@JANEL:~/Develop/demo-projects/blinky-digilent-basys-3$ 
```

¡¡FUNCIONA!! Ya está el led parpadeando! Sintetizado en una Xilinx sólo con herramientas libres!!!!!!! Brutal!!!!! Qué gran avance!!!

# Sábado, 25-Abril-2026

Para evitar un warning en la generación del bitstream hay que instalar la versión 7 de la libffi (la que viene es la 8)

```bash
wget http://es.archive.ubuntu.com/ubuntu/pool/main/libf/libffi/libffi7_3.3-4_amd64.deb
sudo dpkg -i libffi7_3.3-4_amd64.deb
```

Esta no reemplaza a la anterior, todo sigue funcionando, pero siguen saliendo otros warnings... no parecen importantes, así que en el script de construcción los voy a desviar a `/dev/null`

## ledon

Este es el ejemplo más sencillo posible, que solo enciende el LED0 de la Basys3

* **Fichero**: ledon.v

```verilog
`default_nettype none   

//-- Ejemplo basico para encender un led
module ledon (
    output wire led
);

    //-- Encender led!
    assign led = 1'b1;

endmodule
```

Este es el fichero de **restricciones**. Tiene la extensión .xdc (Xilinx design constraits)

* **Fichero**: ledon.xdc

```xdc
set_property LOC U16 [get_ports led]
set_property IOSTANDARD LVCMOS33 [get_ports {led}]
```

Para generar el bitstream he creado el script `buils.sh`. Esto es lo que sale al ejecutarlo:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$ ./build.sh 

➡️  Sintetizando...
➡️  Rutando...
Warning: No clocks found in design
Warning: No clocks found in design
2 warnings, 0 errors
➡️  Generando bitstream...
/snap/openxc7/current/usr/lib/python3/dist-packages/fasm/parser/__init__.py:30: RuntimeWarning: Unable to import fast Antlr4 parser implementation.
  ImportError: cannot import name 'antlr_to_tuple' from partially initialized module 'fasm.parser' (most likely due to a circular import) (/snap/openxc7/current/usr/lib/python3/dist-packages/fasm/parser/__init__.py)

  Falling back to the much slower pure Python textX based parser
  implementation.

  Getting the faster antlr parser can normally be done by installing the
  required dependencies and then reinstalling the fasm package with:
    pip uninstall
    pip install -v fasm

  warn(
➡️  Comprimiendo...
✅ OK!

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$
```

En la generación del bitstream aparece un warning que no afecta a la generación del bitstream, sino a las herramientas para hacerlo. Como no encuentra una determinada biblioteca, usa otra más lenta, pero el bitstream se genera

Para que no moleste el mensaje lo he desviado al `/dev/null`. Cuando todo va ok esto es lo que sale:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$ ./build.sh 

➡️  Sintetizando...
➡️  Rutando...
Warning: No clocks found in design
Warning: No clocks found in design
2 warnings, 0 errors
➡️  Generando bitstream...
➡️  Comprimiendo...
✅ OK!

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$
```

Para cargar el bitstream usamos este comando:

```bash
apio raw -- openFPGALoader --board basys3 --bitstream ledon.bit
```

Lo he metido en el script `upload.sh`

Este es el resultado cuando se carga:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$ ./upload.sh 
empty
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Open file DONE
Parse file DONE
load program
Load SRAM: [==================================================] 100.00%
Done
Shift IR 35
ir: 1 isc_done 1 isc_ena 0 init 1 done 1
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$
```

Nos fijamos que se carga en la SRAM. ¿Cómo puedo hacer para que se guarde en la flash?

Lo tengo!!! Vaaamos!!!!!!! Este es el comando:

```bash
apio raw -- openFPGALoader --board basys3 --write-flash ledon.bit
```

Una vez grabado en la flash, cuando la placa se apaga y se vuelve a enceder, se carga el bitstream desde la flash. PERO tarda unos segundos, por lo que da la sensación de que está muerto. Hay que esperar a que el led `DONE` se encienda y CHAAAAAAN!! se enciende el LED0

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-25-img01-ledon.png)  

## Ledon2: Encender 2 LEDs

El objetivo es pasar de 1 bit a un bus (en este caso de 2 bits), para aprender cómo se ponen buses en los ficheros .xdc

* **Fichero**: ledon2.s

```verilog
`default_nettype none   

//-- Encender dos leds
module ledon2 (
    output wire [1:0] leds
);

    //-- Encender los dos leds
    assign leds = 2'b11;

endmodule
```

El nuevo fichero de restricciones es el siguiente:

* **Fichero**: ledon2.xdc

```xdc
//-- Placa Basys3

//-- LEDs
set_property -dict { PACKAGE_PIN U16  IOSTANDARD LVCMOS33 } [get_ports {leds[0]}]
set_property -dict { PACKAGE_PIN E19  IOSTANDARD LVCMOS33 } [get_ports {leds[1]}]
```
Este es el resultado. Se encienden los dos leds!!

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-25-img02-ledon2.png)  

## led8_value

En este ejemplo se envía un valor de 8 bits a los LEDs (0xAA). La idea es tener controlador el fichero .xdc para que funcione con 8 leds, y poder así mostrar valores en binario (para depuración)

* **Fichero**: led8_value.v

```verilog
`default_nettype none   

//-- Mostrar un numero de 8 bits en los leds
module led8_value (
    output wire [7:0] leds
);

    localparam [7:0] VALUE = 8'hAA;

    //-- Mostrar numero en los leds
    assign leds = VALUE;

endmodule
```

Fichero de restricciones:

* **Fichero**: led8_value.xdc

```xdc
//-- Placa Basys3

//-- LEDs
set_property -dict { PACKAGE_PIN U16   IOSTANDARD LVCMOS33 } [get_ports {leds[0]}]
set_property -dict { PACKAGE_PIN E19   IOSTANDARD LVCMOS33 } [get_ports {leds[1]}]
set_property -dict { PACKAGE_PIN U19   IOSTANDARD LVCMOS33 } [get_ports {leds[2]}]
set_property -dict { PACKAGE_PIN V19   IOSTANDARD LVCMOS33 } [get_ports {leds[3]}]
set_property -dict { PACKAGE_PIN W18   IOSTANDARD LVCMOS33 } [get_ports {leds[4]}]
set_property -dict { PACKAGE_PIN U15   IOSTANDARD LVCMOS33 } [get_ports {leds[5]}]
set_property -dict { PACKAGE_PIN U14   IOSTANDARD LVCMOS33 } [get_ports {leds[6]}]
set_property -dict { PACKAGE_PIN V14   IOSTANDARD LVCMOS33 } [get_ports {leds[7]}]
set_property -dict { PACKAGE_PIN V13   IOSTANDARD LVCMOS33 } [get_ports {leds[8]}]
```

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-25-img03-led8_value.png)  

# Lunes, 27-Abril-2026

Este fin de semena he avanzado mucho con los diseños. He hecho circuitos para manejar los LEDs, los pulsadores, los switches, los displays de 7 segmentos y la VGA. Voy a re-hacer los ejemplos anteriores con los nuevos scripts de sintesis

## leds16

Mostrar un número de 16 bits en los leds

🚧 TODO 🚧

# TODO
* leds16
* Blinky (pausa)
* ledseq2: secuencia en los leds (2 estados)
* ledseq4: Secuencia de 4 estados
* led_walking: Desplazamiento del led hacia la izquierda
* led_cylon: Secuencia del coche fantástico
* led-button (1 boton)
* leds-buttons (mapeo de todos los pulsadores)
* toggle-led --> Encender/apagar un led con el pulsador (sync + antirrebotes)
* toggle-leds --> Lo mismo pero con 5 leds
* button_count --> Contador de pulsaciones (sin rebotes)
* move-particle --> Mover un led de izquierda-derecha con los pulsadores (este-oeste)
* switch-led --> Mapeo de un switch en el led
* switches-leds --> Mapeo de todos los switches en los leds
* switches-leds: Mostrar los switches en los leds
* disp0-lamp-test: Encender todos los segmentos de un display
* disp0-bcd: Mostrar un digito bcd en display 0
* disp0-counter-manual: Contador manual en display 0 (de un digito)
* disp2-lamp-test: Encender todos los segmentos de los displays 0 y 1
* disp2-counter-manual: Contador manual de 2 digitos
* disp2-chrono2: Cronometro de 2 digitos
* disp4-lamp-test
* disp4-chrono4: Cronometro de 4 digitos
* disp4-seq: Secuencia de animación en los leds...
* whisbone-leds: Probar el periférico wishbone en los leds

