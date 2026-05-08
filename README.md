# TCM — Transmission Control Module

> Projeto de Extensão — FATEC 2026
> Desenvolvido por **André Fonseca Fontes**, **Gabriel** e **Vagner**

---

## Sobre o Projeto

O TCM (Transmission Control Module) é um módulo eletrônico embarcado desenvolvido para controlar e simular o funcionamento de uma transmissão automática veicular. O sistema é capaz de receber dados do veículo via rede CAN, controlar solenoides de câmbio, acionar uma bomba d'água hidráulica, exibir informações em um display OLED e registrar códigos de falha — tudo em tempo real.

O projeto foi desenvolvido como trabalho de conclusão de curso na FATEC, utilizando o microcontrolador RP2040 (Raspberry Pi Pico) como plataforma principal.

---

## Funcionalidades Principais

### 🚗 Controle de Transmissão
- Detecção da posição do câmbio: **Park (P)**, **Reverse (R)**, **Neutral (N)** e **Drive (D)**
- Acionamento de solenoides (A e B) de acordo com a marcha selecionada
- Indicação visual por LEDs via expansor de I/O

### 📡 Comunicação CAN Bus
- Recepção de dados do veículo: velocidade, rotação e estado da ignição
- Transmissão da posição do câmbio para a rede
- Suporte a **modo de diagnóstico OBD** com protocolo ISO-TP

### 🔧 Diagnóstico (DTCs)
- Monitoramento e registro de 5 Diagnostic Trouble Codes:
  - `P0562` — Subtensão da bateria
  - `P0563` — Sobretensão da bateria
  - `P0730` — Razão de marcha incorreta (chave seletora)
  - `P0750` — Falha no solenoide A
  - `P0760` — Falha no solenoide B
- Armazenamento de DTCs e DIDs em memória flash não volátil
- Leitura, escrita e apagamento de DTCs via ferramenta de diagnóstico (tester CAN)

### 📊 Display OLED
- Exibição da marcha atual, RPM e velocidade
- Telas dedicadas para cada estado da ignição (desligada, Line 15, ligada)
- Telas de erro para falhas de comunicação CAN e de câmbio

### 🌊 Controle de Bomba Hidráulica
- Acionamento da bomba d'água com PWM variável
- Pressão ajustada conforme a marcha engajada

### ⚙️ Simulação de Motor
- Leitura de potenciômetro para simular aceleração e rotação
- Transição suave de RPM em aceleração brusca e desaceleração
- Saída PWM para motor DC representando a rotação do motor

---

## Hardware Utilizado

| Componente | Função |
|---|---|
| Raspberry Pi Pico (RP2040) | Microcontrolador principal |
| MCP2515 | Controlador CAN Bus (500 kbps) |
| SSD1306 | Display OLED 128x64 |
| PCF8574 | Expansor de I/O I2C para LEDs |
| INA219 (x2) | Sensor de corrente/tensão (solenoides A e B) |
| Servo PWM (x2) | Atuadores dos solenoides A e B |
| Motor DC | Simulação da rotação do motor |
| Bomba d'água | Controle hidráulico da transmissão |
| Potenciômetro | Simulação do acelerador |
| Chave seletora (P/R/N/D) | Entrada de posição do câmbio |

---

## Arquitetura do Software

O firmware é construído sobre o **FreeRTOS**, com múltiplas tasks concorrentes, cada uma responsável por uma função específica do sistema:

| Task | Responsabilidade |
|---|---|
| `task_can` | Processamento dos dados recebidos via CAN |
| `task_leituraCAN` | Gerenciamento do buffer de recepção CAN |
| `task_testerPresent` | Protocolo de diagnóstico (keep-alive, modo diagnóstico) |
| `taskCanDTCs` | Leitura, envio e apagamento de DTCs via CAN |
| `task_setaDTCs` | Monitoramento e disparo de DTCs |
| `task_escreveFlash` | Persistência de dados em memória flash |
| `task_marchas_servo` | Acionamento dos solenoides conforme marcha |
| `task_bomba_dagua` | Controle PWM da bomba hidráulica |
| `task_pwm_motor` | Saída PWM para o motor DC |
| `task_cargas` | Detecção de aceleração e desaceleração |
| `task_adc_read_kick_domw` | Leitura do ADC e simulação de kick-down |
| `task_muda_no_display` | Atualização do display OLED |
| `task_reverse` / `task_neutral` | RPM em Ré e Neutro |

O **núcleo 1 (Core 1)** do RP2040 é utilizado para transmitir continuamente a posição do câmbio na rede CAN, enquanto o núcleo principal executa o scheduler do FreeRTOS.

---

## Comunicação CAN

O sistema opera no barramento com os seguintes identificadores:

| ID | Direção | Conteúdo |
|---|---|---|
| `0x050` | Recepção | Velocidade, rotação, estado da ignição |
| `0x115` | Transmissão | Posição atual do câmbio |
| `0x7E0` | Recepção | Mensagens de diagnóstico (tester) |
| `0x7E8` | Transmissão | Respostas de diagnóstico (DTCs, DIDs) |

---

## DIDs Suportados

| DID | Identificador | Conteúdo |
|---|---|---|
| Software Version | `0xF189` | Versão do firmware |
| Hardware Version | `0xF191` | Versão do hardware |
| VIN | `0xF190` | Número de identificação do veículo |
| ECU Serial | `0xF18C` | Número de série da ECU |
| Supplier ID | `0xF18A` | Identificador do fornecedor |

---

## Como Compilar

Este projeto utiliza o **RP2040 C/C++ SDK** com **CMake**.

```bash
# Clone o repositório
git clone https://github.com/seu-usuario/tcm-project.git
cd tcm-project

# Configure o ambiente do Pico SDK
export PICO_SDK_PATH=/caminho/para/pico-sdk

# Compile
mkdir build && cd build
cmake ..
make
```

Após a compilação, grave o arquivo `.uf2` no Raspberry Pi Pico mantendo o botão BOOTSEL pressionado durante a conexão USB — ou segure o botão `B1` do circuito na inicialização para entrar automaticamente em modo bootloader.

---

## Dependências Externas

- [pico-sdk](https://github.com/raspberrypi/pico-sdk)
- [FreeRTOS-Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel)
- Biblioteca `ssd1306` (display OLED)
- Biblioteca `mcp2515` (controlador CAN)
- Biblioteca `pcf8574` (expansor I2C)
- Biblioteca `ina219` (sensor de corrente)
- Biblioteca `pico_servo` (controle de servo por PWM)

---

## Versão

**v8.1.4** — 02/05/2026

---

## Licença

Este projeto foi desenvolvido para fins acadêmicos. Consulte os autores para uso comercial ou redistribuição.
