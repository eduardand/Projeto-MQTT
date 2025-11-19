# Controle de LED via MQTT com ESP32

Este projeto demonstra a comunicação bidirecional essencial em IoT (Internet das Coisas), utilizando o módulo **ESP32 WROOM-32** para controlar um LED remotamente via protocolo **MQTT (Message Queuing Telemetry Transport)**.

O ESP32 escuta comandos de um painel web e publica mensagens de status em um broker MQTT público.

---

## Demonstração em Vídeo  
 *Assista ao funcionamento do projeto:* **[[link do vídeo aqui](https://drive.google.com/file/d/1s8wPZ4fMclRtynEbOhNLOOg9YSKKdOj_/view?usp=sharing)]**

---

## ⚙️ Funcionalidades

| Funcionalidade            | Tópico Envolvido                | Descrição                                                                 |
|---------------------------|----------------------------------|---------------------------------------------------------------------------|
| Controle Remoto de LED    | `Eduarda_ESP32_recebe_comando`   | O ESP32 escuta neste tópico. Enviar **LIGA** ou **DESLIGA** aciona o LED. |
| Publicação de Status      | `Eduarda_ESP32_envia_informacao` | Publicação a cada 1s de mensagem de keep-alive.                           |
| Confirmação de Comando    | `Eduarda_ESP32_envia_informacao` | Publica mensagem de confirmação após comando válido.                      |

---

##  Requisitos de Software

- **Arduino IDE**: Ambiente de desenvolvimento.  
- **Placa ESP32**: Certifique-se de instalar o *Board Support Package* do ESP32 no Arduino IDE.  
- **Biblioteca PubSubClient**: Necessária para comunicação MQTT (instalar via Gerenciador de Bibliotecas).  
- **Cliente MQTT**: Para enviar e receber mensagens (ex: *HiveMQ Public MQTT Client*).  

---

## 🔌 Montagem do Hardware (LED)

Este circuito requer apenas um LED e um resistor.

| Componente | Conexão | Módulo |
|-----------|---------|---------|
| LED (Anodo – perna longa) | GPIO 27 (`LED_PIN`) | ESP32 WROOM-32 |
| LED (Cátodo – perna curta) | Resistor (220Ω ou 330Ω) | — |
| Resistor | Pino **GND** (terra) do ESP32 | — |

---

##  Configuração e Uso

### 1. Ajuste do Código

Antes de fazer o upload, altere as credenciais de rede no início do código:

```c++
/* SSID / nome da rede WI-FI que deseja se conectar */
const char* SSID = "SUA_REDE_WIFI"; // <-- Trocar
/* Senha da rede WI-FI que deseja se conectar */
const char* PASSWORD = "SUA_SENHA_WIFI"; // <-- Trocar
```

## 2. Configuração do Broker

O projeto utiliza o broker público do **HiveMQ**.

- **Host:** `broker.hivemq.com`  
- **Porta (ESP32):** `1883`

---

## 3. Teste e Controle Remoto

Use o cliente web do HiveMQ (ou qualquer outro cliente MQTT).

###  Conexão do Cliente Web

Conecte utilizando:

- **Host:** `broker.hivemq.com`  
- **Porta:** `8883` (WebSocket seguro para navegadores)

---

### Monitorar Status (Subscrição)

Inscreva-se no tópico:
```
Eduarda_ESP32_envia_informacao
```

Você deverá visualizar a mensagem: “ESP32 se comunicando com MQTT” chegando a cada segundo.
---

###  Enviar Comando (Publicação)

- **Topic:** `Eduarda_ESP32_recebe_comando`

Comandos disponíveis:

- **Message:** `LIGA` → LED acende  
- **Message:** `DESLIGA` → LED apaga  
