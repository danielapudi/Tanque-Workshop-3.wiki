# PLC Program
Teniendo en cuenta el diseño lógico del sistema esta configuración se representa en CODESYS haciendo uso de contactos y bobinas.
En primer lugar se definen las variables globales B1, B2, B3, H1, H2, H3, H4 y H5. Obteniendo así el siguiente esquema.
![image](https://github.com/user-attachments/assets/4778d5c1-5cac-4949-ba30-3aa0f6fcd2fe)
> _PLC program tanque_

# Visualización
Se diseñó una interfaz gráfica en CODESYS para simular el funcionamiento del sistema de control del tanque. Se emplearon tres interruptores para representar los sensores de nivel de agua: alto, medio y bajo. A su vez, se utilizaron cinco lámparas para indicar las siguientes alarmas. Cada interruptor y lámpara fue vinculado a una variable booleana del programa, permitiendo observar el estado de cada componente y la activación de las alarmas. La figura adjunta muestra la interfaz gráfica final.
![image](https://github.com/user-attachments/assets/8ae47bc7-4481-4ed3-8e41-bd8bdb48b58f)
> _Visualización tanque_

# Resultados Simulación
De esta forma se obtuvo la simulación donde se observan las alertas descritas en la problemática.

## H1: Nivel correcto
![image](https://github.com/user-attachments/assets/5c18ded6-068e-4f20-addc-95199a1fafe2)
> _H1 Nivel correcto_

## H2: Nivel bajo
![image](https://github.com/user-attachments/assets/85775f2e-130f-47f2-8a89-8056b81151c6)
> _H2 Nivel bajo_

## H3: Nivel alto
![image](https://github.com/user-attachments/assets/54cdc587-6275-4c47-ae87-c52890cfb892)
> _H3 Nivel alto_

## H4: Tanque vacío
![image](https://github.com/user-attachments/assets/eac0a651-5c97-4770-a08b-3b9549ff3b14)
> _H4 Tanque vacío_

## H5: Error

###Error 1
![image](https://github.com/user-attachments/assets/0ff4ecd2-7154-4eef-abd2-b8717e761c06)
> _H5 Error 1_

### Error 2
![image](https://github.com/user-attachments/assets/8cfcde17-9e88-4250-bc40-32475ae8412c)
> _H5 Error 2_

### Error 3
![image](https://github.com/user-attachments/assets/0cf29088-11e7-4d67-84ee-e240dc39f785)
> _H5 Error 3_

### Error 4
![image](https://github.com/user-attachments/assets/c7db634e-e16b-4bea-81e3-95f53aaffe51)
> _H5 Error 4_





