Existem três métodos de estabelecer comunicação com a ESP32 conectada ao hoverboard:
- UART, através de um cabo USB conectado a ESP32 e no computador
- Bluetooth, através de qualquer aplicativo, em especial o [Serial Bluetooth Terminal](https://play.google.com/store/apps/details?id=de.kai_morich.serial_bluetooth_terminal)
- ESP-NOW, que é o controle remoto.

# UART

Para este caso, basta conectar um cabo USB na ESP32 e no computador, com isso, é possível enviar comando através do Monitor Serial, além de receber feedback da tensão da bateria, corrente no motor, velocidade de setpoint e real:
<img width="1919" height="69" alt="image" src="https://github.com/user-attachments/assets/5653de25-8e72-46ef-a655-95dfa77b34e9" />

No terminal serial, os comandos devem  
- S<numero> -> Define a velocidade (ex: S300) 
- P<numero> -> Define o ganho Kp (ex: P25.5)
- I<numero> -> Define o ganho Ki (ex: I12.0)
- D<numero> -> Define o ganho Kd (ex: D0.8)

Podem ser enviados múltiplos comandos separados por ';'. Exemplo: S400;P22.0;I11.5; 

Além disso, o Monitor Serial deve ser configurado dessa forma (baudrate de 115200 e em New Line):

<img width="1875" height="203" alt="image" src="https://github.com/user-attachments/assets/9c2a9e96-b9ba-4aee-81b6-128aa10c03de" />

# Bluetooth
 
Neste caso, pode ser utilizado um celular. Primeiro, pareamos a ESP32 com o dispositivo, ligando o bluetooth e encontrado a ESP32. Depois disso, basta abrir o aplicativo Serial Bluetooth Terminal, apertar no botão do canto superior esquerdo, com 3 linhas horizontais.

Depois, encontrar a ESP32 e clicar nela.

No nova tela que se abre, é possível enviar os mesmos comandos mostrados anteriormente e receber feedback.

# ESP-NOW