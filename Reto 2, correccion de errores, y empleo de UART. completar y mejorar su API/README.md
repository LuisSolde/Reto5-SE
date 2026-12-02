Reto 2: Corrección de errores y empleo de UART, completar y mejorar su API
===

# Objetivo del reto

+ (Partiendo de lo hecho en la práctica 4)
+ Entráis en la empresa SPGroup, y como primer encargo tenéis el arreglar y mejorar el código que se había empleado anteriormente en un montaje, ya que a anterior persona al cargo se fue a la NASA a trabajar y lo dejó todo a medias.
+ Os dicen que el objetivo es arreglar todo el tema de la UART y la comunicación serie mediante RS232
OS CUENTAN
+ que el sistema ha dejado de comunicar y no saben porqué
+ que la UART a veces saca carácteres extraños, si lo podríais solucionar
+ que falta por implementar las otras UART, sólo está la UART 1, y quieren las 4, 0,1,2 y 3 implementadas. (aunque sólo probéis las dos conectadas al puerto serie: 0 y 1)
+ quieren más velocidades de transmisión, al menos: 4800, 9600, 19200, 38400, 57600, 115200. (y que las probéis!)
+ Por último, SP Group quiere que se lo expliquéis al cliente, Joaquín Cuéllar de la UCO, que no tiene ni idea de sistemas empotrados: como habéis realizado todo el proceso, entorno de trabajo, búsqueda de información, pruebas, tropiezos, y resultado.

# Recordad

## Makefile

Editad el Makefile si añadís más ficheros de código de fuente o los renombrais.

### Para flashear mediante el Makefile:
```
make flash
```

Algunas veces la placa falla en programarse, resetearse, etc. Leed el mensaje de vuelta bien y repetid el comando que haya fallado si es necesario.

y recordad el tipo de programador que tenéis, cambiad los comandos según sea el ulink2 o el jlink, en el Makefile:

(si tenéis el programador Keil ulink 2)
```
$ openocd -f interface/cmsis-dap.cfg -f mcb2300.cfg [...]
```

(si tenéis el programador jlink, el de color negro)
```
$ openocd -f interface/jlink.cfg -f mcb2300.cfg [...]
```

### Para borrar todos los binarios y código objeto:
```
make clean
```

## Dependencias nuevas para esta práctica

Necesitaréis instalar un terminal serie, uno clásico que funciona muy bien es minicom:
```
# emerge --ask minicom
```
```
$ sudo apt install minicom
```

Para conectarnos con minicom, habrá que detectar el puerto usb empleado por el conversor, estar en el grupo dialout de usuarios, y el comando será:
```
minicom -D /dev/ttyUSB0 -b 9600
```
\* /dev/ttyUSB= cambiará según como se mapeé el dispositivo

# Licencia

Copyright 2026 Joaquín Cuéllar <p22cupaj@uco.es>

Este código está licenciado bajo Apache2, podéis hacer lo que queráis con él, es vuestro.