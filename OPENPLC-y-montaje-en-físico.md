# Montaje OPENPLC
### Definir variables
Para implementar físicamente el sistema, se utiliza la plataforma OPENPLC. Inicialmente, se definen las variables necesarias: tres entradas digitales para representar los sensores y cinco salidas digitales para las alarmas. Cada variable se caracteriza por su nombre, tipo (booleano) y ubicación la cual hace referencia a la asignación al pin correspondiente del Arduino. Además, se documenta la función de la variable para facilitar la comprensión de esta.
![image](https://github.com/user-attachments/assets/675b2fee-f310-4578-8e09-a13032835f39)
> _Definición de variables OPENPLC_

### Montaje 
Tras la simulación en CODESYS, se replica el circuito en OPENPLC utilizando los mismos elementos lógicos: contactos y bobinas. Este programa se transfiere al PLC físico para realizar pruebas en tiempo real y verificar que el comportamiento del sistema sea el esperado.
![image](https://github.com/user-attachments/assets/fa0d4020-ca20-47b9-a930-328b84f84694)
> _Montaje OPENPLC_

# Montaje en físico
Para validar la programación realizada en OPENPLC, se llevó a cabo un montaje físico utilizando pulsadores como simuladores de los sensores del tanque y LEDs como indicadores de las alarmas. Cada pulsador y LED fue conectado a los pines del Arduino según la configuración establecida en OPENPLC. Al ejecutar el programa en el Arduino, se comprobó el funcionamiento del sistema, verificando que las alarmas se activaban correctamente según las condiciones simuladas por los pulsadores. Como se observa en la imagen, los pulsadores rojo (B1), azul (B2) y negro (B3) corresponden a los sensores, mientras que los LEDs verde (H1), amarillo (H2), azul (H3), amarillo (H4) y rojo (H5) representan las diferentes alarmas.  
![image](https://github.com/user-attachments/assets/ddc69e16-e5f1-437e-99b5-50a33631d2ac)
> _Montaje en físico_

### H1: Nivel correcto 
![image](https://github.com/user-attachments/assets/f1d30b8f-995c-4d45-a7aa-0723be38b621)
> _H1 Nivel correcto_

### H2: Nivel bajo 
![image](https://github.com/user-attachments/assets/4d0dcc11-b3db-4fae-8ab5-7dd2cc7b45db)
> _H2 Nivel bajo_

### H3: Nivel alto
![image](https://github.com/user-attachments/assets/4d32ed79-7d05-421f-a3b0-3f67cc28d5f3)
> _H3 Nivel alto_

### H4: Tanque vacío
![image](https://github.com/user-attachments/assets/c7ae9ee9-ddb6-41c3-8ebe-612eeacf0cab)
> _H4 Tanque vacío_

### H5: Error
![image](https://github.com/user-attachments/assets/626670bb-1d42-459f-bef7-409f42d24277)
> _H5 Error 1_
![image](https://github.com/user-attachments/assets/c25b70fa-a8b4-4f29-9b7b-8def6e921f72)
> _H5 Error 2_
![image](https://github.com/user-attachments/assets/5b2fd219-23df-419f-bc73-e885e464e12a)
> _H5 Error 3_
![image](https://github.com/user-attachments/assets/6a5967c6-6d1c-4654-adf6-03c8dc4dc831)
> _H5 Error 4_
