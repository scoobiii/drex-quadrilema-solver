# drex-quadrilema-solver
Busca para solução do quadrilema drex

# Projeto Drex: Em Busca da Solução para o Quadrilema

![Build](https://img.shields.io/badge/build-failing-red)
![Privacy](https://img.shields.io/badge/privacy-conflicted-yellow)
![Performance](https://img.shields.io/badge/performance-critical_latency_(minutes)-red)
![Control](https://img.shields.io/badge/control-partially_implemented-orange)
![License](https://img.shields.io/badge/license-MIT-blue)

## 🎯 1. O Desafio: Do Trilema ao Quadrilema

O Piloto Drex Fase 1 buscou conciliar Privacidade, Programabilidade e Descentralização. No entanto, os testes revelaram que a arquitetura adotada, ao tentar resolver a privacidade, sacrificou drasticamente o **Desempenho**, transformando o desafio em um **Quadrilema** intratável com a abordagem atual.

## 📉 2. Diagnóstico: A Causa Raiz da "Lambança"

Nossa análise profunda, baseada no relatório do piloto e no funcionamento das tecnologias subjacentes (Java, Hyperledger Besu, QBFT, ZKP), concluiu:

-   **O Problema NÃO é a Linguagem (Java):** Java é altamente performático.
-   **O Problema é o Paradigma de Execução:** A arquitetura da Ethereum Virtual Machine (EVM), adotada pelo Besu, é **monolítica e sequencial na execução computacional**.

Isso significa que, embora a **confiança seja distribuída** (entre os 6 nós validadores do BC), o **trabalho computacional é replicado**. Cada validador precisa executar a mesma tarefa pesada (validar provas ZKP) do início ao fim, sem divisão de trabalho. É um paradigma inerentemente inadequado para a carga computacional exigida pela privacidade.

### Análise Comparativa de Arquiteturas

| Arquitetura | Desempenho | Privacidade | Descentralização | Viabilidade |
| :--- | :--- | :--- | :--- | :--- |
| **1. Centralizada (API+BD)** | **Excelente** (ms) | Alta (Legal) | Nenhuma | **Inviável:** Mata a inovação aberta. |
| **2. DLT Transparente (Baseline)** | **Bom** (< 5s) | Nenhuma (Pseudoanônima) | Alta | **Inviável:** Viola o sigilo bancário. |
| **3. DLT com Privacidade (Fase 1)** | **Péssimo** (> 2 min) | Alta (Criptográfica) | Alta | **Inviável:** Latência impede o uso real. |

---

## 💡 3. A Solução Proposta: Uma Nova Arquitetura para o Drex

A solução não é otimizar a arquitetura atual, mas sim substituí-la por um paradigma de **computação paralela e heterogênea**. Propomos refatorar os algoritmos de privacidade (ZKP) e consenso (QBFT) como funções leves ("lambdas") e executá-los em uma grade de computação de alto desempenho (HVM).

### Diagrama da Arquitetura Proposta

```mermaid
graph TD
    subgraph "Camada de Aplicação (Participantes)"
        App["Aplicações dos Participantes"]
        App -- "Envia Transação (Intenção)" --> API_Gateway
    end

    subgraph "Camada de Orquestração e Paralelização (O Novo Core)"
        API_Gateway[("API Gateway / Sequencer")]
        Job_Scheduler[("Agendador de Tarefas Paralelas")]
        API_Gateway -- "Quebra a transação em tarefas" --> Job_Scheduler
    end

    subgraph "Camada de Execução: Grade Computacional Heterogênea (HVM)"
        HVM_Grid[("<b>Grade de Execução Massivamente Paralela</b>")]
        CPU_Pool[("Pool de CPUs")]
        GPU_Pool[("Pool de GPUs")]
        HVM_Grid -- "Distribui para" --> CPU_Pool & GPU_Pool
    end

    subgraph "Camada de Persistência (DLT Leve)"
        DLT_State[("<b>DLT para Registro de Estado</b>")]
        DLT_State -- "Armazena o resultado final" --> HVM_Grid
    end

    Job_Scheduler -- "Refatorado como Funções Lambda" --> ZKP_Lambda["λ(ZKP)"]
    Job_Scheduler -- "Refatorado como Funções Lambda" --> Consensus_Lambda["λ(Consenso)"]
    
    ZKP_Lambda -- "Executa em" --> GPU_Pool
    Consensus_Lambda -- "Executa em" --> CPU_Pool

