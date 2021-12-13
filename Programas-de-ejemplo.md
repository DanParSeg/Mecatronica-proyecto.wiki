## Suma de 2 numeros

```
define :loop_addr 0
data :loop

zero r0
addi 0010
left
left
left
left
addi 1011
copy r0r1

#00101011 en r1

zero r0
addi 0001
left
left
left
left
addi 0111
copy r0r2

#00010111 en r2

add
:loop
    left
    right
    left
    right
    left
    right
    left
    right
    left
    right
    left
    right
    copy r0r3

    zero r0
    addi :loop_addr
    copy r0r1
    ld
    copy r0r1
    copy r3r0
    jump 8
```

el ensamblador nos devuelve:

```
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40 41 42 43 44 45 46 47 48 
30 22 60 60 60 60 2b 81 30 21 60 60 60 60 27 82 00 60 70 60 70 60 70 60 70 60 70 60 70 83 30 2:loop_addr 81 c0 81 8c b8 

sustituyendo constantes...
{':loop_addr': '0', ':loop': '11'}

text:
30 22 60 60 60 60 2b 81 30 21 60 60 60 60 27 82 00 60 70 60 70 60 70 60 70 60 70 60 70 83 30 20 81 c0 81 8c b8 
data:
11
```

TODO: video

## Fibonacci:
```
#valor 1 en r3

zero R0
addi 1
copy R0R3

#valor 1 en R2
copy r0r2

#r3 es el valor grande, lo paso temporalmente a r1 para sumar
#r2 es el valor pequeño
:loop
    #sumo grande + pequeño
    copy R3R1
    add
    #sobreescribo el pequeño con el grande anterior
    copy R1R2
    #sobreescribo el grande anterior con el resultado
    copy R0R3

    #ahora tengo libres r0 y r1 puedo hacer jump
    #direccion de memoria en r1
    zero R0
    addi :loop
    copy R0R1
    #salto incondicional
    jump 8
```

el ensamblador nos devuelve:

```
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 
30 21 83 82 8d 00 86 83 30 2:loop 81 b8 

sustituyendo constantes...
{':loop': '4'}

text:
30 21 83 82 8d 00 86 83 30 24 81 b8
data:
```

TODO: video