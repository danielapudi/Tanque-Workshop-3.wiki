# Montaje OPENPLC
### Definir variables
Para implementar físicamente el sistema, se utiliza la plataforma OPENPLC. Inicialmente, se definen las variables necesarias: tres entradas digitales para representar los sensores y cinco salidas digitales para las alarmas. Cada variable se caracteriza por su nombre, tipo (booleano) y ubicación la cual hace referencia a la asignación al pin correspondiente del Arduino. Además, se documenta la función de la variable para facilitar la comprensión de esta.
![image](https://github.com/user-attachments/assets/675b2fee-f310-4578-8e09-a13032835f39)

### Montaje 
Tras la simulación en CODESYS, se replica el circuito en OPENPLC utilizando los mismos elementos lógicos: contactos y bobinas. Este programa se transfiere al PLC físico para realizar pruebas en tiempo real y verificar que el comportamiento del sistema sea el esperado.
![image](https://github.com/user-attachments/assets/fa0d4020-ca20-47b9-a930-328b84f84694)

# Montaje en físico