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

## Ledon

Ahora estoy utilizando como fichero de restricciones `basys3.xdc`, que lo he creado con los ejemplos avanzados, y que está super probado. Incluye las restricciones para los LEDs, pulsadores, switches, Display de 7 segmentos y VGA. Todavía me faltan recursos que incluiré más adelante

* **Fichero**: basys3.xdc

```xdc
#-- Placa Basys3

#-- Reloj del sistema
set_property -dict { PACKAGE_PIN W5    IOSTANDARD LVCMOS33 } [get_ports {clk}]

#-- LEDs
set_property -dict { PACKAGE_PIN U16   IOSTANDARD LVCMOS33 } [get_ports {leds[0]}]
set_property -dict { PACKAGE_PIN E19   IOSTANDARD LVCMOS33 } [get_ports {leds[1]}]
set_property -dict { PACKAGE_PIN U19   IOSTANDARD LVCMOS33 } [get_ports {leds[2]}]
set_property -dict { PACKAGE_PIN V19   IOSTANDARD LVCMOS33 } [get_ports {leds[3]}]
set_property -dict { PACKAGE_PIN W18   IOSTANDARD LVCMOS33 } [get_ports {leds[4]}]
set_property -dict { PACKAGE_PIN U15   IOSTANDARD LVCMOS33 } [get_ports {leds[5]}]
set_property -dict { PACKAGE_PIN U14   IOSTANDARD LVCMOS33 } [get_ports {leds[6]}]
set_property -dict { PACKAGE_PIN V14   IOSTANDARD LVCMOS33 } [get_ports {leds[7]}]
set_property -dict { PACKAGE_PIN V13   IOSTANDARD LVCMOS33 } [get_ports {leds[8]}]
set_property -dict { PACKAGE_PIN V3    IOSTANDARD LVCMOS33 } [get_ports {leds[9]}]
set_property -dict { PACKAGE_PIN W3    IOSTANDARD LVCMOS33 } [get_ports {leds[10]}]
set_property -dict { PACKAGE_PIN U3    IOSTANDARD LVCMOS33 } [get_ports {leds[11]}]
set_property -dict { PACKAGE_PIN P3    IOSTANDARD LVCMOS33 } [get_ports {leds[12]}]
set_property -dict { PACKAGE_PIN N3    IOSTANDARD LVCMOS33 } [get_ports {leds[13]}]
set_property -dict { PACKAGE_PIN P1    IOSTANDARD LVCMOS33 } [get_ports {leds[14]}]
set_property -dict { PACKAGE_PIN L1    IOSTANDARD LVCMOS33 } [get_ports {leds[15]}]

#------------- Botones
#-- Centro
set_property -dict { PACKAGE_PIN U18   IOSTANDARD LVCMOS33 } [get_ports {buttons[0]}]

#-- Arriba
set_property -dict { PACKAGE_PIN T18   IOSTANDARD LVCMOS33 } [get_ports {buttons[1]}]

#-- Izquierda
set_property -dict { PACKAGE_PIN W19   IOSTANDARD LVCMOS33 } [get_ports {buttons[2]}]

#-- Derecha
set_property -dict { PACKAGE_PIN T17   IOSTANDARD LVCMOS33 } [get_ports {buttons[3]}]

#-- Abajo
set_property -dict { PACKAGE_PIN U17   IOSTANDARD LVCMOS33 } [get_ports {buttons[4]}]

#------------ Switches
set_property -dict { PACKAGE_PIN V17   IOSTANDARD LVCMOS33 } [get_ports {switches[0]}]
set_property -dict { PACKAGE_PIN V16   IOSTANDARD LVCMOS33 } [get_ports {switches[1]}]
set_property -dict { PACKAGE_PIN W17   IOSTANDARD LVCMOS33 } [get_ports {switches[2]}]
set_property -dict { PACKAGE_PIN W16   IOSTANDARD LVCMOS33 } [get_ports {switches[3]}]
set_property -dict { PACKAGE_PIN W15   IOSTANDARD LVCMOS33 } [get_ports {switches[4]}]
set_property -dict { PACKAGE_PIN V15   IOSTANDARD LVCMOS33 } [get_ports {switches[5]}]
set_property -dict { PACKAGE_PIN W14   IOSTANDARD LVCMOS33 } [get_ports {switches[6]}]
set_property -dict { PACKAGE_PIN W13   IOSTANDARD LVCMOS33 } [get_ports {switches[7]}]
set_property -dict { PACKAGE_PIN V2    IOSTANDARD LVCMOS33 } [get_ports {switches[8]}]
set_property -dict { PACKAGE_PIN T3    IOSTANDARD LVCMOS33 } [get_ports {switches[9]}]
set_property -dict { PACKAGE_PIN T2    IOSTANDARD LVCMOS33 } [get_ports {switches[10]}]
set_property -dict { PACKAGE_PIN R3    IOSTANDARD LVCMOS33 } [get_ports {switches[11]}]
set_property -dict { PACKAGE_PIN W2    IOSTANDARD LVCMOS33 } [get_ports {switches[12]}]
set_property -dict { PACKAGE_PIN U1    IOSTANDARD LVCMOS33 } [get_ports {switches[13]}]
set_property -dict { PACKAGE_PIN T1    IOSTANDARD LVCMOS33 } [get_ports {switches[14]}]
set_property -dict { PACKAGE_PIN R2    IOSTANDARD LVCMOS33 } [get_ports {switches[15]}]

#------------ Displays de 7 segmentos

#-- Seleccion del display donde mostrar los segmentos
set_property -dict { PACKAGE_PIN U2   IOSTANDARD LVCMOS33 } [get_ports {display_sel[0]}]
set_property -dict { PACKAGE_PIN U4   IOSTANDARD LVCMOS33 } [get_ports {display_sel[1]}]
set_property -dict { PACKAGE_PIN V4   IOSTANDARD LVCMOS33 } [get_ports {display_sel[2]}]
set_property -dict { PACKAGE_PIN W4   IOSTANDARD LVCMOS33 } [get_ports {display_sel[3]}]

#-- Segmentos de los displays
set_property -dict { PACKAGE_PIN W7   IOSTANDARD LVCMOS33 } [get_ports {segments[0]}]
set_property -dict { PACKAGE_PIN W6   IOSTANDARD LVCMOS33 } [get_ports {segments[1]}]
set_property -dict { PACKAGE_PIN U8   IOSTANDARD LVCMOS33 } [get_ports {segments[2]}]
set_property -dict { PACKAGE_PIN V8   IOSTANDARD LVCMOS33 } [get_ports {segments[3]}]
set_property -dict { PACKAGE_PIN U5   IOSTANDARD LVCMOS33 } [get_ports {segments[4]}]
set_property -dict { PACKAGE_PIN V5   IOSTANDARD LVCMOS33 } [get_ports {segments[5]}]
set_property -dict { PACKAGE_PIN U7   IOSTANDARD LVCMOS33 } [get_ports {segments[6]}]
set_property -dict { PACKAGE_PIN V7   IOSTANDARD LVCMOS33 } [get_ports {segments[7]}]


#--------- VGA
set_property -dict { PACKAGE_PIN G19   IOSTANDARD LVCMOS33 } [get_ports {vga_red[0]}]
set_property -dict { PACKAGE_PIN H19   IOSTANDARD LVCMOS33 } [get_ports {vga_red[1]}]
set_property -dict { PACKAGE_PIN J19   IOSTANDARD LVCMOS33 } [get_ports {vga_red[2]}]
set_property -dict { PACKAGE_PIN N19   IOSTANDARD LVCMOS33 } [get_ports {vga_red[3]}]
set_property -dict { PACKAGE_PIN N18   IOSTANDARD LVCMOS33 } [get_ports {vga_blue[0]}]
set_property -dict { PACKAGE_PIN L18   IOSTANDARD LVCMOS33 } [get_ports {vga_blue[1]}]
set_property -dict { PACKAGE_PIN K18   IOSTANDARD LVCMOS33 } [get_ports {vga_blue[2]}]
set_property -dict { PACKAGE_PIN J18   IOSTANDARD LVCMOS33 } [get_ports {vga_blue[3]}]
set_property -dict { PACKAGE_PIN J17   IOSTANDARD LVCMOS33 } [get_ports {vga_green[0]}]
set_property -dict { PACKAGE_PIN H17   IOSTANDARD LVCMOS33 } [get_ports {vga_green[1]}]
set_property -dict { PACKAGE_PIN G17   IOSTANDARD LVCMOS33 } [get_ports {vga_green[2]}]
set_property -dict { PACKAGE_PIN D17   IOSTANDARD LVCMOS33 } [get_ports {vga_green[3]}]
set_property -dict { PACKAGE_PIN P19   IOSTANDARD LVCMOS33 } [get_ports {vga_hsync}]
set_property -dict { PACKAGE_PIN R19   IOSTANDARD LVCMOS33 } [get_ports {vga_vsync}]
```

El nuevo ejemplo "hola mundo" incluye los 15 leds en la entidad `top`, sin embargo sólo se activa el LED 15

* **Fichero**: ledon.v

```verilog
`default_nettype none   

//-- Ejemplo basico para encender un led
module ledon (

    //-- LEDs de la BASYS3
    output wire [15:0] leds
);

    //-- Encender led15!
    assign leds[15] = 1'b1;

endmodule
```

El script de construcción es un pelín más elaborado. Toma el nombre del ejemplo a partir del directorio actual, eliminado los 3 primeros caracteres. También se han eliminado las opciones para optimizar

* **Fichero**: build.sh

```bash
#!/usr/bin/env bash

#-- Colores
GREEN='\033[0;32m'
RED='\033[0;31m'
BLUE='\033[0;34m'
YELLOW='\033[1;33m'
RESET='\033[0m'  #-- Color por defecto

#-- Obtener el nombre del directorio actual,
#-- ${PWD##*/} elimina todo hasta la última barra diagonal
CURRENT_DIR=${PWD##*/}

#-- Obtener el nombre del ejemplo, eliminando los 3
#-- primeros caracteres
#-- La sintaxis ${variable:posicion} empieza a contar desde 0
NAME=${CURRENT_DIR:3}

#-- Dependencias
DEPS=""

#-- Path del nextpnr-xilinx
NEXTPNR_XILINX_DIR="/snap/openxc7/current/opt/nextpnr-xilinx"

#-- Path a la base de datos
PRJXRAY_DB_DIR=${NEXTPNR_XILINX_DIR}"/external/prjxray-db/artix7"

#-- Descripcion de la FPGA usada
PART=xc7a35tcpg236
PART1=$PART"-1"

#-- Indicar el nombre del ejemplo actual (sin extension)
echo -e "\n$YELLOW─────────────────────────────────"
echo -e "🟡 $YELLOW$NAME$RESET"
echo -e "$YELLOW─────────────────────────────────"$RESET

#------------------------------
#-- SINTESIS
#------------------------------
echo -e $BLUE"➡️  Sintetizando..."$RESET
apio raw -- yosys -p "synth_xilinx  \
              -arch xc7 -top $NAME; write_json $NAME.json" \
              $NAME.v $DEPS -q

if [ $? -ne 0 ]; then
    echo -e $RED"> Abortando...\n"$RESET
    exit 1
fi


#--------------------------------------
#-- RUTADO
#--------------------------------------
echo -e $BLUE"➡️  Rutando..."$RESET
openxc7.nextpnr-xilinx --chipdb ../chipdb/$PART.bin \
       --xdc basys3.xdc --json $NAME.json --fasm $NAME.fasm #-q

if [ $? -ne 0 ]; then
    echo -e $RED"> Abortando...\n"$RESET
    exit 1
fi

#--------------------------------------------
#-- GENERACION DEL BITSTREAM
#--------------------------------------------

#-- Generacion del bitstream
echo -e $BLUE"➡️  Generando bitstream..."$RESET
openxc7.fasm2frames --part $PART1 \
  --db-root $PRJXRAY_DB_DIR \
  $NAME.fasm > $NAME.frames 2> /dev/null

if [ $? -ne 0 ]; then
    echo -e $RED"> Abortando...\n"$RESET
    exit 1
fi

#------------------------------
#-- Compresion del Bitstream
#------------------------------
echo -e $BLUE"➡️  Comprimiendo..."
openxc7.xc7frames2bit --part_file $PRJXRAY_DB_DIR/$PART1/part.yaml \
  --part_name $PART1 --frm_file $NAME.frames \
  --output_file $NAME.bit

if [ $? -ne 0 ]; then
    echo -e $RED"> Abortando...\n"$RESET
    exit 1
fi

echo -e "$GREEN─────────────────────────────────"
echo -e $GREEN"✅ OK!"$RESET
echo -e "$GREEN─────────────────────────────────\n"$RESET
```

Para probar este "hola mundo" hay que hacer los siguiente

* Primero construimos el bitstream, ejecutando `./build.sh`:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$ ./build.sh 

─────────────────────────────────
🟡 ledon
─────────────────────────────────
➡️  Sintetizando...
Warning: Wire ledon.\leds [14] is used but has no driver.
Warning: Wire ledon.\leds [13] is used but has no driver.
Warning: Wire ledon.\leds [12] is used but has no driver.
Warning: Wire ledon.\leds [11] is used but has no driver.
Warning: Wire ledon.\leds [10] is used but has no driver.
Warning: Wire ledon.\leds [9] is used but has no driver.
Warning: Wire ledon.\leds [8] is used but has no driver.
Warning: Wire ledon.\leds [7] is used but has no driver.
Warning: Wire ledon.\leds [6] is used but has no driver.
Warning: Wire ledon.\leds [5] is used but has no driver.
Warning: Wire ledon.\leds [4] is used but has no driver.
Warning: Wire ledon.\leds [3] is used but has no driver.
Warning: Wire ledon.\leds [2] is used but has no driver.
Warning: Wire ledon.\leds [1] is used but has no driver.
Warning: Wire ledon.\leds [0] is used but has no driver.
➡️  Rutando...
Info: Packing constants..
Info: Inserting IO buffers..
Info:     IO port 'leds[0]' driven by OBUF '$iopadmap$ledon.leds'
Info:     IO port 'leds[1]' driven by OBUF '$iopadmap$ledon.leds_1'
Info:     IO port 'leds[10]' driven by OBUF '$iopadmap$ledon.leds_10'

[...]

Info: Routing complete.
Info: Router1 time 0.00s
Info: Checksum: 0x561bb4f7
Warning: No clocks found in design

Info: Running post-routing legalisation...
2 warnings, 0 errors
➡️  Generando bitstream...
➡️  Comprimiendo...
─────────────────────────────────
✅ OK!
─────────────────────────────────

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/01-led-on$
```

Lo cargamos en la FPGA con `./upload.sh`:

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

Los warnings iniciales son debidos a que estamos usando LED15, pero NO el resto (del 14 al 0) por lo que nos indica que no se están usando. Este warning se puede ignorar sin problemas

## Ledon2

Actualizado con los nuevos scripts y fichero de restricción

## Led8

Lo mismo. Scripts y fichero de restricciones actualizados

## Leds16

Mostrar un número de 16 bits en los leds

* **Fichero**: leds16.v

```verilog
`default_nettype none   

//-- Mostrar un numero de 16 bits en los leds
module leds16 (
    output wire [15:0] leds
);

    localparam [15:0] VALUE = 16'hF355;

    //-- Mostrar numero en los leds
    assign leds = VALUE;

endmodule
```

El número 0xF355 se ve en binario en los LEDs. Podemos mostrar números de 16 bits va a ser muy útil para depurar circuitos más adelante

Este es el resultado:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-27-img01-leds16.png)  

Se observa perfectamente el valor **0xF355** en los LEDs

## Blinky

El ejemplo clásico es hacer **parpadear un LED**. Para ello necesitamos la señal del reloj del sistema, clk,  que es de **100MHz**. Esta señal es muy rápida y si sea la aplicamos directamente al LED lo único que veremos es que está siempre encendido

Para hacer que parpadee hay que generar una señal cuadrada mucho más lenta. Esto lo conseguimos definiendo un contador de N bits. Con cada ciclo de reloj el contador se incrementa en una unidad. Por los pines de este contador obtenemos señales cuadradas cuyas frecuencias son menores la original. Si usamos el bit de menor peso, C0, obtenemos una frecuencia de 50 Mhz (División entre 2). Si usamos C1, 25Mhz (División entre 4). En general, para la salida CN obtenemos una señal de frecuencia $$\frac{100Mhz}{2^N}$$. Si usamos un contador de **25 bits**, obtenemos una señal de casi 3Hz, con un periodo aproximado de unos 300ms. Es señal es lo suficientemente lenta, y veremos cómo parpadea el LED

* **Fichero**: blinky.v

```verilog
`default_nettype none   

//-- Led parpadeante
module blinky (
    input clk,
    output wire [15:0] leds
);

    //-- Contador de 25 bits
    reg [24:0] counter;
    always @(posedge clk) begin
        counter <= counter + 1;
    end

    //-- Mostrar en el LED0 el bit de mayor peso del contador
    assign leds[0] = counter[24];

endmodule
```

En este vídeo de youtube se muestra en funcionamiento:


[![Click to see the youtube video](http://img.youtube.com/vi/tv-U6Ah-16Q/0.jpg)](https://www.youtube.com/watch?v=tv-U6Ah-16Q)  

# Martes, 28-Abril-2026

## Led_seq1

Reproducción de una secuencia en los LEDs. Se envían alternativamente los valores 0xAAAA y 0x5555

* **Fichero**: led_seq1.v

```verilog
`default_nettype none   

//-- Secuencia en los leds

module led_seq1 (
    input clk,
    output wire [15:0] leds
);

    //-- Contador de 25 bits
    reg [25:0] counter;
    always @(posedge clk) begin
        counter <= counter + 1;
    end

    //-- Multiplexor para mostrar los
    //-- estados de la secuencia
    assign leds = (counter[25]) ? 16'hAAAA : 16'h5555;

endmodule
```

[![Click to see the youtube video](http://img.youtube.com/vi/EiqBE5jNiFE/0.jpg)](https://www.youtube.com/watch?v=EiqBE5jNiFE)  

## Led_seq2

Segunda secuencia en los leds. En este caso es una secuencia de 4 estados: 0x000F, 0x00F0, 0x0F00, 0xF000

* **Fichero**:lLed_seq2.v

```verilog
`default_nettype none   

//-- Secuencia en los leds

module led_seq2 (
    input clk,
    output wire [15:0] leds
);

    //-- Contador
    reg [26:0] counter;
    always @(posedge clk) begin
        counter <= counter + 1;
    end

    //-- Numero de secuencia
    wire [1:0] seq_num;
    assign seq_num = counter[26:25];

    //-- Secuencia de 4 estados
    assign leds = 
        (seq_num == 2'b00) ? 16'h000F :
        (seq_num == 2'b01) ? 16'h00F0 :
        (seq_num == 2'b10) ? 16'h0F00 :
                             16'hF000;

endmodule
```

Este es el resultado. Vídeo de youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/Ex7clW95Lis/0.jpg)](https://www.youtube.com/watch?v=Ex7clW95Lis)  

## Led_walking

Generación de una secuencia en los LEDs utilizando un **registro de desplazamiento** de 16 bits

* **Fichero**: led_walking.v

```verilog
`default_nettype none   

//-- Desplazamiento de un led hacia la izquierda

module led_walking (
    input clk,
    output wire [15:0] leds
);

    //-- Bits del contador
    localparam N = 25;

    //-- Contador
    reg [N-1:0] counter;
    always @(posedge clk) begin
        if (counter[N-1])
            counter <= 0;
        else
            counter <= counter + 1;
    end

    //-- Señal que indica que el contador ha llegado a su 
    //-- valor maximo
    wire max;
    assign max = counter[N-1];

    //-- Registro de desplazamiento hacia la izquierda de 16 bits
    reg [15:0] shift_reg = 15'h1;
    always @(posedge clk) begin

        //-- Solo funciona en el tic que se alcanza
        //-- el valor maximo del contador
        if (max) begin
            shift_reg <= {shift_reg[14:0], shift_reg[15]};
        end
    end

    //-- Mostrar el registro de desplazamiento en los leds
    assign leds = shift_reg;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/DCwu1OM1TJ0/0.jpg)](https://www.youtube.com/watch?v=DCwu1OM1TJ0)  

## Led_cylon

La última secuencia, como no podía ser de otra manera, es la de los ojos de los Cylones, que también es la del coche fantástico (Knight rider). Se utiliza un registro de desplazamiento de izquierda-derecha

* **Fichero**: led_cylon.v

```verilog
`default_nettype none   

//-- Movimiento del led como un Cylon
//-- (o Coche fantastico, knight rider)

module led_cylon (
    input clk,
    output wire [15:0] leds
);

    //-- Bits del contador
    localparam N = 24;

    //-- Contador
    reg [N-1:0] counter;
    always @(posedge clk) begin
        if (counter[N-1])
            counter <= 0;
        else
            counter <= counter + 1;
    end

    //-- Señal que indica que el contador ha llegado a su 
    //-- valor maximo
    wire max;
    assign max = counter[N-1];

    //-- El led ha alcanzado el tope izquierdo
    wire left_end;
    assign left_end = shift_reg[15];

    //-- El led ha alcanzado el tope derecho
    wire right_end;
    assign right_end = shift_reg[0];

    //-- Biestable que indica el sentido actual
    reg sentido = 1; //-- Arrancamos yendo hacia la izquierda
    always @(posedge clk) begin

        //-- Cambio de sentido a la derecha
        if (sentido == 1 && left_end)
            sentido <= 0;
        else if (sentido == 0 && right_end)
            sentido <= 1;
    end

    //-- Registro de desplazamiento izquierda-derecha
    reg [15:0] shift_reg = 15'h1;
    always @(posedge clk) begin

        //-- Solo funciona en el tic que se alcanza
        //-- el valor maximo del contador
        if (max) begin

            //-- Segun el sentido se desplaza hacia un lado
            //-- o hacia otro
            if (sentido == 1)  //-- Sentido: Izquierda
                shift_reg <= {shift_reg[14:0], 1'b0};
            else //-- sentido: derecha
                shift_reg <= {1'b0, shift_reg[15:1]};
        end
    end

    //-- Mostrar el registro de desplazamiento en los leds
    assign leds = shift_reg;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/m0v1srof1w4/0.jpg)](https://www.youtube.com/watch?v=m0v1srof1w4)  

## Led_button

Vamos a poner en marcha los botones. La placa Basys3 tiene en total 5 pulsadores, colocados en forma de estrella. En este ejemplo se prueba el botón central: su estado se envía al LED15

El circuito es un simple cable que une el botón con el LED. No hay sincronizadores ni antirrebotes. Sólo un cable

* **Fichero**: led_button.v

```verilog
`default_nettype none   

//-- Mostrar el estado de un pulsador en un led
//-- El boton central se muestra en el LED 15

module led_button (
    input wire [4:0] buttons,
    output wire [15:0] leds,
);

assign leds[15] = buttons[0];

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/cicsKDq2Wz8/0.jpg)](https://www.youtube.com/watch?v=cicsKDq2Wz8)  

## Leds_buttons

En este ejemplo se muestran en los 5 leds de mayor peso el estado de los 5 botones

* **Fichero**: leds_buttons.v

```verilog
`default_nettype none   

//-- Mostrar el estado los 5 pulsadores en
//-- 5 LEDs de mayor peso

module leds_buttons (
    input wire [4:0] buttons, 
    output wire [15:0] leds
);

//-- Sacar los botones por los leds
assign leds[15:11] = buttons;


//-- BUG!
//-- Si se asignan valores a los leds restantes
//-- se obtiene este error
//-- ERROR: Invalid global constant node 'INT_L_X0Y3/GND_WIRE'
//assign leds[10:0] = 11'h0;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/xyEEOnc4oNY/0.jpg)](https://www.youtube.com/watch?v=xyEEOnc4oNY)  

> [!WARNING]
> ¡He encontrado un BUG! Si se asignan valores a los leds del 10 al 0, se produce un ERROR en el rutado

Esto es lo que se obtiene cuando se descomenta la línea que provoca el error:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/11-leds_buttons$ ./build.sh 

─────────────────────────────────
🟡 leds_buttons
─────────────────────────────────
➡️  Sintetizando...
➡️  Rutando...
Info: Packing constants..
Info: Inserting IO buffers..

[...]

Info: Checksum: 0x4db4fa15
Info: Running post-placement legalisation...
Info: Routing global clocks...
Info: Running router2...
Info: Setting up routing resources...
Info: Running main router loop...
ERROR: Invalid global constant node 'INT_L_X0Y3/GND_WIRE'
1 warning, 1 error
> Abortando...

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/11-leds_buttons$ 
```

No es un problema grave. Seguramente se arregle separando en el fichero .xdc los leds, dejando un puerto para los leds conectados a los pulsadores y el resto de leds en otro puerto. En cualquier caso hay que tenerlo en cuenta por si ocurre en los ejemplos futuros

## Button_posedge

Para trabajar con los pulsadores hay que hacer un procesado previo. Lo primero a realizar es sincronizar la salida del pulsador, para evitar problemas de metaestabilidad

Otro de los problemas son **los rebotes** del pulsador

En este ejemplo se sincroniza el pulsador y se pasa por una etapa **detectora de flancos de subida** para producir un 'tic' cada vez que se aprieta el pulsador. Mediante un contador realizamos el conteo de estos tics para determinar cuántas veces se ha apretado el pulsador

LOS REBOTES NO SE ELIMINAN, por lo que en los LEDs veremos todas las pulsaciones además de las producidas por los rebotes

* **Fichero**: button_posedge.v

```verilog
`default_nettype none   

//-- Contar los flancos de subida en un pulsador CENTRAL
//-- (Incluidos los que llegan por rebotes)

module button_posedge (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);

//-- Poscion del boton central
localparam BTN_CENTER = 0;

//──────── Sincronizador para el pulsador
//── Pulsador sincronizado
wire button_sync;
synchronizer u_sync (
    .clk(clk),
    .async_in(buttons[BTN_CENTER]),
    .sync_out(button_sync)
);

//──────── Detectar flanco de subida en el pulsador
wire button_press;
posedge_detector u_posedge (
    .clk(clk),
    .value(button_sync),
    .tic(button_press)
);

//-- Contador de pulsaciones
//-- (Cuenta también los rebotes)
reg [15:0] cont;
always @(posedge clk) begin
    if (button_press)
      cont <= cont + 1; 
end

//-- Mostrar el contador en los leds
assign leds = cont;

endmodule
```

Los bloques para el **procesado** de señales los voy a meter dentro del fichero `signals.v`. En este ejemplo se ha metido el sincronizador y el detector de flancos de subida

* **Fichero**: signals.v

```verilog
//══════════════════════════════════════════════════════════
//─ Bibloteca de modulos para procesado basico de señales
//══════════════════════════════════════════════════════════


//──────────────────────────────────────────────────────────────────────
//──  SINCRONIZADOR
//──────────────────────────────────────────────────────────────────────
//── Estabilizar las señales de entrada, para evitar problemas
//── de metaestabilidad
//──────────────────────────────────────────────────────────────────────
module synchronizer(
    input wire clk,
    input wire async_in,  //-- Entrada asíncrona
    output wire sync_out  //-- Salida sincronizada
);

    //-- La señal se pasa por dos biestables en serie
    reg [1:0] stages;
    always @(posedge clk) begin
        stages <= { stages[0], async_in };
    end

    //-- Salida estabilizada
    assign sync_out = stages[1];
endmodule


//──────────────────────────────────────────────────────────────────────
//──  DETECTOR DE FLANCOS DE SUBIDA ↑
//──────────────────────────────────────────────────────────────────────
//── Detectar un flanco de subida en la señal de entrada
//── Se devuelve un 'tic' por cada flanco de subida detectado
//──────────────────────────────────────────────────────────────────────
module posedge_detector (
    input wire clk,

    //-- Valor de entrada
    input wire value,

    //-- Flanco de subida detectado
    output wire tic
);

//-- Valor en el siguiente ciclo
reg value_r;
always @( posedge clk ) begin
    value_r <= value;
end

//-- Hay flanco de subida si el valor actual es 1
//-- y el del ciclo anterior era 0
assign tic = ~value_r & value;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/8TiQrPsz_ag/0.jpg)](https://www.youtube.com/watch?v=8TiQrPsz_ag) 

## Button_edges

Vamos a añadir más módulos a la biblioteca **signals.v**: un detector de **flancos de bajada** y uno de **flancos** (que detecta tanto subida como bajada)

Estos son los nuevo módulos en la biblioteca `signals.v`:

```verilog
//──────────────────────────────────────────────────────────────────────
//──  DETECTOR DE FLANCOS DE BAJADA ↓
//──────────────────────────────────────────────────────────────────────
//── Detectar un flanco de bajada en la señal de entrada
//── Se devuelve un 'tic' por cada flanco de bajada detectado
//──────────────────────────────────────────────────────────────────────
module negedge_detector (
    input wire clk,

    //-- Valor de entrad
    input wire value,

    //-- Flanco detectado
    output wire tic
);

//-- Valor en el siguiente ciclo
reg value_r;
always @( posedge clk ) begin
    value_r <= value;
end

//-- Hay flanco de bajada cuando el valor actual es 0 
//-- y el del ciclo anterior era 1
assign tic = value_r & ~value;

endmodule



//──────────────────────────────────────────────────────────────────────
//──  DETECTOR DE FLANCOS DE SUBIDA Y BAJADA ↑↓
//──────────────────────────────────────────────────────────────────────
//── Detectar un flanco, tanto de subida como bajada, en la 
//── señal de entrada. Se devuelve un 'tic' por cada flanco de detectado
//──────────────────────────────────────────────────────────────────────
module edge_detector(
    input wire clk,

    //-- Valor de entrad
    input wire value,

    //-- Flanco detectado
    output wire tic
);

//-- Valor en el siguiente ciclo
reg value_r;
always @( posedge clk ) begin
    value_r <= value;
end

//-- Hay flanco (de subida o bajada) cuando el valor
//-- actual es diferente al del ciclo anterior
assign tic = value ^ value_r;

endmodule
```

En este ejemplo se cuentan las veces que un botón se **pulsa** y también las que **se libera**. Es decir, se cuentan TODOs los flancos que produce, incluidos los de los rebotes

* **Fichero**: button_edges.v

```verilog
`default_nettype none   

//-- Contar los flancos de subida en un pulsador
//-- (Incluidos los que llegan por rebotes)
module button_edges (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);

//-- Poscion del boton central
localparam BTN_CENTER = 0;

//──────── Sincronizador para el pulsador
//── Pulsador sincronizado
wire button_sync;
synchronizer u_sync (
    .clk(clk),
    .async_in(buttons[BTN_CENTER]),
    .sync_out(button_sync)
);

//──────── Detectar flancos en el pulsador
wire button_action;
edge_detector u_edge (
    .clk(clk),
    .value(button_sync),
    .tic(button_action)
);

//-- Contador de pulsaciones y liberaciones
//-- (Cuenta también los rebotes)
reg [15:0] cont;
always @(posedge clk) begin
    if (button_action)
      cont <= cont + 1; 
end

//-- Mostrar el contador en los leds
assign leds = cont;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/t_Alc1MHCUY/0.jpg)](https://www.youtube.com/watch?v=t_Alc1MHCUY) 

## Toggle_button

Vamos a implementar un **botón de cambio**. Cada vez que se apriete el pulsador central, el LED15 cambia de estado. Para ello necesitamos tener un un bloque **Antirrebotes** en cuya salida tenemos un valor estable del pulsador

Aprovechamos para crear el **bloque button** que encapsula todo lo necesario para leer un pulsador: el sincronizador más el antirrebotes. Además, este bloque devuelve el estado actual de pulsador, el tic de botón apretado y el tic de botón liberado. En nuestros diseños podemos usar lo que necesitemos: el estado o sus tics de eventos

En el `buttons.v` metemos el modulo **normal_button** que contiene todo lo necesario para realizar el procesamiento del botón: sincronizador + antirrebotes. Saca las señales de estado y eventos necesarias

* **Fichero**: buttons.v

```verilog
//══════════════════════════════════════════════════════════
//─ Bibloteca de modulos para acceder a los PULSADORES
//══════════════════════════════════════════════════════════

//──────────────────────────────────────────────────────────────────────
//──  BOTON NORMAL
//──────────────────────────────────────────────────────────────────────
//── Lectura de un pulsador normal
//── A la salida se obtiene la señal de estado y los eventos:
//──   * Botón apretado
//──   * Botón liberado
//──────────────────────────────────────────────────────────────────────
module normal_button (
    input wire clk,
    input wire btn_pin,  //-- Pin del boton

    output wire btn_state,   //-- Estado del pulsador
    output wire tic_press,   //-- Evento: Buton apretado
    output wire tic_release, //-- Evento: Botón liberado
);


//──────────── Sincronizador para el pulsador
//── Pulsador sincronizado
wire btn_sync;
synchronizer u_sync (
    .clk(clk),
    .async_in(btn_pin),  //-- Entrada asíncrona
    .sync_out(btn_sync)  //-- Salida sincronizada
);

//-- Tamaño del contador
parameter SIZE = 18;

//-------------------------------------------------------------
//-- Tiempo que tarda el contador en alcanzar su valor maximo
//-- t (seg) = (2**SIZE) / F
//--
//-- Para la Basys3, F=100Mhz = 100_000_000
//--
//-- Para SIZE=18 --> t = 2.6ms
//--------------------------------------------------------------


//-- NOTA: Código adaptado de fpga4fun.com

//-- Estado del pulsador
reg state = 0;  //-- Inicialmente 0

//-- Detectar estado de reposo: no hay cambios entre el 
//-- estado actual y el siguiente
wire idle;
assign idle = (state == btn_sync);

//-- Contador de SIZE bits para medir la estabilidad
reg [15:0] cnt;

//-- El contador empieza a contar cuando hay cambio en 
//-- la señal. De lo contrario se lleva a 0, absorbiendo
//-- todos los pulsos espúreos
always @(posedge clk) begin
    if (idle)
        cnt <= 0;

    //-- Hay cambio. Contar!
    else begin
        cnt <= cnt + 16'd1;

        //-- Calcular el valor del estado actual
        //-- Si el contador llega al valor maximo, el cambio
        //-- es estable: cambiar el estado!
        if (cnt_max)
            state <= ~state;
    end
end

//-- Calcular cuando el contador llega al valor maximo
wire cnt_max;
assign cnt_max = &cnt;

//--------------- SALIDAS
assign btn_state = state;

//-- Eventos
assign tic_press   = ~idle & cnt_max & (state==0);
assign tic_release = ~idle & cnt_max & (state==1);

endmodule
```

La idea es que cuando se produce un cambio en la entrada, ese cambio NO surte efecto hasta que se haya estabilizado, para lo que debe transcurrir un tiempo sin que se produzcan cambios. Esto se hace utilizando un contador de N bits. La fórmula para saber cuánto tiempo tarda un contador de N bits en llegar a su valor máximo es:  $$t = \frac{2^N}{F}$$, donde F es la frecuencia del reloj del sistema en Hz. Para el caso de la Basys3 es de 100_000_000Hz

Si usamos un tamaño del contador de **18 bits**, entonces el tiempo es de **2.6ms** aprox. Cualquier señal del pulsador que permanezca ese tiempo sin cambios, se considera estable, y se convierte en el nuevo valor del pulsador

En este ejemplo se conecta la salida del pulsador a un biestable T, para que cambie de estado cada vez que se aprieta

* **Fichero**: toggle_button.v

```verilog
`default_nettype none   
`include "buttons.vh"


//-- Cambiar de estado el LED 15 cuando
//-- se aprieta el boton central
module toggle_button (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);

//── Señales para el pulsador
wire btn_state;
wire btn_press;

//──────── PROCESAR PULSADOR
normal_button u_btn0(
    .clk(clk),
    .btn_pin(buttons[BTN_CENTER]),  
    .btn_state(btn_state),   
    .tic_press(btn_press),
    .tic_release(),  //-- No usado
);

//-- Conectar el pulsador a un biestable T
reg state;
always @(posedge clk) begin
    if (btn_press)
        state <= ~state; 
end

//-- Mostrar el biestable T en el LED
assign leds[15] = state;

endmodule
```

En el fichero `buttons.vh` están definidas las constantes para el acceso a los 5 botones de la basys3:

* **Fichero**: buttons.vh

```verilog
//-- Constantes para pulsadores
localparam BTN_CENTER = 0;
localparam BTN_UP = 1;
localparam BTN_DOWN = 4;
localparam BTN_LEFT = 2;
localparam BTN_RIGHT = 3;
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/PY1Ac-eIcgk/0.jpg)](https://www.youtube.com/watch?v=PY1Ac-eIcgk) 

## Toggle_button2

Este es el mismo ejemplo que el anterior: un botón de cambio que se muestra en el LED15. PERO se ha encapsulado todo en el módulo **toggle_button**. Así es más fácil de utilizar. Procesa el pulsador (como un botón normal) y le añade el biestable T

El modulo se encuentra en el fichero `buttons.v`:

```verilog
//──────────────────────────────────────────────────────────────────────
//──  BOTON DE CAMBIO
//──────────────────────────────────────────────────────────────────────
//── Convertir un pulsador en un botón de CAMBIO
//── Su estado interno cambia cada vez que se aprieta el botón
//── Por la salida se obtiene:
//──   * Estado actual del boton
//──   * Señal de cambio: El pulsador ha cambiado de estado
//──────────────────────────────────────────────────────────────────────
module toggle_button (
    input wire clk,
    input wire btn_pin,  //-- Pin del boton

    output wire btn_state,   //-- Estado del pulsador
    output wire tic_change,  //-- Evento: Cambio de estado
);

//-- Pulsador apretado
wire btn_press;

//──────── PROCESAR PULSADOR
normal_button u_btn0(
    .clk(clk),
    .btn_pin(btn_pin),  
    .btn_state(),  //-- No usado  
    .tic_press(btn_press),         //-- Pulsador normal apretado
    .tic_release(),  //-- No usado
);

//-- Conectar el pulsador a un biestable T
reg state;
always @(posedge clk) begin
    if (btn_press)
        state <= ~state; 
end

//──────── DETECTOR DE FLANCOS
//-- Para detectar los cambios
edge_detector u_edge (
    .clk(clk),
    .value(state),
    .tic(tic_change)
);

//-- Devolver el estado del boton
assign btn_state = state;

endmodule
``` 

Este es el ejemplo. Queda más limpio

* **Fichero**: toggle_button2.v

```verilog
`default_nettype none
`include "buttons.vh"   

//-- Cambiar de estado el LED 15 cuando
//-- se aprieta el boton central
module toggle_button2 (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);

//-- Señales del pulsador
wire btn_toggle;

toggle_button u_toggle0 (
    .clk(clk),
    .btn_pin(buttons[BTN_CENTER]),
    .btn_state(btn_toggle),
    .tic_change(),  //-- No usado
);

//-- Mostrar el pulsador de cambio
assign leds[15] = btn_toggle;

endmodule
```
El funcionamiento es exactamente igual que el vídeo del ejemplo anterior

## Toggle_buttons

Vamos a convertir los 5 botones de la Basys3 en botones de cambio. Basta con instanciar 5 módulos **toggle_button** y conectarlos a los leds, uno por uno. Así podemos probar todos los pulsadores a la vez, y comprobar que ya no hay rebotes

* **Fichero**: toggle_buttons.v

```verilog
`default_nettype none 
`include "buttons.vh"   

//-- Convertir todos los botones en botones de cambio
//-- Mostrar su estado en los leds
module toggle_buttons (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);

//-- Pulsadores de cambio
wire [4:0] btn_toggle;

toggle_button u_toggle0 (
    .clk(clk),
    .btn_pin(buttons[BTN_CENTER]),
    .btn_state(btn_toggle[BTN_CENTER]),
    .tic_change(),  //-- No usado
);

toggle_button u_toggle1 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),
    .btn_state(btn_toggle[BTN_UP]),
    .tic_change(),  //-- No usado
);

toggle_button u_toggle2 (
    .clk(clk),
    .btn_pin(buttons[BTN_DOWN]),
    .btn_state(btn_toggle[BTN_DOWN]),
    .tic_change(),  //-- No usado
);

toggle_button u_toggle3 (
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),
    .btn_state(btn_toggle[BTN_LEFT]),
    .tic_change(),  //-- No usado
);


toggle_button u_toggle4 (
    .clk(clk),
    .btn_pin(buttons[BTN_RIGHT]),
    .btn_state(btn_toggle[BTN_RIGHT]),
    .tic_change(),  //-- No usado
);

//---- SALIDAS
assign leds[15] = btn_toggle[BTN_CENTER];
assign leds[14] = btn_toggle[BTN_UP];
assign leds[13] = btn_toggle[BTN_LEFT];
assign leds[12] = btn_toggle[BTN_RIGHT];
assign leds[11] = btn_toggle[BTN_DOWN];

endmodule
```

* Demostración del funcionamiento. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/h85bwIPX_s0/0.jpg)](https://www.youtube.com/watch?v=h85bwIPX_s0) 

# Miércoles, 29-Abril-2029

## Toggle_buttons_gen

En el ejemplo anterior las instanciaciones de los bloques **toggle_button** y las conexiones a sus respectivos LEDs se hacen **manualmente**. Esto está bien cuando son pocos, pero si hay que conectar muchos, es mejor que sea el propio verilog el que realice estas conexiones por tí. Para eso están los **genéricos**. La idea de este ejemplo es comprobar si los genéricos se sintetizan correctamente en la basys3

* **Fichero**: toggle_buttons_gen.v

```verilog
`default_nettype none   

//-- Convertir todos los botones en botones de cambio
//-- Mostrar su estado en los leds
module toggle_buttons_gen (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);

//-- Numero de botones a usar como toggle
localparam N = 5;

//-- Señales de los pulsadores listas para usarse
reg [4:0] btn_toggle;

//------- Instanciar modulos para los N botones

//-- Numero de modulo a instanciar
genvar i;

generate

    //-- Para cada pulsador...
    for (i = 0; i < N; i = i + 1) begin : inst_toggle_button

        //-- Instanciar modulo de acceso al pulsador i
        toggle_button u_toggle0 (
            .clk(clk),
            .btn_pin(buttons[i]),
            .btn_state(btn_toggle[i]),
            .tic_change(),  //-- No usado
        );

        //-- SALIDA
        //-- Conectar salidas biestable T a LEDs
        //-- Boton0 --> LED15
        //-- Boton1 --> LED14
        //-- ...
        //-- Boton4 --> LED11
        assign leds[15-i] = btn_toggle[i];

    end
endgenerate;

endmodule
```

El resultado es el mismo que el del ejemplo anterior, pero se usa mucho menos código

## Cursor_buttons

Vamos a utilizar los botones izquierdo y derecho para mover un LED por los 16 leds. Es como si tuviésemos una pantalla de 1x16 píxeles. Cada pixel es un LED. Sólo hay un LED encendido, que representa el cursor. Con los pulsadores lo movemos hacia ambos lados

* **Fichero**: cursor_buttons.v

```verilog
`default_nettype none  
`include "buttons.vh" 

//-- Movimiento de un cursor en los LEDs
//-- con los botones izquierda-derecha
//-- El cursor es un LED encendido
module cursor_buttons (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);


//──────── PROCESAR PULSADORES
wire btn_izq; 
wire bn_der;
wire btn_izq_press;
wire btn_der_press;

normal_button u_btn_izq(
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),  
    .btn_state(),   //-- No usado
    .tic_press(btn_izq_press),
    .tic_release(),  //-- No usado
);

normal_button u_btn_der(
    .clk(clk),
    .btn_pin(buttons[BTN_RIGHT]),  
    .btn_state(),   //-- NO usado
    .tic_press(btn_der_press),
    .tic_release(),  //-- No usado
);


//-- Registro que almacena el contenido de los LEDs
//-- Es una patalla 1x16: 1 file de 16 posiciones
reg [15:0] screen = 15'h0080;
always @(posedge clk) begin

    //-- Boton derecho: Desplazamiento a la derecha
    if (btn_der_press)
        screen <= {screen[0], screen[15:1]};

    //-- Boton izquierdo: Desplazamiento a la izquierda
    else if (btn_izq_press)
        screen <= {screen[14:0], screen[15]};
end


//-- Refrescar la pantalla
assign leds = screen;


endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/4fJfU2-OOVo/0.jpg)](https://www.youtube.com/watch?v=4fJfU2-OOVo) 

## Particle_gravity

Movimiento de una partícula con gravedad. El suelo está situado en la parte derecha. Se lanza hacia la izquierda, con una velocidad inicial. La gravedad la va frenando hasta que llega a su punto más alto, donde empieza a caer

Con el pulsador de "arriba" se realiza el lanzamiento. Cuando llega al suelo se para

* **Fichero**: particle_gravity.v

```verilog
`default_nettype none   
`include "buttons.vh" 

module particle_gravity (
    input wire clk, 
    input wire [4:0] buttons, 
    output wire [15:0] leds
);


//-- Valores iniciales de la partícula
localparam POS_INI = 0;
localparam VEL_INI = 9'd22;

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
//-- Se usa el pulsador UP para comenzar la simulacion
wire btn_up;
wire btn_up_press;
normal_button u_btn_up(
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),  //-- No usado
);


//──────────────────────────────────────────
//── TEMPORIZADOR DE TIEMPO DE SIMULACION
//──────────────────────────────────────────
localparam TBIT = 22;

reg [TBIT:0] sim_time = 0;
always @(posedge clk) begin
    if (step)
      sim_time <= 0;
    else begin
        sim_time <= sim_time + 1;
    end
end

//-- Señal de paso de simulacion 
wire step;
assign step = sim_time[TBIT]; 

//-- Señal de comienzo
wire start;
assign start = btn_up;

//-- Señal de contacto con el suelo
wire is_ground;


//─────────────────────────────────
//── AUTOMATA
//─────────────────────────────────
//-- Estados
reg E0 = 1;  //-- REPOSO
reg E1 = 0;  //-- MOVIMIENTO

//-- Señal de actualizacion al siguiente estado
wire next;

//-- Evolucion del estado
always @(posedge clk) begin
    if (next) begin
        E0 <= E1;
        E1 <= E0;
    end
end

//-- Transiciones
wire T01;
assign T01 = E0 && start && step;

wire T10;
assign T10 = E1 && is_ground && step;

//-- Señal de actualizacion de estado
assign next = T01 || T10;


//-- Detectar colision con suelo!
assign is_ground = pos[8] || pos==8'h0;

//────────────────────────────────────────────
//──  Posicion de la particula
//──  Usamos 8 bits
//────────────────────────────────────────────
reg [8:0] pos = POS_INI;
always @(posedge clk) begin
    if (T10) 
        pos <= POS_INI;
    
    else if ((E1 && step) || T01)
        pos <= pos + vel;
end

//────────────────────────────────────────────
///──   Velocidad de la particula
//────────────────────────────────────────────
reg [8:0] vel = VEL_INI;
always @(posedge clk) begin
    if (T10)
        vel <= VEL_INI;
    else if ((E1 && step) || T01)
        vel <= vel + accel;
end 

//-- Gravedad. Es una constante
wire [8:0] accel = 9'h1FF; //(-1)

//-- Convertir la posicion a coordenadas de pantalla
//-- Decodificador de 4 a 16
//-- Técnica de subpixel. Solo se usan los 4 bits de mayor peso
//-- de la posicion
wire [15:0] screen;
assign screen = 1 << pos[7:4];

//-- Mostrar la particula en los leds!
assign leds[15:0] = screen;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/-swsmb3VIdQ/0.jpg)](https://www.youtube.com/shorts/-swsmb3VIdQ) 

## Switch_led

Vamos a poner en marcha los switches! Empezamos primero por un único switch. El estado del switch0 se muestra en el LED15

* **Fichero**: switch_led.v

```verilog
`default_nettype none   


module switch_led (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds
);

//-- Mostrar el siwtch 0 en el led 15
assign leds[15] = switches[0];

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/ivo_TW4tZc8/0.jpg)](https://www.youtube.com/watch?v=ivo_TW4tZc8) 

## Switches_leds

Probamos TODOS los switches, mostrándolos en sus LEDs correspondientes

* **Fichero**: switches_leds.v

```verilog
`default_nettype none   


module switches_leds (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds
);

//-- Mostrar los switches en los leds
assign leds = switches;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/t--UiAQZsSY/0.jpg)](https://www.youtube.com/watch?v=t--UiAQZsSY) 

## Display0_lamp_test

Vamos a poner en marcha los displays de 7 segmentos. Lo primero es encender TODOS los segmentos del display 0, para comprobar que todo está OK y que entendemos todas las señales

Para seleccionar cada display hay 4 cables, y se hace mediante lógica negativa. Así, el número 1110 selecciona el display 0, el de menor peso (situado más a la derecha). Los segmentos también se indican en lógica negativa, por ello, para encender todos los segmentos habría que enviar el valor 00000000. 

Siempre resulta más sencillo trabajar con lógica positiva. También es más cómodo trabajar con el número del dipslay (0-3) en vez de con sus señales de selección. Así es como trabajamos desde el circuito princpal (MAIN). Luego realizamos las modificaciones oportunas para convertirlo a lógica negativa y decodificar la señal de selección

Este ejemplo enciende TODOS los segmentos (y el punto) del display 0, situado a la derecha

* **Fcihero**: display0_lamp_test.v

```verilog
`default_nettype none   

module display0_lamp_test (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [1:0] disp_sel; //-- Seleccion del display (0-3)
wire [7:0] seg;      //-- Segmentos a encender

//-- Mapear las señales del usuario a las reales
//-- Conexion con el display
assign segments = ~seg;

//-- Decodificador de 2 a 4, negado
assign display_sel = ~(1 << disp_sel);


//─────────────────────────────────
//──       MAIN
//─────────────────────────────────

//-- Encender todos los segmentos
assign seg = 8'hFF;

//-- Seleccionar display 0 (menor peso)
assign disp_sel = 0;

endmodule
```

Este es el resultado:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-29-img01-disp0.png)  

¡¡Ya tenemos el display 0 funcionando!!

## Display_switches

Para que el acceso al display de 7 segmentos sea más limpio, creamos el bloque **disp7seg** que pasa de la lógica negativa a la positiva

* **Fichero**: disp7seg.v

```verilog
//══════════════════════════════════════════════════════════
//─ Bibloteca para los DISPLAYS DE 7 SEGMENTOS
//══════════════════════════════════════════════════════════

//──────────────────────────────────────────────────────────────────────
//──  BOTON NORMAL
//──────────────────────────────────────────────────────────────────────
//── Lectura de un pulsador normal
//── A la salida se obtiene la señal de estado y los eventos:
//──   * Botón apretado
//──   * Botón liberado
//──────────────────────────────────────────────────────────────────────
module display7seg (
    input wire [7:0] seg_in,  //-- Estado de los segmentos (log. positiva)
    input wire [1:0] sel_in,  //-- Seleccion del display (0-3) a usar

    //-- Conexion con los pines del 7seg
    output wire [7:0] segments_out,
    output wire [3:0] display_sel_out
);

    //-- Mapear las señales del usuario a las reales
    //-- Conexion con el display
    assign segments_out = ~seg_in;

    //-- Decodificador de 2 a 4, negado
    assign display_sel_out = ~(1 << sel_in);

endmodule
```

En este ejemplo se encienden los segmentos del display actual con los switches. Con el botón de izquierda se selecciona el siguiente display

* **FICHERO**: display_switches.v

```verilog
`default_nettype none 
`include "buttons.vh"   


//-- Encender los segmentos del display actual con los switches
//-- Con el botón izquierdo se selecciona el siguiente display
module display_switches (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),

    //-- Conexion al display físico
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_izq;
wire btn_izq_press;

normal_button u_btn_izq(
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),  
    .btn_state(btn_izq),
    .tic_press(btn_izq_press),
    .tic_release(), 
);

//─────────────────────────────────
//──   MAIN
//─────────────────────────────────

//-- Llevar los 8 switches de menor peso a sus
//-- correspondientes leds
assign leds[7:0] = switches[7:0];

//-- Llevar los swithces a los segmentos
assign seg = switches[7:0];

//-- Contador para seleccionar el display actual
reg [1:0] ndisp = 0;
always @(posedge clk) begin
    if (btn_izq_press)
      ndisp <= ndisp + 1;
end

//-- Seleccionar display indicado por el contador
assign disp_sel = ndisp;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/4XicbRqeOF8/0.jpg)](https://www.youtube.com/watch?v=4XicbRqeOF8) 

## Ejemplo 24: disp0_bcd

Vamos a sacar números en el display0. Para ello necesitamos un conversor de BCD a 7segmentos,  que está en el fichero `dis7seg.v`

```verilog
//─────────────────────────────────────────────
//──  CONVESOR DE BCD A 7 SEGMENTOS
//─────────────────────────────────────────────
module bcd_to_7seg (
    input wire [3:0] bcd_in,
    output wire [7:0] disp_out
);

//-- Resultado intermedio
reg [7:0] d7seg;
always @* begin
    case (bcd_in)
        4'h0: d7seg <= 8'h3F;
        4'h1: d7seg <= 8'h06;
        4'h2: d7seg <= 8'h5B;
        4'h3: d7seg <= 8'h4F;
        4'h4: d7seg <= 8'h66;
        4'h5: d7seg <= 8'h6D;
        4'h6: d7seg <= 8'h7D;
        4'h7: d7seg <= 8'h07;
        4'h8: d7seg <= 8'h7F; 
        4'h9: d7seg <= 8'h6F;
        4'hA: d7seg <= 8'h77;
        4'hB: d7seg <= 8'h7C;
        4'hC: d7seg <= 8'h39;
        4'hD: d7seg <= 8'h5E;
        4'hE: d7seg <= 8'h79;
        4'hF: d7seg <= 8'h71; 
        default: d7seg <= 8'h00; 
    endcase
end

//-- Devolver resultado
assign disp_out = d7seg;

endmodule
```

En este ejemplo se muestra en el display 0 el dígito bcd hexadecimal indicado por un contador. Mediante el pulsador superio se incrementa este contador y se muestra el siguiente dígito en el display. El resultado es que se muestran los dígitos de 0 al 9 y de la A a la F

* **Fichero**: disp0_bcd.v

```verilog
`default_nettype none   
`include "buttons.vh"   


//-- Mostrar un digito BCD en el display 7 segmentos
//-- Con el botón de UP se incrementa el numero que se muestra
//-- en el display 0
module disp0_bcd (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),

    //-- Conexion al display físico
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//──────────────────────────────────
//── CONVERSOR BCD-7SEG
//──────────────────────────────────
bcd_to_7seg u_conv_bcd2seg (
    .bcd_in(num),
    .disp_out(seg)
);

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;

normal_button u_btn_up(
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(), 
);


//─────────────────────────────────
//──   MAIN
//─────────────────────────────────

//-- Contador BCD
reg [3:0] num = 0;
always @(posedge clk) begin
    if (btn_up_press)
        num <= num + 1; 
end

//-- Seleccionar display
assign disp_sel = 0;


endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/asa_pZtyQEw/0.jpg)](https://www.youtube.com/watch?v=asa_pZtyQEw) 

## Ejemplo 25: display_hex2.v

Vamos a probar a mostrar dos números. Esto hay que hacerlo mediante multiplexación, para lo que necesitamos un prescaler que genere la señal de temporización para la multeplexación

Todo lo relacionado con las temporizaciones lo metemos en el fichero `timming.v`

```verilog
//══════════════════════════════════════════════════════════
//─ Bibloteca de modulos para TEMPORIZACION
//══════════════════════════════════════════════════════════

//─────────────────────────────────────
//──  PRESCALER DE N BITS
//─────────────────────────────────────
module prescaler (
    input wire clk,

    output wire signal,  //-- Señal cuadrada de salida
    output wire done    //-- Tic de periodo 
);

//-- Parametro: Numero de bits del prescaler
parameter N = 20;

//-- Registro del prescaler
reg [N-1:0] value = 0;
always @(posedge clk) begin
    value <= value + 1;
end

//-- Cuando esta todo a 1s ha llegado a su valor
//-- maximo, y en el siguiente ciclo comienza un
//-- periodo nuevo
assign done = |value;

//-- Asignar la salida
assign signal = value[N-1];

endmodule
```

En el ejemplo se colocan 2 contadores BCD. Cada uno se muestra en un display (1 y 0). Mediante los pulsadores izquierdo y derecho se incrementan estos contadores

* **Fichero**: display_hex2.v

```verilog
`default_nettype none   
`include "buttons.vh"   


//-- Mostrar un numero hexadecimal de 2 digitos
//-- en los 2 displays de menor peso
module display_hex2 (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),

    //-- Conexion al display físico
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//──────────────────────────────────
//── CONVERSORES BCD-7SEG
//──────────────────────────────────
wire [3:0] num;
bcd_to_7seg u_conv_bcd2seg0 (
    .bcd_in(num),
    .disp_out(seg)
);

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_right;
wire btn_right_press;

normal_button u_btn_right(
    .clk(clk),
    .btn_pin(buttons[BTN_RIGHT]),  
    .btn_state(btn_right),
    .tic_press(btn_right_press),
    .tic_release(), 
);

wire btn_left;
wire btn_left_press;
normal_button u_btn_left(
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),  
    .btn_state(btn_left),
    .tic_press(btn_left_press),
    .tic_release(), 
);


//─────────────────────────────────────
//──  PRESCALER DE N BITS
//─────────────────────────────────────
//-- Generador de señal cuadrada
wire gen;
prescaler #(.N(20)
) u_press0 (
    .clk(clk),

    .signal(gen),  
    .done()
);

//─────────────────────────────────
//──   MAIN
//─────────────────────────────────

//-- Contador BCD0
reg [3:0] num0 = 0;
always @(posedge clk) begin
    if (btn_right_press)
        num0 <= num0 + 1; 
end

//-- Contador BCD1
reg [3:0] num1 = 0;
always @(posedge clk) begin
    if (btn_left_press)
        num1 <= num1 + 1; 
end

//-- Seleccionar display
//-- Alternar entre el display 1 y 0
assign disp_sel = {1'b0, gen};

//-- Multiplexar los digitos
assign num = gen ? num1 : num0;

endmodule
```

En esta foto se muestran los dígitos '7' y '3' en los displays:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-29-img02-disp-bcd2.png)  


* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/qoIK4O6vTEs/0.jpg)](https://www.youtube.com/watch?v=qoIK4O6vTEs) 

## Ejemplo 26: display_hex4.v

Ponemos en marcha los 4 dígitos. Para multiplexarlos necesitamos una señal de temporización de 2 bits. Utilizamos el módulo **prescaler2**, situado en el fichero `timming.v`

```verilog
//─────────────────────────────────────
//──  PRESCALER DE N BITS
//──  Salida de 2 bits
//─────────────────────────────────────
module prescaler2 (
    input wire clk,
    output wire [1:0] signal,  //-- Señal cuadrada de salida
);

//-- Parametro: Numero de bits del prescaler
parameter N = 20;

//-- Registro del prescaler
reg [N-1:0] value = 0;
always @(posedge clk) begin
    value <= value + 1;
end

//-- Asignar la salida
assign signal = value[N-1:N-2];

endmodule
```

En este ejemplo se envían los switches a los displays. Cada grupo de 4 switches se muestra en un display

* **Fichero**: display_hex4.v

```verilog
`default_nettype none   


//-- Mostrar un numero hexadecimal de 4 digitos
//-- en los 4 displays de menor peso
//-- El numero se obtiene de los switches
module display_hex4 (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),

    //-- Conexion al display físico
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//──────────────────────────────────
//── CONVERSORES BCD-7SEG
//──────────────────────────────────
wire [3:0] num;
bcd_to_7seg u_conv_bcd2seg (
    .bcd_in(num),
    .disp_out(seg)
);

//──────────────────────
//──  PRESCALER 
//──────────────────────
wire [1:0] gen;

prescaler2 #(.N(20)
) u_press0 (
    .clk(clk),
    .signal(gen),  
);


//─────────────────────────
//──       MAIN
//─────────────────────────

//-- Seleccionar display
assign disp_sel = gen;

//-- Multiplexar los digitos BCD que vienen
//-- de los switches
assign num = gen==2'b00 ? switches[3:0] : 
             gen==2'b01 ? switches[7:4] : 
             gen==2'b10 ? switches[11:8] :
             gen==2'b11 ? switches[15:12] : 
             8'h0;

endmodule
```

En esta foto se muestra el display con los números **1234**

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-29-img03-disp-bcd4.png)  

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/OqZRU9mx_0U/0.jpg)](https://www.youtube.com/watch?v=OqZRU9mx_0U) 

## Ejemplo 27: display_letters.v

En los displays de 7 segmentos también podemos mostrar **letras**, lo que nos permite mostrar **mensajes**. Para ello necesitamos un codificador nuevo. He creado el módulo **disp_letter** dentro del fichero `disp7seg.v`

```verilog
//─────────────────────────────────────────────
//──  GENERADOR DE LETRAS PARA DISPLAY DE 7 SEG
//─────────────────────────────────────────────
module disp_letter (
    input wire [4:0] code_in,
    output wire [7:0] letter_out
);
  
reg [7:0] letter;   //-- Letra a enviar al display
always @* begin
    case (code_in)
        0: letter <= 8'h77;  //-- 'A'
        1: letter <= 8'h7C;  //-- 'B'
        2: letter <= 8'h39;  //-- 'C'
        3: letter <= 8'h5E;  //-- 'D'
        4: letter <= 8'h79;  //-- 'E'
        5: letter <= 8'h71;  //-- 'F'
        6: letter <= 8'h7B;  //-- 'G'
        7: letter <= 8'h76;  //-- 'H'
        8: letter <= 8'h30;  //-- 'I'
        9: letter <= 8'h1E;  //-- 'J'
        10: letter <= 8'h70;  //-- 'K'
        11: letter <= 8'h38;  //-- 'L'
        12: letter <= 8'h55;  //-- 'M'
        13: letter <= 8'h54;  //-- 'N'
        14: letter <= 8'h3F;  //-- 'O'
        15: letter <= 8'h73;  //-- 'P'
        16: letter <= 8'h67;  //-- 'Q'
        17: letter <= 8'h50;  //-- 'R'
        18: letter <= 8'h6D;  //-- 'S'
        19: letter <= 8'h78;  //-- 'T'
        20: letter <= 8'h3E;  //-- 'U'
        21: letter <= 8'h3E;  //-- 'V'
        22: letter <= 8'h4F;  //-- 'W'
        23: letter <= 8'h76;  //-- 'X'
        24: letter <= 8'h6E;  //-- 'Y'
        25: letter <= 8'h5B;  //-- 'Z'
        default: letter <= 8'hFF;
    endcase;
end

//-- Devolver resultado
assign letter_out = letter;

endmodule
```

En este ejemplo escribimos el mensaje "HOLA" en el display:

* **Fichero**: display_letters.v

```verilog
`default_nettype none   

//-- Mosrar el mensaje "HOLA" en los displays

module display_letters (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),

    //-- Conexion al display físico
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//─────────────────────────────
//──  GENERADOR DE LETRAS
//─────────────────────────────
wire [7:0] letter;
wire [4:0] code;
disp_letter u_disp_letter0 (
    .code_in(code),
    .letter_out(letter)
);


//──────────────────────
//──  PRESCALER 
//──────────────────────
wire [1:0] gen;

prescaler2 #(.N(20)
) u_press0 (
    .clk(clk),
    .signal(gen),  
);


//-- Funcion de ayuda para obtener el codigo de cada
//-- letra, a partir de su codigo ASCII
function [7:0] letra (
    input [7:0] car
);

    letra = car-65;
endfunction

//─────────────────────────
//──       MAIN
//─────────────────────────
//-- Seleccionar display
assign disp_sel = gen;

//-- Mostrar las letras en el display
assign seg = letter;

//-- Letras a sacar en el display
assign code = gen==2'b11 ? letra("H") :
              gen==2'b10 ? letra("O") :
              gen==2'b01 ? letra("L") :
              gen==2'b00 ? letra("A") :
              8'h0;


endmodule
```

Cada letra tiene un **código** único. La 'A' tiene el código 0, la 'B' el 1, etc... Para que sea más fácil su uso, nos guataría usar el código ASCII. Para pasar del código ASCII al nuestro, se usa la función **letra**

Al cargarlo vemos el mensaje en el display:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-29-img04-disp-HOLA.png)  

## Ejemplo 28: msg_anim_buttons.v

Aunque el display sólo tenga espacio para mostrar 4 dígitos, se puede convertir en un "display virtual" mayor, con capacidad para mensajes más grandes, aunque sólo se pueden ver 4 caracteres en cada instante

En este ejemplo el mensaje "HOLA" se mueve hacia la derecha e izquierda con las los pulsadores respectivos

* **Fichero**: msg_anim_buttons.v

```verilog
`default_nettype none   
`include "buttons.vh" 


//-- Se muestra el mensaje "HOLA" en el display de 7 segmentos
//-- Con los pulsadores izquierda-derecha se mueve manualmente
module msg_anim_buttons (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//─────────────────────────────
//──  GENERADOR DE LETRAS
//─────────────────────────────
wire [7:0] letter;
wire [4:0] code;
disp_letter u_disp_letter0 (
    .code_in(code),
    .letter_out(letter)
);

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
//-- Se usa el pulsador UP para comenzar la simulacion
wire btn_left;
wire btn_left_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),  
    .btn_state(btn_left),
    .tic_press(btn_left_press),
    .tic_release(),
);

wire btn_right;
wire btn_right_press;
normal_button u_btn1 (
    .clk(clk),
    .btn_pin(buttons[BTN_RIGHT]),  
    .btn_state(btn_right),
    .tic_press(btn_right_press),
    .tic_release(),
);

//──────────────────────
//──  PRESCALER 
//──────────────────────
wire [1:0] gen;

prescaler2 #(.N(20)
) u_press0 (
    .clk(clk),
    .signal(gen),  
);

//─────────────────────────
//──       MAIN
//─────────────────────────
//-- Seleccionar display
assign disp_sel = gen;

//-- Funcion para obtener el codigo de cada
//-- letra, a partir de su codigo ASCII
function [4:0] letra (
    input [7:0] car
);

    letra = car-65;
endfunction

//-- Espacio
localparam ESP = 5'd26;

//-- Registro con las letras a mostrar en el display
reg [59:0] msg = { ESP, ESP, ESP, ESP,
                   letra("H"), letra("O"), letra("L"), letra("A"),
                   ESP, ESP, ESP, ESP};

//-- Mostrar las letras en el display
assign seg = letter;

//-- Letras a sacar en el display
assign code = gen==2'b11 ? msg[39:35] :
              gen==2'b10 ? msg[34:30] :
              gen==2'b01 ? msg[29:25] :
              gen==2'b00 ? msg[24:20] :
              8'h0;

//-- Contador de limites, para que la palabra NO se
//-- salga de su zona
reg [3:0] cnt_zone = 4;

//--- Registro de desplazamiento de las letras
always @(posedge clk) begin
    if (btn_left_press && cnt_zone < 8) begin
        msg <= {msg[54:0], ESP}; 
        cnt_zone <= cnt_zone + 1;
    end
    else if (btn_right_press && cnt_zone > 0) begin
        msg <= {ESP,msg[59:5]};
        cnt_zone <= cnt_zone - 1;
    end
end

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/PE4dTvWkmPs/0.jpg)](https://www.youtube.com/watch?v=PE4dTvWkmPs) 

# Jueves, 30-Abril-2026

## Ejemplo 29: msg_anim2_auto.v

En este ejemplo se muestra el mensaje "HOLA" desplazándose de izquierda a derecha, sin apretar pulsadores

* **Fichero**: msg_anim2_auto.v

```verilog
`default_nettype none   


//-- Animacion del mensaje "HOLA". Se mueve automaticamente
//-- de derecha a izquierda
module msg_anim2_auto (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//─────────────────────────────
//──  GENERADOR DE LETRAS
//─────────────────────────────
wire [7:0] letter;
wire [4:0] code;
disp_letter u_disp_letter0 (
    .code_in(code),
    .letter_out(letter)
);

//──────────────────────
//──  PRESCALER 
//──────────────────────
wire [1:0] gen;

//-- Prescaler para el DISPLAY 7-seg
prescaler2 #(.N(20)
) u_press0 (
    .clk(clk),
    .signal(gen),  
);

//------- Perscaler para la animacion
//-- Señal de movimiento para la animacion
wire shift;
prescaler #(.N(26)
) u_press1 (
    .clk(clk),
    .signal(), //-- No usado  
    .done(shift)
);

//─────────────────────────
//──       MAIN
//─────────────────────────

//-- Seleccionar display
assign disp_sel = gen;

//-- Funcion para obtener el codigo de cada
//-- letra, a partir de su codigo ASCII
function [4:0] letra (
    input [7:0] car
);

    letra = car-65;
endfunction

localparam ESP = 5'd26;


//-- Registro con las letras a mostrar en el display
localparam [39:0] INIT =  
     { ESP, ESP, ESP, ESP, 
       letra("H"), letra("O"), letra("L"), letra("A")};
reg [39:0] msg = INIT; 

//-- Mostrar las letras en el display
assign seg = letter;

//-- Letras a sacar en el display
assign code = gen==2'b11 ? msg[39:35] :
              gen==2'b10 ? msg[34:30] :
              gen==2'b01 ? msg[29:25] :
              gen==2'b00 ? msg[24:20] :
              8'h0;

//-- Contador de limites, para que la palabra NO se
//-- salga de su zona
reg [3:0] cnt_zone = 7;

//--- Registro de desplazamiento de las letras
always @(posedge clk) begin
    if (init) begin
        msg <= INIT;
        cnt_zone <= 0;
    end
    else if (shift) begin
        msg <= {msg[34:0], ESP}; 
        cnt_zone <= cnt_zone + 1;
    end
end

//-- Reinicio de la secuencia
wire init;
assign init = (cnt_zone == 7 && shift);

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/CnNrqblMb9k/0.jpg)](https://www.youtube.com/watch?v=CnNrqblMb9k)  

## Ejemplo 30: chrono.v

Cronómetro de 4 dígitos BCD en el display. No es tiempo real (no cuenta en segundos)

* **Fichero**: chrono.v

```verilog
`default_nettype none   


//-- Cronometro de 4 digitos (no es tiempo exacto)
module chrono (
    input wire clk, 
    input wire [4:0] buttons,
    input wire [15:0] switches, 
    output wire [15:0] leds,
    output wire [7:0] segments,
    output wire [3:0] display_sel
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//─────────────────────────────────────────────
//──  CONVESOR DE BCD A 7 SEGMENTOS
//─────────────────────────────────────────────
wire [3:0] bcd;
wire [7:0] disp7;
bcd_to_7seg U_conv0 (
    .bcd_in(bcd),
    .disp_out(disp7)
);


//──────────────────────
//──  PRESCALER 
//──────────────────────
//-- Temporizacion DISPLAY
wire [1:0] gen;
prescaler2 #(.N(20)
) u_press0 (
    .clk(clk),
    .signal(gen),  
);

//------- Perscaler para el cronometro
wire timer;
prescaler #(.N(23)
) u_press1 (
    .clk(clk),
    .signal(),  
    .done(timer)
);

//─────────────────────────
//──       MAIN
//─────────────────────────

//-- Seleccionar display
assign disp_sel = gen;

//-- Mostrar los numeros en el display
assign seg = disp7;

//-- Letras a sacar en el display
assign bcd =  gen==2'b11 ? bcd3 :
              gen==2'b10 ? bcd2 :
              gen==2'b01 ? bcd1 :
              gen==2'b00 ? bcd0 :
              4'h0;

//-- Digito BCD0
reg [3:0] bcd0 = 0;
wire bcd0_max;
always @(posedge clk) begin
    if (timer) begin
        if (bcd0_max)
          bcd0 <= 0;
        else
          bcd0 <= bcd0 + 1;
    end
end

//-- Valor maximo alcanzado en bcd0
assign bcd0_max = (bcd0 == 9);

//----- Digito bcd1
reg [3:0] bcd1 = 0;
wire bcd1_max;
always @(posedge clk) begin
    if (timer & bcd0_max) begin
        if (bcd1_max)
          bcd1 <= 0;
        else
          bcd1 <= bcd1 + 1;
    end
end

//-- Valor maximo alcanzado en bcd1
assign bcd1_max = (bcd1 == 9);


//----- Digito BCD 2
reg [3:0] bcd2 = 0;
wire bcd2_max;
always @(posedge clk) begin
    if (timer & bcd1_max & bcd0_max) begin
        if (bcd2_max)
          bcd2 <= 0;
        else
          bcd2 <= bcd2 + 1;
    end
end

//-- Valor maximo alcanzado en bcd2
assign bcd2_max = (bcd2 == 9);

//----- Digito BCD 3
reg [3:0] bcd3 = 0;
wire bcd3_max;
always @(posedge clk) begin
    if (timer && bcd2_max && bcd1_max && bcd0_max) begin
        if (bcd3_max)
          bcd3 <= 0;
        else
          bcd3 <= bcd3 + 1;
    end
end

//-- Valor maximo alcanzado en bcd3
assign bcd3_max = (bcd3 == 9);

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/OCNSRalhODo/0.jpg)](https://www.youtube.com/watch?v=OCNSRalhODo) 

## Ejemplo 31: vga_sync.v

Vamos a poner en marcha la VGA. Vamos a lo más sencillo, de los 3 colores, sólo vamos a usar 1: el verde (como en los monitores retro que eran de fósforo verde). Primero vamos a poner en marcha la sincronización: hay que general las señales **hsync** y **vsync** correctas

En este primer ejemplo pintamos toda la zona visible de la pantalla de color verde. Esto lo logramos poniendo el valor contante `1` en la señal de vídeo (Esta señal sólo se activa en las zonas visibles. Para el resto de zonas la señal es 0)

* **Fichero**: vga_sync.v

```verilog
`default_nettype none   

module vga_sync (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync
);

//──────────────────────────────────
//── PARAMETROS DE LA VGA
//──────────────────────────────────
localparam LINE_WIDTH = 640;
localparam LINE_FRONT_PORCH = 16;
localparam LINE_SYNC_PULSE = 96;
localparam LINE_BACK_PORCH = 48;

localparam FRAME_HEIGHT = 480;
localparam FRAME_FRONT_PORCH = 10;
localparam FRAME_SYNC_PULSE = 2;
localparam FRAME_BACK_PORCH = 29; //33

//──────────────────────────────────
//── RELOJ de la VGA: 25Mhz
//──────────────────────────────────
wire vga_clk;
reg [1:0] vga_prescaler = 0;
always @(posedge clk) begin
    vga_prescaler <= vga_prescaler + 1;
end

//-- Este es mi pixel clock
assign vga_clk = vga_prescaler[1];

//───────────────────────────────────────
//── SINCRONIZACION
//───────────────────────────────────────
//-- Hay 800 pixeles horizontales en total. De todos ellos solo hay 
//-- 680 visibles. 800 --> necesitamos 10 bits para representarlo
//--  --> Las columnas se representan con 10 bits
reg [9:0] col;  //-- Desde la 0 hasta la 799 (800 en total)

//-- Hay 521 lineas verticales en total, de las cuales solo 480 son visibles
//-- Necesitamos 9 bits para su representacion
reg [8:0] row;  //-- Desde 0 hasta 520 (521 en total)
always @(posedge vga_clk) begin
    if (col < 799) begin
        col <= col + 1;
    end
    else begin
        col <= 0;

        //-- Incrementar las filas
        if (row < 520) begin
            row <= row + 1;
        end
        else begin
            row <= 0;
        end
    end
end

//── Contador de sincronizacion horizontal
reg hsync;
always @(posedge vga_clk) begin
    if (col < LINE_WIDTH + LINE_FRONT_PORCH) begin
        hsync <= 1;
    end
    else if (col < LINE_WIDTH + LINE_FRONT_PORCH + LINE_SYNC_PULSE) begin
        hsync <= 0;
    end

    //-- Back porch
    else begin
        hsync <= 1;
    end
end

//── Contador de sincronizacion vertical
reg vsync;
always @(posedge vga_clk) begin
    if (row < FRAME_HEIGHT + FRAME_FRONT_PORCH) begin
        vsync <= 1;
    end
    else if (row < FRAME_HEIGHT + FRAME_FRONT_PORCH + FRAME_SYNC_PULSE) begin
        vsync <= 0;
    end
    else begin
        vsync <= 1;
    end
end


//───────────────────────────────────────
//── ASIGNACION DE SEÑALES A LA VGA
//───────────────────────────────────────

//-- Intensidad del verde (0-15)
localparam INTENSIDAD = 4'h7;
localparam APAGADO = 4'h0;

//-- Solo hay que asignar color si estamos en la zona visible
//-- De lo contrario NO se vera nada en la VGA
//-- draw=1 cuando estamos en la zona visible y 0 en caso contrario
wire draw;
assign draw = (col < LINE_WIDTH) && (row < FRAME_HEIGHT);

//-- Enviar las señales de sincronizacion a la VGA
assign vga_hsync = hsync;
assign vga_vsync = vsync;

//--- Establecer colores
assign vga_red   = 4'h0;  //-- Deshabilitado
assign vga_blue  = 4'h0;  //-- Deshabilitado
assign vga_green = (video & draw) ? INTENSIDAD : APAGADO;

//──────────────────────────────────────────
//── GENERACION DE LA SEÑAL DE VIDEO
//──────────────────────────────────────────

//-- Señal de video a generar
wire video;

//-- Encender todos los pixeles (de la zona visible)
assign video = 1;

//-- TEST
assign leds[15] = hsync;
assign leds[14] = vsync;
assign leds[13] = draw;

endmodule
```

El resultado es que la pantalla se pone VERDE. ¡Funciona!

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-04-30-img01-vga-gree.png)  

## Ejemplo 32: vga_led_btn.v

Este es el ejemplo del MONSTER-LED: conver la FPGA en un LED ENORME, verde, que se enciende cuando se aprieta el pulsador UP. Aprovecho para encapsular el módulo **vga_sync** en el fichero `vga.v`:

* **Fichero**: vga.v

```verilog
//══════════════════════════════════════════════════════════
//─            MODULOS PARA LA VGA
//══════════════════════════════════════════════════════════

//─────────────────────────────────────
//──  VGA-SYNC
//─────────────────────────────────────
module vga_sync (

    //-- Reloj del sistema
    input wire clk,

    //-- Reloj para la VGA (25Mhz). Pixel-clock
    output wire vga_clk,

    output wire [9:0] px, //-- Coordenada x del pixel actual
    output wire [8:0] py, //-- Coordenada y del pixzel actual
    output wire draw,     //-- Indica la zona visible (draw==1)
    output wire refresh,  //-- Indica que el frame ha terminado 

    //-- Señales de la VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire vga_hsync,
    output wire vga_vsync

);

//──────────────────────────────────
//── PARAMETROS DE LA VGA
//──────────────────────────────────
localparam LINE_WIDTH = 640;
localparam LINE_FRONT_PORCH = 16;
localparam LINE_SYNC_PULSE = 96;
localparam LINE_BACK_PORCH = 48;

localparam FRAME_HEIGHT = 480;
localparam FRAME_FRONT_PORCH = 10;
localparam FRAME_SYNC_PULSE = 2;
localparam FRAME_BACK_PORCH = 29; //33

//──────────────────────────────────
//── RELOJ de la VGA: 25Mhz
//──────────────────────────────────
reg [1:0] vga_prescaler = 0;
always @(posedge clk) begin
    vga_prescaler <= vga_prescaler + 1;
end

//-- Este es mi pixel clock
assign vga_clk = vga_prescaler[1];

//───────────────────────────────────────
//── SINCRONIZACION
//───────────────────────────────────────
//-- Hay 800 pixeles horizontales en total. De todos ellos solo hay 
//-- 680 visibles. 800 --> necesitamos 10 bits para representarlo
//--  --> Las columnas se representan con 10 bits
reg [9:0] col;  //-- Desde la 0 hasta la 799 (800 en total)

//-- Hay 521 lineas verticales en total, de las cuales solo 480 son visibles
//-- Necesitamos 9 bits para su representacion
reg [8:0] row;  //-- Desde 0 hasta 520 (521 en total)
always @(posedge vga_clk) begin
    if (col < 799) begin
        col <= col + 1;
    end
    else begin
        col <= 0;

        //-- Incrementar las filas
        if (row < 520) begin
            row <= row + 1;
        end
        else begin
            row <= 0;
        end
    end
end

//── Contador de sincronizacion horizontal
reg hsync;
always @(posedge vga_clk) begin
    if (col < LINE_WIDTH + LINE_FRONT_PORCH) begin
        hsync <= 1;
    end
    else if (col < LINE_WIDTH + LINE_FRONT_PORCH + LINE_SYNC_PULSE) begin
        hsync <= 0;
    end

    //-- Back porch
    else begin
        hsync <= 1;
    end
end

//── Contador de sincronizacion vertical
reg vsync;
always @(posedge vga_clk) begin
    if (row < FRAME_HEIGHT + FRAME_FRONT_PORCH) begin
        vsync <= 1;
    end
    else if (row < FRAME_HEIGHT + FRAME_FRONT_PORCH + FRAME_SYNC_PULSE) begin
        vsync <= 0;
    end
    else begin
        vsync <= 1;
    end
end

//───────────────────────────────────────
//── ASIGNACION DE SEÑALES A LA VGA
//───────────────────────────────────────
//-- Intensidad del verde (0-15)
localparam INTENSIDAD = 4'h7;
localparam APAGADO = 4'h0;

//-- Solo hay que asignar color si estamos en la zona visible
//-- De lo contrario NO se vera nada en la VGA
//-- draw=1 cuando estamos en la zona visible y 0 en caso contrario
//wire draw;
assign draw = (col < LINE_WIDTH) && (row < FRAME_HEIGHT);

//-- Fin del frame
wire end_frame;
assign end_frame = (row > FRAME_HEIGHT);

//-- Señal de refresco: se ha salido de la zona visible, por tanto
//-- se puede colocar un nuevo valor en la señal de video para
//-- el siguiente frame
wire refresh;
posedge_detector u_posedge0 (
    .clk(clk),
    .value(end_frame),
    .tic(refresh)
);

//--- Establecer colores
assign vga_red = 4'h0;
assign vga_blue  = 4'h0;  //-- Deshabilitado


//-- Enviar las señales de sincronizacion a la VGA
assign vga_hsync = hsync;
assign vga_vsync = vsync;

assign px = col;
assign py = row;

endmodule
```

Este es el ejemplo del MONSTER-LED:

* **Fichero**: vga_led_btn.v

```verilog
`default_nettype none   
`include "buttons.vh" 


module vga_led_btn (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync
);

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
//-- Se usa el pulsador UP para encender el 
//-- MONSTER-LED (la pantalla VGA se pone verde)
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);

//──────────────────────────────────
//──   VGA VERDE
//──────────────────────────────────
wire vga_clk;
wire draw;
wire refresh;
wire video;
vga_sync u_vga_sync (
    .clk(clk),
    .vga_clk(vga_clk),

    .px(),
    .py(),
    .draw(draw),
    .refresh(refresh),

    .vga_red(vga_red),
    .vga_blue(vga_blue),
    .vga_hsync(vga_hsync),
    .vga_vsync(vga_vsync)
);

//──────────────────────────────────────────
//── GENERACION DE LA SEÑAL DE VIDEO VERDE
//──────────────────────────────────────────
//-- NOTA: Lo suyo sería meter esto dentro del modulo
//-- vga_sync... pero si se mete, se produce un error extraño
//-- en el rutado. Yo creo que es un BUG
//-- ➡️  Rutando...
//-- terminate called after throwing an instance of 'std::out_of_range'
//--  what():  vector::_M_range_check: __n (which is 86) >= this->size() (which is 0)
//--b./build.sh: line 61: 106403 Aborted (core dumped) openxc7.nextpnr-xilinx

//-- Intensidad del verde (0-15)
localparam [3:0] INTENSIDAD = 4'h7;
localparam [3:0] APAGADO = 4'h0;

//--- Señal de video para el color verde
//-- Solo hay señal en la zona visible de la VGA
//-- de lo contrario NO hya que enviar señal
assign vga_green = (video & draw) ? INTENSIDAD : APAGADO;

//──────────────────────────────────────────
//── DAR VALORES A LA SEÑAL DE VIDEO
//──────────────────────────────────────────

//-- Biestable con el estado del MONSTER-LED
reg monster_led;
always @(posedge clk) begin

    //-- Cuando se termina de pintar el frame,
    //-- ya se puede capturar el nuevo valor
    //-- del pulsador
    //-- Es para evitar que cambie de valor
    //-- en mitad del frame, lo que provoca un efecto
    //-- visual extraño
    if (refresh)
      monster_led <= btn_up;
end

//-- Visualizar el monsterled
assign video = monster_led;

//-- TEST
assign leds[15] = 1;
assign leds[14] = btn_up;

endmodule
```

Todo está encapsulado en el módulo **vga-sync** salvo la parte de generar el vídeo de la señal verde, que es la que se utiliza. Es debido a que al encapsularlo sale un error en el rutado, posiblemente por un BUG. Tengo que investigarlo más a fondo, pero de momento lo dejo así, porque funciona, y sigo adelante

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/rDzGDnWXQag/0.jpg)](https://www.youtube.com/shorts/rDzGDnWXQag) 

# Viernes, 1-Mayo-2026

## Ejemplo 33: vga_2x1.v

La pantalla se divide en dos mitades, izquierda (pixeles con x < 320) y derecha (lo contario, píxeles con x>=320)
La señal de video que se genera se pone a 1 cuando el raster está en x<320, es decir, que se pinta de verde la mitad izquierda. La derecha queda en negro

Al apretar el pulsador se genera la señal de vídeo con la condición contraria (x>=320), por lo que se pinta de verde la mitad derecha

* **Fichero**: vga_2x1.v

```verilog
`default_nettype none   
`include "buttons.vh" 


//-- Pintar cada mitad de la pantalla de un color: Verde - Negro
//-- Con el botón UP se niega. El efecto es que se mueve la barra vertical
module vga_2x1 (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync
);

//──────────────────────────────────
//──   VGA VERDE
//──────────────────────────────────
wire vga_clk;
wire draw;
wire refresh;
wire video;
//-- Coordenadas del pixel
wire [9:0] px;
wire [8:0] py;
vga_sync u_vga_sync (
    .clk(clk),
    .vga_clk(vga_clk),

    .px(px),
    .py(py),
    .draw(draw),
    .refresh(refresh),

    .vga_red(vga_red),
    .vga_blue(vga_blue),
    .vga_hsync(vga_hsync),
    .vga_vsync(vga_vsync)
);

//──────────────────────────────────────────
//── GENERACION DE LA SEÑAL DE VIDEO VERDE
//──────────────────────────────────────────
//--- Señal de video para el color verde
//-- Solo hay señal en la zona visible de la VGA
//-- de lo contrario NO hya que enviar señal
assign vga_green = (video & draw) ? 4'h7 : 4'h0;

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);

//────────────────────────────────────────────
//── DIBUJAR
//────────────────────────────────────────────
//-- Objeto a dibujar: Se ponen en verde el conjunto
//-- de pixeles cuyas coordenadas x están en la parte izquierda
//-- y el resto negros
wire object;
assign object = px < 320;

//-- Valor estable a pintar. Se captura el estado del pulsador
//-- Cuando se ha terminado de renderizar el frame
//-- Actual
reg stable;
always @(posedge clk) begin
    if (refresh)
        stable <= btn_up;
end

//-- Señal que se envía. El objeto o su negado en funcion
//-- del estado del pulsador
wire video;
assign video = (stable) ? ~object : object;

endmodule
```

Al cargar el circuito la pantalla se pone así:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img01-vga-2x1-1.png)  

Y al apretar el pulsador UP se enciende la mitad derecha y se apaga la izquierda

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img02-vga-2x1-2.png)  

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi//0.jpg)](https://www.youtube.com/shorts/zaMjOmC3aHo)  

## Ejemplo 34: vga_2x2.v

Este ejemplo es similar al anterior pero ahora la pantalla se divide en 4 regiones. Los rectágulos superior izquierdo e inferior derecha están en verde. Al apretar el pulsador se apagan y se activan el superior derecho y el inferior izquierda

* **Fichero**: vga_2x2.v

```verilog
`default_nettype none   
`include "buttons.vh" 


module vga_2x2 (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync
);

//──────────────────────────────────
//──   VGA VERDE
//──────────────────────────────────
wire vga_clk;
wire draw;
wire refresh;
wire video;
//-- Coordenadas del pixel
wire [9:0] px;
wire [8:0] py;
vga_sync u_vga_sync (
    .clk(clk),
    .vga_clk(vga_clk),

    .px(px),
    .py(py),
    .draw(draw),
    .refresh(refresh),

    .vga_red(vga_red),
    .vga_blue(vga_blue),
    .vga_hsync(vga_hsync),
    .vga_vsync(vga_vsync)
);

//──────────────────────────────────────────
//── GENERACION DE LA SEÑAL DE VIDEO VERDE
//──────────────────────────────────────────
//--- Señal de video para el color verde
//-- Solo hay señal en la zona visible de la VGA
//-- de lo contrario NO hya que enviar señal
assign vga_green = (video & draw) ? 4'h7 : 4'h0;

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);


//────────────────────────────────────────────
//── DIBUJAR
//────────────────────────────────────────────
//-- Objeto a dibujar:  Dos regiones cuadradas
wire cuad0;
wire cuad1;
assign cuad0 = (py < 240) && (px < 320);
assign cuad1 = (py >= 240) && (px >= 320);

//-- Dibujar la union de ambas regiones
wire object;
assign object = cuad0 || cuad1;
                
//-- Valor estable a pintar. Se captura el estado del pulsador
//-- Cuando se ha terminado de renderizar el frame
//-- Actual
reg stable;
always @(posedge clk) begin
    if (refresh)
        stable <= btn_up;
end

//-- Señal que se envía. El objeto o su negado en funcion
//-- del estado del pulsador
wire video;
assign video = (stable) ? ~object : object;

endmodule
```

Al cargar el circuito esto es lo que se ve en el monitor:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img03-vga-2x2-1.png)  

Al apretar el pulsador se obtiene esto:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img03-vga-2x2-2.png)  

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/S7QF6dLWnjQ/0.jpg)](https://www.youtube.com/shorts/S7QF6dLWnjQ) 

## Ejemplo 35: vga_obj_mov.v

Movimiento de una barra vertical de izquierda a derecha con los pulsadores. Su posición se muestra en los LEDs

```verilog
`default_nettype none   
`include "buttons.vh" 

module vga_obj_mov (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync
);

//──────────────────────────────────
//──   VGA VERDE
//──────────────────────────────────
wire vga_clk;
wire draw;
wire refresh;
wire video;
//-- Coordenadas del pixel
wire [9:0] px;
wire [8:0] py;
vga_sync u_vga_sync (
    .clk(clk),
    .vga_clk(vga_clk),

    .px(px),
    .py(py),
    .draw(draw),
    .refresh(refresh),

    .vga_red(vga_red),
    .vga_blue(vga_blue),
    .vga_hsync(vga_hsync),
    .vga_vsync(vga_vsync)
);

//──────────────────────────────────────────
//── GENERACION DE LA SEÑAL DE VIDEO VERDE
//──────────────────────────────────────────
//--- Señal de video para el color verde
//-- Solo hay señal en la zona visible de la VGA
//-- de lo contrario NO hya que enviar señal
assign vga_green = (video & draw) ? 4'h7 : 4'h0;

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_right;
wire btn_right_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_RIGHT]),  
    .btn_state(btn_right),
    .tic_press(btn_right_press),
    .tic_release(),
);

wire btn_left;
wire btn_left_press;
normal_button u_btn1 (
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),  
    .btn_state(btn_left),
    .tic_press(btn_left_press),
    .tic_release(),
);


//────────────────────────────────────────────
//── DIBUJAR
//────────────────────────────────────────────

//-- Anchura x del personaje
localparam HERO_WX = 10;

//-- Velocidad x del personaje
localparam HERO_VX = 10;

//-- Objeto a dibujar:  Un personaje, que es una barra vertical
wire hero;

//-- Posicion de la barra
reg [9:0] hero_x = 40;

//-- Dibujo de la barra: se pintan los pixeles que se encuentra
//-- en el intervalo [hero_x, hero_x + HERO_WX]
assign hero = (px >= hero_x) && (px <= hero_x + HERO_WX); 

//-- Dibujar personaje
wire video;
assign video = hero;
                
//-- Limites derecho de izquierdo
wire right_end;
wire left_end;
assign right_end = (hero_x >= 639-HERO_WX);
assign left_end = (hero_x == 0);

//-- Incremento de la coordenada x, si está dentro
//-- de los límites
always @(posedge clk) begin
    if (btn_right && refresh) begin
        if (!right_end)
            hero_x <= hero_x + HERO_VX;
    end
    else if (btn_left && refresh) begin
        if (!left_end)
            hero_x <= hero_x - HERO_VX;
    end
end

//-- TEST: Mostrar la posición en los LEDs
assign leds[15:6] = hero_x;

endmodule
```

Este es el aspecto que tiene la barra:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img04-vga-2x2-2.png)  

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/RA4g6fxZ24o/0.jpg)](https://www.youtube.com/shorts/RA4g6fxZ24o) 

## Ejemplo 36: vga_obj_mov2.v

Movimiento de un cuadrado con los pulsadores

En este ejemplo se usan los 4 pulsadores para mover un personaje cuadrado por la pantalla

* **Fichero**: vga_obj_mov2.v

```verilog
`default_nettype none   
`include "buttons.vh" 

module vga_obj_mov2 (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync
);

//──────────────────────────────────
//──   VGA VERDE
//──────────────────────────────────
wire vga_clk;
wire draw;
wire refresh;
wire video;
//-- Coordenadas del pixel
wire [9:0] px;
wire [8:0] py;
vga_sync u_vga_sync (
    .clk(clk),
    .vga_clk(vga_clk),

    .px(px),
    .py(py),
    .draw(draw),
    .refresh(refresh),

    .vga_red(vga_red),
    .vga_blue(vga_blue),
    .vga_hsync(vga_hsync),
    .vga_vsync(vga_vsync)
);

//──────────────────────────────────────────
//── GENERACION DE LA SEÑAL DE VIDEO VERDE
//──────────────────────────────────────────
//--- Señal de video para el color verde
//-- Solo hay señal en la zona visible de la VGA
//-- de lo contrario NO hya que enviar señal
assign vga_green = (video & draw) ? 4'h7 : 4'h0;

//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_right;
wire btn_right_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_RIGHT]),  
    .btn_state(btn_right),
    .tic_press(btn_right_press),
    .tic_release(),
);

wire btn_left;
wire btn_left_press;
normal_button u_btn1 (
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),  
    .btn_state(btn_left),
    .tic_press(btn_left_press),
    .tic_release(),
);

wire btn_up;
wire btn_up_press;
normal_button u_btn2 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);

wire btn_down;
wire btn_down_press;
normal_button u_btn3 (
    .clk(clk),
    .btn_pin(buttons[BTN_DOWN]),  
    .btn_state(btn_down),
    .tic_press(btn_down_press),
    .tic_release(),
);


//────────────────────────────────────────────
//── DIBUJAR
//────────────────────────────────────────────

//-- Dimensiones del personaje
localparam HERO_WX = 10;
localparam HERO_WY = 10;

//-- Velocidad del personaje
localparam HERO_VX = 5;
localparam HERO_VY = 5;

//-- Coordenadas del personaje
reg [9:0] hero_x = 40;
reg [8:0] hero_y = 40;

//-- Objeto a dibujar:  Un personaje, que es un cuadrado
wire hero;
assign hero = (px >= hero_x) && (px <= hero_x + HERO_WX) &&
              (py >= hero_y) && (py <= hero_y + HERO_WY); 

//-- Dibujar personaje
wire video;
assign video = hero;
                
//-- Limites derecho de izquierdo
wire right_end;
wire left_end;
assign right_end = (hero_x >= 639-HERO_WX);
assign left_end = (hero_x == 0);

//-- Limites superior e inferior
wire top_end;
wire bottom_end;
assign top_end = (hero_y == 0);
assign bottom_end = (hero_y >= 480-HERO_WY);

//-- Incremento de la coordenada x
always @(posedge clk) begin
    if (btn_right && refresh) begin
        if (!right_end)
            hero_x <= hero_x + HERO_VX;
    end
    else if (btn_left && refresh) begin
        if (!left_end)
            hero_x <= hero_x - HERO_VX;
    end
end

//-- Cambio en la coordenada y
always @(posedge clk) begin
    if (btn_up && refresh) begin
        if (!top_end)
            hero_y <= hero_y - HERO_VY;
    end
    else if (btn_down && refresh) begin
        if (!bottom_end)
            hero_y <= hero_y + HERO_VY;
    end
end


//-- TEST: Mostrar la posición en los LEDs
assign leds[15:6] = hero_x;

endmodule
```

* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/JGkfBaNd318/0.jpg)](https://www.youtube.com/shorts/JGkfBaNd318) 

## Ejemplo 37: Bola rebotando

Ejemplo de una bola (cuadrada) rebotando dentro del recinto donde está confinada

* **Fichero**: vga_bola.v

```verilog
`default_nettype none   

//-- Bola que rebota en las paredes
module vga_bola (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync
);

//──────────────────────────────────
//──   VGA VERDE
//──────────────────────────────────
wire vga_clk;
wire draw;
wire refresh;
wire video;
//-- Coordenadas del pixel
wire [9:0] px;
wire [8:0] py;
vga_sync u_vga_sync (
    .clk(clk),
    .vga_clk(vga_clk),

    .px(px),
    .py(py),
    .draw(draw),
    .refresh(refresh),

    .vga_red(vga_red),
    .vga_blue(vga_blue),
    .vga_hsync(vga_hsync),
    .vga_vsync(vga_vsync)
);

//──────────────────────────────────────────
//── GENERACION DE LA SEÑAL DE VIDEO VERDE
//──────────────────────────────────────────
//--- Señal de video para el color verde
//-- Solo hay señal en la zona visible de la VGA
//-- de lo contrario NO hya que enviar señal
assign vga_green = (video & draw) ? 4'h7 : 4'h0;

//────────────────────────────────────────────
//── DIBUJAR
//────────────────────────────────────────────

//-- Anchura x del personaje
localparam HERO_WX = 10;
localparam HERO_WY = 10;

//-- Velocidades iniciales
localparam HERO_VX = 9'd1;
localparam HERO_VY = 9'd1;

//-- Posiciones iniciales
localparam HERO_X = 50;
localparam HERO_Y = 40;

//-- Posicion del suelo y la pared derecha
localparam PARED_X = 200;
localparam SUELO_Y = 80;

//-- Objeto a dibujar:  Un personaje, que es un cuadrado
wire hero;
reg [9:0] hero_x = HERO_X;
reg [8:0] hero_y = HERO_Y;
assign hero = (px >= hero_x) && (px <= hero_x + HERO_WX) &&
              (py >= hero_y) && (py <= hero_y + HERO_WY); 

//-- Suelo
wire suelo;
assign suelo = (py >= SUELO_Y);

//-- pared
wire pared;
assign pared = (px >= PARED_X);

//-- Dibujar personaje
wire video;
assign video = hero || suelo || pared;
                
//-- Limite derecho
wire right_end;
wire left_end;
assign right_end = (hero_x >= PARED_X - HERO_WX);
assign left_end = (hero_x <= 2);

//-- Limites verticales
wire top_end;
wire bottom_end;
assign top_end = (hero_y == 10);
assign bottom_end = (hero_y == SUELO_Y - HERO_WY);

//-----------------------------------------
//-- VELOCIDAD
//-----------------------------------------
reg [9:0] hero_vx = HERO_VX;
reg [8:0] hero_vy = HERO_VY;

always @(posedge clk) begin

    //-- Actualizar velocidad x
    if (left_end && (hero_vx==-HERO_VX))
        hero_vx <= HERO_VX; 
    else if (right_end && (hero_vx==HERO_VX))
        hero_vx <= -HERO_VX;

    //-- Actualizar velocidad y
    if (top_end && (hero_vy==-HERO_VY))
        hero_vy <= HERO_VY;
    else if (bottom_end && hero_vy==HERO_VY)
            hero_vy <= -HERO_VY;
end

//-------------------------------------------
//-- POSICION
//-------------------------------------------

always @(posedge clk) begin
    if (refresh) begin
        hero_x <= (hero_x + hero_vx);
        hero_y <= (hero_y + hero_vy);
    end
end


//-- TEST: Mostrar la posición en los LEDs
assign leds[15:6] = hero_x;

endmodule
```

La bola está en un recinto en la parte superior izquierda. El resto de la pantalla está pintado de verde:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img05-vga-bola-rebotando.png)  


* Demostración. Vídeo en Youtube:

[![Click to see the youtube video](http://img.youtube.com/vi/65Op4PXLtGo/0.jpg)](https://www.youtube.com/shorts/65Op4PXLtGo) 

## Ejemplo 38: tx_char.v

Vamos a poner el marcha el puerto serie. Empezamos por el transmisor, que es más sencillo. Esta es la línea que hay que añadir en el fichero de restricciones:

```xdc
set_property -dict { PACKAGE_PIN A18   IOSTANDARD LVCMOS33 } [get_ports {uart_tx}]
```
Los módulos de la uart están en el fichero `uart.v`. De momento sólo el transmisor:

```verilog
//══════════════════════════════════════════════════════════
//─ MODULOS DE ACCESO A LA UART
//══════════════════════════════════════════════════════════

//──────────────────────────────
//──  TRANSMISOR SERIE
//──────────────────────────────
module uart_tx_module (
    input wire clk,
    input wire start_in,        //-- Comienzo de la transmision
    input wire [7:0] data_in,   //-- Data a transmitir

    output wire tx_pin_out,   //-- Pin de TX
    output wire busy_out,     //-- Está transmitiendo
    output wire done_out      //-- Transmisión terminada
);

//-- Tiempo de bit, en ciclos
//localparam CLK_FREQ_MHZ = 100
//localparam BAUD_RATE = 115200
//CLK_PER_BIT = CLK_FREQUENCY_MHZ*1_000_000.0/BAUD_RATE
localparam CLK_PER_BIT = 868; //-- 115200 Baudios

//──────────── Temporizador de transmisión de bits
//── Señal bit: Ha transcurrido el tiempo de un bit
//── Hay que enviar el siguiente
wire bit;
reg [9:0] count;
always @(posedge clk) begin
    if (bit)
        count = 10'h0;
    else
        count <= count + 1;
end

//-- Reiniciar contador cuando ha transcurrido
//-- el tiempo
assign bit = (count == CLK_PER_BIT) | Tstart;

//-- Bits de START y STOP
localparam START = 1'b0;
localparam STOP = 1'b1;

//-- Registro de transmisión
//-- Contiene bit de start, 8 bits de datos y uno de stop
reg [9:0] data_reg = 10'b1_1111_1111_1;
wire load_data;
always @(posedge clk) begin
    if (load_data)
        data_reg = {STOP, data_in, START};

    //-- Transmision del un bit
    else if (Tbit)
        data_reg = {1'b1, data_reg[9:1]};
end

//────────────────────────────────
//──    AUTOMATA
//────────────────────────────────
//-- Se usa una máquina de estados con codificacion 1-HOT

//--       transmit         bit        bit     bit        bit        bit
//--  E_IDLE ──────> E_START ─> E_BIT0 ──> ... ──> E_BIT7 ──> E_STOP ───> +
//--     ^                                                                |
//--     |                                                                |
//--     +-──────────────────────────────<────────────────────────────────+

//-- Estados
reg E_IDLE  = 1;  //-- Reposo. Esperando
reg E_START = 0;  //-- Envio del bit de start
reg E_BIT0  = 0;  //-- Envío bit0
reg E_BIT1  = 0;  //-- Envio bit1
reg E_BIT2  = 0;  //-- Envío bit2
reg E_BIT3  = 0;  //-- Envio bit3
reg E_BIT4  = 0;  //-- Envío bit4
reg E_BIT5  = 0;  //-- Envio bit5
reg E_BIT6  = 0;  //-- Envío bit6
reg E_BIT7  = 0;  //-- Envio bit7
reg E_STOP  = 0;  //-- Envío del bit de stop

//-- Cambio de estado
wire next;
always @(posedge clk) begin
    if (next) begin
        E_START <= E_IDLE;
        E_BIT0 <= E_START;
        E_BIT1 <= E_BIT0;
        E_BIT2 <= E_BIT1; 
        E_BIT3 <= E_BIT2;
        E_BIT4 <= E_BIT3;
        E_BIT5 <= E_BIT4;
        E_BIT6 <= E_BIT5;
        E_BIT7 <= E_BIT6;
        E_STOP <= E_BIT7;
        E_IDLE <= E_STOP;
    end 
end

//----- Transiciones
wire Tstart;  //-- E_IDLE --> E_START
assign Tstart = E_IDLE & start_in;

//-- En la transicion Tstart se carga el dato y se arranca el temporizador
assign load_data = Tstart;

//-- Transiciones de bit
wire Tbit;
assign Tbit = (E_START || E_BIT0 || E_BIT1 || E_BIT2 ||
               E_BIT3  || E_BIT4 || E_BIT5 || E_BIT6 ||
               E_BIT7  || E_STOP) & bit;

//-- Siguiente estado
assign next = Tstart || Tbit;

//-- Señal de done
assign done_out = E_STOP & bit;

//-- Señal de busy
assign busy_out = E_BIT0 || E_BIT1 || E_BIT2 || E_BIT3 || E_START ||
                  E_BIT4 || E_BIT5 || E_BIT6 || E_BIT7 || E_STOP;

//-- Conectar al pin de transmision
assign tx_pin_out = data_reg[0];

endmodule
```

En este ejemplo se envía la letra `A` cuando se aprieta el pulsador UP

* **Fichero**: tx_char.v

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Transmitir el carácter 'A' al apretar el pulsador up
module tx_char (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    output wire uart_rx_async,
    output wire uart_tx
);
    
//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);


//-- Instanciar la UART
uart_tx_module u_uart_tx0 (
    .clk(clk),
    .start_in(btn_up_press),
    .data_in("A"),   

    .tx_pin_out(uart_tx),   
    .busy_out(),     
    .done_out()
);

//-- TEST
assign leds[15] = btn_up;

endmodule
```
¡¡Funciona!! Este es el resultado tras apretar varias veces el pulsador:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img06-tx_char.png)  

## Ejemplo 39: tx_chars_time.v

En este ejemplo se envían los caracteres de la 'A' a la 'Z' a velocidad lenta

* **Fichero**: tx_chars_time.v

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Transmitir automaticamente y a velocidad lenta las letras
//-- de la 'A' a la 'Z'
module tx_chars_time (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    output wire uart_rx_async,
    output wire uart_tx
);
    
//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);

//────────────────────────────
//──  PRESCALER
//────────────────────────────
reg next;
prescaler #(
    .N(26)
) u_prescaler0 (
    .clk(clk),
    .signal(),
    .done(next)
);

//────────────────────────────────────────────
//── UART: TRANSMISOR
//────────────────────────────────────────────
//-- Instanciar la UART
wire transmit;
uart_tx_module u_uart_tx0 (
    .clk(clk),
    .start_in(transmit),
    .data_in(char),   

    .tx_pin_out(uart_tx),   
    .busy_out(),     
    .done_out()
);

//-- Contador: Caracteres desde 'A' a la 'Z'
reg [7:0] char = 8'h41;
wire reset;
always @(posedge clk) begin
    if (reset)
        char <= 8'h41;
    else if (transmit)
        char <= char + 1;
end

assign reset = (char == ("Z"+1));

//-- Realizar la transmision (bien automatica o bien manual)
assign transmit = next | btn_up_press;

//-- TEST
assign leds[15] = btn_up;
assign leds[7:0] = char;

endmodule
```
Este es el resultado:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-01-img07-tx_chars_time.png)  

## Ejemplo 40: tx_str.v 

Envío de la cadela "HOLA..." periódicamente (o cualdo se pulse el botón up). Para hacer la transmisión de la cadena se usa un autómata. El último carácter de la cadena debe ser 0. Así es como se detecta que la transmisión ha terminado

* **Fichero**: tx_str.v

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Imprimir la cadena HOLA...
module tx_str (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    output wire uart_rx_async,
    output wire uart_tx
);
    
//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);

//────────────────────────────
//──  PRESCALER
//────────────────────────────
wire timer;
prescaler #(
    .N(26)
) u_prescaler0 (
    .clk(clk),
    .signal(),
    .done(timer)
);

//────────────────────────────────────────────
//── UART: TRANSMISOR
//────────────────────────────────────────────
//-- Instanciar la UART
wire transmit;
uart_tx_module u_uart_tx0 (
    .clk(clk),
    .start_in(transmit),
    .data_in(car),   

    .tx_pin_out(uart_tx),   
    .busy_out(),     
    .done_out(done)
);


//────────────────────────────────────────────
//──   AUTOMATA
//────────────────────────────────────────────
reg E0 = 1;  //-- Idle
reg E1 = 0;  //-- Obtener caracter
reg E2 = 0;  //-- Transmitir caracter

//--       start      car!=0
//--   E0  ------> E1 -------> E2
//--   E0  <------ E1 <------- E2
//--       car==0       done

//-- Señales
wire start;
reg [7:0] car;
reg [2:0] adr;
wire transmit;
wire is_car0;
assign is_car0 = (car==0);

//──── Evolucion del estado
wire next;

always @(posedge clk) begin
    if (next) begin
        E1 <= E0 | E2;
        E2 <= E1 & T12;
        E0 <= E1 & T10;
    end
end

//── Transiciones
wire T01;
wire T12;
wire T10;
wire T21;
wire done;
assign T01 = E0 && start;
assign T12 = E1 && !is_car0;
assign T10 = E1 && is_car0;
assign T21 = E2 && done;

//── Siguiente estado
assign next = (T01 | T12 | T10 | T21);

//── Comienzo de la transmicion
assign start = btn_up_press | timer;

//── Lectura de los caracteres
always @* begin
    case (adr)
        3'h0: car <= "H";
        3'h1: car <= "O";
        3'h2: car <= "L";
        3'h3: car <= "A";
        3'h4: car <= ".";
        3'h5: car <= ".";
        3'h6: car <= ".";
        default: car <= 8'h0;
    endcase
end 

//── Direccion del caracter
always @(posedge clk) begin
    if (E0)
      adr <= 0;
    else if (T12)
      adr <= adr + 1; 
end

//── Tranmision del cararacter
assign transmit = T12;


//-- TEST
assign leds[15] = E0;
assign leds[13] = E2;
assign leds[8] = btn_up;
assign leds[7:0] = car;

endmodule
```
Este es el resultado:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-02-img01-tx_str.png)  

# Sábado, 2-mayo-2026

## Ejemplo 41: rx_char.v

Vamos a construir el receptor UART. Es el módulo **uart_rx_module** que está en el fichero **uart.v**

```verilog
//──────────────────────────────
//──  RECEPTOR SERIE
//──────────────────────────────
module uart_rx_module (
    input wire clk,
    input wire rx_pin_in,       //-- Pin RX
    output wire [7:0] data_out, //-- Caracter recibido
    output wire done_out,       //-- Tic de caracter recibido
);

//-- Tiempo de bit, en ciclos
localparam CLK_PER_BIT = 868; //-- 115200 Baudios
localparam CLK_PER_BIT_DIV2 = CLK_PER_BIT >> 1;

//────────────  Sincronizador
wire rx_sync;
synchronizer u_sync0 (
    .clk(clk),
    .async_in(rx_pin_in),  //-- Entrada asíncrona
    .sync_out(rx_sync)     //-- Salida sincronizada
);

//────────────  Detectar llegada caracter nuevo
//-- Sabes que llega un caracter nuevo cuando llega un flanco
//-- de bajada por rx. Esto activa la señal start!
wire start;
negedge_detector u_neg_edge0 (
    .clk(clk),
    .value(rx_sync),
    .tic(start)
);

//──────────── Temporizador de recepcion serie
reg [9:0] cnt;
wire bit;
always @(posedge clk) begin
    if (E_IDLE)
        cnt <= CLK_PER_BIT_DIV2;  //-- Valor inicial: medio periodo de bit
    else if (bit)
        cnt <= CLK_PER_BIT;  //-- Reiniciar. Siguiente bit
    else
        cnt <= cnt - 1;  //-- Un ciclo menos 
end

//-- La cuenta ha finalizado!
assign bit = (cnt == 10'h0);

//-- Bits de START y STOP
localparam START = 1'b0;
localparam STOP = 1'b1;

////────────────  Registro de recepcion
//-- Contiene bit de start, 8 bits de datos y uno de stop
//-- Una vez recibido el caracter, contiene:
//--   9  | 8 7 6 5 4 3 2 1 | 0
//-- STOP |    DATA         | START
reg [9:0] data_reg = 10'b0;
always @(posedge clk) begin
    //-- Leer el bit recibido
    //-- Se reciben de izquierda a derecha. Con cada bit
    //-- el receptor se desplaza hacia la derecha y el bit
    //-- recibido se mete como el de mayor peso
    if (bit)
        data_reg = {rx_sync, data_reg[9:1]};
end


//────────────────────────────────
//──    AUTOMATA
//────────────────────────────────
//-- Se usa una máquina de estados con codificacion 1-HOT

//--       transmit         bit        bit     bit        bit        bit
//--  E_IDLE ──────> E_START ─> E_BIT0 ──> ... ──> E_BIT7 ──> E_STOP ───> +
//--     ^                                                                |
//--     |                                                                |
//--     +-──────────────────────────────<────────────────────────────────+

//-- Estados
reg E_IDLE  = 1;  //-- Reposo. Esperando
reg E_START = 0;  //-- Recepcion bit de start
reg E_BIT0  = 0;  //-- Recepcion bit0
reg E_BIT1  = 0;  //-- Recepcion bit1
reg E_BIT2  = 0;  //-- Recepcion bit2
reg E_BIT3  = 0;  //-- Recepcion bit3
reg E_BIT4  = 0;  //-- Recepcion bit4
reg E_BIT5  = 0;  //-- Recepcion bit5
reg E_BIT6  = 0;  //-- Recepcion bit6
reg E_BIT7  = 0;  //-- Recepcion bit7
reg E_STOP  = 0;  //-- Recepcion del bit de stop


//-- Cambio de estado
wire next;
always @(posedge clk) begin
    if (next) begin
        E_START <= E_IDLE;
        E_BIT0 <= E_START;
        E_BIT1 <= E_BIT0;
        E_BIT2 <= E_BIT1; 
        E_BIT3 <= E_BIT2;
        E_BIT4 <= E_BIT3;
        E_BIT5 <= E_BIT4;
        E_BIT6 <= E_BIT5;
        E_BIT7 <= E_BIT6;
        E_STOP <= E_BIT7;
        E_IDLE <= E_STOP;
    end 
end

//----- Transiciones
wire Tstart;  //-- E_IDLE --> E_START
assign Tstart = E_IDLE & start;

//-- Transiciones de bit
wire Tbit;
assign Tbit = (E_START || E_BIT0 || E_BIT1 || E_BIT2 ||
               E_BIT3  || E_BIT4 || E_BIT5 || E_BIT6 ||
               E_BIT7  || E_STOP) & bit;

//-- Siguiente estado
assign next = Tstart || Tbit;

//-- Señal de done
assign done_out = E_STOP & bit;

//-- Datos recibidos
assign data_out = data_reg[8:1];


endmodule
```

El ejemplo captura en un registro el dato recibido y lo saca por los LEDs para comprobar lo recibido:

* **Fichero**: rx_char.v

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Recibir un caracter por el puerto serie y 
//-- mostrarlo en los LEDs
module rx_char (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    input wire uart_rx_async,
    output wire uart_tx
);
    

//────────────────────────────────────────────
//── UART: RECEPTOR
//────────────────────────────────────────────
wire [7:0] car;
wire done;
uart_rx_module u_uart_rx0 (
    .clk(clk),
    
    .rx_pin_in(uart_rx_async),
    .data_out(car), 
    .done_out(done)
);


//────────────────────────────────────────────
//──  MAIN
//────────────────────────────────────────────

//-- Capturar dato recibido
reg [7:0] data = 0;
always @(posedge clk) begin
   if (done)
     data <= car;  
end

//-- Conectar la salida del receptor a los LEDs
assign leds[7:0] = data;

//────────────────────────────────────────────
//──  ELIMINAR WARNINGS
//────────────────────────────────────────────
//-- Conexion de las señales de salida NO USADAS
//-- para eliminar los warnings

//-- Puerto serie
assign uart_tx = 1;

//-- VGA
assign vga_red = 4'h0;
assign vga_blue = 4'h0;
assign vga_green = 4'h0;
assign vga_hsync = 0;
assign vga_vsync = 0;

//-- DISPLAY 7seg
assign segments = 8'hF;
assign display_sel = 4'hF;

endmodule
```

El ejemplo funciona perfectamente. Todo lo enviado se ve en los LEDs

## Ejemplo 42: rx_leds.v

Cuando se envía por el puerto serie el carácter '0', se cambia de estado el LED0, y con '1' el LED1. Con este ejemplo comprobamos que se recibe el dato exactamente

* **Fichero**: rx_leds.v

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Recibir un caracter por el puerto serie y 
//-- mostrarlo en los LEDs
module rx_leds (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    input wire uart_rx_async,
    output wire uart_tx
);
    

//────────────────────────────────────────────
//── UART: RECEPTOR
//────────────────────────────────────────────
wire [7:0] car;
wire done;
uart_rx_module u_uart_rx0 (
    .clk(clk),
    
    .rx_pin_in(uart_rx_async),
    .data_out(car), 
    .done_out(done)
);

//────────────────────────────────────────────
//──  MAIN
//────────────────────────────────────────────

//─── Control del LED0 con '0'
reg led0 = 0;
wire is_0;
always @(posedge clk) begin
    if (done && is_0)
        led0 <= ~led0; 
end

assign is_0 = (car == "0");
assign leds[0] = led0;

//─── Control del LED1 con '1'
reg led1 = 0;
wire is_1;
always @(posedge clk) begin
    if (done && is_1)
        led1 <= ~led1; 
end

assign is_1 = (car == "1");
assign leds[1] = led1;




//────────────────────────────────────────────
//──  ELIMINAR WARNINGS
//────────────────────────────────────────────
//-- Conexion de las señales de salida NO USADAS
//-- para eliminar los warnings

//-- Puerto serie
assign uart_tx = 1;

//-- VGA
assign vga_red = 4'h0;
assign vga_blue = 4'h0;
assign vga_green = 4'h0;
assign vga_hsync = 0;
assign vga_vsync = 0;

//-- DISPLAY 7seg
assign segments = 8'hF;
assign display_sel = 4'hF;

endmodule
```

Funciona perfectamente

## Ejemplo 43: echo.v

La prueba definitiva del puerto serie es el programa de eco... volver a enviar cualquier carácter recibido

* **Fichero**: echo.v

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Hacer de eco de todos los caracteres recibidos
module echo (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    input wire uart_rx_async,
    output wire uart_tx
);
    

//────────────────────────────────────────────
//── UART: RECEPTOR
//────────────────────────────────────────────
wire [7:0] car;
wire rcv_done;
uart_rx_module u_uart_rx0 (
    .clk(clk),
    
    .rx_pin_in(uart_rx_async),
    .data_out(car), 
    .done_out(rcv_done)
);

//────────────────────────────────────────────
//── UART: TRANSMISOR
//────────────────────────────────────────────
uart_tx_module u_uart_tx0 (
    .clk(clk),
    .start_in(rcv_done),
    .data_in(car),   

    .tx_pin_out(uart_tx),   
    .busy_out(),     
    .done_out()
);

//────────────────────────────────────────────
//──  MAIN
//────────────────────────────────────────────

//-- Capturar el caracter recibido y mandarlo a los leds
reg [7:0] data;
always @(posedge clk) begin
    if (rcv_done)
        data <= car;
end

assign leds[7:0] = data;


//────────────────────────────────────────────
//──  ELIMINAR WARNINGS
//────────────────────────────────────────────
//-- Conexion de las señales de salida NO USADAS
//-- para eliminar los warnings

//-- VGA
assign vga_red = 4'h0;
assign vga_blue = 4'h0;
assign vga_green = 4'h0;
assign vga_hsync = 0;
assign vga_vsync = 0;

//-- DISPLAY 7seg
assign segments = 8'hF;
assign display_sel = 4'hF;

endmodule
```

Este es el resultado

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-02-img02-echo.png)  

## Ejemplo 44: mem_leds.v

Vamos a empezar a sintetizar memorias, a ver qué pasa. En este primer ejemplo se usa una memoria de 32-bits, con 10 bits para las direcciones. Se inicializa con unos valores concretos, que se muestran en los LEDs

Esta es la **memoria 1**, situada en el fichero `memory.v`. Cada ejemplo utilizará una memoria diferente, inicializada con distintos valores

* **Fichero**: memory.v

```verilog
module memory1 (
    input wire clk,
    input wire [9:0] addr,
    input wire [31:0] data_in,
    input wire wr,
    output wire [31:0] data_out
);

//-- Address with
localparam ADDR_WIDTH = 10;
//-- Data with
localparam DATA_WIDTH = 32;

//-- Size of the memory
localparam SIZE = 1 << ADDR_WIDTH;

//-- Memory itself
reg [DATA_WIDTH-1:0] mem[0:SIZE-1];

//-- The data_out is a registered output (not a wire)
reg [31:0] data_out_i;
assign data_out = data_out_i;

//-- Reading port: Synchronous
always @(posedge clk)
begin
  data_out_i <= mem[addr];
end

//-- Writing port: Synchronous
always @(posedge clk)
begin
    if (wr) mem[addr] <= data_in;
end


//-- Init the memory
initial begin

    //-- Valores iniciales para pruebas
    mem[0] = 32'h0000_00AA;
    mem[1] = 32'h0000_0055;
    mem[2] = 32'h0000_00F0;
    mem[3] = 32'h0000_000F;
    mem[4] = 32'h0000_00FF;
    
    //$readmemh(ROMF, mem, 0, SIZE-1);
  
end

endmodule
```

En el ejemplo se muestra el contenido de la memoria en los LEDs. Cada vez que se aprieta el pulsador UP se pasa a la siguiente posicion de memoria

* **Fichero**: mem_leds.v
```verilog
`default_nettype none
`include "buttons.vh" 


//-- Mostrar contenido de la memoria en los leds
module mem_leds (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    input wire uart_rx_async,
    output wire uart_tx
);
    
//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);


//---- Memoria
reg [9:0] addr = 0;
wire [31:0] data;
memory1 u_mem0 (
    .clk(clk),
    .addr(addr),
    .data_in(31'h0),
    .wr(1'b0),
    .data_out(data)
);

//-- Acceso a la memoria
//-- Con el pulsador se incrementa la direccion
always @(posedge clk) begin
    if (btn_up_press)
        addr <= addr + 1;    
end


//-- Ver el contenido actual en los LEDs
assign leds = data[15:0];



//────────────────────────────────────────────
//──  ELIMINAR WARNINGS
//────────────────────────────────────────────
//-- Conexion de las señales de salida NO USADAS
//-- para eliminar los warnings
assign uart_tx = 1'b1;

//-- VGA
assign vga_red = 4'h0;
assign vga_blue = 4'h0;
assign vga_green = 4'h0;
assign vga_hsync = 0;
assign vga_vsync = 0;

//-- DISPLAY 7seg
assign segments = 8'hF;
assign display_sel = 4'hF;

endmodule
```

Al realizar el rutado esto es lo que se obtiene:

```bash
Info: Device utilisation:
Info:             SLICE_LUTX:    67/65200     0%
Info:              SLICE_FFX:    29/65200     0%
Info:                 CARRY4:     7/ 8150     0%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:                  HARD0:     0/ 1980     0%
Info:               RAMB18E1:     0/  150     0%
Info:               FIFO18E1:     0/   75     0%
Info:           RAMBFIFO36E1:     0/   75     0%
Info:               RAMB36E1:     1/   75     1%
Info:                DSP48E1:     0/  120     0%
Info:                    PAD:    66/  512    12%
Info:          IOB33M_OUTBUF:     0/  120     0%
Info:          IOB33S_OUTBUF:     0/  120     0%
Info:           IOB33_OUTBUF:    43/  250    17%
Info:        IOB33M_INBUF_EN:     0/  120     0%
Info:        IOB33S_INBUF_EN:     0/  120     0%
Info:         IOB33_INBUF_EN:    23/  250     9%
Info:   IOB33M_TERM_OVERRIDE:     0/  120     0%
Info:   IOB33S_TERM_OVERRIDE:     0/  120     0%
Info:    IOB33_TERM_OVERRIDE:     0/  250     0%
Info:          PULL_OR_KEEP1:     0/  490     0%
Info:               IDELAYE2:     0/  250     0%
Info:           OLOGICE3_TFF:     0/  250     0%
Info:         OLOGICE3_OUTFF:     0/  250     0%
Info:          OLOGICE3_MISR:     0/  250     0%
Info:              OSERDESE2:     0/  250     0%
Info:           ILOGICE3_IFF:     0/  250     0%
Info:   ILOGICE3_ZHOLD_DELAY:     0/  250     0%
Info:              ISERDESE2:     0/  250     0%
Info:                  BUFIO:     0/   20     0%
Info:             IDELAYCTRL:     0/    5     0%
Info:               BUFGCTRL:     1/   32     3%
Info:                  BSCAN:     0/    4     0%
Info:                   BUFG:     0/   32     0%
Info:                 BUFHCE:     0/   72     0%
Info:               DCIRESET:     0/    1     0%
Info:               DNA_PORT:     0/    1     0%
Info:              EFUSE_USR:     0/    1     0%
Info:              FRAME_ECC:     0/    1     0%
Info:          GTPE2_CHANNEL:     0/    4     0%
Info:           GTPE2_COMMON:     0/    1     0%
Info:            IBUFDS_GTE2:     0/    2     0%
Info:                   ICAP:     0/    2     0%
Info:               INVERTER:     0/  120     0%
Info:             MMCME2_ADV:     0/    5     0%
Info:           OLOGICE2_TFF:     0/  250     0%
Info:         OLOGICE2_OUTFF:     0/  250     0%
Info:              PLLE2_ADV:     0/    5     0%
Info:              SELMUX2_1:     3/25450     0%
Info:                STARTUP:     0/    1     0%
Info:             USR_ACCESS:     0/    1     0%
Info:                 BUFFER:     0/   22     0%
Info:           ILOGICE2_IFF:     0/  250     0%
Info:          OLOGICE2_MISR:     0/  250     0%
```

De todos los recursos nos fijamos que hay 1 unidad de **RAMB36E1**. Así que parece que lo ha detectado

El programa funciona perfectamente

## Ejemplo 45-mem_leds2.v

Este ejemplo es similar, pero ahora se usan otros datos para la memoria. También se usa el botón DOWN para ver la posicion de memoria anterior. La nueva memoria es la **memory2**, que es igual a **memory1**, pero con estos valores de inicializacion:

```verilog
//-- Init the memory
initial begin

    //-- Valores iniciales para pruebas
    mem[0] = 32'h0000_F000;
    mem[1] = 32'h0000_0F00;
    mem[2] = 32'h0000_00F0;
    mem[3] = 32'h0000_000F;
    mem[4] = 32'h0000_FFFF;
 
end
```

Este es el programa de ejemplo. Con los pulsadores UP y DOWN nos movemos por la memoria, observando todo su contenido...

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Mostrar contenido de la memoria en los leds
module mem_leds2 (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    input wire uart_rx_async,
    output wire uart_tx
);
    
//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);

wire btn_down;
wire btn_down_press;
normal_button u_btn1 (
    .clk(clk),
    .btn_pin(buttons[BTN_DOWN]),  
    .btn_state(btn_down),
    .tic_press(btn_down_press),
    .tic_release(),
);

//---- Memoria
reg [9:0] addr = 0;
wire [31:0] data;
memory2 u_mem0 (
    .clk(clk),
    .addr(addr),
    .data_in(31'h0),
    .wr(1'b0),
    .data_out(data)
);

//-- Acceso a la memoria
//-- Con el pulsador se incrementa la direccion
always @(posedge clk) begin
    if (btn_up_press)
        addr <= addr + 1;  
    else if (btn_down_press)
        addr <= addr - 1;  
end


//-- Ver el contenido actual en los LEDs
assign leds = data[15:0];



//────────────────────────────────────────────
//──  ELIMINAR WARNINGS
//────────────────────────────────────────────
//-- Conexion de las señales de salida NO USADAS
//-- para eliminar los warnings
assign uart_tx = 1'b1;

//-- VGA
assign vga_red = 4'h0;
assign vga_blue = 4'h0;
assign vga_green = 4'h0;
assign vga_hsync = 0;
assign vga_vsync = 0;

//-- DISPLAY 7seg
assign segments = 8'hF;
assign display_sel = 4'hF;

endmodule
```

Funciona perfectamente! Las posiciones en las que no hemos puesto información, todos los LEDs permanecen a 0

## Ejemplo 46: mem_leds3.v

Este ejemplo es similar, pero ahora con las teclas izquierda y derecha se pueden ver los 16 bits de mayor o menor peso. Así es posible comprobar que el valor completo de 32 bits es correcto

Funciona muy bien....

## Ejemplo 47: mem_disp7.v

Este ejemplo es también similar, pero ahora se muestra la información a la vez en los displays de 7 segmentos y en los LEDs.
Funciona muy muy bien!!!!

## Ejemplo 48: mem_disp7_2.v

En este ejemplo ya tengo completo el **Memory monitor** inicial. Con los switches se puede establecer la dirección a leer, que se captura con el botón central. Los botones arriba y abajo incrementan/decrementan la dirección actual, y los pulsadores izquierda/derecha permiten ver en el display/led los valores altos bajos

He hecho una modificación muy interesante: En el display se muestra inicialmente el dato bajo, y en los LEDs el alto. Así se puede ver el dato completo, una parte como número hexadecimal y la otra como binario. Si se aprieta el pulsador izquierdo, en los displays se ve el dato de mayor peso, y en los leds el de menor (a la inversa). Esto va a resultar muy muy util para hacer depuraciones y comprobar la memoria

## Ejemplo 49: mem_monitor.v

En esta versión del monitor la memoria se carga con el contenido de un fichero. Este es el módulo **memory4**, que se carga desde el fichero pasado como parámetro

```verilog
module memory4 (
    input wire clk,
    input wire [9:0] addr,
    input wire [31:0] data_in,
    input wire wr,
    output wire [31:0] data_out
);

//-- Nombre del fichero
parameter MEMFILE = "test-01.mem";

//-- Address with
localparam ADDR_WIDTH = 10;
//-- Data with
localparam DATA_WIDTH = 32;

//-- Size of the memory
localparam SIZE = 1 << ADDR_WIDTH;

//-- Memory itself
reg [DATA_WIDTH-1:0] mem[0:SIZE-1];

//-- The data_out is a registered output (not a wire)
reg [31:0] data_out_i;
assign data_out = data_out_i;

//-- Reading port: Synchronous
always @(posedge clk)
begin
  data_out_i <= mem[addr];
end

//-- Writing port: Synchronous
always @(posedge clk)
begin
    if (wr) mem[addr] <= data_in;
end


//-- Init the memory
initial begin

    //-- Leer memoria de un fichero
    $readmemh(MEMFILE, mem, 0, SIZE-1);
  
end

endmodule
```

Este es el ejemplo que instanacia la memoria y permite navegar por ella

* **Fichero**: mem_monitor.v

```verilog
`default_nettype none
`include "buttons.vh" 


//-- Mostrar contenido de la memoria en los 7 segmentos y
//-- los LEDs
module mem_monitor (
    input wire clk, 

    //-- BOTONES
    input wire [4:0] buttons,

    //-- SWITCHES
    input wire [15:0] switches,

    //-- LEDS 
    output wire [15:0] leds,

    //-- DIPLAY 7 SEGMENTOS
    output wire [7:0] segments,
    output wire [3:0] display_sel,

    //-- VGA
    output wire [3:0] vga_red,
    output wire [3:0] vga_blue,
    output wire [3:0] vga_green,
    output wire       vga_hsync,
    output wire       vga_vsync,

    //-- UART
    input wire uart_rx_async,
    output wire uart_tx
);
    
//────────────────────────────────────────────
//── PULSADORES
//────────────────────────────────────────────
wire btn_up;
wire btn_up_press;
normal_button u_btn0 (
    .clk(clk),
    .btn_pin(buttons[BTN_UP]),  
    .btn_state(btn_up),
    .tic_press(btn_up_press),
    .tic_release(),
);

wire btn_down;
wire btn_down_press;
normal_button u_btn1 (
    .clk(clk),
    .btn_pin(buttons[BTN_DOWN]),  
    .btn_state(btn_down),
    .tic_press(btn_down_press),
    .tic_release(),
);

wire btn_left;
wire btn_left_press;
normal_button u_btn2 (
    .clk(clk),
    .btn_pin(buttons[BTN_LEFT]),  
    .btn_state(btn_left),
    .tic_press(btn_left_press),
    .tic_release(),
);

wire btn_right;
wire btn_right_press;
normal_button u_btn3 (
    .clk(clk),
    .btn_pin(buttons[BTN_RIGHT]),  
    .btn_state(btn_right),
    .tic_press(btn_right_press),
    .tic_release(),
);

wire btn_center;
wire btn_center_press;
normal_button u_btn4 (
    .clk(clk),
    .btn_pin(buttons[BTN_CENTER]),  
    .btn_state(btn_center),
    .tic_press(btn_center_press),
    .tic_release(),
);

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
wire [7:0] seg;      //-- Segmentos a encender
wire [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),

    //-- Conexion al display físico
    .segments_out(segments),
    .display_sel_out(display_sel)
);

//──────────────────────────────────
//── CONVERSORES BCD-7SEG
//──────────────────────────────────
wire [3:0] num;
bcd_to_7seg u_conv_bcd2seg (
    .bcd_in(num),
    .disp_out(seg)
);

//─────────────────────────────────────
//──  PRESCALER para Display 7-seg
//─────────────────────────────────────
wire [1:0] gen;

prescaler2 #(.N(20)
) u_press0 (
    .clk(clk),
    .signal(gen),  
);


//─────────────────────────
//──    MEMORIA
//─────────────────────────
reg [9:0] addr = 0;
wire [31:0] data;
memory4  #(
    .MEMFILE("test-01.mem")
) u_mem0(
    .clk(clk),
    .addr(addr),
    .data_in(31'h0),
    .wr(1'b0),
    .data_out(data)
);

//─────────────────────────
//──    MAIN
//─────────────────────────

//-- Acceso a la memoria
//-- Con el pulsador se incrementa la direccion
always @(posedge clk) begin

    //-- Incrementar direccion actual
    if (btn_up_press)
        addr <= addr + 1;  

    //-- Decrementar direccion actual
    else if (btn_down_press)
        addr <= addr - 1;  

    //-- Leer nueva direccion de los switches
    else if (btn_center_press)
        addr <= {16'h0, switches};
end

//-- Biestable para mostrar la parte alta o baja del dato de memoria
//-- en los LEDs
reg show_hi = 0;
always @(posedge clk) begin
    if (btn_left_press)
        show_hi <= 1;
    else if (btn_right_press)
        show_hi <= 0;
end


//-- Obtener los 16-bits a visualizar
wire [15:0] data_show1;
wire [15:0] data_show2;
assign data_show1 = (show_hi) ? data[31:16] : data[15:0];
assign data_show2 = (show_hi) ? data[15:0] : data[31:16];

//-- Ver el contenido actual en los LEDs
assign leds = data_show2;

//-- Seleccionar display
assign disp_sel = gen;

//-- Multiplexar los digitos BCD
assign num = gen==2'b00 ? data_show1[3:0] : 
             gen==2'b01 ? data_show1[7:4] : 
             gen==2'b10 ? data_show1[11:8] :
             gen==2'b11 ? data_show1[15:12] : 
             8'h0;


//────────────────────────────────────────────
//──  ELIMINAR WARNINGS
//────────────────────────────────────────────
//-- Conexion de las señales de salida NO USADAS
//-- para eliminar los warnings
assign uart_tx = 1'b1;

//-- VGA
assign vga_red = 4'h0;
assign vga_blue = 4'h0;
assign vga_green = 4'h0;
assign vga_hsync = 0;
assign vga_vsync = 0;

endmodule
```

Este es el fichero que se carga: **test-01**:

```
@00000000
8000CAF0 8001CAF1 8002CAF2 8003CAF3
8004CAF4 8005CAF5 8006CAF6 8007CAF7
8008CAF8 8009CAF9 800ACAFA 800BCAFB
800CCAFC 800DCAFD 800ECAFE 800FCAFF

@00000200
CAFECAC0 CAFECAC1 CAFECAC2 CAFECAC3
```

Al cargarlo esto es lo que se ve:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-02-img04-mem2.png)  

Al apretar el pulsador izquierdo se ve esto:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-02-img03-mem1.png)  

Es decir, el valor 8000CAF0!!

## Ejemplo 50: ledon.sv

Empezamos ahora a hacer pruebas con **System Verilog**. Comenzamos por el ejemplo más sencillo: encender un LED

* **Fichero**: ledon.sv

```systemverilog
//-- Encender un LED
//-- Ejemplo en system verilog

module ledon(
    output logic [15:0] leds
);

assign leds[0] = 1;

endmodule
```
Esta es la parte que hay que modificar del script `build.sh`, para leer system verilog en vez de verilog normal. En la parte de rutado no hay que modificar nada:

```bash
apio raw -- yosys -m slang \
    -p "read_slang --ignore-unknown-modules \
       -I../lib $NAME.sv" \
    -p "synth_xilinx -arch xc7 -top $NAME; \
        write_json $NAME.json" \
    -q
```

El circuito ha sintetizado perfectamente, y al cargarse se enciende el LED. ¡Esto es un gran paso!. Vamos a ir poco a poco probando ejemplos de system verilog, hasta lograr tener sintetizado el procesador HADES-V

## Ejemplo 51: leds_ports.sv

Implementación de un puerto de 16 bits. Se instancia en el modulo top. Cualquier valor que se envíe lo registra y lo vuelve a sacar. La entidad top lo saca por los leds. Es un ejemplo más complejo que el ledon, porque se usa el reloj y un registro

* **Fichero**: leds_ports.sv

```verilog
//-- Modulo leds_port.sv
//-- Puerto de salida de 16 leds

module leds_port(
    input logic clk,
    input logic rst,

    input logic [15:0] data_in,
    input logic wen,

    output logic [15:0] data_out
);

    //-- Registro para almacenar el valor de los leds
    always_ff @(posedge clk) begin
        if (rst) begin
            data_out <= 16'b0;
        end else if (wen) begin
            data_out <= data_in;
        end
    end

endmodule
```

Esta es la entidad **top**:

```verilog
module top(
    input logic clk,

    //-- BOTONES
    input wire [4:0] buttons,

    //-- LEDs
    output logic [15:0] leds
);

//-- Conexion a los leds
logic [15:0] led_o;

//-- Instanciar modulo
//-- Sacar un valor por el puerto
leds_port u1(
    .clk(clk),
    .rst(buttons[0]),

    .data_in(16'hAAAA),
    .wen(1'b1),

    .data_out(led_o)
);

//-- Sacar por los leds...
//-- Salida registrada
always_ff @( posedge clk ) begin : test
    leds <= led_o;
end

endmodule
```

La salida en los LEDs es registrada. Si no se registra, se genera este mensaje de error:

```
[...]
Info: SA placement time 0.00s
Warning: No clocks found in design

Info: Checksum: 0x86afdbcd
Info: Running post-placement legalisation...
Info: Routing global clocks...
Info:     routing clock 'u1.clk'
Info: Running router2...
Info: Setting up routing resources...
Info: Running main router loop...
ERROR: Invalid global constant node 'INT_L_X0Y23/VCC_WIRE'
1 warning, 1 error
> Abortando...
```

# Domingo, 3-Mayo-2026

## Ejemplo 52: simple_bus.sv

Probamos con más sintaxis de system verilog: las interfaces. Vamos a definir un bus muy simple, con un maestro y un esclavo. Por el bus circulan las señales `data` y `valid`. En el caso del maestro son señales de salida, pero para el esclavo son de entrada

El interfaz está definido en el fichero `interfaz.sv`:

```systemverilog
interface simple_bus;
    logic [15:0] data;
    logic       valid;

    //-- El Maestro ENVÍA datos y señal de validez
    modport master (
        output data, 
        output valid);

    //-- El Esclavo RECIBE datos y señal de validez
    modport slave  (
        input data, 
        input valid);
endinterface
```

En el fichero `simple_bus.sv` creamos un módulo para el maestro y otro para el esclavo. El maestro simplemente escribe un valor constante en el bus, y lo valida. El esclavo captura este valor en un registro, y lo devuelve por un puerto

```systemverilog
//-- Módulo Maestro: Pone un valor en el bus
module master_mod (
    simple_bus.master bus_if
);
    assign bus_if.data = 16'hAAF1;
    assign bus_if.valid = 1'b1;
endmodule

//-- Módulo Esclavo: Saca lo que llega por los LEDs
module slave_mod (
    input logic clk,
    simple_bus.slave bus_if,
    output logic [15:0] data_out
);
    always_ff @( posedge clk ) begin 
        if (bus_if.valid)
            data_out <= bus_if.data;
    end
        
endmodule
```

En el `top` se instancian un maestro y un esclavo, conectados a través del mismo bus. La salida del esclavo se conecta a los LEDs
El ejemplo funciona perfectamente! Parece que las interfaces, al menos las simples, se pueden implementar sin problemas en la Artix7 de Xilinx

## Ejemplo 53: wishbone_leds.sv

Vamos a probar con el periférico de leds para wishbone que estamos usando en el curso de HADES-V. El fichero está en system verilog, y lo proporcionan los instructores del curso

En el ejemplo se envían dos valores diferentes a los LEDs, según el estado del pulsador UP. Esta es la entidad **top**:

```systemverilog
module top(
    input logic clk,

    //-- BOTONES
    input wire [4:0] buttons,

    //-- LEDs
    output logic [15:0] leds
);

//-- Conexion a los leds
logic [15:0] led_o;

//-- Instanciar interfaz para wishbone
wishbone_interface wb_if();

//-- Instanciar los LEDs
wishbone_leds #(
    .ADDRESS(32'h0008_0000),
    .SIZE(1)
) u_wishbone_leds (
    .clk(clk),
    .rst(buttons[0]), 
    .leds(led_o),
    .wishbone(wb_if)
);

//-- Escribir un valor en los LEDs
assign wb_if.adr = 32'h0008_0000;
assign wb_if.cyc = 1;
assign wb_if.we  = 1;
assign wb_if.sel = 4'b0011;
assign wb_if.stb = 1;

//-- Seleccionar con pulsador el valor a escribir
//-- en los leds, a través del wishbone
always_comb begin : mux
    if (buttons[1])
        wb_if.dat_mosi = 32'h0000_AAAA;
    else 
        wb_if.dat_mosi = 32'h0000_5555;
end

//-- Mostrar en los LEDs
assign leds = led_o;

endmodule
```

El diseño sintetiza perfectamente. Aquí he puesto los recursos usados. Hay muchas más cosas en una Artix7, pero sólo he puesto los componentes que son diferentes de 0:

```
Info: Device utilisation:
Info:             SLICE_LUTX:     3/65200     0%
Info:              SLICE_FFX:     3/65200     0%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:                    PAD:    22/  512     4%
Info:           IOB33_OUTBUF:    16/  250     6%
Info:         IOB33_INBUF_EN:     6/  250     2%
Info:               BUFGCTRL:     1/   32     3%
```

¡Ya tenemos periférico wishbone para los LEDs!. Sintetiza perfectamente!

## Ejemplo 54: wishbone_buttons.sv

Vamos a poner en marcha los botones a través del wishbone. El circuito de prueba lo que hace es leer los 5 pulsadores y escribir sus valores en los 5 bits de mayor peso de los LEDs (Leds del 15 al 11)

Este es el diseño **top**:

```systemverilog
module top(
    input logic clk,

    //-- BOTONES
    input wire [4:0] buttons,

    //-- LEDs
    output logic [15:0] leds
);

//-- Conexion a los leds
logic [15:0] led_o;

//-- Mostrar en los LEDs
assign leds = led_o;

//-- Botones sincronizados
logic [4:0] buttons_sync;

//-- Pulsador de reset
logic rst;
assign rst = 0;

//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Dos puertos
wishbone_interface mem_bus_slaves[2]();

//-- Puerto de LEDs
localparam bit [31:0] LEDS_START = 32'h0008_0000;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

//-- Puerto de pulsadores
localparam bit [31:0] BUTTONS_START = 32'h0008_1000;
localparam bit [31:0] BUTTONS_SIZE = 32'h0000_0001;

//───────────────────────────────────────────────────────────
//──              BUS WISHBONE 
//───────────────────────────────────────────────────────────
wishbone_interconnect #(
        .NUM_SLAVES(2),
        .SLAVE_ADDRESS({
            LEDS_START,
            BUTTONS_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            BUTTONS_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
    );

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: LEDS 
//──────────────────────────────────────
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),
    .leds(leds),
    .wishbone(mem_bus_slaves[0])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: BOTONES
//──────────────────────────────────────
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons (
    .clk(clk),
    .rst(rst),
    .buttons(buttons),
    .wishbone(mem_bus_slaves[1])
);

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE PULSADORES 
//───────────────────────────────────────────────────────────
localparam BOTONES = 5;
for (genvar btn_i = 0; btn_i < BOTONES; btn_i++) begin : gen_0

    //-- Instanciar sincronizador para el boton i
    synchronizer u_sync (
        .clk(clk),
        .async_in(buttons[btn_i]),
        .sync_out(buttons_sync[btn_i])
    );
end


//───────────────────────────────────────────────────────────
//──         AUTOMATA 
//───────────────────────────────────────────────────────────
//──  Leer pulsadores y mostrar su valor en los LEDs

//── ESTADOS
logic E0 = 1;  //-- Estado inicial: Lectura botones
logic E1 = 0;  //-- Escritura en LEDs

//── TRANSICIONES
logic T01;
assign T01 = E0 && mem_bus.ack;

logic T12;
assign T12 = E1 && mem_bus.ack;

//── Logica para pasar al siguiente estado
logic next;
assign next = T01 || T12;


//── Registro intermedio con el valor de los botones
logic [4:0] btn_reg;
logic capture;
always_ff @( posedge clk ) begin 
    if (T01)
        btn_reg <= mem_bus.dat_miso[4:0];
end

//── BIESTABLES DE ESTADO
always_ff @( posedge clk ) begin 
    if (next) begin
        E0 <= E1;
        E1 <= E0;
    end
end


//── SALIDAS: Valor de las señales en cada estado
always_comb begin

    //-- Valor por defecto de las señales
    mem_bus.cyc = 0;
    mem_bus.sel = 4'b0;
    mem_bus.stb = 0;
    mem_bus.adr = 32'h0;
    mem_bus.dat_mosi = 32'h0;
    mem_bus.we = 0;

    //-- Lectura de botones
    if (E0) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0001;
        mem_bus.stb = 1;
        mem_bus.adr = BUTTONS_START;
        mem_bus.we = 0;
        //-- Se leen en la transicion en el 
        //-- registro btn_reg
    end

    //-- Escritura en LEDs
    else if (E1) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0011;
        mem_bus.stb = 1;
        mem_bus.adr = LEDS_START;
        mem_bus.we = 1;
        mem_bus.dat_mosi = {16'b0, btn_reg, 11'b0};
    end
end

endmodule
```

Sintetiza y funciona ok. Estos son los **recursos** consumidos

```
Info: Device utilisation:
Info:             SLICE_LUTX:    56/65200     0%
Info:              SLICE_FFX:    21/65200     0%
Info:                 CARRY4:     8/ 8150     0%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:                    PAD:    22/  512     4%
Info:           IOB33_OUTBUF:    16/  250     6%
Info:         IOB33_INBUF_EN:     6/  250     2%
Info:               BUFGCTRL:     1/   32     3%
Info:              SELMUX2_1:     4/25450     0%
```

## Ejemplo 55: wishbone_switches.sv

Ponemos en marcha los switches. En este programa de pruebas se muestra en los leds los switches. Si el switch 15 está a 1, en los 5 bits de menor peso de los leds se muestran los pulsadores

* **Fichero**: wishbone_switches.sv

```verilog
module top(
    input logic clk,

    //-- LEDs
    output logic [15:0] leds,

    //-- BOTONES
    input logic [4:0] buttons,

    //-- Switches
    input  logic [15:0] switches
    
);

//-- Conexion a los leds
logic [15:0] led_o;

//-- Mostrar en los LEDs
assign leds = led_o;

//-- Botones sincronizados
logic [4:0] buttons_sync;

//-- Switches sincronizados
logic [15:0] switches_sync;

//-- Pulsador de reset
logic rst;
assign rst = 0;

//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Buses para los esclavos
wishbone_interface mem_bus_slaves[3]();

//-- Puerto de LEDs
localparam bit [31:0] LEDS_START = 32'h0008_0000;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

//-- Puerto de pulsadores
localparam bit [31:0] BUTTONS_START = 32'h0008_1000;
localparam bit [31:0] BUTTONS_SIZE = 32'h0000_0001;

//-- Puerto de switches
localparam bit [31:0] SWITCHES_START = 32'h0008_2000;
localparam bit [31:0] SWITCHES_SIZE = 32'h0000_0001;

//───────────────────────────────────────────────────────────
//──              BUS WISHBONE 
//───────────────────────────────────────────────────────────
wishbone_interconnect #(
        .NUM_SLAVES(3),
        .SLAVE_ADDRESS({
            LEDS_START,
            BUTTONS_START,
            SWITCHES_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            BUTTONS_SIZE,
            SWITCHES_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
);


//──────────────────────────────────────
//──   PERIFERICO WISHBONE: LEDS 
//──────────────────────────────────────
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),
    .leds(leds),
    .wishbone(mem_bus_slaves[0])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: BOTONES
//──────────────────────────────────────
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons (
    .clk(clk),
    .rst(rst),
    .buttons(buttons),
    .wishbone(mem_bus_slaves[1])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: SWITCHES
//──────────────────────────────────────
wishbone_switches #(
    .ADDRESS(SWITCHES_START),
    .SIZE(SWITCHES_SIZE)
) u_wishbone_switches (
    .clk(clk),
    .rst(rst),
    .switches(switches),
    .wishbone(mem_bus_slaves[2])
);

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE PULSADORES 
//───────────────────────────────────────────────────────────
localparam BOTONES = 5;
for (genvar btn_i = 0; btn_i < BOTONES; btn_i++) begin : gen_0

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(buttons[btn_i]),
        .sync_out(buttons_sync[btn_i])
    );
end


//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE SWITCHES 
//───────────────────────────────────────────────────────────
localparam SWITCHES = 16;
for (genvar sw_i = 0; sw_i < SWITCHES; sw_i++) begin : gen_1

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(switches[sw_i]),
        .sync_out(switches_sync[sw_i])
    );
end



//───────────────────────────────────────────────────────────
//──         AUTOMATA 
//───────────────────────────────────────────────────────────
//──  Leer switches y pulsadores y mostrar su valor en los leds

//── ESTADOS
logic E0 = 1;  //-- Estado inicial: Lectura botones
logic E1 = 0;  //-- Lectura de switches
logic E2 = 0;  //-- Escritura en LEDs

//── TRANSICIONES
logic T01;
assign T01 = E0 && mem_bus.ack;

logic T12;
assign T12 = E1 && mem_bus.ack;

logic T20;
assign T20 = E2 && mem_bus.ack;

//── Logica para pasar al siguiente estado
logic next;
assign next = T01 || T12 || T20;


//-- Registro intermedio con el valor de los botones
logic [4:0] btn_reg;
always_ff @( posedge clk ) begin 
    if (T01)
        btn_reg <= mem_bus.dat_miso[4:0];
end

//-- Registro intermedio con el valor de los switches
logic [15:0] switches_reg;
always_ff @( posedge clk ) begin
    if (T12)
        switches_reg <= mem_bus.dat_miso[15:0];
end

//── BIESTABLES DE ESTADO
always_ff @( posedge clk ) begin 
    if (next) begin
        E0 <= E2;
        E1 <= E0;
        E2 <= E1;
    end
end

logic [15:0] data_out;

//── SALIDAS: Valor de las señales en cada estado
always_comb begin

    //-- Valor por defecto de las señales
    mem_bus.cyc = 0;
    mem_bus.sel = 4'b0;
    mem_bus.stb = 0;
    mem_bus.adr = 32'h0;
    mem_bus.dat_mosi = 32'h0;
    mem_bus.we = 0;

    //-- Lectura de botones
    if (E0) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0011;
        mem_bus.stb = 1;
        mem_bus.adr = BUTTONS_START;
        mem_bus.we = 0;
        //-- Se leen en la transicion en el 
        //-- registro btn_reg
    end

    //-- Lectura de switches
    else if (E1) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0011;
        mem_bus.stb = 1;
        mem_bus.adr = SWITCHES_START;
        mem_bus.we = 0;
        //-- Se leen en la transicion en el 
        //-- registro switches_reg
    end

    //-- Escritura en LEDs
    else if (E2) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0011;
        mem_bus.stb = 1;
        mem_bus.adr = LEDS_START;
        mem_bus.we = 1;

        //-- Si switch 15 está activo, se muestra en los LEDs
        //-- los pulsadores
        data_out = (switches_reg[15]) ? {switches_reg[15:5], btn_reg[4:0]} :
                                        {switches};
        mem_bus.dat_mosi = data_out;
    end
end

endmodule
```

Se sintetiza y funciona perfectamente. Estos son los **recursos** empleados

```
Info: Device utilisation:
Info:             SLICE_LUTX:   114/65200     0%
Info:              SLICE_FFX:    78/65200     0%
Info:                 CARRY4:    12/ 8150     0%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:                    PAD:    38/  512     7%
Info:           IOB33_OUTBUF:    16/  250     6%
Info:         IOB33_INBUF_EN:    22/  250     8%
Info:               BUFGCTRL:     1/   32     3%
```

## Ejemplo 56: uart_tx.sv

**Transmisor serie** para la uart hecho en verilog. El código es el proporcionado en el curso del HADES-V. Se encuentra en el fichero `uart_tx.sv`:

```systemverilog
/* Copyright (c) 2024 Tobias Scheipel, David Beikircher, Florian Riedl
 * Embedded Architectures & Systems Group, Graz University of Technology
 * SPDX-License-Identifier: MIT
 * ---------------------------------------------------------------------
 * File: uart_tx.sv
 */

module uart_tx_module #(
    parameter bit [31:0] CLKS_PER_BIT
) (
    input  logic clk,
    input  logic rst,
    // Input signals
    input  logic       tx_start_in,
    input  logic [7:0] tx_byte_in,
    // Output signals
    output logic       tx_serial_out,
    output logic       tx_done_out,
    output logic       tx_active_out
);

    // --------------------------------------------------------------------------------------------
    // |                                      State Machine                                       |
    // --------------------------------------------------------------------------------------------

    logic  [7:0] tx_byte_reg;
    logic [31:0] clk_count;
    logic  [3:0] bit_idx;

    enum {
        INIT,
        IDLE,
        TRANSMITT_START_BIT,
        TRANSMITT_DATA,
        TRANSMITT_STOP_BIT,
        CLEANUP
    } tx_state;

    always_ff @(posedge clk) begin
        if (rst) begin
            tx_state    <= INIT;
            tx_byte_reg <= 0;
            bit_idx     <= 0;
            clk_count   <= 0;
        end
        else begin
            // decrement clk_counter
            clk_count <= clk_count - 1;
            // handle state machine
            case (tx_state)
                INIT: begin
                    tx_byte_reg <= 0;
                    bit_idx     <= 0;
                    clk_count   <= 0;
                    tx_state    <= IDLE;
                end
                IDLE: begin
                    if (tx_start_in == 1) begin
                        tx_byte_reg <= tx_byte_in;
                        clk_count   <= CLKS_PER_BIT;
                        tx_state    <= TRANSMITT_START_BIT;
                    end
                end
                TRANSMITT_START_BIT: begin
                    if (clk_count == 0) begin
                        clk_count <= CLKS_PER_BIT;
                        bit_idx   <= 0;
                        tx_state  <= TRANSMITT_DATA;
                    end
                end
                TRANSMITT_DATA: begin
                    if (clk_count == 0) begin
                        clk_count   <= CLKS_PER_BIT;
                        tx_byte_reg <= { 1'b0, tx_byte_reg[7:1] };
                        // check if last bit transmitted
                        if (bit_idx == 7) begin tx_state <= TRANSMITT_STOP_BIT; end
                        else              begin bit_idx  <= bit_idx + 1; end
                    end
                end
                TRANSMITT_STOP_BIT: begin
                    if (clk_count == 0) begin
                        tx_state <= CLEANUP;
                    end
                end
                CLEANUP: begin
                    tx_state <= IDLE; // set done
                end
                default: begin tx_state <= INIT; end
            endcase
        end
    end

    // --------------------------------------------------------------------------------------------
    // |                                       Output Logic                                       |
    // --------------------------------------------------------------------------------------------

    assign tx_done_out = (tx_state == CLEANUP) ? 1 : 0;

    always_comb begin
        case (tx_state)
            INIT:                tx_active_out = 0;
            IDLE:                tx_active_out = 0;
            TRANSMITT_START_BIT: tx_active_out = 1;
            TRANSMITT_DATA:      tx_active_out = 1;
            TRANSMITT_STOP_BIT:  tx_active_out = 1;
            CLEANUP:             tx_active_out = 1;
            default:             tx_active_out = 0;
        endcase
    end

    always_comb begin
        case (tx_state)
            INIT:                tx_serial_out = 1;
            IDLE:                tx_serial_out = 1;
            TRANSMITT_START_BIT: tx_serial_out = 0;
            TRANSMITT_DATA:      tx_serial_out = tx_byte_reg[0];
            TRANSMITT_STOP_BIT:  tx_serial_out = 1;
            CLEANUP:             tx_serial_out = 1;
            default:             tx_serial_out = 1;
        endcase
    end

endmodule
```
Este es el ejemplo, que funciona igual que el anterior: poner en los leds el estado de los switches/pulsadores. Además, al apretar el pulsador central se envía el carácter `A`

Estos son los resultados de la **síntesis**:

```
Info: Device utilisation:
Info:             SLICE_LUTX:   306/65200     0%
Info:              SLICE_FFX:   125/65200     0%
Info:                 CARRY4:    21/ 8150     0%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:                    PAD:    39/  512     7%
Info:           IOB33_OUTBUF:    17/  250     6%
Info:         IOB33_INBUF_EN:    22/  250     8%
Info:               BUFGCTRL:     1/   32     3%
Info:              SELMUX2_1:    51/25450     0%
```

El circuito funciona perfectamente. Ya tenemos el transmisor seríe en **system verilog**!

## Ejemplo 57: uart_rx.v

El siguiente paso es poner en marcha el receptor serie en **system verilog**. Voy a usar también el código que nos han proporcionado en el curso del HADES-V

* **Fichero**: uart_rx.v

```systemverilog
/* Copyright (c) 2024 Tobias Scheipel, David Beikircher, Florian Riedl
 * Embedded Architectures & Systems Group, Graz University of Technology
 * SPDX-License-Identifier: MIT
 * ---------------------------------------------------------------------
 * File: uart_tx.sv
 */

module uart_tx_module #(
    parameter bit [31:0] CLKS_PER_BIT
) (
    input  logic clk,
    input  logic rst,
    // Input signals
    input  logic       tx_start_in,
    input  logic [7:0] tx_byte_in,
    // Output signals
    output logic       tx_serial_out,
    output logic       tx_done_out,
    output logic       tx_active_out
);

    // --------------------------------------------------------------------------------------------
    // |                                      State Machine                                       |
    // --------------------------------------------------------------------------------------------

    logic  [7:0] tx_byte_reg;
    logic [31:0] clk_count;
    logic  [3:0] bit_idx;

    enum {
        INIT,
        IDLE,
        TRANSMITT_START_BIT,
        TRANSMITT_DATA,
        TRANSMITT_STOP_BIT,
        CLEANUP
    } tx_state;

    always_ff @(posedge clk) begin
        if (rst) begin
            tx_state    <= INIT;
            tx_byte_reg <= 0;
            bit_idx     <= 0;
            clk_count   <= 0;
        end
        else begin
            // decrement clk_counter
            clk_count <= clk_count - 1;
            // handle state machine
            case (tx_state)
                INIT: begin
                    tx_byte_reg <= 0;
                    bit_idx     <= 0;
                    clk_count   <= 0;
                    tx_state    <= IDLE;
                end
                IDLE: begin
                    if (tx_start_in == 1) begin
                        tx_byte_reg <= tx_byte_in;
                        clk_count   <= CLKS_PER_BIT;
                        tx_state    <= TRANSMITT_START_BIT;
                    end
                end
                TRANSMITT_START_BIT: begin
                    if (clk_count == 0) begin
                        clk_count <= CLKS_PER_BIT;
                        bit_idx   <= 0;
                        tx_state  <= TRANSMITT_DATA;
                    end
                end
                TRANSMITT_DATA: begin
                    if (clk_count == 0) begin
                        clk_count   <= CLKS_PER_BIT;
                        tx_byte_reg <= { 1'b0, tx_byte_reg[7:1] };
                        // check if last bit transmitted
                        if (bit_idx == 7) begin tx_state <= TRANSMITT_STOP_BIT; end
                        else              begin bit_idx  <= bit_idx + 1; end
                    end
                end
                TRANSMITT_STOP_BIT: begin
                    if (clk_count == 0) begin
                        tx_state <= CLEANUP;
                    end
                end
                CLEANUP: begin
                    tx_state <= IDLE; // set done
                end
                default: begin tx_state <= INIT; end
            endcase
        end
    end

    // --------------------------------------------------------------------------------------------
    // |                                       Output Logic                                       |
    // --------------------------------------------------------------------------------------------

    assign tx_done_out = (tx_state == CLEANUP) ? 1 : 0;

    always_comb begin
        case (tx_state)
            INIT:                tx_active_out = 0;
            IDLE:                tx_active_out = 0;
            TRANSMITT_START_BIT: tx_active_out = 1;
            TRANSMITT_DATA:      tx_active_out = 1;
            TRANSMITT_STOP_BIT:  tx_active_out = 1;
            CLEANUP:             tx_active_out = 1;
            default:             tx_active_out = 0;
        endcase
    end

    always_comb begin
        case (tx_state)
            INIT:                tx_serial_out = 1;
            IDLE:                tx_serial_out = 1;
            TRANSMITT_START_BIT: tx_serial_out = 0;
            TRANSMITT_DATA:      tx_serial_out = tx_byte_reg[0];
            TRANSMITT_STOP_BIT:  tx_serial_out = 1;
            CLEANUP:             tx_serial_out = 1;
            default:             tx_serial_out = 1;
        endcase
    end

endmodule
```

Este ejemplo muestra en la parte baja de los LEDs el carácter recibido. Al apretar el botón central se envía el carácter `A`. En los leds superiores se muestran los swithces y/o pulsadores (como en el ejemplo anterior)

```systemverilog
module top(
    input logic clk,

    //-- LEDs
    output logic [15:0] leds,

    //-- BOTONES
    input logic [4:0] buttons,

    //-- Switches
    input  logic [15:0] switches,
    
    //-- SERIAL PORT
    input  logic uart_rx_async,
    output logic uart_tx
);

//-- Parametros del reloj
localparam real SYS_CLK_FREQ_MHZ = 100;
localparam real SYS_CLK_PERIOD_PS = (1 / SYS_CLK_FREQ_MHZ)*1000*1000;
localparam int  SIM_CLK_PERIOD = int'(SYS_CLK_PERIOD_PS);
localparam real CLK_FREQUENCY_MHZ = SYS_CLK_FREQ_MHZ;

//-- Parametros para la UART
localparam int BAUD_RATE = 115200;
localparam int CLKS_PER_BIT =int'(CLK_FREQUENCY_MHZ*1_000_000.0/BAUD_RATE);

//-- Conexion a los leds
logic [15:0] leds_o;

//-- Botones sincronizados
logic [4:0] buttons_sync;

//-- Switches sincronizados
logic [15:0] switches_sync;

//-- Cable de recepcion serie
logic rx_serial_in;

//-- Pulsador de reset
logic rst;
assign rst = 0;

//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Buses para los esclavos
wishbone_interface mem_bus_slaves[3]();

//-- Puerto de LEDs
localparam bit [31:0] LEDS_START = 32'h0008_0000;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

//-- Puerto de pulsadores
localparam bit [31:0] BUTTONS_START = 32'h0008_1000;
localparam bit [31:0] BUTTONS_SIZE = 32'h0000_0001;

//-- Puerto de switches
localparam bit [31:0] SWITCHES_START = 32'h0008_2000;
localparam bit [31:0] SWITCHES_SIZE = 32'h0000_0001;

//───────────────────────────────────────────────────────────
//──              BUS WISHBONE 
//───────────────────────────────────────────────────────────
wishbone_interconnect #(
        .NUM_SLAVES(3),
        .SLAVE_ADDRESS({
            LEDS_START,
            BUTTONS_START,
            SWITCHES_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            BUTTONS_SIZE,
            SWITCHES_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
);


//──────────────────────────────────────
//──   PERIFERICO WISHBONE: LEDS 
//──────────────────────────────────────
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),
    .leds(leds_o),
    .wishbone(mem_bus_slaves[0])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: BOTONES
//──────────────────────────────────────
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons (
    .clk(clk),
    .rst(rst),
    .buttons(buttons),
    .wishbone(mem_bus_slaves[1])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: SWITCHES
//──────────────────────────────────────
wishbone_switches #(
    .ADDRESS(SWITCHES_START),
    .SIZE(SWITCHES_SIZE)
) u_wishbone_switches (
    .clk(clk),
    .rst(rst),
    .switches(switches),
    .wishbone(mem_bus_slaves[2])
);

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE PULSADORES 
//───────────────────────────────────────────────────────────
localparam BOTONES = 5;
for (genvar btn_i = 0; btn_i < BOTONES; btn_i++) begin : gen_0

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(buttons[btn_i]),
        .sync_out(buttons_sync[btn_i])
    );
end


//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE SWITCHES 
//───────────────────────────────────────────────────────────
localparam SWITCHES = 16;
for (genvar sw_i = 0; sw_i < SWITCHES; sw_i++) begin : gen_1

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(switches[sw_i]),
        .sync_out(switches_sync[sw_i])
    );
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE RX
//───────────────────────────────────────────────────────────
synchronizer u_rx_sync (
    .clk(clk),
    .async_in(uart_rx_async),
    .sync_out(rx_serial_in)
);

//───────────────────────────────────────────────────────────
//──         AUTOMATA 
//───────────────────────────────────────────────────────────
//──  Leer switches y pulsadores y mostrar su valor en los leds

//── ESTADOS
logic E0 = 1;  //-- Estado inicial: Lectura botones
logic E1 = 0;  //-- Lectura de switches
logic E2 = 0;  //-- Escritura en LEDs

//── TRANSICIONES
logic T01;
assign T01 = E0 && mem_bus.ack;

logic T12;
assign T12 = E1 && mem_bus.ack;

logic T20;
assign T20 = E2 && mem_bus.ack;

//── Logica para pasar al siguiente estado
logic next;
assign next = T01 || T12 || T20;


//-- Registros intermedio con el valor de los botones
logic [4:0] btn_reg;
logic [4:0] btn_reg_old;
always_ff @( posedge clk ) begin 
    if (T01) begin
        //-- Estado actual del pulsador
        btn_reg <= mem_bus.dat_miso[4:0];

        //-- Estado anterior pulsador
        btn_reg_old <= btn_reg;

    end
end

//-- Registro intermedio con el valor de los switches
logic [15:0] switches_reg;
always_ff @( posedge clk ) begin
    if (T12)
        switches_reg <= mem_bus.dat_miso[15:0];
end

//── BIESTABLES DE ESTADO
always_ff @( posedge clk ) begin 
    if (next) begin
        E0 <= E2;
        E1 <= E0;
        E2 <= E1;
    end
end

logic [15:0] data_out;

//── SALIDAS: Valor de las señales en cada estado
always_comb begin

    //-- Valor por defecto de las señales
    mem_bus.cyc = 0;
    mem_bus.sel = 4'b0;
    mem_bus.stb = 0;
    mem_bus.adr = 32'h0;
    mem_bus.dat_mosi = 32'h0;
    mem_bus.we = 0;

    //-- Lectura de botones
    if (E0) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0011;
        mem_bus.stb = 1;
        mem_bus.adr = BUTTONS_START;
        mem_bus.we = 0;
        //-- Se leen en la transicion en el 
        //-- registro btn_reg
    end

    //-- Lectura de switches
    else if (E1) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0011;
        mem_bus.stb = 1;
        mem_bus.adr = SWITCHES_START;
        mem_bus.we = 0;
        //-- Se leen en la transicion en el 
        //-- registro switches_reg
    end

    //-- Escritura en LEDs
    else if (E2) begin
        mem_bus.cyc = 1;
        mem_bus.sel = 4'b0011;
        mem_bus.stb = 1;
        mem_bus.adr = LEDS_START;
        mem_bus.we = 1;

        //-- Si switch 15 está activo, se muestra en los LEDs
        //-- los pulsadores
        data_out = (switches_reg[15]) ? {switches_reg[15:13], btn_reg[4:0], 8'h0} :
                                        {switches_reg[15:8], 8'h0};
        mem_bus.dat_mosi = {16'h0, data_out};
    end
end

//-------- Detectar cambios en el estado de los botones
//-- Pulsador central apretado
logic btn_press;
assign btn_press = btn_reg[0] & !btn_reg_old[0]; 


//───────────────────────────────────────────────────────────
//──      UART: TRANSMISOR 
//───────────────────────────────────────────────────────────
logic tx_start;
logic [7:0] tx_byte;
logic tx_serial_out;
logic tx_done;
logic tx_active;

uart_tx_module #(
   .CLKS_PER_BIT(CLKS_PER_BIT)
) u_tx (
    .clk(clk),
    .rst(rst),

    // Input signals
    .tx_start_in(tx_start),
    .tx_byte_in(tx_byte),

    // Output signals
    .tx_serial_out(tx_serial_out),
    .tx_done_out(tx_done),
    .tx_active_out(tx_active)
);

//---- Pruebas de transmisión
//-- Envio de un caracter al apretar el pulsador central
assign tx_byte = "A";
assign tx_start = btn_press;

//---- Conectar el pin TX
assign uart_tx = tx_serial_out;


//───────────────────────────────────────────────────────────
//──      UART: RECEPTOR
//───────────────────────────────────────────────────────────
logic [7:0] rx_byte;
logic rx_done;
logic rx_error;

uart_rx #(
    .CLKS_PER_BIT(CLKS_PER_BIT)
) u_rx (
    .clk(clk),
    .rst(rst),

    // Serial input
    .rx_serial_in(rx_serial_in),

    // Output signals
    .rx_byte_out(rx_byte),
    .rx_done_out(rx_done),
    .rx_error_out(rx_error)
);

//-- Capturar el dato recibido
logic [7:0] rx_byte_r;
always_ff @( posedge(clk) ) begin
    if (rx_done) begin
        rx_byte_r <= rx_byte;
    end
end

//-- Sacar información por los LEDs
always_ff @(posedge(clk)) begin
    leds <= {leds_o[15:8], rx_byte_r};
end

endmodule
```

Sintetiza y funciona perfectamente. **Recursos**:

```
Info: Device utilisation:
Info: 	          SLICE_LUTX:   481/65200     0%
Info: 	           SLICE_FFX:   177/65200     0%
Info: 	              CARRY4:    30/ 8150     0%
Info: 	          PSEUDO_GND:     1/18055     0%
Info: 	          PSEUDO_VCC:     1/18055     0%
Info: 	                 PAD:    40/  512     7%
Info: 	        IOB33_OUTBUF:    17/  250     6%
Info: 	      IOB33_INBUF_EN:    23/  250     9%
Info: 	           SELMUX2_1:   101/25450     0%
```

# Lunes, 4-Mayo-2026

## Ejemplo 58: wishbone_uart.sv

Puesta en marcha de la UART a través del bus wishbone. El circuito de ejemplo hace eco y muestra lo recibido en los LEDs

* **Fichero**: wishbone_uart.sv

```systemverilog
module top(
    input logic clk,

    //-- LEDs
    output logic [15:0] leds,

    //-- BOTONES
    input logic [4:0] buttons,

    //-- Switches
    input  logic [15:0] switches,
    
    //-- SERIAL PORT
    input  logic uart_rx_async,
    output logic uart_tx
);

//-- Parametros del reloj
localparam real SYS_CLK_FREQ_MHZ = 100;
localparam real SYS_CLK_PERIOD_PS = (1 / SYS_CLK_FREQ_MHZ)*1000*1000;
localparam int  SIM_CLK_PERIOD = int'(SYS_CLK_PERIOD_PS);
localparam real CLK_FREQUENCY_MHZ = SYS_CLK_FREQ_MHZ;

//-- Parametros para la UART
localparam int UART_BAUD_RATE = 115200;
localparam int CLKS_PER_BIT =
    int'(CLK_FREQUENCY_MHZ*1_000_000.0/UART_BAUD_RATE);

//-- Conexion a los leds
logic [15:0] leds_o;

//-- Botones sincronizados
logic [4:0] buttons_sync;

//-- Switches sincronizados
logic [15:0] switches_sync;

//-- Cable de recepcion serie
logic rx_serial_in;

//-- Pulsador de reset
logic rst;
assign rst = 0;

logic rx_full;
logic tx_empty;

//-- Pines de la UART
logic uart_interrupt;

//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Buses para los esclavos
wishbone_interface mem_bus_slaves[4]();

//-- Puerto de LEDs
localparam bit [31:0] LEDS_START = 32'h0008_0000;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

//-- Puerto de pulsadores
localparam bit [31:0] BUTTONS_START = 32'h0008_1000;
localparam bit [31:0] BUTTONS_SIZE = 32'h0000_0001;

//-- Puerto de switches
localparam bit [31:0] SWITCHES_START = 32'h0008_2000;
localparam bit [31:0] SWITCHES_SIZE = 32'h0000_0001;

//-- UART
localparam bit [31:0] UART_START = 32'h0008_4000;
localparam bit [31:0] UART_SIZE  = 32'h0000_0001;

//───────────────────────────────────────────────────────────
//──              BUS WISHBONE 
//───────────────────────────────────────────────────────────
wishbone_interconnect #(
        .NUM_SLAVES(4),
        .SLAVE_ADDRESS({
            LEDS_START,
            BUTTONS_START,
            SWITCHES_START,
            UART_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            BUTTONS_SIZE,
            SWITCHES_SIZE,
            UART_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
);


//──────────────────────────────────────
//──   PERIFERICO WISHBONE: LEDS 
//──────────────────────────────────────
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),
    .leds(leds_o),
    .wishbone(mem_bus_slaves[0])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: BOTONES
//──────────────────────────────────────
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons (
    .clk(clk),
    .rst(rst),
    .buttons(buttons),
    .wishbone(mem_bus_slaves[1])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: SWITCHES
//──────────────────────────────────────
wishbone_switches #(
    .ADDRESS(SWITCHES_START),
    .SIZE(SWITCHES_SIZE)
) u_wishbone_switches (
    .clk(clk),
    .rst(rst),
    .switches(switches),
    .wishbone(mem_bus_slaves[2])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: UART
//──────────────────────────────────────
logic tx_serial_out;
wishbone_uart #(
    .ADDRESS(UART_START),
    .SIZE(UART_SIZE),
    .BAUD_RATE(UART_BAUD_RATE),
    .CLK_FREQUENCY_MHZ(CLK_FREQUENCY_MHZ)
) wb_uart (
    .clk(clk),
    .rst(rst),
    .rx_serial_in(rx_serial_in),
    .tx_serial_out(tx_serial_out),
    .interrupt(uart_interrupt),
    .wishbone(mem_bus_slaves[3])
);


//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE PULSADORES 
//───────────────────────────────────────────────────────────
localparam BOTONES = 5;
for (genvar btn_i = 0; btn_i < BOTONES; btn_i++) begin : gen_0

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(buttons[btn_i]),
        .sync_out(buttons_sync[btn_i])
    );
end


//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE SWITCHES 
//───────────────────────────────────────────────────────────
localparam SWITCHES = 16;
for (genvar sw_i = 0; sw_i < SWITCHES; sw_i++) begin : gen_1

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(switches[sw_i]),
        .sync_out(switches_sync[sw_i])
    );
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE RX
//───────────────────────────────────────────────────────────
synchronizer u_rx_sync (
    .clk(clk),
    .async_in(uart_rx_async),
    .sync_out(rx_serial_in)
);

//───────────────────────────────────────────────────────────
//──         AUTOMATA 
//───────────────────────────────────────────────────────────
//-- Hacer Eco de todo lo recibido
//-- Sacar el byte recibido por los leds

logic E0 = 1;  //-- READ RX_STATUS
logic E1 = 0;  //-- Check RX_FULL (¿Caracter recibido?)
logic E2 = 0;  //-- Write leds
logic E3 = 0;  //-- Transmit
logic E4 = 0;  //-- READ TX_STATUS
logic E5 = 0;  //-- Check Tx_EMPTY
logic E6 = 0;  //-- Read buttons
logic E7 = 0;  //-- Read switches

logic next;

logic E10; //-- cable del estado 1 al 0
logic E12; //-- cable del estado 1 al 2
logic E56; //-- Cable del estado 5 al 6
logic E54; //-- Cable del estado 5 al 4

//-- Evolucion del Estado del automata
always_ff @( posedge(clk) ) begin
    if (next) begin
        E0 <= E10  || E7;
        E1 <= E0;
        E2 <= E12; 
        E3 <= E2;
        E4 <= E3 || E54;
        E5 <= E4;
        E6 <= E56;
        E7 <= E6;
    end
end

//-- Transiciones
logic T01;
assign T01 = E0 && mem_bus.ack;

logic T10;
assign T10 = E1 && (rx_full==0); 

logic T12;
assign T12 = E1 && (rx_full);

logic T23;
assign T23 = E2 && mem_bus.ack;

logic T34;
assign T34 = E3 && mem_bus.ack;

logic T45;
assign T45 = E4 && mem_bus.ack;

logic T54;
assign T54 = E5 && (tx_empty==0);

logic T56;
assign T56 = E5 && (tx_empty);

logic T67;
assign T67 = E6 && mem_bus.ack;

logic T70;
assign T70 = E7 && mem_bus.ack;

//-- Pasar al siguiente estado
assign next = T01 || T10 || T12 || T23  || T34 || T45 ||
              T54 || T56 || T67 || T70;

//-- Leer el registro de stado del receptor
logic [7:0] rx_byte;
always_ff @( posedge(clk) ) begin
    if (T01) begin
        rx_full <= mem_bus.dat_miso[18];

        //-- Este valor solo es valido cuando rx_full==1
        rx_byte <= mem_bus.dat_miso[7:0];
    end
end

//-- Leer registro de estado del transmisor
always_ff @( posedge(clk) ) begin
    if (T45) begin
        tx_empty <= mem_bus.dat_miso[26];
    end
end

//-- Leer los pulsadores
logic [4:0] read_buttons;
always_ff @( posedge(clk) ) begin
    if (T67)
        read_buttons <= mem_bus.dat_miso[4:0];
end

//-- Leer los switches
logic [15:0] read_switches;
always_ff @( posedge(clk) ) begin
    if (T70)
        read_switches <= mem_bus.dat_miso[15:0];
end

//-- Demultiplexor de salida del estado E1
always_comb begin
    if (rx_full) begin
        E12 = E1;
        E10 = 0;
    end
    else begin
        E12 = 0;
        E10 = E1;
    end
end

//-- Demultiplexor de salida del estado E4
always_comb begin
    if (tx_empty) begin
        E56 = E5;
        E54 = 0;
    end 
    else begin
        E56 = 0;
        E54 = E5;
    end
end

//--- Generar las señales del estado actual
logic [15:0] data_out;
always_comb begin

    //-- Señales por defecto
    mem_bus.cyc = 0;
    mem_bus.stb = 0;
    mem_bus.adr = 32'h0;
    mem_bus.we = 0;
    mem_bus.sel = 4'b1111;
    mem_bus.dat_mosi = 32'h0;

    //-- Lectura del registro de estado RX de la uart
    if (E0) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = UART_START;
    end

    //-- Check RX_FULL
    else if (E1) begin
        //-- rx_full esta disponible

    end

    //-- Write Leds
    else if (E2) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 1;
        mem_bus.adr = LEDS_START;

        //-- Si switch 15 está activo, se muestra en los LEDs
        //-- los pulsadores
        data_out = (read_switches[15]) ? 
            {read_switches[15:13], read_buttons[4:0], rx_byte} :
            {read_switches[15:8], rx_byte};
        mem_bus.dat_mosi = {16'h0, data_out};
    end

    //-- Transmit! (eco)
    else if (E3) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 1;
        mem_bus.adr = UART_START;
        mem_bus.dat_mosi = {24'b0, rx_byte};
    end

    //-- Lectura de TX_EMPTY para saber cuando se ha completado
    //-- la transmision
    else if (E4) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = UART_START;
    end
    else if (E5) begin
        //-- tx_empy esta disponible
    end

    //-- Lectura de los pulsadores
    else if (E6) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = BUTTONS_START;
    end

    //-- Lectura de los switches
    else if (E7) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = SWITCHES_START;
    end
end

//---- Conectar el pin TX
assign uart_tx = tx_serial_out;

//-- Conectar los leds
assign leds = leds_o;

endmodule
```

Este es el circuito principal, que hace el eco (**top**):

```systemverilog
/* Copyright (c) 2024 Tobias Scheipel, David Beikircher, Florian Riedl
 * Embedded Architectures & Systems Group, Graz University of Technology
 * SPDX-License-Identifier: MIT
 * ---------------------------------------------------------------------
 * File: wishbone_uart.sv
 */



module wishbone_uart #(
    parameter bit [31:0] ADDRESS,
    parameter bit [31:0] SIZE,
    parameter bit [31:0] BAUD_RATE,  //-- 115200
    parameter real CLK_FREQUENCY_MHZ //-- 50Mhz (Periodo=20ns)
) (
    input logic clk,
    input logic rst,

    input  logic rx_serial_in,
    output logic tx_serial_out,

    output logic interrupt,

    wishbone_interface.slave wishbone
);

    // --------------------------------------------------------------------------------------------
    // |                                        Registers                                         |
    // --------------------------------------------------------------------------------------------

    /*
    <--------- TX STATUS ---------> <-------- RX STATUS ---------> <----------> <- BUFFER ->
    |           31...24           |||          23...16           |||  15...8  |||  7...0   |
    | 31-27|   26   |  25 |  24   ||| 23-19|   18  |  17 |  16   ||| 15-----8 ||| 7------0 |
    | xxxxx|TX_EMPTY|TX_IE|TX_ERR ||| xxxxx|RX_FULL|RX_IE|RX_ERR ||| xxxxxxxx |||  BUFFER  |
    */

    /*verilator lint_off UNUSED*/
    localparam TX_EMPTY_IDX = 26;
    localparam TX_IE_IDX    = 25;
    localparam TX_ERR_IDX   = 24;
    localparam RX_FULL_IDX  = 18;
    localparam RX_IE_IDX    = 17;
    localparam RX_ERR_IDX   = 16;
    localparam BUFFER_IDX   =  0;
    /*verilator lint_on UNUSED*/

    logic [7:0] tx_buffer_reg;
    logic       tx_err_reg;
    logic       tx_intr_enable_reg;
    logic       tx_buffer_empty;

    logic [7:0] rx_buffer_reg;
    logic       rx_err_reg;
    logic       rx_intr_enable_reg;
    logic       rx_buffer_full;

    logic  wb_read_rx_status, wb_write_rx_status;
    logic [31:0] wb_dat_mosi;
    logic  wb_read_rx_buffer, wb_write_tx_buffer;
    logic  wb_read_tx_status, wb_write_tx_status;


    // --------------------------------------------------------------------------------------------
    // |                                        Interrupt                                         |
    // --------------------------------------------------------------------------------------------

    logic rx_intr_enable_sig;
    always_comb begin
        rx_intr_enable_sig = rx_intr_enable_reg;
        if (wb_write_rx_status) begin
            rx_intr_enable_sig = wb_dat_mosi[RX_IE_IDX];
        end
    end

    logic tx_intr_enable_sig;
    always_comb begin
        tx_intr_enable_sig = tx_intr_enable_reg;
        if (wb_write_rx_status) begin
            tx_intr_enable_sig = wb_dat_mosi[TX_IE_IDX];
        end
    end

    assign interrupt = ((rx_buffer_full  && rx_intr_enable_sig) ||
                        (tx_buffer_empty && tx_intr_enable_sig) );

    // --------------------------------------------------------------------------------------------
    // |                                     UART Transmitter                                     |
    // --------------------------------------------------------------------------------------------

    logic tx_start;
    /*verilator lint_off UNUSED*/
    logic tx_done;
    /*verilator lint_on UNUSED*/
    logic tx_active;

    uart_tx_module #(
        //-- Aprox: CLKS_PER_BIT = 434
        //-- Para la Alhambra deberia ser aproximadamente de 104
        .CLKS_PER_BIT(int'(CLK_FREQUENCY_MHZ*1_000_000.0/BAUD_RATE))
    ) uart_tx_module (
        .clk(clk),
        .rst(rst),
        .tx_start_in(tx_start),
        .tx_byte_in(tx_buffer_reg),
        .tx_serial_out(tx_serial_out),
        .tx_done_out(tx_done),
        .tx_active_out(tx_active)
    );

    // --------------------------------------------------------------------------------------------
    // TX - State Machine
    enum {
        TX_INIT,
        TX_BUFFER_EMPTY_IDLE,
        TX_BUFFER_FULL_START,
        TX_BUFFER_EMPTY_ACTIVE,
        TX_BUFFER_FULL_ACTIVE
    } tx_state;

    always_ff @(posedge clk) begin
        if (rst) begin
            tx_state <= TX_INIT;
        end
        else begin
            case(tx_state)
                TX_INIT: begin
                    tx_state <= TX_BUFFER_EMPTY_IDLE;
                end
                TX_BUFFER_EMPTY_IDLE: begin
                    if (wb_write_tx_buffer && tx_active) begin tx_state <= TX_BUFFER_EMPTY_ACTIVE; end // should not happen (tx started without start signal)
                    else if (wb_write_tx_buffer)         begin tx_state <= TX_BUFFER_FULL_START; end
                    else if (tx_active)                  begin tx_state <= TX_BUFFER_EMPTY_IDLE; end // should not happen (tx started without start signal)
                end
                TX_BUFFER_FULL_START: begin
                    if (wb_write_tx_buffer && tx_active) begin tx_state <= TX_BUFFER_FULL_ACTIVE; end
                    else if (wb_write_tx_buffer)         begin tx_state <= TX_BUFFER_FULL_START; end // signal error
                    else if (tx_active)                  begin tx_state <= TX_BUFFER_EMPTY_ACTIVE; end
                end
                TX_BUFFER_EMPTY_ACTIVE: begin
                    if (wb_write_tx_buffer && tx_active == 0) begin tx_state <= TX_BUFFER_FULL_START; end
                    else if (wb_write_tx_buffer)              begin tx_state <= TX_BUFFER_FULL_ACTIVE; end
                    else if (tx_active == 0)                  begin tx_state <= TX_BUFFER_EMPTY_IDLE; end
                end
                TX_BUFFER_FULL_ACTIVE: begin
                    if (wb_write_tx_buffer && tx_active == 0) begin tx_state <= TX_BUFFER_FULL_START; end // signal error
                    else if (wb_write_tx_buffer)              begin tx_state <= TX_BUFFER_FULL_ACTIVE; end // signal error
                    else if (tx_active == 0)                  begin tx_state <= TX_BUFFER_FULL_START; end
                end
                default: begin
                    tx_state <= TX_INIT;
                end
            endcase
        end
    end
    // --------------------------------------------------------------------------------------------
    // TX - Start signal
    assign tx_start = (tx_state == TX_BUFFER_FULL_START) ? 1 : 0;
    // --------------------------------------------------------------------------------------------
    // TX - Buffer Register
    always_ff @(posedge clk) begin
        if (rst) begin
            tx_buffer_reg <= 0;
        end
        else begin
            case(tx_state)
                TX_INIT: begin
                    tx_buffer_reg <= 0;
                end
                TX_BUFFER_EMPTY_IDLE: begin
                    if (wb_write_tx_buffer && tx_active) begin tx_buffer_reg <= 0; end // should not happen (tx started without start signal)
                    else if (wb_write_tx_buffer)         begin tx_buffer_reg <= wb_dat_mosi[7:0]; end
                    else if (tx_active)                  begin tx_buffer_reg <= 0; end // should not happen (tx started without start signal)
                end
                TX_BUFFER_FULL_START: begin
                    if (wb_write_tx_buffer && tx_active) begin tx_buffer_reg <= wb_dat_mosi[7:0]; end
                    else if (wb_write_tx_buffer)         begin tx_buffer_reg <= wb_dat_mosi[7:0]; end // signal error
                    else if (tx_active)                  begin tx_buffer_reg <= 0; end
                end
                TX_BUFFER_EMPTY_ACTIVE: begin
                    if (wb_write_tx_buffer && tx_active == 0) begin tx_buffer_reg <= wb_dat_mosi[7:0]; end
                    else if (wb_write_tx_buffer)              begin tx_buffer_reg <= wb_dat_mosi[7:0]; end
                    else if (tx_active == 0)                  begin tx_buffer_reg <= tx_buffer_reg; end
                end
                TX_BUFFER_FULL_ACTIVE: begin
                    if (wb_write_tx_buffer && tx_active == 0) begin tx_buffer_reg <= wb_dat_mosi[7:0]; end // signal error
                    else if (wb_write_tx_buffer)              begin tx_buffer_reg <= wb_dat_mosi[7:0]; end // signal error
                    else if (tx_active == 0)                  begin tx_buffer_reg <= tx_buffer_reg; end
                end
                default: begin
                    tx_buffer_reg <= 0;
                end
            endcase
        end
    end
    // --------------------------------------------------------------------------------------------
    // TX - Buffer empty
    always_comb begin
        case(tx_state)
            TX_INIT:                begin tx_buffer_empty = 1'b1; end
            TX_BUFFER_EMPTY_IDLE:   begin tx_buffer_empty = 1'b1; end
            TX_BUFFER_FULL_START:   begin tx_buffer_empty = 1'b0; end
            TX_BUFFER_EMPTY_ACTIVE: begin tx_buffer_empty = 1'b1; end
            TX_BUFFER_FULL_ACTIVE:  begin tx_buffer_empty = 1'b0; end
            default:                begin tx_buffer_empty = 1'b1; end
        endcase
    end
    // --------------------------------------------------------------------------------------------
    // TX - Error
    always_ff @(posedge clk) begin
        if (rst) begin
            tx_err_reg <= 0;
        end
        else begin
            if (tx_state == TX_BUFFER_FULL_START && (wb_write_tx_buffer)) begin
                tx_err_reg <= 1;
            end
            else if (tx_state == TX_BUFFER_FULL_ACTIVE && (wb_write_tx_buffer)) begin
                tx_err_reg <= 1;
            end
            else if (wb_write_tx_status) begin
                tx_err_reg <= wb_dat_mosi[TX_ERR_IDX];
            end
            else if (wb_read_tx_status) begin // clear on read
                tx_err_reg <= 0;
            end
        end
    end
    // --------------------------------------------------------------------------------------------
    // TX - Interrupt enable
    always_ff @(posedge clk) begin
        if (rst) begin
            tx_intr_enable_reg <= 0;
        end
        else begin
            if (wb_write_tx_status) begin
                tx_intr_enable_reg <= wb_dat_mosi[TX_IE_IDX];
            end
        end
    end

    // --------------------------------------------------------------------------------------------
    // |                                      UART Receiver                                       |
    // --------------------------------------------------------------------------------------------

    logic [7:0] rx_recieved_byte_sig;
    logic       rx_done;
    /*verilator lint_off UNUSED*/
    logic       rx_receiver_err_sig;
    /*verilator lint_on UNUSED*/

    uart_rx #(
        .CLKS_PER_BIT(int'(CLK_FREQUENCY_MHZ*1_000_000.0/BAUD_RATE))
    ) uart_rx_module (
        .clk(clk),
        .rst(rst),
        .rx_serial_in(rx_serial_in),
        .rx_byte_out(rx_recieved_byte_sig),
        .rx_done_out(rx_done),
        .rx_error_out(rx_receiver_err_sig)
    );

    // --------------------------------------------------------------------------------------------
    // RX - State Machine
    enum {
        RX_INIT,
        RX_BUFFER_EMPTY,
        RX_BUFFER_FULL
    } rx_state;

    always_ff @(posedge clk) begin
        if (rst) begin
            rx_state <= RX_INIT;
        end
        else begin
            case(rx_state)
                RX_INIT: begin
                    rx_state <= RX_BUFFER_EMPTY;
                end
                RX_BUFFER_EMPTY: begin
                    if (wb_read_rx_buffer && rx_done == 1) begin rx_state <= RX_BUFFER_EMPTY; end // set rx_buffer_sig and clear buffer reg
                    else if (wb_read_rx_buffer)            begin rx_state <= RX_BUFFER_EMPTY; end
                    else if (rx_done == 1)                 begin rx_state <= RX_BUFFER_FULL; end
                end
                RX_BUFFER_FULL: begin
                    if (wb_read_rx_buffer && rx_done == 1) begin rx_state <= RX_BUFFER_FULL; end // set rx_buffer_reg to new value and return old one
                    else if (wb_read_rx_buffer)            begin rx_state <= RX_BUFFER_EMPTY; end
                    else if (rx_done == 1)                 begin rx_state <= RX_BUFFER_FULL; end // signal error
                end
                default: begin
                    rx_state <= RX_INIT;
                end
            endcase
        end
    end
    // --------------------------------------------------------------------------------------------
    // RX - Buffer Register
    always_ff @(posedge clk) begin
        if (rst) begin
            rx_buffer_reg <= 0;
        end
        else begin
            case(rx_state)
                RX_INIT: begin
                    rx_buffer_reg <= 0;
                end
                RX_BUFFER_EMPTY: begin
                    if (wb_read_rx_buffer && rx_done == 1) begin rx_buffer_reg <= 0; end // set rx_buffer_sig and clear buffer reg
                    else if (wb_read_rx_buffer)            begin rx_buffer_reg <= 0; end
                    else if (rx_done == 1)                 begin rx_buffer_reg <= rx_recieved_byte_sig; end
                end
                RX_BUFFER_FULL: begin
                    if (wb_read_rx_buffer && rx_done == 1) begin rx_buffer_reg <= rx_recieved_byte_sig; end // set rx_buffer_reg to new value and return old one
                    else if (wb_read_rx_buffer)            begin rx_buffer_reg <= 0; end
                    else if (rx_done == 1)                 begin rx_buffer_reg <= rx_recieved_byte_sig; end // signal error
                end
                default: begin
                    rx_buffer_reg <= 0;
                end
            endcase
        end
    end

    logic [7:0] rx_buffer_sig;
    always_comb begin
        rx_buffer_sig = rx_buffer_reg;
        if (rx_state == RX_BUFFER_EMPTY && (wb_read_rx_buffer && rx_done == 1)) begin
            rx_buffer_sig = rx_recieved_byte_sig;
        end
    end
    // --------------------------------------------------------------------------------------------
    // RX - Buffer full
    always_comb begin
        case(rx_state)
            RX_INIT:         begin rx_buffer_full = 0; end
            RX_BUFFER_EMPTY: begin rx_buffer_full = (wb_read_rx_buffer && rx_done == 1) ? 1 : 0; end
            RX_BUFFER_FULL:  begin rx_buffer_full = 1; end
            default:         begin rx_buffer_full = 0; end
        endcase
    end
    // --------------------------------------------------------------------------------------------
    // RX - Error
    always_ff @(posedge clk) begin
        if (rst) begin
            rx_err_reg <= 0;
        end
        else begin
            if (rx_state == RX_BUFFER_FULL && (wb_read_rx_buffer == 0 && rx_done == 1)) begin
                rx_err_reg <= 1;
            end
            else if (wb_write_rx_status) begin
                rx_err_reg <= wb_dat_mosi[RX_ERR_IDX];
            end
            else if (wb_read_rx_status) begin // clear on read
                rx_err_reg <= 0;
            end
        end
    end
    // --------------------------------------------------------------------------------------------
    // RX - Interrupt enable
    always_ff @(posedge clk) begin
        if (rst) begin
            rx_intr_enable_reg <= 0;
        end
        else begin
            if (wb_write_rx_status) begin
                rx_intr_enable_reg <= wb_dat_mosi[RX_IE_IDX];
            end
        end
    end

    // --------------------------------------------------------------------------------------------
    // |                                         Wishbone                                         |
    // --------------------------------------------------------------------------------------------

    /*verilator lint_off UNUSED*/
    assign       wb_dat_mosi = wishbone.dat_mosi;

    logic  wb_access;
    assign wb_access = (wishbone.cyc && wishbone.stb && wishbone.ack == 0 && wishbone.err == 0) && // wb cycle
                       (wishbone.adr >= ADDRESS && wishbone.adr < ADDRESS + SIZE); // wb address valid

    logic [3:0] wb_write_sel;
    assign      wb_write_sel = (wb_access && wishbone.we) ? wishbone.sel : 0;
    /*verilator lint_on UNUSED*/

    always_ff @(posedge clk) begin
        if (rst) begin
            wishbone.ack      <= 0;
            wishbone.err      <= 0;
            wishbone.dat_miso <= 0;
        end
        else begin
            // default output
            wishbone.ack      <= 0;
            wishbone.err      <= 0;
            wishbone.dat_miso <= 0;
            // wishbone access
            if (wishbone.cyc && wishbone.stb && wishbone.ack == 0 && wishbone.err == 0) begin
                // check address space
                if (wishbone.adr >= ADDRESS && wishbone.adr < ADDRESS + SIZE) begin
                    wishbone.ack <= 1;
                    wishbone.err <= 0;
                    if (wishbone.we == 0) begin
                        // read
                        wishbone.dat_miso <= { 5'b0, tx_buffer_empty, tx_intr_enable_reg, tx_err_reg,
                                               5'b0, rx_buffer_full,  rx_intr_enable_reg, rx_err_reg,
                                               8'b0,
                                               rx_buffer_sig
                                             };
                    end
                end
                else begin
                    wishbone.ack <= 0;
                    wishbone.err <= 1;
                end
            end
        end
    end

    // Helper signals detecting individual read/write
   
    assign wb_read_rx_buffer  = wb_access && wishbone.we == 0 && wishbone.sel[0];
    assign wb_write_tx_buffer = wb_access && wishbone.we == 1 && wishbone.sel[0];

    
    assign wb_read_rx_status  = wb_access && wishbone.we == 0 && wishbone.sel[2];
    assign wb_write_rx_status = wb_access && wishbone.we == 1 && wishbone.sel[2];

    assign wb_read_tx_status  = wb_access && wishbone.we == 0 && wishbone.sel[3];
    assign wb_write_tx_status = wb_access && wishbone.we == 1 && wishbone.sel[3];

endmodule
```

El circuito sintetiza y funciona perfectamente!!!

```
Info: Device utilisation:
Info: 	          SLICE_LUTX:   534/65200     0%
Info: 	           SLICE_FFX:   250/65200     0%
Info: 	              CARRY4:    34/ 8150     0%
Info: 	          PSEUDO_GND:     1/18055     0%
Info: 	          PSEUDO_VCC:     1/18055     0%
Info: 	                 PAD:    40/  512     7%
Info: 	        IOB33_OUTBUF:    17/  250     6%
Info: 	      IOB33_INBUF_EN:    23/  250     9%
Info: 	            BUFGCTRL:     1/   32     3%
Info: 	           SELMUX2_1:    38/25450     0%
```

## Ejemplo 59: wishbone-ram.sv

Metemos la memoria por el wishbone. De momento es de 2K palabras (12 bits de anchura de direcciones, y direcciones que contienen una palabra). Para que se inicialice correctamente hay que separar la memoria en un fichero separado, que se instancia en wishbone_ram

* **Fichero**: memory.sv

```systemverilog
module memory(
    input logic clk,

    //-- Puerto a: Lectura
    input logic [11:0] porta_adr,
    output logic [31:0] porta_data_out,

    //-- Puerto b: Lectura/escritura
    input logic [11:0] portb_adr,
    input logic [31:0] portb_data_in,
    input logic portb_wen,
    input logic [3:0] portb_sel,
    output logic [31:0] portb_data_out
);

//-- Address with
localparam ADDR_WIDTH = 12;

//-- Size of the memory
localparam SIZE = 1 << ADDR_WIDTH;

//-- Memory itself
logic [31:0] mem[0:SIZE-1];


//------ PUERTO A: Lectura
always_ff @(posedge clk)
begin
  porta_data_out <= mem[porta_adr];
end

//------ PUERTO B: Lectura
always_ff @(posedge clk)
begin
    if (portb_wen == 0)
        portb_data_out <= mem[portb_adr];
    else
        portb_data_out <= 32'h0;
end

//------ PUERTO B: Escritura
always_ff @(posedge clk)
begin
    if (portb_wen) begin
        if (portb_sel[0] == 1) begin 
            mem[portb_adr][7:0] <= portb_data_in[7:0]; 
        end

        if (portb_sel[1] == 1) begin 
            mem[portb_adr][15:8] <= portb_data_in[15:8]; 
        end

        if (portb_sel[2] == 1) begin 
            mem[portb_adr][23:16] <= portb_data_in[23:16]; 
        end

        if (portb_sel[3] == 1) begin 
            mem[portb_adr][31:24] <= portb_data_in[31:24]; 
        end
    end
end


    

//-- Init the memory
initial begin
    $readmemh("init.mem", mem, 0, SIZE-1);
end

endmodule
```

Este es el módulo de wishbone_ram.sv:

* **Fichero**: wishbone_ram.sv

```systemverilog
/* Copyright (c) 2024 Tobias Scheipel, David Beikircher, Florian Riedl
 * Embedded Architectures & Systems Group, Graz University of Technology
 * SPDX-License-Identifier: MIT
 * ---------------------------------------------------------------------
 * File: wishbone_ram.sv
 */



// ----------------------------------------------------------------------------------------------
// |                                          WARNING                                           |
// |                                                                                            |
// | This ram module uses an inverted clk signal to achieve single cycle performance.           |
// | This should *not* be replicated in any other module. Inverted clocks are discouraged.      |
// | If you're looking for examples on how to implement a Wishbone slave, look elsewhere.       |
// ----------------------------------------------------------------------------------------------

module wishbone_ram #(
    parameter bit [31:0] ADDRESS,
    parameter bit [31:0] SIZE
)(
    input logic clk,
    input logic rst,

    wishbone_interface.slave port_a,
    wishbone_interface.slave port_b
);

    // --------------------------------------------------------------------------------------------
    // |                                          Memory                                          |
    // --------------------------------------------------------------------------------------------

    //-- Instanciar la memoria
    logic [31:0] porta_adr;
    assign porta_adr = port_a.adr - ADDRESS;


    logic [31:0] portb_adr;
    logic [31:0] porta_data;
    logic [31:0] portb_data_in;
    logic [31:0] portb_data_out;
    logic [3:0] portb_sel;
    logic portb_wen;
    logic porta_read_ok;
    logic portb_access;

    memory u_mem (
        .clk(clk),

        //-- Puerto A
        .porta_adr(porta_adr[11:0]),
        .porta_data_out(porta_data),

        //-- Puerto B
        .portb_adr(portb_adr[11:0]),
        .portb_data_in(portb_data_in),
        .portb_wen(portb_wen),
        .portb_sel(portb_sel),
        .portb_data_out(portb_data_out)
    );

    assign port_a.dat_miso = porta_read_ok ? porta_data : 32'h0;

    //-- Conexion al puerto B
    assign portb_wen = port_b.we & portb_access;
    assign port_b.dat_miso = portb_data_out;
    assign portb_data_in = port_b.dat_mosi;
    assign portb_adr = port_b.adr;
    assign portb_sel = port_b.sel;

    // --------------------------------------------------------------------------------------------
    // |                                          Port A                                          |
    // --------------------------------------------------------------------------------------------
    

    always_ff @(posedge clk) begin
        if (rst) begin
            port_a.ack      <= 0;
            port_a.err      <= 0;
            porta_read_ok <= 0;
        end
        else begin
            // default output
            port_a.ack      <= 0;
            port_a.err      <= 0;
            porta_read_ok <= 0;
            // wishbone access
            if (port_a.cyc && port_a.stb) begin
                // check address space
                if (port_a.adr >= ADDRESS && port_a.adr < ADDRESS + SIZE) begin
                    port_a.ack <= 1;
                    port_a.err <= 0;
                    porta_read_ok <= 1;
                end
                else begin
                    port_a.ack <= 0;
                    port_a.err <= 1;
                end
            end
        end
    end

    // --------------------------------------------------------------------------------------------
    // |                                          Port B                                          |
    // --------------------------------------------------------------------------------------------
    always_ff @(posedge clk) begin
        if (rst) begin
            port_b.ack      <= 0;
            port_b.err      <= 0;
            portb_access <= 0;
        end
        else begin
            // default output
            port_b.ack      <= 0;
            port_b.err      <= 0;
            portb_access <= 0;
            // wishbone access
            if (port_b.cyc && port_b.stb) begin
                // check address space
                if (port_b.adr >= ADDRESS && port_b.adr < ADDRESS + SIZE) begin
                    port_b.ack <= 1;
                    port_b.err <= 0;
                    portb_access <= 1;
                end
                else begin
                    port_b.ack <= 0;
                    port_b.err <= 1;
                end
            end
        end
    end

endmodule
```

Este es el **top**:

```systemverilog
module top(
    input logic clk,

    //-- LEDs
    output logic [15:0] leds,

    //-- BOTONES
    input logic [4:0] buttons,

    //-- Switches
    input  logic [15:0] switches,
    
    //-- SERIAL PORT
    input  logic uart_rx_async,
    output logic uart_tx
);

//-- Parametros del reloj
localparam real SYS_CLK_FREQ_MHZ = 100;
localparam real SYS_CLK_PERIOD_PS = (1 / SYS_CLK_FREQ_MHZ)*1000*1000;
localparam int  SIM_CLK_PERIOD = int'(SYS_CLK_PERIOD_PS);
localparam real CLK_FREQUENCY_MHZ = SYS_CLK_FREQ_MHZ;

//-- Parametros para la UART
localparam int UART_BAUD_RATE = 115200;
localparam int CLKS_PER_BIT =
    int'(CLK_FREQUENCY_MHZ*1_000_000.0/UART_BAUD_RATE);


//-----------------------------------------------------------
//---------- COMUN SINTESIS - SIMULACION --------------------
//-----------------------------------------------------------

//-- Cables para los perifericos
logic [15:0] leds_o;
logic [4:0] buttons_sync;
logic [15:0] switches_sync;

//-- Lectura de memoria a traves del puerto fetch
logic [31:0] read_mem_fetch;

//-- PINES
logic sw1;
logic sw2;
logic d13;
logic d12;
logic rx;
logic tx;

logic sw1_sync;
logic sw2_sync;
logic d13_sync;
logic d12_sync;
logic rx_sync;

//-- Reloj para la memoria
logic clk_mem;
assign clk_mem = ~clk;

//-- Pulsador de reset
logic rst;
logic [6:0] rst_cnt = 7'b0;

assign rst = ~rst_cnt[5];

always_ff @( posedge(clk) ) begin
    if (rst_cnt[5]==0)
        rst_cnt <= rst_cnt + 1;
end

logic rx_full;
logic tx_empty;
logic uart_interrupt;


//----------- Conexion de perifericos a traves del wishbone

//-- Bus de acceso a perifericos
wishbone_interface fetch_bus();
wishbone_interface mem_bus();

//------------- PERIFERICOS

//-- Buses para los esclavos
wishbone_interface mem_bus_slaves[5]();

//-- Memoria RAM
localparam bit [31:0] MEMORY_START = 32'h0001_0000;
localparam bit [31:0] MEMORY_SIZE  = 32'h0000_2000;

//-- Puerto de LEDs
localparam bit [31:0] LEDS_START = 32'h0008_0000;
localparam bit [31:0] LEDS_SIZE  = 32'h0000_0001;

//-- Puerto de pulsadores
localparam bit [31:0] BUTTONS_START = 32'h0008_1000;
localparam bit [31:0] BUTTONS_SIZE = 32'h0000_0001;

//-- Puerto de switches
localparam bit [31:0] SWITCHES_START = 32'h0008_2000;
localparam bit [31:0] SWITCHES_SIZE = 32'h0000_0001;

//-- UART
localparam bit [31:0] UART_START = 32'h0008_4000;
localparam bit [31:0] UART_SIZE  = 32'h0000_0001;


//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE PULSADORES 
//───────────────────────────────────────────────────────────
localparam BOTONES = 5;
for (genvar btn_i = 0; btn_i < BOTONES; btn_i++) begin : gen_0

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(buttons[btn_i]),
        .sync_out(buttons_sync[btn_i])
    );
end


//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE SWITCHES 
//───────────────────────────────────────────────────────────
localparam SWITCHES = 16;
for (genvar sw_i = 0; sw_i < SWITCHES; sw_i++) begin : gen_1

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(switches[sw_i]),
        .sync_out(switches_sync[sw_i])
    );
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE RX
//───────────────────────────────────────────────────────────
synchronizer u_rx_sync (
    .clk(clk),
    .async_in(uart_rx_async),
    .sync_out(rx_sync)
);



//───────────────────────────────────────────────────────────
//──              BUS WISHBONE 
//───────────────────────────────────────────────────────────
wishbone_interconnect #(
        .NUM_SLAVES(5),
        .SLAVE_ADDRESS({
            LEDS_START,
            BUTTONS_START,
            SWITCHES_START,
            UART_START,
            MEMORY_START
        }),
        .SLAVE_SIZE({
            LEDS_SIZE,
            BUTTONS_SIZE,
            SWITCHES_SIZE,
            UART_SIZE,
            MEMORY_SIZE
        })
    ) peripheral_bus_interconnect (
        .clk(clk),
        .rst(rst),
        .master(mem_bus),
        .slaves(mem_bus_slaves)
);


//──────────────────────────────────────
//──   PERIFERICO WISHBONE: LEDS 
//──────────────────────────────────────
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),
    .leds(leds_o),
    .wishbone(mem_bus_slaves[0])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: BOTONES
//──────────────────────────────────────
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons (
    .clk(clk),
    .rst(rst),
    .buttons(buttons),
    .wishbone(mem_bus_slaves[1])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: SWITCHES
//──────────────────────────────────────
wishbone_switches #(
    .ADDRESS(SWITCHES_START),
    .SIZE(SWITCHES_SIZE)
) u_wishbone_switches (
    .clk(clk),
    .rst(rst),
    .switches(switches),
    .wishbone(mem_bus_slaves[2])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: UART
//──────────────────────────────────────
logic tx_serial_out;
wishbone_uart #(
    .ADDRESS(UART_START),
    .SIZE(UART_SIZE),
    .BAUD_RATE(UART_BAUD_RATE),
    .CLK_FREQUENCY_MHZ(CLK_FREQUENCY_MHZ)
) wb_uart (
    .clk(clk),
    .rst(rst),
    .rx_serial_in(rx_sync),
    .tx_serial_out(tx_serial_out),
    .interrupt(uart_interrupt),
    .wishbone(mem_bus_slaves[3])
);

//──────────────────────────────────────
//──   PERIFERICO WISHBONE: RAM
//──────────────────────────────────────
wishbone_ram #(
    .ADDRESS(MEMORY_START),
    .SIZE(MEMORY_SIZE)
) u_whisbone_ram (
    .clk(clk_mem),
    .rst(rst),
    .port_a(fetch_bus.slave),
    .port_b(mem_bus_slaves[4])
);


//───────────────────────────────────────────────────────────
//──         AUTOMATA 
//───────────────────────────────────────────────────────────
logic E0 = 1;  //-- READ RX_STATUS
logic E1 = 0;  //-- Check RX_FULL (¿Caracter recibido?)
logic E2 = 0;  //-- Write leds
logic E3 = 0;  //-- Transmit
logic E4 = 0;  //-- READ TX_STATUS
logic E5 = 0;  //-- Check Tx_EMPTY
logic E6 = 0;  //-- Read buttons
logic E7 = 0;  //-- Read switches
logic E8 = 0;  //-- Leer memoria
logic E9 = 0;  //-- Escritura en memoria

logic next;

logic E10; //-- cable del estado 1 al 0
logic E12; //-- cable del estado 1 al 2
logic E56; //-- Cable del estado 5 al 6
logic E54; //-- Cable del estado 5 al 4

//-- Evolucion del Estado del automata
always_ff @( posedge(clk) ) begin
    if (rst) begin
        E0 <= 1;
        E1 <= 0;
        E2 <= 0;
        E3 <= 0;
        E4 <= 0;
        E5 <= 0;
        E6 <= 0;
        E7 <= 0;
        E8 <= 0;
        E9 <= 0;
    end
    else if (next) begin
        E0 <= E10  || E9;
        E1 <= E0;
        E2 <= E12; 
        E3 <= E2;
        E4 <= E3 || E54;
        E5 <= E4;
        E6 <= E56;
        E7 <= E6;
        E8 <= E7;
        E9 <= E8;
    end
end

//-- Transiciones
logic T01;
assign T01 = E0 && mem_bus.ack;

logic T10;
assign T10 = E1 && (rx_full==0); 

logic T12;
assign T12 = E1 && (rx_full);

logic T23;
assign T23 = E2 && mem_bus.ack;

logic T34;
assign T34 = E3 && mem_bus.ack;

logic T45;
assign T45 = E4 && mem_bus.ack;

logic T54;
assign T54 = E5 && (tx_empty==0);

logic T56;
assign T56 = E5 && (tx_empty);

logic T67;
assign T67 = E6 && mem_bus.ack;

logic T78;
assign T78 = E7 && mem_bus.ack;

logic T89;
assign T89 = E8 && mem_bus.ack;

logic T90;
assign T90 = E9 && mem_bus.ack;

//-- Pasar al siguiente estado
assign next = T01 || T10 || T12 || T23  || T34 || T45 ||
              T54 || T56 || T67 || T78 || T89 || T90;

//-- Leer el registro de stado del receptor
logic [7:0] rx_byte;
always_ff @( posedge(clk) ) begin
    if (T01) begin
        rx_full <= mem_bus.dat_miso[18];

        //-- Este valor solo es valido cuando rx_full==1
        rx_byte <= mem_bus.dat_miso[7:0];
    end
end

//-- Leer registro de estado del transmisor
always_ff @( posedge(clk) ) begin
    if (T45) begin
        tx_empty <= mem_bus.dat_miso[26];
    end
end

//-- Leer los pulsadores
logic [4:0] read_buttons;
always_ff @( posedge(clk) ) begin
    if (T67)
        read_buttons <= mem_bus.dat_miso[4:0];
end

//-- Leer los switches
logic [7:0] read_switches;
always_ff @( posedge(clk) ) begin
    if (T78)
        read_switches <= mem_bus.dat_miso[7:0];
end

//-- Demultiplexor de salida del estado E1
always_comb begin
    if (rx_full) begin
        E12 = E1;
        E10 = 0;
    end
    else begin
        E12 = 0;
        E10 = E1;
    end
end

//-- Demultiplexor de salida del estado E4
always_comb begin
    if (tx_empty) begin
        E56 = E5;
        E54 = 0;
    end 
    else begin
        E56 = 0;
        E54 = E5;
    end
end

//-- Capturar la lectura de memoria
logic [31:0] read_mem;
always_ff @( posedge(clk) ) begin
    if (T89) begin
        read_mem <= mem_bus.dat_miso;
        //read_mem <= fetch_bus.dat_miso;
    end
end

//-- Contador de direcciones
logic [31:0] adr_cnt;
always_ff @( posedge(clk) ) begin
    if (rst)
        adr_cnt <= (MEMORY_START);
    else if (T90)
        adr_cnt <= adr_cnt + 1;
end

//-- Contador de valores
logic [7:0] mem_value;
always_ff @( posedge(clk) ) begin
    if (rst)
        mem_value <= 8'hA0;
    else if (T90)
        mem_value <= mem_value + 1;
end

//--- Generar las señales del estado actual
always_comb begin

    //-- Señales por defecto
    mem_bus.cyc = 0;
    mem_bus.stb = 0;
    mem_bus.adr = 32'h0;
    mem_bus.we = 0;
    mem_bus.sel = 4'b1111;
    mem_bus.dat_mosi = 32'h0;

    //-- Lectura del registro de estado RX de la uart
    if (E0) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = UART_START;
    end

    //-- Check RX_FULL
    else if (E1) begin
        //-- rx_full esta disponible

    end

    //-- Write Leds
    else if (E2) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 1;
        mem_bus.adr = LEDS_START;

        //-- Escribir el valor leido de memoria (fetch)
        //-- junto con el caracter recibido
        mem_bus.dat_mosi = {16'b0, read_mem_fetch[7:0],rx_byte};
    end

    //-- Transmit! (eco)
    else if (E3) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 1;
        mem_bus.adr = UART_START;
        mem_bus.dat_mosi = {24'b0, rx_byte};
    end

    //-- Lectura de TX_EMPTY para saber cuando se ha completado
    //-- la transmision
    else if (E4) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = UART_START;
    end
    else if (E5) begin
        //-- tx_empy esta disponible
    end

    //-- Lectura de los pulsadores
    else if (E6) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = BUTTONS_START;
    end

    //-- Lectura de los switches
    else if (E7) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.adr = SWITCHES_START;
    end

    //-- Lectura de memoria
    else if (E8) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 0;
        mem_bus.sel = 4'b1111;
        mem_bus.adr = adr_cnt;
    end

    //-- Escritura en memoria
    else if (E9) begin
        mem_bus.cyc = 1;
        mem_bus.stb = 1;
        mem_bus.we = 1;
        mem_bus.sel = 4'b1111;
        mem_bus.adr = adr_cnt + 2;
        mem_bus.dat_mosi = {24'h0, mem_value};
    end
end

//------- Lectura de la memoria a traves del puerto de fetch
always_comb begin
    fetch_bus.cyc = 1;
    fetch_bus.stb = 1;
    fetch_bus.we = 0;
    fetch_bus.sel = 4'b1111;
    fetch_bus.adr = adr_cnt;
end


assign read_mem_fetch = fetch_bus.dat_miso;

//-----------------------------------------------------
//--------------- SOLO SINTESIS -----------------------
//-----------------------------------------------------

//---- Conectar el pin TX
assign uart_tx = tx_serial_out;

//-- Conectar los leds
assign leds = leds_o;

endmodule
```
Funciona perfectamente! Estos son los recursos empleados:

```
Info: Device utilisation:
Info: 	          SLICE_LUTX:  1098/65200     1%
Info: 	           SLICE_FFX:   272/65200     0%
Info: 	              CARRY4:    74/ 8150     0%
Info: 	          PSEUDO_GND:     1/18055     0%
Info: 	          PSEUDO_VCC:     1/18055     0%
Info: 	            RAMB36E1:     4/   75     5%
Info: 	                 PAD:    40/  512     7%
Info: 	        IOB33_OUTBUF:    17/  250     6%
Info: 	      IOB33_INBUF_EN:    23/  250     9%
Info: 	            BUFGCTRL:     1/   32     3%
Info: 	           SELMUX2_1:    49/25450     0%
```

Se puede ver cómo aparecen bloques de RAM (5%)

## Ejemplo 60: Fase de fetch

Ahora empieza lo bueno. Vamos a ir fase por fase poniéndo el micro en marcha
Para realizar las pruebas sacamos por los LEDs y los displays de 7 segmentos tanto la instrucción actual como el contador de programa. Con el switch0 se selecciona qué parte ver: alta o baja, y con el switch15 qué información ver: la instrucción (0) o el PC (1)

Esta es la entidad **top**:

```systemverilog
module top(
    input logic clk,

    //-- BOTONES
    input logic [4:0] buttons,

    //-- Switches
    input  logic [15:0] switches,

    //-- LEDs
    output logic [15:0] leds,

    //-- Display 7 segmentos
    output logic [7:0] segments,
    output logic [3:0] display_sel,
    
    //-- Puerto serie
    input  logic uart_rx_async,
    output logic uart_tx
);


//───────────────────────────────────────────────────────────
//──         MICROCONTROLADOR 
//───────────────────────────────────────────────────────────
import constants::SYS_CLK_FREQ_MHZ;
import constants::UART_BAUD_RATE;
import constants::DEBOUNCER_SIZE;

mcu #(
    .CLK_FREQUENCY_MHZ(SYS_CLK_FREQ_MHZ),
    .UART_BAUD_RATE(UART_BAUD_RATE),
    .DEBOUNCER_SIZE(DEBOUNCER_SIZE)
) u_mcu (
    //-- Main system clk
    .clk(clk),

    //-- Memory clock
    .clk_mem(~clk),

    //-- LEDs
    .leds(leds),

    //-- Buttons 
    .buttons_async(buttons),

    //-- Switches
    .switches_async(switches),

    //-- Display 7 segmentos
    .segments(segments),
    .segments_select(display_sel)
);

//-- ELIMINAR LOS WARNINGS
assign uart_tx = 1'b1;

endmodule
```

Y esta es la implementación del **mcu** que sólo tiene la etapa de Fetcha y los circuitos para hacer las pruebas:

```systemverilog
module mcu #(
    parameter real CLK_FREQUENCY_MHZ,
    parameter int  UART_BAUD_RATE,
    parameter int DEBOUNCER_SIZE
) (
    //-- Main system clk
    input logic clk,

    //-- Memory clock
    input logic clk_mem,

    //-- Buttons 0:center, 1: up, 2:left, 3:right, 4: down
    input  logic [4:0] buttons_async,

    //-- Switches
    input logic [15:0] switches_async,

    //-- LEDs
    output logic [15:0] leds,

    //-- Display 7 segmentos
    output logic [7:0] segments,
    output logic [3:0] segments_select
);

//-----------------------------------------------------------------------
//-- RESET: El reset se realiza tras 32 ciclos
//-- En las FPGAs ICE40 la memoria tarda 32 ciclos en inicializarse tras
//-- la carga del bitstream
//-----------------------------------------------------------------------
logic rst;
logic [6:0] rst_cnt = 7'b0;

assign rst = ~rst_cnt[5];

always_ff @( posedge(clk) ) begin
    if (rst_cnt[5]==0)
        rst_cnt <= rst_cnt + 1;
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE PULSADORES 
//───────────────────────────────────────────────────────────
localparam BOTONES = 5;
logic [4:0] buttons_sync;
for (genvar btn_i = 0; btn_i < BOTONES; btn_i++) begin : gen_0

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(buttons_async[btn_i]),
        .sync_out(buttons_sync[btn_i])
    );
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE SWITCHES 
//───────────────────────────────────────────────────────────
localparam SWITCHES = 16;
logic [15:0] switches_sync;
for (genvar sw_i = 0; sw_i < SWITCHES; sw_i++) begin : gen_1

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(switches_async[sw_i]),
        .sync_out(switches_sync[sw_i])
    );
end

//--------------------------------------------------
//-- ANTIRREBOTES
//--------------------------------------------------

//-- Antirrebotes para sw1
logic [4:0] buttons_rdy;
debounce #(
    .SIZE(DEBOUNCER_SIZE)
) u_debouncer1 (
    .clk(clk),

    .value_in(buttons_sync[0]),
    .value_out(buttons_rdy[0])
);


//------------------------------------------
//-- PERIFERICOS
//------------------------------------------
import constants::MEMORY_START;
import constants::MEMORY_SIZE;

//-- Acceso a la memoria
wishbone_interface fetch_bus();
wishbone_interface mem_bus();

wishbone_interface mem_bus_slaves[1]();
wishbone_interconnect #(
    .NUM_SLAVES(1),
    .SLAVE_ADDRESS({
        MEMORY_START
    }),
    .SLAVE_SIZE({
        MEMORY_SIZE
    })
) peripheral_bus_interconnect (
    .clk(clk),
    .rst(rst),
    .master(mem_bus),
    .slaves(mem_bus_slaves)
);

//-- MEMORIA RAM
wishbone_ram #(
    .ADDRESS(MEMORY_START),
    .SIZE(MEMORY_SIZE)
) ram (
    .clk(clk_mem),
    .rst(rst),
    .port_a(fetch_bus.slave),
    .port_b(mem_bus_slaves[0])
);


//------------------------------------
//-- FETCH STAGE
//------------------------------------

//-- Output signals
logic [31:0] fetch_instruction_reg;
logic [31:0] fetch_program_counter_reg;

//-- Pipeline control signal
pipeline_status::forwards_t fetch_status_forwards;
pipeline_status::backwards_t decode_status_backwards;
logic [31:0] decode_jump_address_backwards;

fetch_stage u_fetch (
    .clk(clk), 
    .rst(rst),

    //-- Memory interface
    .wb(fetch_bus),

    //-- Output data
    .instruction_reg_out(fetch_instruction_reg),
    .program_counter_reg_out(fetch_program_counter_reg),

    //-- Pipeline control
    .status_forwards_out(fetch_status_forwards),
    .status_backwards_in(decode_status_backwards),
    .jump_address_backwards_in(decode_jump_address_backwards)
);

//---------------------------------------
//-- Conexiones para eliminar warnings
//---------------------------------------
assign mem_bus.cyc = 0;
assign mem_bus.stb = 0;
assign mem_bus.sel = 4'b1111;
assign mem_bus.we = 0;
assign mem_bus.adr = 32'h0;

//----------------------------
//-- TEST
//-----------------------------

//-- No hay salto en las etapas posteriores
assign decode_jump_address_backwards = 32'h0;

//-- Señal de comienzo
logic start;
assign start = rst_cnt[5];


//-- Mostrar informacion en los LEDs según el estado
//-- de los switches
logic [15:0] data_lower;
logic [15:0] data_upper;

//-- El switch 15 selecciona si queremos ver el contador
//-- de programa (1) o la instruccion (0)
assign data_lower = (switches_sync[15])? 
           fetch_program_counter_reg[15:0] :
           fetch_instruction_reg[15:0];

assign data_upper = (switches_sync[15])? 
           fetch_program_counter_reg[31:16] :
           fetch_instruction_reg[31:16];

//-- El switch 0 seleccion si vemos los 16-bits menores (0) o los mayores (1)
assign leds = (switches_sync[0])? data_upper : data_lower; 

//─────────────────────────────────
//──   DISPLAY DE 7 SEGMENTOS
//─────────────────────────────────
//-- Señales para el usuario, con logica positiva
logic [7:0] seg;      //-- Segmentos a encender
logic [1:0] disp_sel; //-- Seleccion del display (0-3)

display7seg u_disp7 (
    .seg_in(seg),
    .sel_in(disp_sel),

    //-- Conexion al display físico
    .segments_out(segments),
    .display_sel_out(segments_select)
);

//──────────────────────────────────
//── CONVERSORES BCD-7SEG
//──────────────────────────────────
logic [3:0] num;
bcd_to_7seg u_conv_bcd2seg (
    .bcd_in(num),
    .disp_out(seg)
);

//──────────────────────
//──  PRESCALER 
//──────────────────────
logic [1:0] gen;

prescaler2 #(.N(20)
) u_press0 (
    .clk(clk),
    .signal(gen) 
);

//-- Seleccionar display
assign disp_sel = gen;

//-- Sacar en el display de 7 segmentos la informadion contenida
//-- en data_lower o data_upper (que tiene el pc o la instrucción)

//-- Multiplexar los digitos BCD que vienen
//-- de los switches
logic [3:0] num_lower;
logic [3:0] num_upper;
assign num_lower = gen==2'b00 ? data_lower[3:0] : 
                   gen==2'b01 ? data_lower[7:4] : 
                   gen==2'b10 ? data_lower[11:8] :
                   gen==2'b11 ? data_lower[15:12] : 
                   4'h0;

assign num_upper = gen==2'b00 ? data_upper[3:0] : 
                   gen==2'b01 ? data_upper[7:4] : 
                   gen==2'b10 ? data_upper[11:8] :
                   gen==2'b11 ? data_upper[15:12] : 
                   4'h0;

assign num = (switches_sync[0])? num_upper : num_lower; 



//---------------------------
//-- Pruebas de pulsadores
//---------------------------

//-- Detector de flanco de subida en sw1
logic sw1_click;
posedge_detector u_sw1_click (
    .clk(clk),
    .value(buttons_rdy[0]),
    .pos_edge(sw1_click)
);


//---------------------------------------
//-- AUTOMATA DE PRUEBA para Fetch
//---------------------------------------
logic INIT = 1; //-- INIT: esperar señal start para arrancar
logic E0 = 0;  //-- E0: STALL
logic E1 = 0;  //-- E1: READY

//-- Estado
logic next;
always_ff @( posedge clk ) begin
    if (rst) begin
        INIT <= 1;
        E0 <= 0;
        E1 <= 0;
    end
    else if (next) begin
        INIT <= 0;
        E0 <= E1 || INIT;
        E1 <= E0;
    end
end

//-- Transiciones
logic T_INIT;
assign T_INIT = INIT && start;

logic T01;
assign T01 = E0 && sw1_click;

logic T10;
assign T10 = E1;

assign next = T_INIT || T01 || T10;

//-- Salidas del automata
always_comb begin

    //-- Salidas por defecto
    decode_status_backwards = pipeline_status::READY;

    if (INIT) begin
        decode_status_backwards = pipeline_status::READY;
    end
    else if (E0) begin
        decode_status_backwards = pipeline_status::STALL;
    end
    else if (E1) begin
        decode_status_backwards = pipeline_status::READY;
    end
end

endmodule
```

Funciona perfecto!!!! Estos son los recursos utilizados:

```
Info: Device utilisation:
Info: 	          SLICE_LUTX:   362/65200     0%
Info: 	           SLICE_FFX:   151/65200     0%
Info: 	              CARRY4:    26/ 8150     0%
Info: 	          PSEUDO_GND:     1/18055     0%
Info: 	          PSEUDO_VCC:     1/18055     0%
Info: 	            RAMB36E1:     4/   75     5%
Info: 	                 PAD:    52/  512    10%
Info: 	        IOB33_OUTBUF:    29/  250    11%
Info: 	      IOB33_INBUF_EN:    23/  250     9%
Info: 	            BUFGCTRL:     1/   32     3%
```

Al apretar el pulsador central se extrae la siguiente instrucción. Esto es lo que hay guardado en la memoria, para hacer pruebas:

* **Fichero**: init.mem

```
00100313
00000393
00480E37
00041EB7 
00000013
00000013
00000013
00000013 
00000013
000E0E13
C60E8E93
00100393 
000002B7
00128293
400282B3
005032B3
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
CAFEBACA
00100313
00000393
00480E37
00041EB7 
00000013
00000013
[...]
```

En esta foto se muestra la placa con el valor 0x0313 correspondiente a los 16-bits de menor peso de la primera instrucción (que se corresponde con **addi t1, zero, 1**)

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-04-img01-fetch.png)  

## Ejemplo 61: Fase de decodificación

En este ejemplo se muestra el código de operación, decodificado, en los LEDs y en los 7 segmentos. Con el pulsador central se pasa a la siguiente instrucción. En el display de 7 segmentos se van viendo todos los códigos de operación, que en el fichero fuente `test-synth-01-decode.s` están ordenados comenzando por 1 hasta 0x30. El código de operación incorrecto es 0x31

El ejemplo funciona perfectamente, y sintetiza bien. Estos son los resultados:

```
Info: Device utilisation:
Info: 	          SLICE_LUTX:   494/65200     0%
Info: 	           SLICE_FFX:   150/65200     0%
Info: 	              CARRY4:    26/ 8150     0%
Info: 	          PSEUDO_GND:     1/18055     0%
Info: 	          PSEUDO_VCC:     1/18055     0%
Info: 	            RAMB36E1:     4/   75     5%
Info: 	                 PAD:    52/  512    10%
Info: 	        IOB33_OUTBUF:    29/  250    11%
Info: 	      IOB33_INBUF_EN:    23/  250     9%
Info: 	            BUFGCTRL:     1/   32     3%
Info: 	           SELMUX2_1:    32/25450     0%
```

Nada más arrancar se muestra el código de operación 1, correspondiente a la instrucción `auipc x2, 0x41  #-- op=1`. Esto es lo que aparece:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-04-img02-decode.png)  

¡Ya están las dos primeras fases implementadas y funcionando! ¡Vaaaamos!!!

## Ejemplo 62: Etapa de ejecución

Vamos a por la ejecución! En este ejemplo se muestra en los leds y los displays de 7 segmentos el contador de programa y el resultado de las operaciones en la ALU. Los resultados esperados están en los comentarios del programa `test-synth-01-decode.s`

Funciona y sintetiza perfectamente!!!. Estos son los resultados de la síntesis:

```
Info: Device utilisation:
Info: 	          SLICE_LUTX:  2320/65200     3%
Info: 	           SLICE_FFX:   364/65200     0%
Info: 	              CARRY4:    90/ 8150     1%
Info: 	          PSEUDO_GND:     1/18055     0%
Info: 	          PSEUDO_VCC:     1/18055     0%
Info: 	            RAMB36E1:     4/   75     5%
Info: 	                 PAD:    52/  512    10%
Info: 	        IOB33_OUTBUF:    29/  250    11%
Info: 	      IOB33_INBUF_EN:    23/  250     9%
Info: 	            BUFGCTRL:     1/   32     3%
Info: 	           SELMUX2_1:    47/25450     0%
```

La síntesis + rutado tarda más. Ya va por 30 segundos aprox....

```
real    0m25.953s
user    0m28.433s
sys     0m1.642s
```

## Ejemplo 63: Fase de memoria

Esta fase es un poco más complicada de probar... Los valores parecen los correctos. Tarda un poquito más en sintetizar:

```
real    0m31.557s
user    0m36.285s
sys     0m1.250s
```

Sintetiza bien, y en principio está funcionando

```
Info: Device utilisation:
Info: 	          SLICE_LUTX:  2911/65200     4%
Info: 	           SLICE_FFX:   487/65200     0%
Info: 	              CARRY4:    99/ 8150     1%
Info: 	          PSEUDO_GND:     1/18055     0%
Info: 	          PSEUDO_VCC:     1/18055     0%
Info: 	            RAMB36E1:     4/   75     5%
Info: 	                 PAD:    52/  512    10%
Info: 	        IOB33_OUTBUF:    29/  250    11%
Info: 	      IOB33_INBUF_EN:    23/  250     9%
Info: 	            BUFGCTRL:     1/   32     3%
Info: 	           SELMUX2_1:    75/25450     0%
```

# Martes, 5-Mayo-2026

## Ejemplo 64: Writeback

Llegó el momento de la verdad, ¡La última etapa!. La prueba la hacemos directamente comprobando si un programa funciona. Vamos a utilizar este, que envía el patrón 0xAAAA a los LEDs

* **Fichero**: test-01-ledon.s

```asm
#-- Direccion de los LEDs
.equ LEDS, 0x200000

.global __reset
__reset:

    #-- s0: Direccion de los LEDs
    li s0, LEDS

    #-- Encender led
    li t0, 0xAAAA
    sw t0, (s0)

    #-- STOP
inf: j inf
```

Primero lo ensamblamos utilizando `./asm.sh test-01-ledon.s`

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/64-writeback$ ./asm.sh test-01-ledon.s

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: test-01-ledon.elf has a LOAD segment with RWX permissions

• Desensamblado: test-01-ledon.dis
• Ejecutable binario: test-01-ledon.bin
• Ejecutable verilog: test-01-ledon.mem

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/64-writeback$
```
Esto genera el fichero `init.mem` que contiene el código máquina a cargar en la memoria del RISC-V durante la síntesis:

```text
@00000000
00200437 0000B2B7 AAA28293 00542023 
0000006F 
```

También genera el fichero `test-01-ledon.dis` con el código desensamblado, así como las direcciones y las etiquetas usadas:

```asm
SYMBOL TABLE:
00047000 l    d  .boot	00000000 .boot
00040014 l    d  .rodata	00000000 .rodata
00040014 l    d  .sbss	00000000 .sbss
00040000 l    d  .reset	00000000 .reset
00040000 l    d  .text	00000000 .text
00040014 l    d  .data	00000000 .data
00040014 l    d  .sdata	00000000 .sdata
00040014 l    d  .bss	00000000 .bss
00047000 l    d  .reserved	00000000 .reserved
00000000 l    d  .riscv.attributes	00000000 .riscv.attributes
00000000 l    df *ABS*	00000000 ccRfcjMJ.o
00200000 l       *ABS*	00000000 LEDS
00040010 l       .text	00000000 inf
00047000 g       .boot	00000000 __boot_end
00040000 g       *ABS*	00000000 __ram_start
00040814 g       *ABS*	00000000 __global_pointer$
00048000 g       *ABS*	00000000 __ram_end
00040000 g       .text	00000000 __reset
00047000 g       .boot	00000000 __boot_start
00040000 g       *ABS*	00000000 __boot_load
```

Sintetiza perfectamente! Este es el tiempo que ha tardado:

```
real    1m27.269s
user    1m38.262s
sys     0m3.884s
```

Se nota que le cuesta. Estos son los recursos consumidos:

```
Info: Device utilisation:
Info:             SLICE_LUTX:  7313/65200    11%
Info:              SLICE_FFX:  2070/65200     3%
Info:                 CARRY4:   151/ 8150     1%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:               RAMB36E1:     4/   75     5%
Info:                    PAD:    52/  512    10%
Info:           IOB33_OUTBUF:    29/  250    11%
Info:         IOB33_INBUF_EN:    23/  250     9%
Info:               BUFGCTRL:     1/   32     3%
Info:              SELMUX2_1:   705/25450     2%
```

Se carga el diseño y .... LOS LEDS SE ENCIENDEN!!! ¡El RISC-V está ejecutando instrucciones!! woala!!!!!! ¡Increible!. Las herramientas libres para Artix7 están muy muy avanzadas!!!! Mucho más de lo que yo me imaginaba!!!

Esta es la imagen de la VICTORIA!

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-05-img01-ledon.png)  

¡¡¡Se ve el patrón 0xAAAA!!!

En simulación también funciona.

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/64-writeback$ ./sim.sh 
make: Entering directory '/home/obijuan/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/64-writeback/obj_dir'
make: Nothing to be done for 'default'.
make: Leaving directory '/home/obijuan/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/64-writeback/obj_dir'


Todos los tests pasados
================================
=========== EXITO! =============
================================
- top_tb.sv:85: Verilog $finish
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/64-writeback$
```

En la simulación podemos ver cómo el patrón **0xAAAA** aparece en los LEDs:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-05-img02-ledon-sim.png)  

Los primeros 32 ciclos son debidos al RESET. Para que sea compatible con las FPGAs ice40, hay que esperar 32 ciclos antes de que la memoria se active. A partir de esos ciclos, ya se puede acceder con normalidad

## Ejemplo 65: cpu0

En este ejemplo ya están encapsualdas todas las fase de procesador dentro del fichero `cpu.sv`. Desde el fichero `mcu.sv` se instancia esta CPU junto con 7 periféricos wishbones: Memoria RAM, LEDs, botones, switches, Display de 7 segmentos, UART y Temporizador

* **Fichero**: mcu.sv

```systemverilog
module mcu #(
    parameter real CLK_FREQUENCY_MHZ,
    parameter int  UART_BAUD_RATE,
    parameter int DEBOUNCER_SIZE
) (
    //── Reloj del sistema
    input logic clk,

    //── Reloj de acceso a memoria
    input logic clk_mem,

    //── Entrada: Pulsadores
    //-- Centro: 0, Arriba: 1, Izq: 2, Der: 3, Abajo 4
    input  logic [4:0] buttons_async,

    //── Entrada: Switches
    input logic [15:0] switches_async,

    //── Salida: LEDs
    output logic [15:0] leds,

    //── Salida: Display 7 segmentos
    output logic [7:0] segments,
    output logic [3:0] segments_select,

    //── Consola de texto: Puerto serie
    output logic uart_tx,
    input logic uart_rx_async
);

//───────────────────────────────────────────────────────────────────────────
//── RESET: El reset se realiza tras 32 ciclos
//── En las FPGAs ICE40 la memoria tarda 32 ciclos en inicializarse tras
//── la carga del bitstream
//── En la tarjeta Basys3 No es necesario. Pero se deja por compatiblidad
//───────────────────────────────────────────────────────────────────────────
logic rst;
logic [6:0] rst_cnt = 7'b0;

assign rst = ~rst_cnt[5];

always_ff @( posedge(clk) ) begin
    if (rst_cnt[5]==0)
        rst_cnt <= rst_cnt + 1;
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE PULSADORES 
//───────────────────────────────────────────────────────────
localparam BOTONES = 5;
logic [4:0] buttons_sync;
for (genvar btn_i = 0; btn_i < BOTONES; btn_i++) begin : gen_0

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(buttons_async[btn_i]),
        .sync_out(buttons_sync[btn_i])
    );
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE SWITCHES 
//───────────────────────────────────────────────────────────
localparam SWITCHES = 16;
logic [15:0] switches_sync;
for (genvar sw_i = 0; sw_i < SWITCHES; sw_i++) begin : gen_1

    //-- Instanciar sincronizador para el boton i
    synchronizer u_btn_sync (
        .clk(clk),
        .async_in(switches_async[sw_i]),
        .sync_out(switches_sync[sw_i])
    );
end

//───────────────────────────────────────────────────────────
//──         SINCRONIZACION DE RX
//───────────────────────────────────────────────────────────
logic rx_serial_in;
synchronizer u_rx_sync (
    .clk(clk),
    .async_in(uart_rx_async),
    .sync_out(rx_serial_in)
);

//───────────────────────────────────────────────────────────
//──          CPU
//───────────────────────────────────────────────────────────
//-- Acceso a la memoria
wishbone_interface fetch_bus();
wishbone_interface mem_bus();

//-- Interrupciones    
logic uart_interrupt;
logic timer_interrupt;
logic external_interrupt;

assign external_interrupt = uart_interrupt;
assign timer_interrupt = 0;


cpu cpu(
    .clk(clk),
    .rst(rst),

    //-- Memoria de instrucciones
    .memory_fetch_port(fetch_bus.master),

    //-- Memoria de Datos
    .memory_mem_port(mem_bus.master),

    //-- Interrupcion externa
    .external_interrupt_in(external_interrupt),

    //-- Interrupcion del periferico contador
    .timer_interrupt_in(timer_interrupt)
);


//───────────────────────────────────────────────────────────
//──          PERIFERICOS
//───────────────────────────────────────────────────────────
import constants::MEMORY_START;
import constants::MEMORY_SIZE;
import constants::LEDS_START;
import constants::LEDS_SIZE;
import constants::BUTTONS_START;
import constants::BUTTONS_SIZE;
import constants::SWITCHES_START;
import constants::SWITCHES_SIZE;
import constants::SEGMENTS_START;
import constants::SEGMENTS_SIZE;
import constants::UART_START;
import constants::UART_SIZE;
import constants::TIMER_START;
import constants::TIMER_SIZE;


//──────────────────────────────────────────────
//──    BUS WISHBONE
//──────────────────────────────────────────────

//-- Numero total de perifericos en el wishbone
localparam NP = 7;

//-- Esclavos
wishbone_interface mem_bus_slaves[NP]();

//───────────────────────────────
//──   INTERCONEXION
//───────────────────────────────
wishbone_interconnect #(
    .NUM_SLAVES(NP),
    .SLAVE_ADDRESS({
        MEMORY_START,   //-- 0
        LEDS_START,     //-- 1
        BUTTONS_START,  //-- 2
        SWITCHES_START, //-- 3
        SEGMENTS_START, //-- 4
        UART_START,     //-- 5
        TIMER_START     //-- 6
    }),
    .SLAVE_SIZE({
        MEMORY_SIZE,
        LEDS_SIZE,
        BUTTONS_SIZE,
        SWITCHES_SIZE,
        SEGMENTS_SIZE,
        UART_SIZE,
        TIMER_SIZE
    })
) peripheral_bus_interconnect (
    .clk(clk),
    .rst(rst),
    .master(mem_bus),
    .slaves(mem_bus_slaves)
);

//───────────────────────────────
//──   MEMORIA RAM
//───────────────────────────────
wishbone_ram #(
    .ADDRESS(MEMORY_START),
    .SIZE(MEMORY_SIZE)
) ram (
    .clk(clk_mem),
    .rst(rst),
    .port_a(fetch_bus.slave),
    .port_b(mem_bus_slaves[0])
);

//───────────────────────────────
//──   LEDS
//───────────────────────────────
wishbone_leds #(
    .ADDRESS(LEDS_START),
    .SIZE(LEDS_SIZE)
) u_wishbone_leds (
    .clk(clk),
    .rst(rst),
    .leds(leds),
    .wishbone(mem_bus_slaves[1])
);

//───────────────────────────────
//──   BOTONES
//───────────────────────────────
wishbone_buttons #(
    .ADDRESS(BUTTONS_START),
    .SIZE(BUTTONS_SIZE)
) u_wishbone_buttons(
    .clk(clk),
    .rst(rst),
    .buttons(buttons_sync),
    .wishbone(mem_bus_slaves[2])
);

//───────────────────────────────
//──   SWITCHES
//───────────────────────────────
wishbone_switches #(
    .ADDRESS(SWITCHES_START),
    .SIZE(SWITCHES_SIZE)
) u_wishbone_switches(
    .clk(clk),
    .rst(rst),
    .switches(switches_sync),
    .wishbone(mem_bus_slaves[3])
);

//───────────────────────────────
//──   DISPLAY 7 SEGMENTOS
//───────────────────────────────
wishbone_segments #(
    .ADDRESS(SEGMENTS_START),
    .SIZE(SEGMENTS_SIZE)
) wb_segments (
    .clk(clk),
    .rst(rst),
    .segments(segments),
    .segments_select(segments_select),
    .wishbone(mem_bus_slaves[4])
);

//───────────────────────────────
//──   CONSOLA: PUERTO SERIE
//───────────────────────────────
wishbone_uart #(
    .ADDRESS(UART_START),
    .SIZE(UART_SIZE),
    .BAUD_RATE(UART_BAUD_RATE),
    .CLK_FREQUENCY_MHZ(CLK_FREQUENCY_MHZ)
) wb_uart (
    .clk(clk),
    .rst(rst),
    .rx_serial_in(rx_serial_in),
    .tx_serial_out(uart_tx),
    .interrupt(uart_interrupt),
    .wishbone(mem_bus_slaves[5])
);

//───────────────────────────────
//──   TEMPORIZADOR
//───────────────────────────────
wishbone_timer #(
    .ADDRESS(TIMER_START),
    .SIZE(TIMER_SIZE),
    .CLK_FREQUENCY_MHZ(CLK_FREQUENCY_MHZ)
) wb_timer (
    .clk(clk),
    .rst(rst),
    .interrupt(timer_interrupt),
    .wishbone(mem_bus_slaves[6])
);

endmodule
```

El tiempo que tarda en el sintetizado + el rutado es:

```
real    1m33.188s
user    1m44.020s
sys     0m4.984s
```
Aproximadamente 2 minutos. Estos son los recursos utilizados:

```
Info: Device utilisation:
Info:             SLICE_LUTX:  7803/65200    11%
Info:              SLICE_FFX:  2416/65200     3%
Info:                 CARRY4:   200/ 8150     2%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:               RAMB36E1:     4/   75     5%
Info:                    PAD:    52/  512    10%
Info:           IOB33_OUTBUF:    29/  250    11%
Info:         IOB33_INBUF_EN:    23/  250     9%
Info:               BUFGCTRL:     1/   32     3%
Info:              SELMUX2_1:   526/25450     2%
```

Hay una cosa que no entiendo. Me indica esto con respecto a la frecuencia:

```
Info: Max frequency for clock 'u_mcu.clk': 58.66 MHz (PASS at 12.00 MHz)
```

Sin embargo el reloj de la basys3 es de 100Mhz, y la cpu de momento está funcionando a esa frecuencia... no sé muy bien a qué se debe esta discrepancia. Estaré atento a las pruebas, a ver en cuál falla...

Pruebas que he realizado de momento:

* ✅test-01-ledon.s: Encendido de los LEDs
* ✅test-02-ledoff-delay.s: Encendido de un LED, pausa de 1 segundos aprox, y apagarlo de vuelta
* ✅test-03-blinky.s: Parpadeo del LED0

## f4pga-xc7-bram-patch

Voy a intentar poner en marcha el programa **f4pga-xc7-bram-patch** que en principio permite insertar valores en las memorias bram de la FPGA directmente en el bitstream, sin tener que resintetizar cada vez. Es una forma mucho más rápido de hacer pruebas software

En la ice40 funciona muy bien, utilizando icebram. Pero no he hecho nada parecido con la ARtix7, así que a ver si hay suerte

ummmm... la cosa está complicada... no lo veo claro... Las instrucciones están más orientadas a los desarrolladores, para que aprendan el funcionamiento de la herramienta, más que para un usaurio final...

Este es el repositorio oficial de la herramienta: https://github.com/chipsalliance/f4pga-xc7-bram-patch

De momento lo dejo en standby... lo miraré más adelante. Voy a seguir pobrando ejemplos en ensamblador a la vieja usanza...

## Ejemplo 65: Mas pruebas software

Sigo con las pruebas software para validar el micro y encontrar/solucionar bugs

* ✅test-04-stack.s --> La pila funciona. Ya se pueden hacer llamadas a subrutina multinivel
* ✅test-05-seq1.s --> Secuencia básica de 8 bits (Leds 7 - 0)
* ✅test-06-seq2.s --> Secuencia básica de 16 bits (Leds 15 - 0)

Estoy teniendo problemas con el ejemplo test-07-seq3.s. Está funcionando "a medias"... Parece que es un problema con la pila, pero no estoy seguro... Tengo la mosca detrás de la oreja con el tema de la frecuencia...

## Ejemplo 66: CPU a 50Mhz

Voy a cambiar el reloj para que funcione a 50Mhz... para descartar problemas. No está funcionando y no tengo claro qué está pasando. En simulación va bien, PERO no en la síntesis...

SOLUCIONADO! Efectivamente era un problema de la frecuencia. Hay que bajar a 50Mhz. Ahora ya sí que va todo ok. Este es el nuevo top:

```systemverilog
module top(
    input logic clk,

    //-- BOTONES
    input logic [4:0] buttons,

    //-- Switches
    input  logic [15:0] switches,

    //-- LEDs
    output logic [15:0] leds,

    //-- Display 7 segmentos
    output logic [7:0] segments,
    output logic [3:0] display_sel,
    
    //-- Puerto serie
    input  logic uart_rx_async,
    output logic uart_tx
);


//───────────────────────────────────────────────────────────
//──         MICROCONTROLADOR 
//───────────────────────────────────────────────────────────
import constants::SYS_CLK_FREQ_MHZ;
import constants::UART_BAUD_RATE;
import constants::DEBOUNCER_SIZE;

logic clk_50Mhz;
always_ff @(posedge clk) begin
   clk_50Mhz <= ~clk_50Mhz; 
end

mcu #(
    .CLK_FREQUENCY_MHZ(SYS_CLK_FREQ_MHZ),
    .UART_BAUD_RATE(UART_BAUD_RATE),
    .DEBOUNCER_SIZE(DEBOUNCER_SIZE)
) u_mcu (
    //-- Main system clk
    .clk(clk_50Mhz),

    //-- Memory clock
    .clk_mem(~clk_50Mhz),

    //-- LEDs
    .leds(leds),

    //-- Buttons 
    .buttons_async(buttons),

    //-- Switches
    .switches_async(switches),

    //-- Display 7 segmentos
    .segments(segments),
    .segments_select(display_sel),

    //-- SERIAL PORT
    .uart_tx(uart_tx),
    .uart_rx_async(uart_rx_async)
);

endmodule
```

* ✅test-07-seq3.s  -->  Dos leds desplazándose hacia la izquierda
* ✅test-08-seq4.s --> 1 LED desplazándose hacia la izquierda

# Miércoles, 6-Mayo-2026

Sigo con la prueba de programas. Estoy ajustando los parámetros de ensamblado, pila, etc, a medida que voy probando
* ✅test-10-seq1.s --> Secuencia de 8 bits (Alhambra-II) portada a la Basys3 para probar
* ✅test-11-seq2.s --> Secuencia de 8 bits (Alhambra-II) portada a la Basys3 para probar

## Ejemplo 67: cpu1-16KB-25Mhz

Vamos a subir la memoria a 32KB, para ir sobrados (es la que tiene el Hades-V). Pero la voy a ir subiendo poco a poco. Actualmente tenemos un tamaño de 11 bits: 2KB. Estos son los recursos empleados:

```
Info: 	            RAMB36E1:     2/   75     2%
```

Ahora pasamos a un tamaño de 12 bits: 4KB:

```
Info: 	            RAMB36E1:     4/   75     5%
```

Parece que los bloques de memoria son de 1KB. Vamos a seguir aumentando. Tamaño de bits: 13 (8KB):

```
Info: 	            RAMB36E1:     8/   75    10%
```

Un aumento más. Tamaño de 14 bits: 16KB. En principio nota incremento en el tiempo de sintetizado:

```
Info: 	            RAMB36E1:    16/   75    21%
```

Y hacemos el aumento final. Tamaño de 15 bits: 32KB!:

```
Info: 	            RAMB36E1:    32/   75    42%
```

Sin embargo este último NO ha funcionado!!. La frecuencia sale de 51Mhz... sin embargo no se genera la secuencia en los leds... se queda muerto....

En esta última síntesis he visto que la frecuencia era de 46MHZ!!!! Vaya... no queda más remedio que bajar a 25Mhz...
En algunas síntesis sí que consigue más de 50Mhz:

```
Info: Max frequency for clock     'clk_25Mhz': 54.55 MHz (PASS at 12.00 MHz)
```

Sin embargo, cuando subo a 32KB... no consigo que funcione... qué raro... con 16KB sí que va...

Entonces vamos a dejar de momento esta configuración: 16KB de memoria y 25Mhz de frecuencia. Voy a seguir haciendo experimentos de validación del software, con esta configuración

Este es el ejemplo de prueba de referencia para probar el micro JADES-25MHZ-16KB

* ✅test-09-seq5.s --> 1 LED desplazándose hacia la izquierda

Estos son los recursos utilizados:

```Info: Device utilisation:
Info:             SLICE_LUTX:  7925/65200    12%
Info:              SLICE_FFX:  2438/65200     3%
Info:                 CARRY4:   204/ 8150     2%
Info:             PSEUDO_GND:     1/18055     0%
Info:             PSEUDO_VCC:     1/18055     0%
Info:               RAMB36E1:    16/   75    21%
Info:                    PAD:    52/  512    10%
Info:           IOB33_OUTBUF:    29/  250    11%
Info:         IOB33_INBUF_EN:    23/  250     9%
Info:               BUFGCTRL:     2/   32     6%
Info:              SELMUX2_1:   347/25450     1%
```

Y la máxima frecuencia a la que podría ir:

```
Info: Max frequency for clock     'clk_25Mhz': 56.80 MHz (PASS at 12.00 MHz)
```

En principio podría ir a 50Mhz, PERO como está un poco al límite, primero voy a validar el micro con la opción segura de 25Mhz, para estar 100% seguros que nunca se superará la frecuencia máxima

He modificado el script del linker para indicar que el sistema tiene 16Kb. Esto me permitirá utilizar los símbolos definidos, y evitar tener números mágicos

```
MEMORY {
    RAM (rwx) : ORIGIN = 0x40000, LENGTH = 16k
}
```

Estos son algunos de los símbolos de interés que se han creado:

```
00040000 g       *ABS*	00000000 __ram_start
00040000 g       .text	00000000 __reset
00040000 g       *ABS*	00000000 __boot_load
00040884 g       *ABS*	00000000 __global_pointer$
00044000 g       *ABS*	00000000 __ram_end
00043000 g       .boot	00000000 __boot_start
00043000 g       .boot	00000000 __boot_end
```

He modificado el programa de referencia para inicializar la pila automáticamente a partir del símbolo `__ram_end`:

```asm
__reset:

   #-- Inicializar la pila
   la sp, __ram_end

   #-- gp -> Direccion de los leds
   li gp, LEDS
   [...]
```
* ✅test-10-seq6.s --> 1 LED desplazándose hacia la izquierda


# Jueves, 7-Mayo-2026

* ✅test-11-seq2.s --> Secuencia del led, más estructurado (ficheros .h, .s...)

## 68-cpu2-test

He metido el módulo wishbone_test.sv para realizar la simulación completa y que salga el mensaje de que se pasan todos los tests, o que falle en caso contrario

Antes de probar con todos los programas asm proporcionados en el curso del HADES-V, voy a empezar preparando los test. En este primer ejemplo se inicializa todo y se hace el primer test (que falla). Para que funcione en la síntesis, he metido un contador de errores. Si es mayor a 1, entonces hay un error y se saca por los LEDS el número de test que falla. Y si los pasa todos entonces sale una secuencia en los leds (led moviéndose hacia la izquierda)

* ✅test-ops-1.s --> Puesta en marcha. Solo se prueba el test 1

Esto es lo que se obtiene en simulación:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/68-cpu2-test$ ./sim.sh 
make: Entering directory '/home/obijuan/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/68-cpu2-test/obj_dir'
make: Nothing to be done for 'default'.
make: Leaving directory '/home/obijuan/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/68-cpu2-test/obj_dir'
(570000 ps) Test fail!
- rtl/top_tb.sv:102: Verilog $finish

All tests passed! (# Errors: 1 = initial test)
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!! TEST DONE !!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/68-cpu2-test$
```
* ✅test-ops-2.s --> Pruebas del programa ops (paso a paso)
* ✅ops.s --> Programa de prueba original del HADES-V

Sólo se han hecho los cambios necesarios para mostrar en los leds el error y la secuencia de éxito. Funciona tanto en síntesis como en simulación. Esto es ¡Un gran avance!!  Ya tengo la seguridad de que todas las instrucciones funcionan, así como las interrupciones mínimas...

* ✅forwarding.s --> Programa de prueba original del HADES-V

Ahora toca probar el programa de las traps... sin embargo este ha fallado en el test 3 en síntesis... (3 es lo que sale por los leds...). Comprobando en el código veo que es la interrupción del temporizador. Lo compruebo en simulación y también falla.

OK. Chequeando el código en `mcu.sv` veo que la interrupción del temporizador NO está conectada. Ahora en simulación funciona perfecto (pasa todos los tests de trap.s) y en síntesis también!

* ✅trap.s --> Programa de prueba original del HADES-V

Listo! Ya funcionan todos los programas de test originales del HADES-V!

## Puerto serie

Vamos a poner en marcha la UART

* ✅test-21-uart-tx.s --> Transmisión del carácter 'A'
* ✅test-22-uart-putchar.s --> Envío de dos caracteres seguidos "AB"
* ✅test-23-uart-putchar.s --> Envío de "HOLA", carácter a carácter
* ✅test-27-rx-char.s --> Mostrar el carácter recibido en los LEDs
* ✅test-28-uart-echo.s --> Eco de todo lo recibido!
* ✅test-29-stdio.s --> Imprimesión de cadenas y eco

Ya está validado el puerto serie. Funciona perfecto!!!

## 69-ledon.c

Es el momento de poner en marcha el Bootloader. La diferencia con el HADES-V original es que tengo una memoria menor, de 16Kb en vez de 32Kb. Esto es algo que no tengo claro... no sé lo que está pasando, y lo tengo pendiente de investigar

Antes de poner el bootloader en marcha hay que hacer programas en c, y comprobar que funcionan bien... También hay que comprender bien qué flags de compilacion se están usando

Empezamos por el programa más simple posible: el `ledon.s`. Enciende el LED0 y se para:

```asm
    li s0, 0x00200000
    li t0, 1
    sw t0, (s0)
    j .
```

Lo ensamblamos como ya sabemos. Aparecen warnings. Uno es porque no se ha definido el símbolo de entrada __reset, y por tanto se asume que el punto de entrada es la primera dirección

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$ ./asm.sh asm/ledon.s 

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: cannot find entry symbol __reset; defaulting to 0000000000040000
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: ./_build/asm/ledon.elf has a LOAD segment with RWX permissions

• Desensamblado: ./_build/asm/ledon.dis
• Ejecutable binario: ./_build/asm/ledon.bin
• Ejecutable verilog: ./_build/asm/ledon.mem
• Generado: init.mem

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$ 
```

El fichero `init.mem` es el mínimo posible:

```
@00000000
00200437 00100293 00542023 0000006F 
```

El fichero desensamblado es:

```asm
SYMBOL TABLE:
00043000 l    d  .boot	00000000 .boot
00040010 l    d  .rodata	00000000 .rodata
00040010 l    d  .sbss	00000000 .sbss
00040000 l    d  .reset	00000000 .reset
00040000 l    d  .text	00000000 .text
00040010 l    d  .data	00000000 .data
00040010 l    d  .sdata	00000000 .sdata
00040010 l    d  .bss	00000000 .bss
00043000 l    d  .reserved	00000000 .reserved
00000000 l    d  .riscv.attributes	00000000 .riscv.attributes
00000000 l    df *ABS*	00000000 ccDLOjnN.o
00043000 g       .boot	00000000 __boot_end
00040000 g       *ABS*	00000000 __ram_start
00040810 g       *ABS*	00000000 __global_pointer$
00044000 g       *ABS*	00000000 __ram_end
00000000         *UND*	00000000 __reset
00043000 g       .boot	00000000 __boot_start
00040000 g       *ABS*	00000000 __boot_load

Disassembly of section .text:

00040000 <.text>:
   40000:	00200437          	lui	s0,0x200
   40004:	00100293          	li	t0,1
   40008:	00542023          	sw	t0,0(s0) # 200000 <__ram_end+0x1bc000>
   4000c:	0000006f          	j	4000c <__boot_load+0xc>
```

Lo sintetizamos y funciona perfecta. Se enciende el LED0. Esto lo hemos hecho muchas veces

El siguiente paso es hacer esto mismo pero desde un fichero en .c. Primero incluyendo **DIRECTAMENTE** el ensamblador, y comprobando si todo funciona

El C nos obliga a meter el código en una función. Normalmente se mete en la función `main()`. Sin embargo nosotros lo queremos meter en el **punto de entrada** `__reset`, que esta definido en el script del linker (precisamente como punto de entrada)

Por ello, creamos la función C `void __reset()`. Ahí es donde metemos todo el código. Pero hay otro problema. El compilador de C, al crear una función, mete código al principio, y código al final (para gestionar la pila, acceder a parámetros, retornar de la función, etc... En nuestro caso NO queremos que eso ocurra. Queremos poner **ensamblador crudo**, sin más...

Esto se soluciona poniendo este prefijo a la función: `__attribute__((naked))`. Creamos una función **desnuda**. Es decir, sólo tiene la etiqueta de su punto de entrada, y nada más...

Desde C podemos escribir instrucciones en ensamblador usando la instrucción especial **asm()**. El compilador lee lo que se le pasa a esa función, y lo mete directamente al ensamblador, sin modificar nada

Así, la función para encender un LED desde C, usando ensamblador es:

* **Fichero**: 01-ledon.c

```c
__attribute__((naked))
void __reset() {
    
    //-- Encender un led en ensamblador
    asm("li s0, 0x00200000");
    asm("li t0, 1");
    asm("sw t0, (s0)");
    asm("j .");
}
``` 

Lo compilamos igual que los ficheros en ensamblador. He creado el scritp `c.sh`:

```bash
#!/usr/bin/env bash

#-- Colores
GREEN='\033[0;32m'
RED='\033[0;31m'
BLUE='\033[0;34m'
RESET='\033[0m'  #-- Color por defecto

#-- Herramientas
BIN="/opt/riscv32i/bin"
GCC=$BIN"/riscv32-unknown-elf-gcc"
OBJDUMP=$BIN"/riscv32-unknown-elf-objdump"
OBJCOPY=$BIN"/riscv32-unknown-elf-objcopy"

#-- Directorio de construccion
BUILD="./_build"

#-- Directorio fuente asm
ASM="asm"

#-- Directorio fuente en c
C="c"

#-- Crear directorio de construccion, si no lo está ya
mkdir -p $BUILD

#-- Crear directorio de construccion, si no lo está ya
mkdir -p $BUILD/$ASM
mkdir -p $BUILD/$C

if [ -z "$1" ]; then
    echo "Uso: $0 fichero"
    echo "Ejemplo: $0 test-synth-01-decode"
    echo ""
    exit 1
fi

#-- Nombre del fichero a ensamblar, sin extension
NAME=$1
NAME="${NAME%.*}" #-- Quitar extension

#-- Ensamblado
echo -e $BLUE"\n• Ensamblando:"$RESET
$GCC -nostdlib -nostartfiles -mno-relax \
     -T $ASM/hades-v.ld \
     -I$ASM \
     -o $BUILD/$NAME.elf $NAME.c

if [ $? -ne 0 ]; then
    echo -e $RED"> Abortando...\n"$RESET
    exit 1
fi

#-- Desensamblado
echo ""
echo -e $BLUE"• Desensamblado: ${RESET}"$BUILD/$NAME.dis
$OBJDUMP -d -r -t -S $BUILD/$NAME.elf > $BUILD/$NAME.dis

#-- Fichero ejecutable en binario
echo -e $BLUE"• Ejecutable binario: ${RESET}"$BUILD/$NAME.bin
$OBJCOPY -O binary $BUILD/$NAME.elf $BUILD/$NAME.bin

#-- Fichero ejecutable para integrar en la memoria
#-- del diseño en verilog
echo -e $BLUE"• Ejecutable verilog: ${RESET}"$BUILD/$NAME.mem
$OBJCOPY -I binary -O verilog --verilog-data-width 4 \
  --reverse-bytes=4 $BUILD/$NAME.bin $BUILD/$NAME.mem

#-- Es el nuevo init.mem
mv $BUILD/$NAME.mem init.mem
echo -e $BLUE"• Generado: ${RESET}init.mem"
echo ""
```

Lo compilamos así:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$ ./c.sh c/01-ledon.c 

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: ./_build/c/01-ledon.elf has a LOAD segment with RWX permissions

• Desensamblado: ./_build/c/01-ledon.dis
• Ejecutable binario: ./_build/c/01-ledon.bin
• Ejecutable verilog: ./_build/c/01-ledon.mem
• Generado: init.mem

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$
```

Este es el fichero desensamblado que genera:

```asm
./_build/c/01-ledon.elf:     file format elf32-littleriscv

SYMBOL TABLE:
00043000 l    d  .boot	00000000 .boot
00040014 l    d  .rodata	00000000 .rodata
00040014 l    d  .sbss	00000000 .sbss
00040000 l    d  .reset	00000000 .reset
00040000 l    d  .text	00000000 .text
00040014 l    d  .data	00000000 .data
00040014 l    d  .sdata	00000000 .sdata
00040014 l    d  .bss	00000000 .bss
00043000 l    d  .reserved	00000000 .reserved
00000000 l    d  .comment	00000000 .comment
00000000 l    d  .riscv.attributes	00000000 .riscv.attributes
00000000 l    df *ABS*	00000000 01-ledon.c
00043000 g       .boot	00000000 __boot_end
00040000 g       *ABS*	00000000 __ram_start
00040814 g       *ABS*	00000000 __global_pointer$
00044000 g       *ABS*	00000000 __ram_end
00040000 g     F .text	00000014 __reset
00043000 g       .boot	00000000 __boot_start
00040000 g       *ABS*	00000000 __boot_load

Disassembly of section .text:

00040000 <__reset>:
   40000:	00200437          	lui	s0,0x200
   40004:	00100293          	li	t0,1
   40008:	00542023          	sw	t0,0(s0) # 200000 <__ram_end+0x1bc000>
   4000c:	0000006f          	j	4000c <__reset+0xc>
   40010:	00000013          	nop
```

Lo sintetizamos y lo cargamos en la FPGA como siempre... El LED se enciende. Pero ahora estamos sobre el COMPILADOR DE C!!!!

## Test 02-ledon.c

Para escribir el ejemplo anterior en C puro, sin usar ensamblador, definimos un puntero cuyo valor es la dirección donde están los LEDs. Como el contenido de este puntero son 16 leds, sólo podemos almacenar un valor de 16 bits, por ello definimos el puntero de tipo `uint16_t`

Al asignar un valor al puntero es obligatorio utilizar el cast `(uint16_t *)`

Así queda el programa. Lo que se envía a los LEDs es el valor `0xAA`

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Definir el puntero a los leds. Es de 16 bits porque
//-- hay 16 leds
uint16_t *led;

__attribute__((naked))
void __reset() {
    
    //-- Asignar la direccion de los LEDs al puntero
    //-- Es obligatorio usar un cast
    led = (uint16_t *) 0x00200000;

    //-- Mostrar un valor en los leds
    *led = 0xAA;
    
    while(1);
}
```

Así queda el fichero desensamblado:

```asm
./_build/c/02-ledon.elf:     file format elf32-littleriscv

SYMBOL TABLE:
00043000 l    d  .boot	00000000 .boot
00040020 l    d  .rodata	00000000 .rodata
00040020 l    d  .sbss	00000000 .sbss
00040000 l    d  .reset	00000000 .reset
00040000 l    d  .text	00000000 .text
00040020 l    d  .data	00000000 .data
00040020 l    d  .sdata	00000000 .sdata
00040024 l    d  .bss	00000000 .bss
00043000 l    d  .reserved	00000000 .reserved
00000000 l    d  .comment	00000000 .comment
00000000 l    d  .riscv.attributes	00000000 .riscv.attributes
00000000 l    df *ABS*	00000000 02-ledon.c
00043000 g       .boot	00000000 __boot_end
00040000 g       .sbss	00000000 __ram_start
00040820 g       *ABS*	00000000 __global_pointer$
00044000 g       .sbss	00000000 __ram_end
00040000 g     F .text	00000020 __reset
00043000 g       .boot	00000000 __boot_start
00040000 g       *ABS*	00000000 __boot_load
00040020 g     O .sbss	00000004 led



Disassembly of section .text:

00040000 <__reset>:
   40000:	000407b7          	lui	a5,0x40
   40004:	00200737          	lui	a4,0x200
   40008:	02e7a023          	sw	a4,32(a5) # 40020 <led>
   4000c:	000407b7          	lui	a5,0x40
   40010:	0207a783          	lw	a5,32(a5) # 40020 <led>
   40014:	0aa00713          	li	a4,170
   40018:	00e79023          	sh	a4,0(a5)
   4001c:	0000006f          	j	4001c <__reset+0x1c>
```

Compilar, sintetizar, cargar... y se observa el valor en los leds

## Test 03-ledon.c

Sin embargo, hay una forma **más compacta** de hacer lo mismo. Al fin y al cabo los LEDs están en una dirección CONSTANTE. Por ello NO es necesario crear una variable puntero, ya que su valor siempre va a ser el mismo. Podemos hacer lo mismo con simple asignación. Así queda la nueva versión:

* **Fichero**: 03-ledon.c

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

__attribute__((naked))
void __reset() {
    
    //-- Guardar el valor 0xFF en la dirección 0x00200000
    *(uint16_t*)0x00200000 = 0xFF;
    
    while(1);
}
```

El fichero desensamblado es **más compacto**:

```asm
./_build/c/03-ledon.elf:     file format elf32-littleriscv

SYMBOL TABLE:
00043000 l    d  .boot	00000000 .boot
00040010 l    d  .rodata	00000000 .rodata
00040010 l    d  .sbss	00000000 .sbss
00040000 l    d  .reset	00000000 .reset
00040000 l    d  .text	00000000 .text
00040010 l    d  .data	00000000 .data
00040010 l    d  .sdata	00000000 .sdata
00040010 l    d  .bss	00000000 .bss
00043000 l    d  .reserved	00000000 .reserved
00000000 l    d  .comment	00000000 .comment
00000000 l    d  .riscv.attributes	00000000 .riscv.attributes
00000000 l    df *ABS*	00000000 03-ledon.c
00043000 g       .boot	00000000 __boot_end
00040000 g       *ABS*	00000000 __ram_start
00040810 g       *ABS*	00000000 __global_pointer$
00044000 g       *ABS*	00000000 __ram_end
00040000 g     F .text	00000010 __reset
00043000 g       .boot	00000000 __boot_start
00040000 g       *ABS*	00000000 __boot_load



Disassembly of section .text:

00040000 <__reset>:
   40000:	002007b7          	lui	a5,0x200
   40004:	0ff00713          	li	a4,255
   40008:	00e79023          	sh	a4,0(a5) # 200000 <__ram_end+0x1bc000>
   4000c:	0000006f          	j	4000c <__reset+0xc>
```

## Test 04-ledon.c

Y ya por fin tenemos la última versión. Definimos la constante LEDS para referirnos a los LEDs. Para escribir un valor en ellos sólo es necesario asignarle ese valor. Lo hacemos en dos partes para tener acceso directo a la dirección de los LEDS, por si nos interesase. O también como documentación

* **Fichero**: 04-ledon.c

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- PERIFERICO: LEDS
#define LEDS_ADDR  ((volatile uint16_t*)0x00200000)
#define LEDS       *LEDS_ADDR

__attribute__((naked))
void __reset() {
    
    //-- Mostrar valor en LEDs
    LEDS = 0xAAAA;
    
    while(1);
}
```

## Test 05-delay

En este ejemplo se muestra un patrón en los LEDs, se espera un tiempo, y luego se muestro otro patrón. La espera se realiza mediante un **bucle for**

* **Fichero**: 05-delay.c

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Acceso a perifericos
#include <peripherals.h>

__attribute__((naked))
void __reset() {
    
    //-- Mostrar valor en LEDs
    LEDS = 0xFF00;

    //-- Pausa
    for (uint32_t i=0; i<0x400000; i++) {
        asm("nop");
    }

    //-- Nuevo valor en LEDs
    LEDS = 0x00FF;
    
    while(1);
}
```

Las constantes de acceso a los periféricos están en el fichero `peripherals.h`

Este es el ficheor desensamblado (sin las etiquetas):

```asm
00040000 <__reset>:
   40000:	002007b7          	lui	a5,0x200
   40004:	f0000713          	li	a4,-256
   40008:	00e79023          	sh	a4,0(a5) # 200000 <__ram_end+0x1bc000>
   4000c:	00000093          	li	ra,0
   40010:	00c0006f          	j	4001c <__reset+0x1c>
   40014:	00000013          	nop
   40018:	00108093          	addi	ra,ra,1
   4001c:	004007b7          	lui	a5,0x400
   40020:	fef0eae3          	bltu	ra,a5,40014 <__reset+0x14>
   40024:	002007b7          	lui	a5,0x200
   40028:	0ff00713          	li	a4,255
   4002c:	00e79023          	sh	a4,0(a5) # 200000 <__ram_end+0x1bc000>
   40030:	0000006f          	j	40030 <__reset+0x30>
```

## Test 06-seq1.c

Secuencia de dos valores en los LEDs

* **Fichero**: 06-seq1.c

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Acceso a perifericos
#include <peripherals.h>

__attribute__((naked))
void __reset() {
    
    //-- Secuencia infinita
    while (1) {
        //-- Mostrar valor 1 en LEDs
        LEDS = 0xFF00;

        //-- Pausa
        for (uint32_t i=0; i<0x400000; i++) {
            asm("nop");
        }

        //-- Valor 2 LEDs
        LEDS = 0x00FF;

        //-- Pausa
        for (uint32_t i=0; i<0x400000; i++) {
            asm("nop");
        }
    }
}
```

Fichero desensamblado:

```asm
00040000 <__reset>:
   40000:	002007b7          	lui	a5,0x200
   40004:	f0000713          	li	a4,-256
   40008:	00e79023          	sh	a4,0(a5) # 200000 <__ram_end+0x1bc000>
   4000c:	00000093          	li	ra,0
   40010:	00c0006f          	j	4001c <__reset+0x1c>
   40014:	00000013          	nop
   40018:	00108093          	addi	ra,ra,1
   4001c:	004007b7          	lui	a5,0x400
   40020:	fef0eae3          	bltu	ra,a5,40014 <__reset+0x14>
   40024:	002007b7          	lui	a5,0x200
   40028:	0ff00713          	li	a4,255
   4002c:	00e79023          	sh	a4,0(a5) # 200000 <__ram_end+0x1bc000>
   40030:	00000093          	li	ra,0
   40034:	00c0006f          	j	40040 <__reset+0x40>
   40038:	00000013          	nop
   4003c:	00108093          	addi	ra,ra,1
   40040:	004007b7          	lui	a5,0x400
   40044:	fef0eae3          	bltu	ra,a5,40038 <__reset+0x38>
   40048:	fb9ff06f          	j	40000 <__reset>
```

## Test 07-seq2.c

Refactorizamos el ejemplo anterior, para crear la función `delay()`. Para que funcione es necesario **inicializar la pila**. Es importante que la función `__reset` esté al comienzo, porque es la primera que se tiene que ejecutar

* **Fichero**: 07-seq2.c

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Acceso a perifericos
#include <peripherals.h>

//-- Otras bibliotecas
#include <delay.h>

//-- Pausa para la secuencia
#define PAUSA _500ms


__attribute__((naked))
void __reset() {
    
    //-- Inicializar la pila
    asm("la sp, __ram_end");

    //-- Secuencia infinita
    while (1) {

        //-- Mostrar valor en LEDs
        LEDS = 0xAAAA;

        delay(PAUSA);

        //-- Valor 2 LEDs
        LEDS = 0x5555;

        delay(PAUSA);
    }
}

//-- Dependencias
#include <delay.c>
```

Este es el código desensamblado:

```asm
./_build/c/07-seq2.elf:     file format elf32-littleriscv

00040000 <__reset>:
   40000:	00004117          	auipc	sp,0x4
   40004:	00010113          	mv	sp,sp
   40008:	002007b7          	lui	a5,0x200
   4000c:	ffffb737          	lui	a4,0xffffb
   40010:	aaa70713          	addi	a4,a4,-1366 # ffffaaaa <__ram_end+0xfffb6aaa>
   40014:	00e79023          	sh	a4,0(a5) # 200000 <__ram_end+0x1bc000>
   40018:	001067b7          	lui	a5,0x106
   4001c:	94278513          	addi	a0,a5,-1726 # 105942 <__ram_end+0xc1942>
   40020:	00000097          	auipc	ra,0x0
   40024:	02c080e7          	jalr	44(ra) # 4004c <delay>
   40028:	002007b7          	lui	a5,0x200
   4002c:	00005737          	lui	a4,0x5
   40030:	55570713          	addi	a4,a4,1365 # 5555 <__reset-0x3aaab>
   40034:	00e79023          	sh	a4,0(a5) # 200000 <__ram_end+0x1bc000>
   40038:	001067b7          	lui	a5,0x106
   4003c:	94278513          	addi	a0,a5,-1726 # 105942 <__ram_end+0xc1942>
   40040:	00000097          	auipc	ra,0x0
   40044:	00c080e7          	jalr	12(ra) # 4004c <delay>
   40048:	fc1ff06f          	j	40008 <__reset+0x8>

0004004c <delay>:
   4004c:	fd010113          	addi	sp,sp,-48 # 43fd0 <__boot_end+0xfd0>
   40050:	02812623          	sw	s0,44(sp)
   40054:	03010413          	addi	s0,sp,48
   40058:	fca42e23          	sw	a0,-36(s0)
   4005c:	fe042623          	sw	zero,-20(s0)
   40060:	0140006f          	j	40074 <delay+0x28>
   40064:	00000013          	nop
   40068:	fec42783          	lw	a5,-20(s0)
   4006c:	00178793          	addi	a5,a5,1
   40070:	fef42623          	sw	a5,-20(s0)
   40074:	fec42703          	lw	a4,-20(s0)
   40078:	fdc42783          	lw	a5,-36(s0)
   4007c:	fef764e3          	bltu	a4,a5,40064 <delay+0x18>
   40080:	00000013          	nop
   40084:	00000013          	nop
   40088:	02c12403          	lw	s0,44(sp)
   4008c:	03010113          	addi	sp,sp,48
   40090:	00008067          	ret
```
## Test 08-tx-char.c

Puesta en marcha del puerto serie en C. Lo primero es transmitir un carácter. Voy a usar las mismas rutinas que se usan en el HADES-V, ligeramente modificadas para entenderlas un poco mejor

Este ejemplo meustra una secuencia en los leds y envía alternativamente los caracteres 'A' y 'B' por el puerto serie

* **Fichero**: 08-tx-char.c

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Acceso a perifericos
#include <peripherals.h>

//-- Otras bibliotecas
#include <delay.h>

//-- Prototipos
void __transmit_char(char c);

//-- Pausa para la secuencia
#define PAUSA _500ms



__attribute__((naked))
void __reset() {
    
    //-- Inicializar la pila
    asm("la sp, __ram_end");

    //-- Secuencia infinita
    while (1) {

        //-- Mostrar valor en LEDs
        LEDS = 0xAA55;
        __transmit_char('A');

        delay(PAUSA);

        //-- Valor 2 LEDs
        LEDS = 0x55AA;
        __transmit_char('B');

        delay(PAUSA);
    }
}

//---------------------------------------------------
//-- Transmitir un caracter por el puerto serie 
//---------------------------------------------------
void __transmit_char(char c) {

    //-- Esperar mientras el bit esté a 0
    while (! (UART_TX_STATUS & UART_TX_STATUS_EMPTY_MASK));

    //-- Bit se pone a 1: Listo para transmitir
    //-- Transmitir!
    UART_BUFFER = c;
}

//-- Dependencias
#include <delay.c>
```

## Test 09-tx-str.c

Este ejemplo es el mismo, pero se imprimen unos mensajes al principio, y se ha encapsulado todo en el fichero `uart.s`

* **Fichero**: 09-tx-str.c

```asm
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Acceso a perifericos
#include <peripherals.h>

//-- Otras bibliotecas
#include <delay.h>
#include <uart.h>

//-- Pausa para la secuencia
#define PAUSA _500ms



__attribute__((naked))
void __reset() {
    
    //-- Inicializar la pila
    asm("la sp, __ram_end");

    __transmit_string("Ejemplo 09-tx-str.c\n");
    __transmit_string("-------------------\n");

    //-- Secuencia infinita
    while (1) {

        //-- Mostrar valor en LEDs
        LEDS = 0xF00F;
        __transmit_char('*');

        delay(PAUSA);

        //-- Valor 2 LEDs
        LEDS = 0x0FF0;
        __transmit_char('-');

        delay(PAUSA);
    }
}



//-- Dependencias
#include <delay.c>
#include <uart.c>
```

## Test 10-rx-char.c

Ejemplo de recepción serie. Se hace eco de todo lo recibido... y se muestra lo recibido en los LEDs

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Acceso a perifericos
#include <peripherals.h>

//-- Otras bibliotecas
#include <delay.h>
#include <uart.h>

//-- Pausa para la secuencia
#define PAUSA _500ms

int __receive_byte();

__attribute__((naked))
void __reset() {
    
    //-- Inicializar la pila
    asm("la sp, __ram_end");

    __transmit_string("Ejemplo 10-rx-char.c\n");
    __transmit_string("====================\n");

    //-- Mostrar valor en LEDs
        LEDS = 0xAAAA;

    uint8_t car;

    //-- Secuencia infinita
    while (1) {

        //-- Esperar a recibir un caracter
        car = __receive_byte();

        //-- Mostrarlo en los leds
        LEDS = car;

        //-- Hacer eco
        __transmit_char(car);
    }
}


//-- Dependencias
#include <delay.c>
#include <uart.c>
```

## Test 11-rx-hex-byte.c

Estoy probando las rutinas del bootloader. Este programa recibe un byte hexadecimal (formado por 2 caracteres ASCII en MAYUSUCLAS) y muestra su valor binario en los LEDs. Si se recibe un byte diferente al esperado se imprime un mensaje de error en la pantalla

* **Fichero**: 11-rx-hex-byte.c

```c
//-- Acceso a los tipos estandares: uint8_t, uint16_t...
#include <stdint.h>

//-- Acceso a perifericos
#include <peripherals.h>

//-- Otras bibliotecas
#include <uart.h>

__attribute__((naked))
void __reset() {
    
    //-- Inicializar la pila
    asm("la sp, __ram_end");

    __transmit_string("Ejemplo 11-rx-hex-byte\n");
    __transmit_string("======================\n");
    __transmit_string("Introduce bytes en hexa: \n");

    //-- Mostrar valor en LEDs
    LEDS = 0xAAAA;

    uint8_t byte;

    //-- Secuencia infinita
    while (1) {

        //-- Leer un caracter hexa
        byte = __receive_hex_byte();

        //-- Mostrarlo en los leds
        LEDS = byte;
    }
}


//-- Dependencias
#include <delay.c>
#include <uart.c>
```

# Viernes, 9-Mayo-2026

## Test: 12-bootloader.c

Voy a ir poco a poco entendiendo el bootloader. Las rutinas ya más o menos las entiendo. Ahora quiero comprender bien cómo funciona el script de linkado, y cómo los diferentes ficheros se combinan para generar el bootloader

El fichero donde está la función principal **main** es `bootloader.c`:

```c
/* Copyright (c) 2024 Tobias Scheipel, David Beikircher, Florian Riedl
 * Embedded Architectures & Systems Group, Graz University of Technology
 * SPDX-License-Identifier: MIT
 * ---------------------------------------------------------------------
 * File: bootloader.c
 */

// ------------------------------------------------------------------------------------------------
// |                                                                                              |
// | Bootloader wrapper function.                                                                 |
// |                                                                                              |
// ------------------------------------------------------------------------------------------------
#include <boot.h>

void main() {
    run_bootloader();
}
```

Lo único que hace es llamar a la función `run_bootloader()`

Esta función se encuentra en el fichero `boot.c`. Lo que hace es inicializar la pila y copia el codigo máquina del bootloader desde las direcciones bajas hacia la parte final de la RAM. Una vez hecho esto, llama a la función _bootloader() que es el bootloader real, que se ejecuta desde las direcciones altas. La clave es que la etiqueta _bootloader() contiene la dirección final en la RAM, y la ha calculado el linker script

```c
/* Copyright (c) 2024 Tobias Scheipel, David Beikircher, Florian Riedl
 * Embedded Architectures & Systems Group, Graz University of Technology
 * SPDX-License-Identifier: MIT
 * ---------------------------------------------------------------------
 * File: boot.c
 */




// ------------------------------------------------------------------------------------------------
// |                                                                                              |
// | This file contains the functions to copy bootloader from the LMA to the VMA.                 |
// |                                                                                              |
// ------------------------------------------------------------------------------------------------

#include <string.h>

__attribute__((naked))
void __reset_bootloader_stack() {
    // Reset the stack pointer
    asm("la sp, __ram_end");

    // Return to c code
    asm("j __copy_bootloader");
}

extern char __boot_start;
extern char __boot_end;
extern char __boot_load;

extern void __bootloader();

void run_bootloader() {
    // Disable all interrupts
    asm("csrw mie, x0");

    __reset_bootloader_stack();
}

void __copy_bootloader() {
    // Copy from the LMA to the VMA
    char *source = &__boot_load;
    char *dest = &__boot_start;

    while (dest < &__boot_end) {
        *dest = *source;
        dest++;
        source++;
    }

    while (1) {
        __bootloader();
    }
}
```

La función **__booloader()**, que ya se encuentra en la zona alta de la RAM, está en el fichero `boot_internals.c`. En este fichero es donde se encuentra el bootloader propiamente dicho, junto con todas sus funciones auxiliares (acceso a la uart, etc...). Este código el linker script lo sitúa en el segmento `.boot`. Pero OJO! en el fichero `init.mem` su código máquina está en las posiciones del principio, PERO el linker sabe que luego estará en la parte alta de la RAM, por lo que TODOS SUS SIMBOLOS se han calculado con esa dirección

Otro fichero importante es el `start.c`

```c
/* Copyright (c) 2024 Tobias Scheipel, David Beikircher, Florian Riedl
 * Embedded Architectures & Systems Group, Graz University of Technology
 * SPDX-License-Identifier: MIT
 * ---------------------------------------------------------------------
 * File: start.c
 */



#include "peripherals.h"

// ------------------------------------------------------------------------------------------------
// | Forward declaration of the main fucntion.                                                    |
// | The user program will define this.                                                           |
// ------------------------------------------------------------------------------------------------
int main();

// ------------------------------------------------------------------------------------------------
// | The actual reset vector and the first code that is executed.                                 |
// | This function must be raw assembly.                                                          |
// ------------------------------------------------------------------------------------------------
__attribute__((naked))
void __reset() {
    // Disable pointer relaxation since the global pointer isn't set up
    asm(".option push");
    asm(".option norelax");

    // Initialize the global pointer and re-enable pointer relaxation
    asm("la gp, __global_pointer$");
    asm(".option pop");

    // Initialize stack pointer
    asm("la sp, __ram_end");

    // Jump to c code
    asm("j __start");
}

// ------------------------------------------------------------------------------------------------
// |                                             Start                                            |
// ------------------------------------------------------------------------------------------------
void __start() {
    // TODO: Initialize everything, e.g. clear data/bss
    main();

    // Signal halt via test register
    *TEST_ADDRESS = 2;

    // Loop forever
    while (1);
}
```
Este es común para cualquier programa en C. Lo que hace es inicializar el puntero de pila (sp) y el global pointer (gp). Luego salta a la función `_start`. Esta es la que llama a `main` y luego se mete en un bucle infinito (por si main() retornase)

El proceso de arranque es el siguiente. El linke script sitúa en la dirección inicial de la RAM la función `__reset` (y se especifica que esta es el punto de entrada). Configura pila y gp, y salta a `_start`, que se encarga de llamar a main. Esto es así para cualquier programa c que hagamos

* Arranque --> __reset() --->  _start()  ---> main() ---> run_bootloader() --> __copy_bootloader() --> __bootloader()

Todo esto se puede simplificar, sin duda, pero de momento lo dejamos así

¡¡YA ESTÁ EL BOOTLOADER FUNCIONANDO!!!

Resumo el proceso para ponerlo en marcha:

1. Compilamos el bootloader con el script `./boot.sh`. Esto genera el fichero init.mem
2. Sintetizamos el micro con el bootloader: `./build.sh`
3. Lo cargamos en la FPGA: `./upload.sh`
4. Lo dejamos permanente en la flash: `./upload-flash.sh`

Una vez que arranca el bootloader, aparece el siguiente mensaje en la consola:

```
INFO: Bootloader started! 
INFO: Ready to receive .hex file...
```

Vamos a probar a cargar el primer ejemplo: 01-ledon.c. Primero lo compilamos con: `./c.sh c/01-ledon.c`

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$ ./c.sh c/01-ledon.c 

• Ensamblando:
/opt/riscv32i/lib/gcc/riscv32-unknown-elf/12.2.0/../../../../riscv32-unknown-elf/bin/ld: warning: ./_build/c/01-ledon.elf has a LOAD segment with RWX permissions

• Desensamblado: ./_build/c/01-ledon.dis
• Ejecutable binario: ./_build/c/01-ledon.bin
• Ejecutable HEX: ./_build/c/01-ledon.hex
• Ejecutable verilog: ./_build/c/01-ledon.mem
• Generado: init.mem

(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$
``` 

Lo podemos cargar en la memoria redireccionándolo directamente hacia el puerto serie:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$ cat _build/c/01-ledon.hex > /dev/ttyUSB1
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/69-ledon.c$ 
```

En la consola veremos este mensaje:

```
INFO: Bootloader started! 
INFO: Ready to receive .hex file...
INFO: Programmed device successfully!
```

Y el LED0 estará encendido. El proceso es muy muy rápido!!!

## 70-Bootloader

Ahora que ya tengo el bootloader al 100%, voy a hacer ejemplos de programación, tanto en ensamblador como en C para poner en marcha todos los recursos. Aprovecharé para hacer bibliotecas para todos ellos, que se linkarán para generar el ejecutable

* ✅01-ledon.s: Encender el LED0
* ✅02-led-value16.s: Enviar un valor de 16 bits a los LEDs, para verlo en binario
* ✅03-led-delay.s: Rutina de delay. Mostrar un valor, hacer pausa, mostrar otro y terminar
* ✅04-blinky.s: LED parpadeante
* ✅05-seq1.s: Secuencia de dos estados
* ✅06-seq2.s: Secuencia formada mediante desplazamiento a la izquierda de un valor

# Sábado, 9-Mayo-2026

Sigo con los ejemplos de prueba en ensamblador, que se cargan mediante el Bootloader

* ✅07-buttons-leds.s: Mostrar el estado de los pulsadores en los LEDs
* ✅08-toggle-buttons-leds.s: Mostrar los pulsadores de cambio en los LEDs

# Domingo, 10-Mayo-2026

* ✅09-led-left-right-btn.s: Mover el led a izquierda y derecha con los pulsadores LEFT y RIGHT

# Lunes, 11-Mayo-2026

* ✅11-memory-navigator.s: Mostrar el contenido de la memoria en el display de 7 segmentos
* ✅12-switches-leds-disp7.s: Mostrar los switches en los leds y en el display de 7 segmentos
* ✅13-serial-eco.s: Hacer eco de todo lo recibido por el puerto serie
* ✅14-ansi.s: Borrar la pantalla e imprimir mensajes en diferentes colores
* ✅15-mandelbrot.s: Dibujar el conjunto de mandelbrot en la consola
* ✅16-timer-chrono.s: Cronómetro usando el timer: decimas, segundos y minutos

# Martes, 12-Mayo-2026

* ✅17-traps_monitor.s: Monitorizar TODAS las traps: excepciones e interrupciones

Empezamos a preparar los programa definitivos en C:

* ✅01-ledon.c: Encender un LED
* ✅02-led-value16.c: Enviar un valor de 16 bits a los LEDs, para verlo en binario
* ✅03-led-delay.c: Rutina de delay. Mostrar un valor, hacer pausa, mostrar otro y terminar
* ✅04-blinky.c: LED parpadeante
* ✅05-seq1.c: Secuencia de dos estados
* ✅06-seq2.c: Secuencia formada mediante desplazamiento a la izquierda de un valor
* ✅07-buttons-leds.c: Mostrar el estado de los pulsadores en los LEDs
* ✅08-toggle-buttons-leds.c: Mostrar los pulsadores de cambio en los LEDs
* ✅09-led-left-right-btn.c: Mover el led a izquierda y derecha con los pulsadores LEFT y RIGHT
* ✅10-disp7-hex-value.c: Mostrar un numero de 4 digitos hexa en el display de 7 segmentos
* ✅11-memory-navigator.c: Mostrar el contenido de la memoria en el display de 7 segmentos
* ✅12-switches-leds-disp7.c: Mostrar los switches en los leds y en el display de 7 segmentos
* ✅13-serial-eco.c: Hacer eco de todo lo recibido por el puerto serie

# Miércoles, 13-Mayo-2026

* ✅14-ansi.c: Borrar la pantalla e imprimir mensajes en diferentes colores
* ✅15-mandelbrot.c: Dibujar el conjunto de mandelbrot en la consola
* ✅16-timer-chrono.c: Cronómetro usando el timer: decimas, segundos y minutos
* ✅17-traps_monitor.c: Monitorizar TODAS las traps: excepciones e interrupciones

# viernes, 15-Mayo-2026

* ✅18-strings.s: Impresion de numeros: binario, hexa y decimal

# Domingo, 17-Mayo-2026

* ✅19-GL_tty.s. Prueba de la biblioteca GL_tty. Se ha portado el programa hello_graphics.c a ensamblador

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-17-img01-GL_tty.png)  

# Lunes, 18-Mayo-2026

* ✅20-GL_breakout.c: Juego del pong entre dos universos: el rojo y el amarillo... (pongwars)

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-18-img01-GL_breakout.png)  

* ✅21-GL_donut.c

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-18-img02-GL_donut.png)

* ✅22-GL_fire.c: Simulación de un fuego en la consola

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-18-img03-GL_fire.png)  

* ✅23-GL_humanshader.c

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-19-img04-GL_humanshader.png)  

* ✅24-GL_lotus.c

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-19-img05-GL_lotus.png)  

* ✅25-GL_mandelbrot.c

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-19-img06-GL_mandelbrot.png)  

* ✅26-GL_rotozoom.c

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-19-img07-GL_rotozoom.png)  

* ✅27-GL_spirograph.c

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-19-img08-GL_spirograph.png)  

* ✅28-GL1-turtle_tree.c

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-19-img09-GL_turtle_tree.png)  

# Martes, 19-Mayo-2026

* ✅39-basys3_demo.c: Programa de prueba de la basys3... del curso del HADES-V

El programa no funciona del todo bien. No tengo claro el motivo. Se producen excepciones de error en load/store. Creo que es algo relacionado con la memoria, que no hay suficiente, pero no lo tengo claro. El problema aparece en la rutina de atención a las interrupciones de la uart. Si añado el receptor aparece el error. Lo tengo que mirar más adelante

## Instalación de herramientas de síntesis con NIX

Para que la síntesis sea reproducible es importante que las herramientas se puedan instalar en cualquier ordenador, en cualquier momento... Una solución podría ser NIX. Voy a profundizar sobre ello...

https://nixos.org/

Lo he instalado en mi ubuntu 24.04 con:

```bash
curl -L https://nixos.org/nix/install | sh
```

En mi sistema NO tengo instalado yosys (ya que uso el de apio). Por ello si lo intento llamar no se puede:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/70-Bootloader$ yosys --version
Command 'yosys' not found, but can be installed with:
sudo apt install yosys
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/70-Bootloader$
```

Esta es la versión que tengo con apio:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/70-Bootloader$ apio raw -- yosys --version
Yosys 0.61+112 (git sha1 ac427a79b, clang++ 18.1.8 -fPIC -O3)
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/wiki/log/examples/70-Bootloader$
```

Ahora voy a probar la versión con nix. Ejecuto esto:

```bash
obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/nix$ nix-shell -p yosys
these 76 paths will be fetched (204.4 MiB download, 933.3 MiB unpacked):
  /nix/store/bifwnk7bvspj2mqc1w7dcydz8lkvfy1q-acl-2.3.2
  /nix/store/sl325r3s6d4gl9lmr2hwg2wgp2m0qs7c-attr-2.5.2
[...]
copying path '/nix/store/qd70v8g0561vm8m33kmnp79z00cgyi5n-gcc-wrapper-15.2.0' from 'https://cache.nixos.org'...
copying path '/nix/store/w708nqm6lvvikrq8d3x45g96hzfij0r8-stdenv-linux' from 'https://cache.nixos.org'...

[nix-shell:~/Develop/Learn-Basys-3-board-OpenFPGA/nix]$
```

Se instala yosys en el entorno de nix. En ese entorno SÍ tengo acceso a yosys:

```bash
[nix-shell:~/Develop/Learn-Basys-3-board-OpenFPGA/nix]$ yosys --version
Yosys 0.62 (git sha1 v0.62, g++ 15.2.0 -fPIC -O3)
[nix-shell:~/Develop/Learn-Basys-3-board-OpenFPGA/nix]$ 
```
Del entorno se sale con `exit`. Para volver a entrar (desde cualquier directorio) hay que volver a escribir `nix-shell -p yosys`. Pero la segunda vez ya no se baja los paquetes

Para tener un entorno con las herramientas necesarias hay que crear el script `shell.nix`. De momento solo he metido yosys. Este es el script:

```nix
{
    #-- Importar paquetes de nix
    pkgs ? import <nixpkgs> { }, 
}:

# mkShell is a helper function                                              
pkgs.mkShell {                                                              
    name = "dev-environment"; # that requires a name                          
    buildInputs = [                                                           
        # -- Lista de paquetes en el entorno                                               
        pkgs.yosys                                                             
    ];                                                                        
    shellHook = ''                                                            
    # bash to run when you enter the shell                                  
    echo "Start developing..."                                              
    '';                                                                       
}
```

Ahora sólo hay que ejecutar `nix-shell` desde el directorio donde está el script, y aparece nuestro entorno con yosys!

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/nix$ nix-shell 
Start developing...

[nix-shell:~/Develop/Learn-Basys-3-board-OpenFPGA/nix]$ yosys --version
Yosys 0.62 (git sha1 v0.62, g++ 15.2.0 -fPIC -O3)

[nix-shell:~/Develop/Learn-Basys-3-board-OpenFPGA/nix]$
```

Los paquetes para Nix se pueden buscar en este repositorio: https://search.nixos.org/packages

# Miércoles, 20-Mayo-2026

Ya tengo yosys, next-xilinx y los scripts para generar la base de datos desde Nix. Los pasos los estoy poniendo en el README principal

Lo siguiente es generar el bitstream a cargar. Hay que hacerlo con la herramienta fasm2frames, pero NO he encontrado paquete Nix que permita su instalación rápida... Voy a buscar el repo donde está la herramienta original, para ver si lo puedo compilar/probar directamente

Se encuentra en este repo: https://github.com/f4pga/prjxray
¡OJO! No confundir con prjxray-db!!

En la carpeta utils: https://github.com/f4pga/prjxray/tree/master/utils  se encuentran herramientas relacionadas con el bitstream... y son scripts python!

Investigando el paquete openxc7/toolchain-nix, veo que tiene creados los paquetes .nix de las utilidades que necesito. Pero esos paquetes NO están subidos al archivo de nixos. Voy a intentar compilarlos a mano

Este comando me abre una shell con el paquete fasm instalado, y ha funcionado:

```bash
obijuan@JANEL:~/Develop/toolchain-nix/nix/fasm$ nix-shell -E 'with import <nixpkgs> {}; python3Packages.callPackage ./default.nix {}'
```

Lo he insertado en el fichero shell.nix, y también ha funcionado

Sin embargo, lo estoy intentando con el fichero prjxray.nix pero me sale un error de dependencias al compilar... no lo consigo solucionar

Creo que la solución es aprender nix más a fondo. Creo que es una buenísima herramienta, pero hay que entenderla bien

Una futura solución es compilarlo todo usando el flake de nix, que he comprobado que funciona (lo que ocurre es que tarda toda una vida en compilar...) y luego subir los ejecutables al sistema de chache cachix: https://www.cachix.org/

Empiezo por aprender un poco más de nix. Aquí está el log de aprendizaje y pruebas:

https://github.com/Obijuan/Learn-nix/wiki/LOG

# Viernes, 22-Mayo-2026

No consigo solucionarlo... así que voy a ir al principio: Voy a utilizar el entorno nix de toolchain-nix. Voy a dejar documentado lo que voy consiguiendo.

Lo primero es clonarse este repositorio: https://github.com/openXC7/toolchain-nix
Después ejecutamos este comando: `nix-develop`. Es el comando clave que compila y monta todo el entorno... pero ES UN INFIERNO. Tarda muchísimo: Unos 20 minutos. PERO con la cpu al 100% y por tanto todo deja de funcionar...

Esto la primera vez, luego ya arranca muy rápido:

```
obijuan@JANEL:~/Develop/toolchain-nix$ nix develop
[nix(openXC7)] 
```
y estamos listos para trabajar...
Si cambio al directorio Develop/demo-projects donde están los ejemplos originales para la basys3, se ejecuta make y se genera el bitstream sin problemas

Repito los mismo: ejecutar "nix develop" desde mi proyecto Learn-Basys-3-board-OpenFPGA y falla!!! Hay algo que no comprendo...

OK. He borrado todo con `nix-collect-garbage` y he vuelto a ejecutar `nix develop` desde el directorio `Learn-Basys-3-board-OpenFPGA`:

```bash
obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA$ nix develop
[nix(openXC7)] 
```
Listo! Ya lo tengo funcionando. Para construir se utiliza `make`. He cambiado de los scripts a make porque ahora con nix ya se puede tener en cualquier ordenador la herramienta make

# Sábado, 23-Mayo-2026

Es el momento de empezar el soporte de la basys3 en apio (para linux de momento). Estoy creando el script openxc7-fetch.py que se encarga de copiar los ficheros ejecutables y sus bibliotecas dentro de la carpeta dist, con la idea de crear un ejecutable con todos los binarios necesarios para realizar la síntesis

Aunque yosys sí está en las oss-cad-suite, lo voy a regenerar con mis scripts para validarlos

Esta es la estructura completa de lo que se instala en nix:

```
[nix(openXC7)] which yosys
/nix/store/b18d9kxyhsjbi3bh99jcshpqx9gyzwpg-yosys-0.44/bin/yosys
[nix(openXC7)] cd /nix/store/b18d9kxyhsjbi3bh99jcshpqx9gyzwpg-yosys-0.44/         
[nix(openXC7)] ls
bin  lib  nix-support  share
[nix(openXC7)] tree
.
├── bin
│   ├── yosys
│   ├── yosys-abc
│   ├── yosys-config
│   ├── yosys-filterlib
│   ├── yosys-smtbmc
│   └── yosys-witness
├── lib
│   ├── python3.12
│   │   └── site-packages
│   │       └── pyosys
│   │           ├── __init__.py
│   │           └── libyosys.so
│   └── yosys
│       └── libyosys.so
├── nix-support
│   ├── propagated-build-inputs
│   └── setup-hook
└── share
    └── yosys
        ├── abc9_map.v
        ├── abc9_model.v
        ├── abc9_unmap.v
        ├── achronix
        │   └── speedster22i
        │       ├── cells_map.v
        │       └── cells_sim.v
        ├── adff2dff.v
        ├── anlogic
        │   ├── arith_map.v
        │   ├── brams_map.v
        │   ├── brams.txt
        │   ├── cells_map.v
        │   ├── cells_sim.v
        │   ├── eagle_bb.v
        │   ├── lutrams_map.v
        │   └── lutrams.txt
        ├── cells.lib
        ├── choices
        │   └── kogge-stone.v
        ├── cmp2lcu.v
        ├── cmp2lut.v
        ├── cmp2softlogic.v
        ├── coolrunner2
        │   ├── cells_counter_map.v
        │   ├── cells_latch.v
        │   ├── cells_sim.v
        │   ├── tff_extract.v
        │   └── xc2_dff.lib
        ├── dff2ff.v
        ├── ecp5
        │   ├── arith_map.v
        │   ├── brams_map.v
        │   ├── brams.txt
        │   ├── cells_bb.v
        │   ├── cells_ff.vh
        │   ├── cells_io.vh
        │   ├── cells_map.v
        │   ├── cells_sim.v
        │   ├── dsp_map.v
        │   ├── latches_map.v
        │   ├── lutrams_map.v
        │   └── lutrams.txt
        ├── efinix
        │   ├── arith_map.v
        │   ├── brams_map.v
        │   ├── brams.txt
        │   ├── cells_map.v
        │   ├── cells_sim.v
        │   └── gbuf_map.v
        ├── fabulous
        │   ├── arith_map.v
        │   ├── cells_map.v
        │   ├── ff_map.v
        │   ├── io_map.v
        │   ├── latches_map.v
        │   ├── prims.v
        │   ├── ram_regfile.txt
        │   └── regfile_map.v
        ├── gate2lut.v
        ├── gatemate
        │   ├── arith_map.v
        │   ├── brams_init_20.vh
        │   ├── brams_init_40.vh
        │   ├── brams_map.v
        │   ├── brams.txt
        │   ├── cells_bb.v
        │   ├── cells_sim.v
        │   ├── inv_map.v
        │   ├── lut_map.v
        │   ├── lut_tree_cells.genlib
        │   ├── lut_tree_map.v
        │   ├── mul_map.v
        │   ├── mux_map.v
        │   └── reg_map.v
        ├── gowin
        │   ├── arith_map.v
        │   ├── brams_map.v
        │   ├── brams.txt
        │   ├── cells_map.v
        │   ├── cells_sim.v
        │   ├── cells_xtra.v
        │   ├── lutrams_map.v
        │   └── lutrams.txt
        ├── greenpak4
        │   ├── cells_blackbox.v
        │   ├── cells_latch.v
        │   ├── cells_map.v
        │   ├── cells_sim_ams.v
        │   ├── cells_sim_digital.v
        │   ├── cells_sim.v
        │   ├── cells_sim_wip.v
        │   └── gp_dff.lib
        ├── ice40
        │   ├── abc9_model.v
        │   ├── arith_map.v
        │   ├── brams_map.v
        │   ├── brams.txt
        │   ├── cells_map.v
        │   ├── cells_sim.v
        │   ├── dsp_map.v
        │   ├── ff_map.v
        │   ├── latches_map.v
        │   ├── spram_map.v
        │   └── spram.txt
        ├── include
        │   ├── backends
        │   │   ├── cxxrtl
        │   │   │   └── runtime
        │   │   │       └── cxxrtl
        │   │   │           ├── capi
        │   │   │           │   ├── cxxrtl_capi.cc
        │   │   │           │   ├── cxxrtl_capi.h
        │   │   │           │   ├── cxxrtl_capi_vcd.cc
        │   │   │           │   └── cxxrtl_capi_vcd.h
        │   │   │           ├── cxxrtl.h
        │   │   │           ├── cxxrtl_replay.h
        │   │   │           ├── cxxrtl_time.h
        │   │   │           └── cxxrtl_vcd.h
        │   │   └── rtlil
        │   │       └── rtlil_backend.h
        │   ├── frontends
        │   │   ├── ast
        │   │   │   ├── ast_binding.h
        │   │   │   └── ast.h
        │   │   └── blif
        │   │       └── blifparse.h
        │   ├── kernel
        │   │   ├── binding.h
        │   │   ├── bitpattern.h
        │   │   ├── cellaigs.h
        │   │   ├── celledges.h
        │   │   ├── celltypes.h
        │   │   ├── consteval.h
        │   │   ├── constids.inc
        │   │   ├── cost.h
        │   │   ├── ff.h
        │   │   ├── ffinit.h
        │   │   ├── ffmerge.h
        │   │   ├── fmt.h
        │   │   ├── fstdata.h
        │   │   ├── hashlib.h
        │   │   ├── json.h
        │   │   ├── log.h
        │   │   ├── macc.h
        │   │   ├── mem.h
        │   │   ├── modtools.h
        │   │   ├── qcsat.h
        │   │   ├── register.h
        │   │   ├── rtlil.h
        │   │   ├── satgen.h
        │   │   ├── scopeinfo.h
        │   │   ├── sigtools.h
        │   │   ├── timinginfo.h
        │   │   ├── utils.h
        │   │   ├── yosys_common.h
        │   │   ├── yosys.h
        │   │   └── yw.h
        │   ├── libs
        │   │   ├── ezsat
        │   │   │   ├── ezminisat.h
        │   │   │   └── ezsat.h
        │   │   ├── fst
        │   │   │   └── fstapi.h
        │   │   ├── json11
        │   │   │   └── json11.hpp
        │   │   └── sha1
        │   │       └── sha1.h
        │   └── passes
        │       └── fsm
        │           └── fsmdata.h
        ├── intel
        │   ├── common
        │   │   ├── altpll_bb.v
        │   │   ├── brams_m9k.txt
        │   │   ├── brams_map_m9k.v
        │   │   ├── ff_map.v
        │   │   └── m9k_bb.v
        │   ├── cyclone10lp
        │   │   ├── cells_map.v
        │   │   └── cells_sim.v
        │   ├── cycloneiv
        │   │   ├── cells_map.v
        │   │   └── cells_sim.v
        │   ├── cycloneive
        │   │   ├── cells_map.v
        │   │   └── cells_sim.v
        │   └── max10
        │       ├── cells_map.v
        │       └── cells_sim.v
        ├── intel_alm
        │   ├── common
        │   │   ├── abc9_map.v
        │   │   ├── abc9_model.v
        │   │   ├── abc9_unmap.v
        │   │   ├── alm_map.v
        │   │   ├── alm_sim.v
        │   │   ├── arith_alm_map.v
        │   │   ├── bram_m10k_map.v
        │   │   ├── bram_m10k.txt
        │   │   ├── dff_map.v
        │   │   ├── dff_sim.v
        │   │   ├── dsp_map.v
        │   │   ├── dsp_sim.v
        │   │   ├── lutram_mlab.txt
        │   │   ├── megafunction_bb.v
        │   │   ├── mem_sim.v
        │   │   └── misc_sim.v
        │   └── cyclonev
        │       └── cells_sim.v
        ├── lattice
        │   ├── arith_map_ccu2c.v
        │   ├── arith_map_ccu2d.v
        │   ├── brams_16kd.txt
        │   ├── brams_8kc.txt
        │   ├── brams_map_16kd.v
        │   ├── brams_map_8kc.v
        │   ├── ccu2c_sim.vh
        │   ├── ccu2d_sim.vh
        │   ├── cells_bb_ecp5.v
        │   ├── cells_bb_xo2.v
        │   ├── cells_bb_xo3d.v
        │   ├── cells_bb_xo3.v
        │   ├── cells_ff.vh
        │   ├── cells_io.vh
        │   ├── cells_map.v
        │   ├── cells_sim_ecp5.v
        │   ├── cells_sim_xo2.v
        │   ├── cells_sim_xo3d.v
        │   ├── cells_sim_xo3.v
        │   ├── common_sim.vh
        │   ├── dsp_map_18x18.v
        │   ├── latches_map.v
        │   ├── lutrams_map.v
        │   └── lutrams.txt
        ├── microchip
        │   ├── arith_map.v
        │   ├── brams_defs.vh
        │   ├── cells_map.v
        │   ├── cells_sim.v
        │   ├── LSRAM_map.v
        │   ├── LSRAM.txt
        │   ├── polarfire_dsp_map.v
        │   ├── uSRAM_map.v
        │   └── uSRAM.txt
        ├── mul2dsp.v
        ├── nexus
        │   ├── arith_map.v
        │   ├── brams_map.v
        │   ├── brams.txt
        │   ├── cells_map.v
        │   ├── cells_sim.v
        │   ├── cells_xtra.v
        │   ├── dsp_map.v
        │   ├── latches_map.v
        │   ├── lrams_map.v
        │   ├── lrams.txt
        │   ├── lutrams_map.v
        │   ├── lutrams.txt
        │   └── parse_init.vh
        ├── pmux2mux.v
        ├── python3
        │   ├── smtio.py
        │   └── ywio.py
        ├── quicklogic
        │   ├── common
        │   │   └── cells_sim.v
        │   ├── pp3
        │   │   ├── abc9_map.v
        │   │   ├── abc9_model.v
        │   │   ├── abc9_unmap.v
        │   │   ├── cells_map.v
        │   │   ├── cells_sim.v
        │   │   ├── ffs_map.v
        │   │   ├── latches_map.v
        │   │   └── lut_map.v
        │   └── qlf_k6n10f
        │       ├── arith_map.v
        │       ├── brams_map.v
        │       ├── brams_sim.v
        │       ├── bram_types_sim.v
        │       ├── cells_sim.v
        │       ├── dsp_final_map.v
        │       ├── dsp_map.v
        │       ├── dsp_sim.v
        │       ├── ffs_map.v
        │       ├── libmap_brams_map.v
        │       ├── libmap_brams.txt
        │       ├── sram1024x18_mem.v
        │       ├── TDP18K_FIFO.v
        │       └── ufifo_ctl.v
        ├── sf2
        │   ├── arith_map.v
        │   ├── cells_map.v
        │   └── cells_sim.v
        ├── simcells.v
        ├── simlib.v
        ├── smtmap.v
        ├── techmap.v
        └── xilinx
            ├── abc9_model.v
            ├── arith_map.v
            ├── brams_defs.vh
            ├── brams_xc2v_map.v
            ├── brams_xc2v.txt
            ├── brams_xc3sda_map.v
            ├── brams_xc3sda.txt
            ├── brams_xc4v_map.v
            ├── brams_xc4v.txt
            ├── brams_xc5v_map.v
            ├── brams_xc6v_map.v
            ├── brams_xcu_map.v
            ├── brams_xcv_map.v
            ├── brams_xcv.txt
            ├── cells_map.v
            ├── cells_sim.v
            ├── cells_xtra.v
            ├── ff_map.v
            ├── lut_map.v
            ├── lutrams_xc5v_map.v
            ├── lutrams_xc5v.txt
            ├── lutrams_xcu.txt
            ├── lutrams_xcv_map.v
            ├── lutrams_xcv.txt
            ├── mux_map.v
            ├── urams_map.v
            ├── urams.txt
            ├── xc3sda_dsp_map.v
            ├── xc3s_mult_map.v
            ├── xc4v_dsp_map.v
            ├── xc5v_dsp_map.v
            ├── xc6s_dsp_map.v
            ├── xc7_dsp_map.v
            └── xcu_dsp_map.v

59 directories, 296 files
[nix(openXC7)] 
```
La idea es copiar todo eso a dist/, pero añadiendo las dependencias. Lo primero es copiar todos los ejecutables y sus librerías:

```
yosys  yosys-abc  yosys-config  yosys-filterlib  yosys-smtbmc  yosys-witness
```

* ✅yosys
* ✅yosys-abc
* ✅yosys-config
* ✅yosys-filterlib
* ✅yosys-smtbmc
* ✅yosys-witness

# Martes, 26-Mayo-2026

He avanzado mucho. Ya tengo el fichero `tools-openxc7-linux-x64-20260526.tgz` con la toolchain de Xilinx, para linux. Con ella ya consigo sintetizar el hola mundo, y cargarlo

He creado el fichero de arranque `start` que primero lanza las oss-cad-suite y luego las tools-openxc7, de manera que desde el terminal se tiene acceso a todas las herramientas

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-26-img01-tools-openxc7.png)  

Vamos al directorio con el hola mundo y sintetizamos:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-26-img02-tools-openxc7.png)  

Al cabao de unos segundos hemos terminado:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-26-img03-tools-openxc7.png)  

Y aparece nuestro flamante **bitstream**, que cargamos en la Basys 3 con `make prog`

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-05-26-img04-tools-openxc7.png)  


## Fase 0.1
- [x] Añadir a makefile variable entorno con la localizacion de las tools-openxc7
- [x] Hacer la variable PRJXRAY_DB_DIR dependiente de tools-openxc7
- [x] Hacer la variable NEXTPNR_XILINX_PYTHON_DIR dependiente de tools-openxc7
- [x] tools-openxc7: Generar la base de datos binaria para xc7a35tcpg236-1
- [x] Meter xc7a35tcpg236-1.bin como parte de las tools-openxc7
- [x] Modificar makefile para leer base de datos a partir del path de tools-openxc7
- [x] Script de arranque environment
- [x] Generar fichero con la version
- [x] Crear un tar.gz con las tools-openxc7
- [x] Instalar oss-cad-suite
- [x] Comprobar que se sintetiza correctamente el hola mundo

# Miércoles, 27-Mayo-2026

Sigo avanzando con la fase 0.2. ¡Ya tengo un paquete con los binarios en github!: apio-openxc7-linux-x86-20260527.tgz

## Fase 0.2
- [x] Crear repo en fpgawars: tools-openxc7
- [x] Meter el nix flake
- [x] Limpiar mi nix
- [x] Crear nix flake desde 0 desde el nuevo repo
- [x] Integrar el script python para crear el tgz
- [x] Quitar yosys de la distribucion
- [x] Cambiar nombre de paquete: apio-openxc7-blah.tgz
- [x] Escribir instrucciones de generacion del paquete
- [x] Eliminar nix de Learn-basys3
- [x] Eliminar script python de Learn-basys3
- [x] Release del .tgz! apio-openxc7-linux-x86-20260527.tgz

# Jueves, 28-Mayo-2026

## Fase 0.2
- [x] Tools-openxc7: Crear un instalador

# Viernes, 29-Mayo-2026

La fase 0.2 ya está terminada!!! A partir de ahora, para sintetizar para la Basys3, basta con instalar la toolchain que está en este repositorio: https://github.com/FPGAwars/tools-openxc7

Se instala en Linux fácilmente ejecutando el script `install.sh`

En el README de este repositorio (Learn-Basys-3-board) están las instrucciones para instalar la toolchain y realizar las pruebas
A partir de ahora la comunidad ya puede hacer pruebas, aunque sea sin apio

Ya está anunciado en FPGAwars, por si alguien lo quiere probar. Es el momento de pasar a  la fase 0.3!!

## Fase 0.2
- [x] Tools-openxc7: Crear un instalador para oss-cad-suite
- [x] Tools-openxc7: Escribir instrucciones (uso de openxc7 sin apio)
- [x] Learn-basys3: Escribir instrucciones de instalacion
- [x] Anunciarlo en github (issue)
- [x] Anunciarlo en FPGAwars

Pasamos a la fase 0.3: Instalar el paquete desde apio

Lo primero es poner en marcha el apio actual y comprobar la versión:

```bash
obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/verilog/01-ledon$ . $HOME/venv/apio/bin/activate
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/verilog/01-ledon$ apio --version
Apio CLI version 1.3.0 (generic-pypi-2026-02-25)
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA/verilog/01-ledon$
```

La última versión estable de apio es la **2026-04-03**, que se corresponde con la **version 1.4.2**

## Fase 0.3: Instalacion del paquete desde apio
- [x] Poner en marcha apio
- [x] Apuntar la versión
- [x] Comprobar si es la última versión

# Sábado, 30-Mayo-2026

* Apio version 1.3.0
  * oss-cad-suite: 2026-02-04
  * Yosys 0.61+112
  * openFPGALoader v1.0.0

Ya he actualizado a la última versión:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA$ apio --version
Apio CLI version 1.4.2 (generic-pypi-2026-04-05)
```

* Apio version 1.4.2
  * oss-cad-suite: 2026.03.24
  * Yosys 0.63+173
  * openFPGALoader v1.1.1

En el nuevo apio no se pueden instalar paquetes por separado, sino que se instalan todos de golpe...

Estos son los resultados:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA$ apio packages list
Fetching 'https://github.com/fpgawars/apio/raw/main/remote-config/apio-1.4.x.jsonc'

Apio Packages Status                                                                            
┌─────────────────┬──────────────┬────────────────┬─────────────────────────────────┬──────────┐
│  PACKAGE NAME   │  VERSION     │  PLATFORM      │  DESCRIPTION                    │  STATUS  │
├─────────────────┼──────────────┼────────────────┼─────────────────────────────────┼──────────┤
│  definitions    │  2026.04.27  │  linux-x86-64  │  Apio definitions               │  OK      │
├─────────────────┼──────────────┼────────────────┼─────────────────────────────────┼──────────┤
│  examples       │  2026.04.03  │  linux-x86-64  │  Apio project examples          │  OK      │
├─────────────────┼──────────────┼────────────────┼─────────────────────────────────┼──────────┤
│  oss-cad-suite  │  2026.03.24  │  linux-x86-64  │  Yosys HQ oss-cad-suite         │  OK      │
├─────────────────┼──────────────┼────────────────┼─────────────────────────────────┼──────────┤
│  verible        │  2025.12.26  │  linux-x86-64  │  Chips Aliance Verible toolset  │  OK      │
└─────────────────┴──────────────┴────────────────┴─────────────────────────────────┴──────────┘

All Apio packages are installed OK.
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA$
```

Esto es lo que ocurre al instalar los paquetes:

```bash
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA$ apio packages install
Fetching 'https://github.com/fpgawars/apio/raw/main/remote-config/apio-1.4.x.jsonc'
All Apio packages are installed OK.
(apio) obijuan@JANEL:~/Develop/Learn-Basys-3-board-OpenFPGA$ 
```

En el repo de desarollo de apio creamos el entorno virtual:

```
python3 -m venv .venv
```

y entramos:

```
. .venv/bin/activate
```

Instalamos la herramienta invoke

```
pip install invoke
```
Para ver todas las tareas disponibles hay que ejecutar: `inv --list`

```bash
(.venv) obijuan@JANEL:~/Develop/FPGAwars/apio$ inv --list
Available tasks:

  clean (c)             Clean caches, artifacts, and temporary files.
  docs-viewer (dv)      Run a local http server to view the Apio docs.
  install-apio (ia)     Install apio package from source code.
  install-deps (id)     Install development tools. Since we do at at the top
                        of this file
  lint (l)              Lint only.
  test (t)              Lint and run all tests using the latest Python.
  test-all (ta)         Lint and run all tests using all Python versions.
  test-coverage (tc)    Generate test coverage report. Use --no-viewer or -n
                        to suppress
  uninstall-apio (ua)   Uninstall the apio package.
  view-coverage (vc)    View test coverage from a previous run of 'test-
                        coverage'.

(.venv) obijuan@JANEL:~/Develop/FPGAwars/apio$
```

## Fase 0.3: Instalacion del paquete desde apio
- [x] Instalar la última version de apio
- [x] Instalar paquetes, para familiarizarme con el sistema
- [x] Clonar el repositorio de apio desde cero
- [x] Establecer el entorno virtual para pruebas

# Domingo, 31-Mayo-2026

¡Ya he podido sintetizar desde apio con apio raw!! La toolchain se instala automáticamente con apio 1.5.0, y el apio raw ha funciona perfecto!!! Vaaaamos!!!!!

## Fase 0.3: Instalacion del paquete desde apio
- [x] familiarizarme con invoke
- [x] Probar los tests en local
- [x] Cambiar a version 1.5.0
- [x] Crear el fichero remoto: apio-1.5.x.jsonc
- [x] tool-openxc7: Dar permiso de escritura a todos los ficheros: chmod -R +x folder
- [x] Re-empaquetado de tool-openxc7
- [x] Subir nuevo tgz al repo
- [x] Objetivo: Que se instale el paquete con `apio packages install`
- [x] Comprobar que se tiene acceso a todas las herramientas con `apio raw`
- [x] Sintetizar el hola mundo con un makefile usando apio raw

# Lunes, 1-Junio-2026

## Fase 0.4: Añadir la placa Basys3
- [x] Añadir la nueva arquitectura: xilinx. En fpgas.json
- [x] Poner en marcha el hola mundo de ice40
- [x] Meter la placa Basys3 en apio
- [x] Hacer que funcione apio boards
- [x] Modificar el hola mundo para la fpga de xilinx
- [x] Solucionar error: "Unexpected fpga_arch value xilinx"
- [x] Solucionar error: "Apio SConstruct dispatch error: unknown arch [4]"

# Sábado, 6-Junio-2026

Ya tengo una primera versión que sintetiza y carga el ledon en la basys 3 usando apio!!! Esto es un gran avance!!!!

## Fase 0.4: Añadir la placa Basys3
- [x] Implementar apio build
- [x] Implementar el nuevo fichero de SConst
- [x] Implementar apio upload

# Domingo, 7-Junio-2026

Fase 0.4 completada!!! Ya está la placa Basys3 incluida!!! De momento está probado con el hola mundo (ledon). El ejemplo NO está incluido todavía en apio-examples...

## Fase 0.4: Añadir la placa Basys3
- [x] Localizar los parametros de la fpga a pasar
- [x] Implementacion de los parametros
- [x] Indicar en issue que fase finalizada

# Lunes, 8-Junio-2026

Ya tengo la fase 0.5 terminada. Hay que esperar a que se genere el paquete para probarlo más a fondo, y que la gente lo pueda usar

## Fase 0.5: Add the hello world verilog project in apio-examples
- [x] Subir el ejemplo al repositorio
- [x] Anunciar en la issue

# Domingo, 14-Junio-2026

La fase 0.5 en realidad no está terminada. He encontrado varios problemas. Uno es que la rama se ha pasado de master a main, y yo los commits los hacía a master. Ahora ya los he hecho en main

Pero para generar la distribución diaria (pre-release) de los ejemplos, se llama a un test... que falla con xilinx

Lo que está fallando es el comando `apio report`:

```bash
(.venv) obijuan@JANEL:~/Develop/FPGAwars/apio/ledon$ apio report
Using env default (basys3)
Setting shell vars.
-----------------------------------------------------------------------
scons: *** [report] Source `_build/default/hardware.pnr' not found, needed by target `report'.
====================== [ERROR] Took 0.14 seconds ======================
```

En el caso de la ice-40, siempre que se llama a `build` se genera un report en el fichero `_build/default/hardware.pnr`. Para el caso del ledon para la alhambra-ii, para generar este report se usa el siguiente comando:

```bash
nextpnr-ice40 --hx8k --package tq144:4k 
    --json _build/default/hardware.json 
    --asc _build/default/hardware.asc 
    --report _build/default/hardware.pnr 
    --pcf pinout.pcf -q
```

El parámetro clave para generar el informe es `--report _build/default/hardware.pnr`

Este es el fichero que se obtiene:

```json
{
  "critical_paths": [], 
  "fmax": {}, 
  "utilization": {
    "ICESTORM_LC": {
      "available": 7680,
      "used": 2
     }, 
    "ICESTORM_PLL": {
      "available": 2, 
      "used": 0
    }, 
    "ICESTORM_RAM": {
      "available": 32, 
      "used": 0
     }, 
     "SB_GB": {
       "available": 8,
       "used": 0
     }, 
     "SB_IO": {
       "available": 256, 
       "used": 8
     }, 
     "SB_WARMBOOT": {
       "available": 1, 
       "used": 0
     }
  }
}
```

Sin embargo, en el caso de `nextpnr-xilinx` NO existe el flag `--report`
He visto que hay una forma alternativa: ejecutando scripts en python

El fichero de report se genera así:

```bash
(.venv) obijuan@JANEL:~/Develop/FPGAwars/apio/ledon$ apio raw -- nextpnr-xilinx --chipdb /home/obijuan/.apio/packages/openxc7/chipdb/xc7a35tcpg236.bin --xdc basys3.xdc --json _build/default/hardware.json --fasm _build/default/hardware.fasm --post-route report.py -q
```

Se le pasa el parámetro `--post-route` que ejecuta el script `report.py`, que es el que genera el fichero de report

Este es el **report.py**. La variable `ctx` la establece el `nextpnr-xilinx`, y llama al script:

```python
import json


print()

# -- Collect total FPGA resources
resources_total = {}
for bel in ctx.getBels():
    bel_type = ctx.getBelType(bel)
    resources_total[bel_type] = resources_total.get(bel_type, 0) + 1

# -- Actual resources used by the current design
resources_used = {}
for cell_name, cell_info in ctx.cells:
    cell_type = str(cell_info.type)
    resources_used[cell_type] = resources_used.get(cell_type, 0) + 1

# -- Build the final blank report json file
report = {
    "critical_paths": [],
    "fmax": {},
    "utilization": {
    }
}

# --- Fill in the report json
for res, amount in resources_used.items():
    cell = {
        "available": resources_total[res],
        "used": amount
    }
    report["utilization"][res] = cell
    # print(f"* {res}: {amount} / {resources_total[res]}")

# -- Generate the report file
with open("_build/default/hardware.pnr", "w") as f:
    json.dump(report, f, indent=4)
```

Este es el fichero `_build/default/hardware.pnr` que se genera:

```json
{
    "critical_paths": [],
    "fmax": {},
    "utilization": {
        "IOB33_OUTBUF": {
            "available": 250,
            "used": 16
        },
        "PAD": {
            "available": 512,
            "used": 16
        },
        "PSEUDO_GND": {
            "available": 18055,
            "used": 1
        },
        "PSEUDO_VCC": {
            "available": 18055,
            "used": 1
        }
    }
}
```
El script lo renombrado a "report-xilinx.py" y está metido en un directorio de apio. Así es como hay que invocarlo para hacer las pruebas:

```bash
(.venv) obijuan@JANEL:~/Develop/FPGAwars/apio/ledon$ apio raw -- nextpnr-xilinx --chipdb /home/obijuan/.apio/packages/openxc7/chipdb/xc7a35tcpg236.bin --xdc basys3.xdc --json _build/default/hardware.json --fasm _build/default/hardware.fasm --post-route ../apio/scons/report-xilinx.py -q
```
## Fase 0.5: Add the hello world verilog project in apio-examples
- [x] Almacenar report.py en la estructura de apio

# Monday, 15-Junio-2026

## Fase 0.5: Add the hello world verilog project in apio-examples
- [x] scons-xilinx: Hacer en el build que se genere el report!
- [x] Bug: comprobar que `apio report` funciona aunque NO esté construido el hardware.pnr (se debería construir automaticamente)
- [x] Comprobar que apio report funciona ok en todos los casos

# Monday, 15-Junio-2026

El ejemplo del ledon ya está listo. He congelado también apio-definitios y apio-examples  
Voy a consolidar este añadiendo test para xilinx

## Fase 0.5: Add the hello world verilog project in apio-examples
- [x] Apio examples: pasar los test
- [x] Probar apio examples desde cero con la basys3
- [x] Hacer release de apio-examples
- [x] Hacer release de apio-definitions

# Miércoles, 17-Jun-2026

## Fase 0.6: Testing on different linux systems
- [x] Hacer tests para nueva arquitectura Xilinx (test-projects.py)

# Jueves, 18-Jun-2026

Ya he metido en el directorio verilog los ejemplos del 01 al 49, adaptados para funcionar con apio. En esos ejemplos están las pruebas de leds, el blinky, pruebas de los 7 segmentos, vga, memoria, etc... Está probados TODOS con apio, y funcionan muy bien!!!

El resto de ejemplos son de system verilog, que también los incluiré más adelante. Ahora me voy a centrar en seguir la ruta para liberar apio 1.5.0 lo antes posible

# Viernes, 19-Jun-2026

Vamos a seguir avanzando con apio, que ya queda muy poco!!

Ya está liberado apio 1.5.0!!! Ahora hay que probarlo. Voy a instalarlo desde 0 para probar los ejemplos de la basys3

1. Crear el entorno virtual

```
python -m venv venv
```

2. Activar el entorno virtual
```
. venv/bin/activate
```
3. Instalar apio
```
pip install apio
```
4. Comprobar la version de apio

```
apio --version
Apio CLI version 1.5.0 (generic-pypi-v1.5.0)
```
5. Obtener el ejemplo hola mundo 'ledon':

```
apio examples fetch basys3/ledon -d ledon
```
6. Entrar en el directorio del ejemplo
```
cd ledon
```
7. Conectar la placa basys3 al USB
8. Ejecutar `apio upload`

```
(venv) obijuan@JANEL:~/test/ledon$ apio upload
Using env default (basys3)
Setting shell vars.
Warning: --serial-port ignored.
Warning: --serial-num ignored.
Checking device presence...
- FILTER [VID=0403, PID=6010, REGEX="^Digilent USB Device*"]
- DEVICE [0403:6010] [1:8] [Digilent] [Digilent USB Device] [210183BF7890]
--------------------------------------------------------------------------------
yosys -p "synth_xilinx -arch xc7 -top ledon; write_json _build/default/hardware.json " -q -DSYNTHESIZE ledon.v
Warning: Wire ledon.\leds [14] is used but has no driver.
Warning: Wire ledon.\leds [13] is used but has no driver.
Warning: Wire ledon.\leds [12] is used but has no driver.
Warning: Wire ledon.\leds [11] is used but has no driver.
Warning: Wire ledon.\leds [10] is used but has no driver.
Warning: Wire ledon.\leds [9] is used but has no driver.
Warning: Wire ledon.\leds [8] is used but has no driver.
Warning: Wire ledon.\leds [7] is used but has no driver.
Warning: Wire ledon.\leds [6] is used but has no driver.
Warning: Wire ledon.\leds [5] is used but has no driver.
Warning: Wire ledon.\leds [4] is used but has no driver.
Warning: Wire ledon.\leds [3] is used but has no driver.
Warning: Wire ledon.\leds [2] is used but has no driver.
Warning: Wire ledon.\leds [1] is used but has no driver.
Warning: Wire ledon.\leds [0] is used but has no driver.
nextpnr-xilinx --chipdb /home/obijuan/.apio/packages/openxc7/chipdb/xc7a35tcpg236.bin --xdc basys3.xdc --json _build/default/hardware.json --fasm _build/default/hardware.fasm --post-route /home/obijuan/test/venv/lib/python3.12/site-packages/apio/scons/report_xilinx.py -q
Warning: No clocks found in design
Warning: No clocks found in design
2 warnings, 0 errors
fasm2frames --part xc7a35tcpg236-1 --db-root /home/obijuan/.apio/packages/openxc7/share/nextpnr/external/prjxray-db/artix7 _build/default/hardware.fasm > _build/default/hardware.frames
xc7frames2bit --part_file /home/obijuan/.apio/packages/openxc7/share/nextpnr/external/prjxray-db/artix7/xc7a35tcpg236-1/part.yaml --part_name xc7a35tcpg236-1 --frm_file _build/default/hardware.frames --output_file _build/default/hardware.bit
openFPGALoader --force-terminal-mode --verify --board basys3 _build/default/hardware.bit
empty
Jtag frequency : requested 6.00MHz    -> real 6.00MHz   
Open file DONE
Parse file DONE
load program
Load SRAM: [==================================================] 100.00%
Done
Shift IR 35
ir: 1 isc_done 1 isc_ena 0 init 1 done 1
========================= [SUCCESS] Took 7.01 seconds ==========================
(venv) obijuan@JANEL:~/test/ledon$ 
```

Se sintetiza el diseño y se carga en la Basys3. El **LED 15** se encenderá 😃

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/images/Basys3-ledon-2.png)  

Ahora el siguiente paso es ir a por **Icestudio**!!!

## Fase 0.6: Testing on different linux systems
- [x] Hacer blinky, para probar el reloj
- [x] Añadir blinky a apio-examples
- [x] Probar pre-release apio-examples
- [x] Release de apio-examples

##  Fase 0.7: Initial release (only for linux, only the basys3 board)
- [x] Release de apio 1.5.0!
- [x] Instalar apio desde 0 para probar
- [x] Crear instrucciones para que la gente lo pueda probar
- [x] Poner issue 1.5.0: Mensajes en plataformas no soportadas: mac/windows
- [x] Poner issue 1.5.0: Añadir documentacion
- [x] Anunciar en issues apio
- [x] Publicar en FPGAwars
- [x] Publicar en Mastodon
- [x] Publicar en twitter
- [x] Publicar en Linkedin

# Lunes, 29-Junio-2026

Ya tengo una primera versión de Icetudio funcionando con la Basys!!! Ahora es el momento de hacer pruebas. Voy a ir poco a poco migrando todos los ejemplos que tengo en verilog a Icestudio. Pero lo voy a hacer de dos maneras: Añadiendo el código verilog en Icestudio por un lado, y haciendo la versión de bloques por otro

# ICESTUDIO

## 01-Ledon

Esta es la versión usando un bloque de código. Lo interesante es que se ha importado directamente desde el fichero verilog

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Icestudio-ledon-verilog.png)  

Esta es la misma versión pero utilizando bloques de Icestudio:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Icestudio-ledon.png)  

Y esta es la versión simplificada, donde sólo se usa 1 bit

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img03-Icestudio-ledon-basic.png)  

## 02-Ledon2

Encendido de 2 LEDs. Utilizando verilog:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img04-Icestudio-ledon2.png)

Usando bloques constantes:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img05-Icestudio-ledon2.png)  

Usando pines separados:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img06-Icestudio-ledon2.png)  

## 03-Led8

Mostrar un número binario de 8 bits en los LEDs. Versión en verilog:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img07-Icestudio-ledon8.png)  

Versión con bloques:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img08-Icestudio-ledon8.png)  

## 04-Led16

Mostrar un número binario de 16-bits en los LEDs. Versión en Verilog:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img09-Icestudio-ledon16.png)  

Versión bloques:

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img10-Icestudio-ledon16.png)  

## 05-Blinky

Versión Verilog. Se usa un contador de 25 bits. El bit de mayor peso (24) se usa para mostrar el estado en el LED. El resto de leds se dejan a 0

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img11-Icestudio-blinky.png)

Esta es la versión bloques Icestudio. El corazón es un prescaler de 25 bits. La salida es el bit de mayor peso (que tiene un ciclo de trabajo del 50%, es decir, que NO es un tic)

![](https://github.com/Obijuan/Learn-Basys-3-board-OpenFPGA/blob/main/wiki/log/images/2026-06-29-Img12-Icestudio-blinky.png)  


# TODO
* Adaptar los ejemplos de verilog a sistema de directorios de apio, para poder tener las funciones comunes en directorios separados
* Migrar los ejemplos de system verilog (del 50 en adelante) a apio
* VGA!!

Otros:
* Tiny asm/disasm: https://ret.futo.org/riscv/
* https://github.com/BrunoLevy/TinyPrograms/blob/main/hello_graphics.c


