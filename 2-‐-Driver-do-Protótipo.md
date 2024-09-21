O driver deve se comunicar com o ESP32 via uma interface serial.
Quando requisitado pela camada de biblioteca, o driver envia o comando "GET_PASS" ao ESP32 para solicitar a chave NFC que foi lida.

A resposta do firmware será tratada pelo driver e armazenada em um arquivo no sistema (sysfile) chamado ```pass``` para ser acessada pela biblioteca.