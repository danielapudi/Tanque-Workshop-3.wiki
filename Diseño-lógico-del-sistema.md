### Entradas y Salidas
Para abordar el problema planteado, se propone un sistema de control con tres puntos de entrada, cada uno asociado a un sensor que medirá el nivel de líquido en el tanque. Por otro lado, se han configurado cinco salidas que activarán las siguientes alarmas en el nivel de líquido del tanque: nivel bajo, nivel correcto, nivel alto, tanque vacío y error.

### Tablas de verdad
A partir de las tres variables de entrada, se construye una tabla de verdad que representa las posibles combinaciones de valores. Para cada una de estas combinaciones, se determinan los estados correspondientes de las cinco salidas de alerta. El resultado visual de este análisis se presenta en un diagrama de la tabla de verdad.
![image](https://github.com/user-attachments/assets/b3430f86-feeb-4a31-ac94-5db8c119052a)
> _Tabla de verdad_

A partir de la tabla de verdad se obtienen las funciones lógicas del sistema.

## H1: Nivel correcto del tanque
Teniendo en cuenta que el nivel correcto del tanque corresponde a cuando los sensores B1 y B2 están activos. Se obtiene esta configuración teniendo en cuenta la tabla de verdad ya que, esta alerta se activa solamente cuando existe el estado A = 1, B = 1 y C = 0. De modo que, utilizamos una compuerta AND de tres entradas para asegurar que las tres condiciones se cumplan simultáneamente.

![image](https://github.com/user-attachments/assets/b42b4d4e-a0ed-4257-bb7a-5137ddcca1a7)
> _Lógica estado H1_

## H2: Nivel demasiado bajo en el tanque
El estado H2 dentro del tanque se cumple solamente cuando el sensor B1 está activo, es decir, cuando A = 1, B = 0 y C = 0. De esta forma se obtiene la siguiente configuración con una compuerta AND de tres entradas.

![image](https://github.com/user-attachments/assets/808fbed4-9118-4627-abe4-e2178cc0d938)
> _Lógica estado H2_

## H3: Nivel demasiado alto en el tanque
El estado H3 dentro del tanque se cumple cuando los sensores B1, B2 y B3 están activos, es decir, cuando A = 1, B = 0 y C = 0. De esta forma se obtiene la siguiente configuración.

![image](https://github.com/user-attachments/assets/aa1f0e19-5cdd-4466-bbd6-7e1af5f82215)
> _Lógica estado H3_

## H4: Tanque vacío
El estado H3 dentro del tanque se cumple cuando los sensores B1, B2 y B3 están inactivos, es decir, cuando A = 0, B = 0 y C = 0. De esta forma se obtiene la siguiente configuración.

![image](https://github.com/user-attachments/assets/ca160269-7fa4-465c-b751-cd74563032a1)
> _Lógica estado H4_

## H5: Error
El estado H5 dentro del tanque se cumple cuando los sensores están activos de una forma que no tiene sentido, como por ejemplo, si ocurre A = 0, B = 1, C = 1, esto no tiene sentido ya que, los sensores deben empezar a encenderse desde A = 1, de esta forma se obtiene la tabla de verdad con los posibles errores.

![image](https://github.com/user-attachments/assets/ba14110e-247a-4c26-8585-74004c0fbad6)
> _Tabla de verdad estados de error H5_

De esta forma se obtiene la configuración.

![image](https://github.com/user-attachments/assets/946df33a-993a-4c44-8347-27c8e32dc9c9)
> _Lógica estado H5_

Teniendo en cuenta esta lógica se continuó al montaje en CODESYS.   

   
