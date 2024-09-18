

---

## 1.1 | Escolher a placa ESP32 com suporte a NFC

Para este projeto, escolhi a placa **ESP32** fabricada pela **Silicon Labs**. Além disso, utilizei o módulo **PN532** como leitor de NFC, que possui excelente suporte e integrações com microcontroladores como o ESP32. O **PN532** é um dos módulos mais populares para a leitura e escrita de tags NFC, oferecendo boa documentação e bi
![DALL·E 2024-09-18 16 48 26 - A simple electrical wiring diagram showing the ESP32 connected to a PN532 NFC module  The connections should include_ ESP32 pin 21 to the SDA pin of t](https://github.com/user-attachments/assets/09e50519-966e-465a-901a-1c415ffa8cf7)
bliotecas.

### Referências:
- [ESP32 com PN532 no Arduino IDE](https://www.electronicwings.com/nodemcu/esp32-with-nfc-pn532)

---

## 1.2 | Configurar o ambiente de desenvolvimento para ESP32

Antes de iniciar o desenvolvimento, foi necessário configurar o ambiente de desenvolvimento. Para isso, utilizei o **Arduino IDE**. Aqui estão os passos que segui para configurar corretamente a IDE para trabalhar com o ESP32:

1. Instalar o **Arduino IDE**.
2. Abrir o Arduino IDE e ir até **Arquivo > Preferências**.
3. No campo "URLs adicionais para Gerenciadores de Placas", inserir o seguinte link: 
   ```
   https://dl.espressif.com/dl/package_esp32_index.json
   ```
4. Ir em **Ferramentas > Placas > Gerenciador de Placas**, procurar por **ESP32** e instalar o pacote oficial da Espressif.
5. Selecionar a placa **ESP32** em **Ferramentas > Placas**.
6. Certificar-se de que as configurações de porta e velocidade de upload estão corretas (normalmente 115200 baud).
7. Garantir a instalação das bibliotecas encontradas na pasta libraries deste repositório.

### Referências:
- [Guia de instalação ESP32 no Arduino IDE](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/)

---

## 1.3 | Desenvolver e testar o firmware básico para comunicação com o leitor NFC

Para garantir a comunicação entre o **ESP32** e o leitor **PN532**, utilizei a biblioteca oficial para **PN532** disponível no GitHub. Abaixo estão os passos que segui para desenvolver e testar o firmware básico:

1. Instalar a biblioteca **PN532** através do **Gerenciador de Bibliotecas** do Arduino IDE.
2. Conectar o **PN532** ao ESP32 utilizando a comunicação I2C:
   - **VCC** do PN532 para **3.3V** no ESP32.
   - **GND** do PN532 para **GND** no ESP32.
   - **SDA** do PN532 para **GPIO 21** (ou o pino I2C configurado no ESP32).
   - **SCL** do PN532 para **GPIO 22** (ou o pino I2C configurado no ESP32).
3. Subir o código de exemplo da biblioteca PN532 (disponível em **Arquivo > Exemplos > PN532 > readMifare**).

Após o upload, abri o monitor serial para verificar a saída do leitor NFC. O firmware foi testado com sucesso, e o **ESP32** conseguiu detectar e ler tags NFC.

### Referências:
- [Código exemplo ESP32 e PN532](https://github.com/elechouse/PN532/tree/master/PN532/examples/esp32)

---

## 1.4 | Realizar testes de leitura/escrita de tags NFC com o ESP32

Após a comunicação básica estar funcional, realizei os testes de leitura e escrita de tags NFC. Utilizei o mesmo exemplo da biblioteca **PN532** para realizar a leitura das tags NFC do tipo **Mifare Classic**. Aqui estão os passos do teste:

1. Executei o código de leitura no ESP32.
2. Aproximei uma tag NFC do módulo **PN532**.
3. O monitor serial do Arduino IDE mostrou as informações lidas da tag (UID da tag e informações básicas).

Para a escrita em uma tag NFC, utilizei um exemplo de escrita disponível na mesma biblioteca.

### Referências:
- [Teste de leitura/escrita com PN532 e ESP32](https://www.electronicwings.com/nodemcu/esp32-with-nfc-pn532)

---

## 1.5 | Integrar a comunicação NFC com outras funcionalidades do ESP32

Com a leitura e escrita de tags NFC funcionando corretamente, o próximo passo foi integrar essa funcionalidade com outras capacidades do **ESP32**, como a conexão Wi-Fi e o controle de GPIOs. Alguns exemplos de integração que podem ser realizados incluem:

1. Uso de NFC para autenticação: o ESP32 pode ler uma tag NFC e acionar um relé ou enviar dados via Wi-Fi, dependendo do UID da tag.
2. Conexão com servidor: após ler uma tag NFC, o ESP32 pode enviar os dados para um servidor web para processamento ou armazenamento.
3. Controle de dispositivos: a leitura de uma tag NFC pode ser usada para acionar dispositivos conectados ao ESP32.
4. Envio de comandos ao serial : O leitor com o codigo irá enviar sempre ao serial uma linha contendo "RES GET_NFC" e o seu código hexadecimal com o conteúdo contido no bloco 4 de bytes, exemplo se estiver escrito "1234" teremos o seguinte resultado  RES_GET_NFC 31323334000000000000000000000000

### Referências:
- [Integração NFC com ESP32](https://randomnerdtutorials.com/esp32-nfc-pn532-arduino/)

---
