# 🧪 Teste de Performance - BlazeDemo

## 📌 Objetivo
Realizar testes de performance no fluxo de compra de passagem aérea do site:
https://www.blazedemo.com

## 🎯 Cenário testado
- Acesso à Home
- Escolha de voo
- Compra de passagem

---

## ⚙️ Ferramenta utilizada
- Apache JMeter

---

## 🚀 Testes realizados

### 🔹 1. Teste de Carga (Load Test)

Objetivo:
- Atingir 250 requisições por segundo
- Tempo de resposta (P90) < 2 segundos

Configuração:
- Threads: 100+
- Ramp-up: 20s
- Loop: Forever
- Duration: 120s
- Constant Throughput Timer: 15000 (250 RPS)

### 📊 Resultados:

- Throughput: ~175 req/s
- 90% Line: ~5976 ms
- Error %: 0%

### ❌ Conclusão:

O teste **não atendeu** ao critério de aceitação:

- Throughput abaixo de 250 RPS
- Tempo de resposta acima de 2 segundos

Apesar disso:
- Fluxo executado com sucesso (0% de erro)

---

### 🔥 2. Teste de Pico (Spike Test)

Objetivo:
- Avaliar comportamento sob aumento repentino de carga

Configuração:

#### Thread Group - Base:
- Threads: 50
- Ramp-up: 10s
- Duration: 120s

#### Thread Group - Spike:
- Threads: 200
- Ramp-up: 1s
- Start Delay: 30s
- Duration: 30s

---

### 📊 Resultados:

- Throughput: ~53 req/s
- 90% Line: ~5959 ms
- Error %: ~0.12%

---

### ❌ Conclusão:

Durante o spike:
- Houve queda significativa no throughput
- Aumento expressivo no tempo de resposta
- Surgimento de erros

Isso indica que:
> A aplicação não é resiliente a picos de carga.

---

## 📈 Considerações finais

- O sistema apresentou degradação de performance sob carga
- O tempo de resposta impacta diretamente o throughput
- BlazeDemo possui limitações para testes de alta carga

---

## ▶️ Como executar o teste

1. Abrir o JMeter
2. Importar o arquivo `.jmx`
3. Executar o teste (botão Start)
4. Visualizar resultados nos Listeners:
   - Summary Report
   - View Results Tree

---

## 📎 Evidências

(Inserir prints aqui)
- Summary Report (Load Test)
- Summary Report (Spike Test)
