# Como compilar

1. Baixar a pasta do [firmware, encontrado no Git.](https://github.com/YujiKF/FirmwareHoverCR/tree/main/HoverBoardGigaDevice) 

2. Abrir o software Keil uVision, que pode ser encontrado [aqui.](https://www.keil.com/demo/eval/arm.htm)

<img width="333" height="55" alt="image" src="https://github.com/user-attachments/assets/bf1542e8-a0b7-4db9-9fbf-38ba69a07d9a" />

3. Abrir o arquivo “Hoverboard.uvprojx” que é encontrado na pasta “HoverBoardGigaDevice” deste repositório Git.

<img width="532" height="30" alt="image" src="https://github.com/user-attachments/assets/361da282-dda9-4557-82e2-53605742ae67" />

4. Acessar o Menu > Project > Rebuild all target files

<img width="1309" height="579" alt="image" src="https://github.com/user-attachments/assets/790c88c4-c0e5-4ca2-bb2e-916be460c27c" />

***

# Como gravar

1. Após o arquivo estar compilado, abrir o ST-Link Utility que pode ser encontrado [aqui.](https://www.st.com/en/development-tools/stsw-link004.html#get-software)

<img width="284" height="58" alt="image" src="https://github.com/user-attachments/assets/a4542877-c4ad-43d6-b2c0-107eac3238a9" />

2. Abrir o arquivo hoverboard.bin gerado na pasta “HoverBoardGigaDevice/BinariesToFlash"

<img width="270" height="187" alt="image" src="https://github.com/user-attachments/assets/414dc9c1-6aa0-41ab-bf74-b484868a9e4a" />

3. Clicar em OK na nova janela aberta para gravar o código, e para isso é necessário que a placa esteja sendo alimentada com pelo menos 38V e o botão de ligar esteja pressionado até o fim da gravação e verificação.

<img width="304" height="136" alt="image" src="https://github.com/user-attachments/assets/bf9a8882-9afc-48a1-9935-aedf79b260f0" />

