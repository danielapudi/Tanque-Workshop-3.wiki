# PLC Program
Teniendo en cuenta el diseño lógico del sistema esta configuración se representa en CODESYS haciendo uso de contactos y bobinas.
En primer lugar se definen las variables globales B1, B2, B3, H1, H2, H3, H4 y H5. Obteniendo así el siguiente esquema.
![image](https://github.com/user-attachments/assets/4778d5c1-5cac-4949-ba30-3aa0f6fcd2fe)

# Visualización
Se diseñó una interfaz gráfica en CODESYS para simular el funcionamiento del sistema de control del tanque. Se emplearon tres interruptores para representar los sensores de nivel de agua: alto, medio y bajo. A su vez, se utilizaron cinco lámparas para indicar las siguientes alarmas. Cada interruptor y lámpara fue vinculado a una variable booleana del programa, permitiendo observar el estado de cada componente y la activación de las alarmas. La figura adjunta muestra la interfaz gráfica final.
![image](https://github.com/user-attachments/assets/8ae47bc7-4481-4ed3-8e41-bd8bdb48b58f)
