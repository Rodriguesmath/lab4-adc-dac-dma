# Potenciômetro Digital Emulado via Acoplamento Óptico (ADC, DAC e DMA) em STM32

![Arquitetura](https://img.shields.io/badge/MCU-STM32F411%20%7C%20STM32F767%20%7C%20STM32H723-blue)
![Perifericos](https://img.shields.io/badge/ADC%20%2B%20DAC%2FPWM%20%2B%20DMA-12--bit-orange)
![Controle](https://img.shields.io/badge/Controle-Malha%20Fechada%20AGC-green)
![Padrao](https://img.shields.io/badge/Code%20Style-ASSERT%20%2F%20IFPB-informational)

**Formação em Sistemas Embarcados Virtus-CC — Curso 2: Introdução aos Microcontroladores de 32 bits (Bare-Metal)**  
**Prof. D.Sc. Rafael Bezerra Correia Lima**

> [!NOTE]
> **Padrão de Engenharia de Firmware:** A arquitetura modular em camadas, a nomenclatura tipada de identificadores (`AssertTypes.h`), o encapsulamento de estado via structs locais (`mainApp`), o isolamento via *Board Support Package* (`Bsp`) e a documentação Doxygen seguem as diretrizes do **Laboratório ASSERT (IFPB)**.

---

## Sumário

1. [Visão Geral do Projeto](#1-visão-geral-do-projeto)
2. [Branches e Suporte Multi-Placa (F411, F767, H723)](#2-branches-e-suporte-multi-placa-f411-f767-h723)
3. [Arquitetura de Software e Diagramas do Sistema](#3-arquitetura-de-software-e-diagramas-do-sistema)
4. [Fundamentação Matemática: Divisor de Tensão e RMSE](#4-fundamentação-matemática-divisor-de-tensão-e-rmse)
5. [Hardware e Pinagem de Conexão](#5-hardware-e-pinagem-de-conexão)
6. [Estrutura do Repositório](#6-estrutura-do-repositório)
7. [Como Rodar: Configuração, Compilação e Gravação](#7-como-rodar-configuração-compilação-e-gravação)
8. [Roteiro de Calibração e Validação Física](#8-roteiro-de-calibração-e-validação-física)

---

## 1. Visão Geral do Projeto

Este projeto implementa um **Potenciômetro Digital Emulado (Digipot)** baseado em **Vactrol** — um acoplamento óptico isolado entre um LED emissor e um fotoresistor (LDR) encapsulados em tubo termo-retrátil opaco. O firmware controla a intensidade luminosa do LED via **DAC / PWM de 12 bits** e mede a resistência resultante do LDR em um divisor de tensão através do **ADC de 12 bits com DMA** e filtro de média móvel.

### Principais Diferenciais Técnicos
- **Palavra Digital de 8 Bits e LUT de 256 Posições:** Mapeamento direto `resWord` (`0` a `255`) $\to$ valor de saída de 12 bits (`0` a `4095`) via Look-Up Table (`dDIGIPOT_LUT_SIZE = 256`).
- **Atualização Dinâmica de Curva via UART + DMA Circular:** Recepção contínua de uma nova tabela de calibração (`512` bytes em `mainApp.dmaRxBuffer`) sem bloqueio de CPU (`DigipotVactrol_UpdateLutFromDma`).
- **Controle de Resistência em Malha Fechada (Requisito Avançado — AGC):** Implementação de `DigipotVactrol_SetTargetResistanceOhm(float targetOhm)`, permitindo especificar a resistência alvo em Ohms (ex.: $10\,\text{k}\Omega$, $5\,\text{k}\Omega$, $2{,}2\,\text{k}\Omega$) com convergência iterativa via ADC até erro inferior a $5\%$. Aplicável a **Controle Automático de Ganho (AGC)**, fontes de corrente programáveis e sintonia de filtros ativos.
- **Validação Automatizada em 10 Pontos com RMSE:** Rotina periódica a cada `5 s` que percorre 10 degraus (`0` a `255`), aguarda `50 ms` de acomodação fotoquímica do LDR e reporta o erro quadrático médio (**RMSE**) via UART.
- **Portabilidade Multi-Arquitetura (Cortex-M4 e Cortex-M7):** Código-fonte unificado compatível com **STM32F411CEU6**, **NUCLEO-F767ZI** e **STM32H723VGT6** via camada `Bsp`.

---

## 2. Branches e Suporte Multi-Placa (F411, F767, H723)

O repositório mantém **3 branches dedicadas por placa** (além da `main`), compartilhando a mesma base de código e selecionando as definições de hardware via diretivas de pré-processador em `Core/Inc/Bsp.h` (`STM32F411xE`, `STM32F767xx`, `STM32H723xx`):

| Branch Git | Placa / Alvo | MCU / Arquitetura | Símbolo de Compilação | LED Heartbeat |
| :--- | :--- | :--- | :---: | :---: |
| `board/stm32f411ceu6` | **Black Pill V2.0** | `STM32F411CEU6` (Cortex-M4F) | `STM32F411xE` | `PC13` |
| `board/nucleo-f767zi` | **NUCLEO-F767ZI** | `STM32F767ZIT6` (Cortex-M7F) | `STM32F767xx` | `PB0` |
| `board/stm32h723vgt6` | **DevEBox / H723** | `STM32H723VGT6` (Cortex-M7F) | `STM32H723xx` | `PC13` |
| `main` | **Branch Principal** | Multi-Target (Default `F411`) | Configurável no IDE | Configurável |

### Alternando entre as Branches de Placa

```sh
# Para trabalhar/gravar na Black Pill (STM32F411CEU6)
git checkout board/stm32f411ceu6

# Para trabalhar/gravar na NUCLEO-F767ZI
git checkout board/nucleo-f767zi

# Para trabalhar/gravar na STM32H723VGT6
git checkout board/stm32h723vgt6
```

---

## 3. Arquitetura de Software e Diagramas do Sistema

### 3.1. Arquitetura em Camadas (Hardware Abstraction)

```mermaid
flowchart TD
    subgraph Camada_Aplicacao
        MAIN["main.c - Rotina de 10 Pontos, RMSE e Loop de 5s"]
    end

    subgraph Camada_Dominio
        DIGI["DigipotVactrol.c / .h - LUT 256, Medicao R_LDR e Malha Fechada AGC"]
    end

    subgraph Camada_BSP
        BSP["Bsp.c / .h - ADC1 + DMA, DAC/PWM 12-bit e UART DMA"]
    end

    subgraph Camada_HAL_CMSIS
        F4["STM32F4xx HAL - STM32F411xE"]
        F7["STM32F7xx HAL - STM32F767xx"]
        H7["STM32H7xx HAL - STM32H723xx"]
    end

    MAIN --> DIGI
    MAIN --> BSP
    DIGI --> BSP
    BSP --> F4
    BSP --> F7
    BSP --> H7
```

### 3.2. Pipeline de Controle Óptico e Malha Fechada

```mermaid
flowchart LR
    WORD["Palavra Digital (0..255) ou Alvo R_target"] --> LUT["LUT 256 Posicoes (0..4095)"]
    LUT --> DAC["Bsp_DacSetValue() -> PA4 (LED Vactrol)"]
    DAC --> OPT["Acoplamento Optico (LED -> LDR)"]
    OPT --> DIV["Divisor de Tensao (R2 = 10 kOhm)"]
    DIV --> ADC["Bsp_AdcReadVoltage() -> PA0 (ADC1 + Media Movel)"]
    ADC --> CALC["Calculo de R_LDR + Erro vs Alvo"]
    CALC --> FB["Ajuste Iterativo (Malha Fechada < 5%)"]
    FB --> LUT
```

### 3.3. Ciclo de Execução e Atualização via DMA (`main.c`)

```mermaid
flowchart TD
    BOOT["Bsp_Init() + DigipotVactrol_Init()"] --> DMA_RX["Bsp_UartStartDmaReceive(dmaRxBuffer, 512 B)"]
    DMA_RX --> TEST1["Main_RunCalibrationTest() - 10 Degraus (50 ms/passo)"]
    TEST1 --> RMSE["DigipotVactrol_CalculateRmse() + Telemetria UART"]
    RMSE --> AGC["Main_RunApplicationExample() - Malha Fechada AGC"]
    AGC --> WAIT{"Passaram 5000 ms?"}
    WAIT -- "Nao" --> WAIT
    WAIT -- "Sim" --> LED["Bsp_LedToggle()"]
    LED --> TEST1
```

---

## 4. Fundamentação Matemática: Divisor de Tensão e RMSE

### 4.1. Conversão Tensão–Resistência no Divisor de Tensão
O LDR forma um divisor de tensão com o resistor de precisão $R_2 = 10\text{ k}\Omega$ (`dBSP_ADC_DIVIDER_RESISTOR_OHM`) alimentado por $V_{\text{ref}} = 3{,}3\text{ V}$ (`dBSP_ADC_VREF_VOLTS`):

$$
V_{\text{adc}} = V_{\text{ref}} \cdot \left(\frac{R_{\text{LDR}}}{R_2 + R_{\text{LDR}}}\right)
$$

Isolando a resistência medida do fotoresistor $R_{\text{LDR}}$:

$$
R_{\text{LDR}} = R_2 \cdot \left(\frac{V_{\text{adc}}}{V_{\text{ref}} - V_{\text{adc}}}\right)
$$

### 4.2. Cálculo de RMSE (*Root Mean Square Error*)
A curva de calibração é validada em $N = 10$ pontos (`cTestWords` contra `cExpectedResistance`):

$$
\text{RMSE} = \sqrt{\frac{1}{N} \sum_{i=1}^{N} \left(R_{\text{medido}}[i] - R_{\text{esperado}}[i]\right)^2}
$$

---

## 5. Hardware e Pinagem de Conexão

| Elemento do Circuito | Black Pill (`F411`) | `STM32H723` | `NUCLEO-F767ZI` | Função / Observação |
| :--- | :---: | :---: | :---: | :--- |
| **Entrada do LDR (Divisor)** | `PA0` | `PA0` | `PA0` | `ADC1_IN0` (Leitura analógica 12 bits) |
| **Controle do LED (Vactrol)** | `PA4` | `PA4` | `PA4` | `TIM2_CH1` (PWM 12-bit) / `DAC1_OUT1` |
| **UART TX (`115200 bps`)** | `PA9` | `PA9` | `PD8` / `PA9` | Telemetria serial dos 10 pontos e RMSE |
| **UART RX (DMA)** | `PA10` | `PA10` | `PD9` / `PA10` | Recepção da nova LUT (`512` bytes) via DMA |
| **LED Heartbeat** | `PC13` | `PC13` | `PB0` | Alterna a cada ciclo de validação (`5 s`) |
| **GND** | `GND` | `GND` | `GND` | Referência comum do divisor e Vactrol |

### Diagrama Esquemático do Circuito
![Esquemático do Digipot Vactrol](Docs/esquematico_circuito.png)

> Versão vetorial para impressão/inspeção: [Docs/Esquematico_Placa1_Digipot_Vactrol.pdf](Docs/Esquematico_Placa1_Digipot_Vactrol.pdf)

---

## 6. Estrutura do Repositório

```text
lab4-adc-dac-dma/
├── Core/
│   ├── Inc/
│   │   ├── AssertTypes.h             # Tipos padronizados de largura fixa (u8, u16, u32, bool)
│   │   ├── Bsp.h                     # Interface BSP (ADC1, DAC/PWM, UART DMA e constantes)
│   │   ├── DigipotVactrol.h          # API do Digipot, LUT 256, RMSE e malha fechada
│   │   ├── main.h                    # Header principal da aplicacao
│   │   ├── stm32f4xx_hal_conf.h      # Configuracao HAL para STM32F4
│   │   └── stm32h7xx_hal_conf.h      # Configuracao HAL para STM32H7
│   └── Src/
│       ├── Bsp.c                     # Inicializacao ADC+DMA, DAC/PWM, UART DMA e media movel
│       ├── DigipotVactrol.c          # Conversao V->Ohm, LUT, RMSE e algoritmo AGC
│       └── main.c                    # Sequencia de 10 pontos, telemetria e loop de 5s
├── Docs/
│   ├── esquematico_circuito.png      # Esquematico do circuito Vactrol e divisor
│   └── Esquematico_Placa1_Digipot_Vactrol.pdf
├── lab4-adc-dac-dma.ioc              # Projeto STM32CubeMX
└── README.md
```

---

## 7. Como Rodar: Configuração, Compilação e Gravação

### 7.1. Pré-requisitos
- **STM32CubeIDE** (ou toolchain `arm-none-eabi-gcc` + drivers CMSIS/HAL da família alvo).
- Vactrol montado (LED + LDR em tubo opaco) com divisor $R_2 = 10\text{ k}\Omega$ em `3.3V` e gravador **ST-Link**.

### 7.2. Compilação e Gravação
1. Importe o projeto no **STM32CubeIDE** (ou utilize `lab4-adc-dac-dma.ioc` para gerar a base HAL da placa selecionada).
2. Compile o projeto para o alvo correspondente (`STM32F411xE`, `STM32F767xx` ou `STM32H723xx`).
3. Grave o firmware via ST-Link e abra o terminal serial em **`115200 bps`, 8-N-1**.

---

## 8. Roteiro de Calibração e Validação Física

1. **Instrumentação:** Conecte o multímetro ou osciloscópio sobre os terminais do LDR (ou nó `PA0`) e abra o terminal serial a `115200 bps`.
2. **Sequência Automática de 10 Pontos:** Ao energizar a placa, o firmware aplica os 10 degraus de `cTestWords` (`0, 28, 56, 85, 113, 142, 170, 198, 227, 255`):
   - `Word = 0` (LED apagado $\to$ alta resistência, $\approx 100\text{ k}\Omega$).
   - `Word = 255` (LED em brilho máximo $\to$ baixa resistência, $\approx 500\,\Omega$).
3. **Leitura de Telemetria:** O terminal exibe, para cada ponto, a resistência medida em Ohms, o valor esperado e o **RMSE global** da curva ao final dos 10 passos.
4. **Validação em Malha Fechada:** Em seguida, `Main_RunApplicationExample()` executa a convergência por resistência alvo via `DigipotVactrol_SetTargetResistanceOhm()`.
5. **Atualização da LUT em Tempo de Execução:** Envie uma nova tabela de `256` valores `u16` (`512` bytes) via UART para atualizar a curva por DMA sem reiniciar o microcontrolador.
