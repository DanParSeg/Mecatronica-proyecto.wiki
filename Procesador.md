## ALU
Lee los registros, la instruccion y la memoria de datos    
<img src="https://github.com/DanParSeg/Mecatronica-proyecto/blob/main/wiki/alu_inputs.png" width="600">  

Devuelve 3 bytes de resultado. 
* out es el resultado de cada operación, por ejemplo, en una resta devuelve la resta.
* control 
<img src="https://github.com/DanParSeg/Mecatronica-proyecto/blob/main/wiki/alu_out.png" width="600">  
<img src="https://github.com/DanParSeg/Mecatronica-proyecto/blob/main/wiki/alu_control.png" width="600">  
<img src="https://github.com/DanParSeg/Mecatronica-proyecto/blob/main/wiki/alu_addr.png" width="600">  

operadores:  
<img src="https://github.com/DanParSeg/Mecatronica-proyecto/blob/main/wiki/alu_suma_resta.png" width="600">  
<img src="https://github.com/DanParSeg/Mecatronica-proyecto/blob/main/wiki/alu_copy_zero.png" width="600">  
<img src="https://github.com/DanParSeg/Mecatronica-proyecto/blob/main/wiki/alu_cmp.png" width="600">  

Programas de ejemplo:
-suma de 2 numeros
```
#cargo el valor 00101111 en r2
zero r0
addi 0010
left
left
left
left
addi 1111
copy r0r2

#cargo el valor 00000001 en r1
zero r0
addi 1
copy r0r1
#sumo los 2 valores
add

#termino con un bucle infinito
:finish
zero r0
addi :finish
copy r0r1
jump 8
```

### reg
### alu