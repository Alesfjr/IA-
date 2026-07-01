# 🚀 InfraHelper AI

![Python](https://img.shields.io/badge/Python-3.10+-blue)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-yellow)
![License](https://img.shields.io/badge/License-MIT-green)

Assistente virtual desenvolvido para auxiliar profissionais de TI na identificação e diagnóstico inicial de incidentes de infraestrutura, redes e ambientes DevOps.

---

## 📋 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Problema](#-problema)
- [Solução](#-solução)
- [Público-Alvo](#-público-alvo)
- [Funcionalidades](#-funcionalidades)
- [Base de Conhecimento](#-base-de-conhecimento)
- [Prompt do Assistente](#-prompt-do-assistente)
- [Tecnologias Utilizadas](#-tecnologias-utilizadas)
- [Estrutura do Projeto](#-estrutura-do-projeto)
- [Como Executar](#-como-executar)
- [Exemplo de Uso](#-exemplo-de-uso)
- [Avaliação e Métricas](#-avaliação-e-métricas)
- [Pitch](#-pitch)
- [Próximos Passos](#-próximos-passos)
- [Autor](#-autor)

---

## 📖 Sobre o Projeto

O **InfraHelper AI** foi criado para apoiar analistas de suporte, infraestrutura, NOC e profissionais DevOps iniciantes durante processos de troubleshooting.

O assistente utiliza uma base de conhecimento estruturada para fornecer orientações objetivas, sugerir verificações iniciais e indicar possíveis causas para problemas comuns encontrados em ambientes corporativos.

Seu principal objetivo é reduzir o tempo de diagnóstico e auxiliar profissionais a seguirem um fluxo de investigação mais eficiente.

---

## 🎯 Problema

Em ambientes corporativos, incidentes como:

- Alto consumo de CPU;
- Disco cheio;
- Falhas de DNS;
- Queda de VPN;
- Lentidão em servidores;
- Problemas de conectividade;

exigem respostas rápidas e diagnósticos precisos.

Profissionais iniciantes nem sempre possuem experiência suficiente para identificar rapidamente quais verificações devem ser realizadas primeiro.

---

## 💡 Solução

O InfraHelper AI atua como um guia de troubleshooting, fornecendo:

- Possíveis causas do problema informado;
- Comandos para diagnóstico;
- Próximos passos recomendados;
- Boas práticas de infraestrutura;
- Solicitação de informações adicionais quando necessário.

---

## 👥 Público-Alvo

- Analistas de Suporte
- Analistas de Infraestrutura
- Operadores NOC
- Estudantes de TI
- Profissionais DevOps Júnior

---

## ⚙️ Funcionalidades

- Diagnóstico inicial de incidentes;
- Sugestão de comandos para troubleshooting;
- Base de conhecimento especializada;
- Respostas objetivas e contextualizadas;
- Orientação para investigação técnica.

---

## 📚 Base de Conhecimento

A base de conhecimento contém cenários comuns de infraestrutura:

- CPU alta
- Disco cheio
- Problemas de DNS
- Falhas de VPN
- Lentidão em servidores
- Problemas de conectividade

Cada registro possui:

- Descrição do incidente
- Possíveis causas
- Comandos para análise
- Ações recomendadas

---

## 🤖 Prompt do Assistente

O assistente segue as seguintes diretrizes:

- Responder de forma clara e objetiva;
- Não inventar informações;
- Solicitar mais contexto quando necessário;
- Priorizar boas práticas de infraestrutura e segurança;
- Sempre sugerir próximos passos para investigação.

---

## 🛠️ Tecnologias Utilizadas

### Atualmente

- Python
- JSON
- Git
- GitHub

### Evoluções Futuras

- OpenAI API
- Streamlit
- Docker
- LangChain

---

## 📂 Estrutura do Projeto

```text
assistente-virtual-ia/
│
├── README.md
├── data/
│   └── incidentes.json
│
├── docs/
│   ├── documentacao.md
│   ├── avaliacao.md
│   └── pitch.md
│
└── src/
    └── app.py
```

---

## 🚀 Como Executar

### Clonar o repositório

```bash
git clone https://github.com/seu-usuario/infrahelper-ai.git
```

### Acessar o diretório

```bash
cd infrahelper-ai
```

### Executar a aplicação

```bash
python src/app.py
```

---

## 🧪 Exemplo de Uso

### Entrada

```text
Meu servidor Linux está com CPU em 100%.
```

### Saída

```text
Possíveis causas:
- Processo em loop
- Aplicação consumindo recursos excessivamente
- Sobrecarga do sistema

Verificações recomendadas:
- top
- htop
- ps aux --sort=-%cpu

Informe a saída dos comandos para uma análise mais detalhada.
```

---

## 📊 Avaliação e Métricas

### Cenários Testados

| Cenário | Resultado Esperado |
|----------|-------------------|
| CPU alta | Orientar análise de processos |
| Disco cheio | Sugerir análise de utilização |
| VPN indisponível | Solicitar mais informações |
| DNS falhando | Orientar testes de resolução |

### Métricas Avaliadas

- Clareza das respostas
- Relevância das recomendações
- Capacidade de orientar próximos passos
- Precisão das informações

---

## 🎤 Pitch

### Problema

Profissionais de TI frequentemente gastam muito tempo tentando identificar a causa inicial de incidentes em ambientes corporativos.

### Solução

O InfraHelper AI auxilia no diagnóstico inicial por meio de uma base de conhecimento estruturada e respostas orientadas por boas práticas de infraestrutura e DevOps.

### Benefícios

- Redução do tempo de troubleshooting;
- Padronização dos processos de diagnóstico;
- Apoio para profissionais iniciantes;
- Maior eficiência operacional.

---

## 🔮 Próximos Passos

- Implementar integração com OpenAI API;
- Criar interface web utilizando Streamlit;
- Adicionar mais cenários à base de conhecimento;
- Implementar histórico de consultas;
- Containerizar a aplicação com Docker.

---

## 👨‍💻 Autor

**Alexandre da Silva Furtado Junior**

Projeto desenvolvido para o laboratório **"Construa Seu Assistente Virtual com Inteligência Artificial"** da DIO.
