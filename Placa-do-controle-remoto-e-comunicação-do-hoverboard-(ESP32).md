# Como compilar e gravar

No caso da ESP32, não é necessário compilar e gravar de forma separada, pois o Arduino IDE se encarrega de compilar e gravar logo em seguida. Além disso, vale lembrar que são utilizadas duas ESP32, uma para comunicação do hoverboard e outra como controle remoto do usuário.

1. Para isso, é necessário ter o Arduino IDE, que é encontrado [aqui.](https://www.arduino.cc/en/software/)

2. Também é necessário ter a ESP32 disponível como placa no Arduino IDE, para isso, é necessário seguir os seguintes passos:

<img width="368" height="642" alt="image" src="https://github.com/user-attachments/assets/ae9ae4c8-a9eb-452c-823a-b76546e14ece" />

3. Em 1, é aberto o gerenciador de placas, dentro dele basta pesquisar 'esp32' e instalar o esp32 by Espressif Systems, indicado em 2.

4. Após isso, conecta-se a ESP32 ao computador, geralmente um cabo micro USB, depois, abrir o menu de seleção de placa e porta:
<img width="371" height="349" alt="image" src="https://github.com/user-attachments/assets/530643fa-8db8-483b-b7f9-e7e28850becc" />

5. Dentro desse menu, selecionamos "ESP32 Dev Module" como placa e a porta deve ser a que tem "(USB)" no final, como destacado na imagem:
<img width="688" height="482" alt="image" src="https://github.com/user-attachments/assets/ee393e87-608e-4999-97db-69b803072378" />

6. Por último, existem três opções:

   * ESP32 para o Hoverboard [versão para Controle Remoto](https://github.com/YujiKF/FirmwareHoverCR/tree/main/ESP32_HoverCR/HoverboardESP32) e [versão de DEBUG](https://github.com/YujiKF/FirmwareHoverCR/tree/main/ESP32_HoverCR/BluetoothHoverCR), que recebe e envia telemetria por Bluetooth, assim como pelo Monitor Serial do Arduino IDE)
   * ESP32 para o [Controle Remoto](https://github.com/YujiKF/FirmwareHoverCR/tree/main/ControleRemoto)

7. Basta abrir o arquivo a ser utilizado:

<img width="238" height="340" alt="image" src="https://github.com/user-attachments/assets/2d932900-6e9a-4753-ad2e-dd871924fe14" />

8. Com isso, vamos gravar na placa clicando no botão da seta que aponta apara direita:

<img width="551" height="101" alt="image" src="https://github.com/user-attachments/assets/0b37d2d2-dd76-4dcd-8d84-68f6d381fe8f" />

Vale observar que as duas ESP32 devem ser carregadas com o código correto.
