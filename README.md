# 🤖 Agente IA para SolidWorks

<p align="center">
  <img src="https://img.shields.io/badge/status-em%20desenvolvimento-yellow" />
  <img src="https://img.shields.io/badge/python-3.x-blue" />
  <img src="https://img.shields.io/badge/SolidWorks-API-red" />
  <img src="https://img.shields.io/badge/automação-engenharia-green" />
</p>

---

## 📌 Sobre o Projeto

Este projeto tem como objetivo desenvolver um **Agente de Inteligência Artificial integrado ao SolidWorks**, capaz de automatizar tarefas repetitivas, gerar drawings automaticamente e aplicar cotagem inteligente com base na geometria da peça.

A proposta é **reduzir tempo de engenharia**, padronizar processos e aumentar a produtividade.

---

## 🚀 Funcionalidades

### 📐 Geração Automática de Drawing
- Criação automática de desenhos técnicos
- Inserção de vistas padrão (frontal, lateral, isométrica)
- Ajuste automático de escala

### 📏 Cotagem Inteligente
- Inserção automática de cotas
- Identificação de furos, cortes e features relevantes
- Padronização conforme regras da empresa

### 🧠 Análise de Geometria
- Classificação da peça (estrutural, usinada, chapa)
- Detecção de padrões e repetições
- Decisão automática de fluxo

### 🔘 Botão Inteligente no SolidWorks
- Execução com um clique
- Decide automaticamente:
  - Gerar drawing
  - Cotar ou não cotar

### 🐍 Integração com Python
- Execução de scripts externos
- Comunicação entre VBA (macro) e Python
- Base para expansão com IA/ML

### 🏗️ Foco em Estruturas Metálicas
- Otimizado para barras estruturais
- Identificação de peças simples (sem furação)
- Tratamento diferenciado para cada caso

---

## 🖥️ Demonstração (exemplo)

<p align="center">
  <img src="https://via.placeholder.com/800x400.png?text=Preview+do+Agente+IA" />
</p>

---

## 🏗️ Arquitetura do Sistema

```text
[ SolidWorks ]
      ↓
[ Macro VBA (Botão) ]
      ↓
[ Script Python (agente.py) ]
      ↓
[ Análise da Peça ]
      ↓
[ Decisão Inteligente ]
      ↓
[ Geração de Drawing / Cotagem ]
