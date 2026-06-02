<div align="center">

# ☀️ SolarNet
### Sistema Inteligente de Monitoramento de Energia Solar
**Global Solution 2026 · FIAP | Edge Computing & Computer Systems**

![Arduino](https://img.shields.io/badge/Arduino-C++-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![Wokwi](https://img.shields.io/badge/Simulador-Wokwi-7B2FBE?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</div>

---

## 📋 Descrição do Projeto

O **SolarNet** é uma solução tecnológica inteligente inspirada nos sistemas de gerenciamento energético utilizados na indústria espacial. A plataforma monitora, analisa e otimiza em tempo real a eficiência de sistemas de energia solar, trazendo para a Terra a mesma lógica de precisão usada em satélites e estações espaciais.

Na indústria espacial, satélites e estações dependem inteiramente de painéis solares — e como manutenção no espaço é praticamente impossível, esses sistemas utilizam monitoramento contínuo e algoritmos de análise de desempenho. O SolarNet adapta essa abordagem para uso terrestre, permitindo que residências, empresas e cidades inteligentes identifiquem falhas, desperdícios e variações de eficiência em tempo real.

---

## 🎯 Objetivo da Solução

- Monitorar a **irradiância solar** (via sensor LDR) e as **condições ambientais** (temperatura e umidade via DHT22)
- Calcular a **eficiência energética** em tempo real com base em modelo matemático inspirado em sistemas espaciais
- Alertar o usuário visual e sonoramente sobre o status do sistema (ótimo, atenção ou crítico)
- Exibir dados consolidados no **display LCD** e transmiti-los via **Serial Monitor** para análise posterior
- Contribuir para a redução de desperdício energético e promoção da sustentabilidade

**ODS alinhados:** ODS 7 (Energia limpa e acessível) · ODS 9 (Inovação e infraestrutura) · ODS 13 (Ação climática)

---

## 🔧 Componentes Utilizados

| Componente | Quantidade | Função |
|---|---|---|
| Arduino Uno | 1 | Microcontrolador principal |
| Sensor LDR (Photoresistor) | 1 | Medição da irradiância solar (luz) |
| Sensor DHT22 | 1 | Medição de temperatura e umidade |
| LED Verde | 1 | Indicador de eficiência alta (≥70%) |
| LED Amarelo | 1 | Indicador de atenção (40–69%) |
| LED Vermelho | 1 | Indicador de eficiência crítica (<40%) |
| Buzzer | 1 | Alerta sonoro proporcional ao status |
| Display LCD 16x2 | 1 | Exibição de dados em tempo real |
| Resistores 220Ω | 3 | Proteção dos LEDs |

---

## ⚙️ Explicação do Funcionamento

O sistema realiza leituras a cada **2 segundos** e processa os dados em três etapas:

### 1. Aquisição de Dados
- O **LDR** lê a intensidade luminosa (0–1023) via entrada analógica `A0`
- O **DHT22** fornece temperatura (°C) e umidade relativa (%) via pino digital `2`

### 2. Cálculo de Eficiência
O SolarNet utiliza um modelo matemático inspirado nos coeficientes de desempenho de painéis fotovoltaicos reais:

```
Eficiência (%) = EficiênciaLuz − PenalidadeTérmica − PenalidadeUmidade

Onde:
  EficiênciaLuz     = LDR normalizado para 0–100%

  PenalidadeTérmica:
    Se Temp > 25°C  → (Temp − 25) × 1.5%   [calor excessivo]
    Se Temp < 10°C  → (10 − Temp) × 2.0%   [frio excessivo]

  PenalidadeUmidade:
    Se Umidade > 70% → (Umidade − 70) × 0.1%
```

> Painéis solares precisam de temperatura dentro de uma faixa ideal para funcionar. Tanto o calor excessivo quanto o frio reduzem a eficiência de conversão fotovoltaica — assim como em sistemas reais usados em satélites.

### 3. Resposta do Sistema

| Eficiência | LED Ativo | Buzzer | Status no LCD |
|---|---|---|---|
| ≥ 70% | 🟢 Verde | Silencioso | `OTIMO` |
| 40–69% | 🟡 Amarelo | Bipe curto (1000 Hz) | `ATENCAO` |
| < 40% | 🔴 Vermelho | Bipe longo (500 Hz) | `CRITICO` |

### 4. Exibição

**LCD (16x2):**
- Linha superior: `Efic: XX% STATUS`
- Linha inferior: alterna a cada 4s entre temperatura/umidade e leitura do LDR

**Serial Monitor (9600 baud):**
```
Tempo | Luz | Temp | Umid | Efic | Status
```

---

## 🗺️ Estrutura do Circuito

```
Arduino Uno
├── A0  ──── LDR (pino AO)
├── D2  ──── DHT22 (pino SDA)
├── D4  ──── Buzzer (pino +)
├── D8  ──── Resistor 220Ω ──── LED Vermelho (anodo)
├── D9  ──── Resistor 220Ω ──── LED Amarelo (anodo)
├── D10 ──── Resistor 220Ω ──── LED Verde (anodo)
├── D5  ──── LCD D7
├── D6  ──── LCD D6
├── D7  ──── LCD D5
├── D11 ──── LCD D4
├── D12 ──── LCD E
├── D13 ──── LCD RS
├── 5V  ──── VCC de todos os sensores e LCD
└── GND ──── GND de todos os componentes e catodos dos LEDs
```

---

## 🗂️ Estrutura do Repositório

```
solarnet/
├── solarnet.ino   # Código-fonte principal (Arduino/C++)
└── README.md      # Documentação completa do projeto
```

---

## 🚀 Instruções de Execução

### Simulação no Wokwi

🔗 **[Acessar simulação no Wokwi]([https://wokwi.com/projects/465692386373022721](https://wokwi.com/projects/465753597831544833))**

1. Acesse o link acima
2. Clique em **▶ Start Simulation**
3. Interaja com os sliders do **LDR** (luz) e **DHT22** (temperatura/umidade)
4. Observe os LEDs, buzzer, LCD e Serial Monitor respondendo em tempo real

**Bibliotecas necessárias:**
- `DHT sensor library` (Adafruit)
- `LiquidCrystal` (nativa do Arduino — não precisa instalar)

### Implementação Física (opcional)

1. Monte o circuito conforme a **Estrutura do Circuito** acima
2. No Arduino IDE, instale a biblioteca `DHT sensor library` (Adafruit)
3. Conecte o Arduino via USB e carregue o `solarnet.ino`
4. Abra o Serial Monitor em **9600 baud**

---

## 👥 Integrantes do Grupo

| Nome | RM |
|---|---|
| Arthur Romão | RM568878 |
| Anna Carolina | RM570544 |
| Henrique Ferreira | RM570740 |
| Henrique Cortez | RM571366 |
| Vinicius Romão | RM564379 |

---

<div align="center">

**FIAP · Engenharia de Software · 1º Ano · 2026**
*Prof. Paulo Marcotti · Prof. Lucas Demetrius*

</div>
