# Desafio 01 — Do Dado ao Algoritmo (Machine Learning)

Notebook da disciplina **Inteligência Artificial** (Engenharia de Controle e Automação — Câmpus Chapecó), Dinâmica/Desafio 01: primeiro contato prático com dois paradigmas clássicos de Machine Learning supervisionado, aplicados a um dataset industrial real de manutenção preditiva.

> 📎 Este projeto é independente do repositório do **forno automatizado de tijolos** — é um trabalho de outra disciplina (Inteligência Artificial), mas documentado e organizado do mesmo jeito, pronto para subir no GitHub.

## 🎯 Objetivo

Transformar dados brutos de sensores industriais em modelos preditivos, usando:

1. **Regressão Linear** — prever um valor numérico contínuo (Torque, em Nm) a partir da velocidade de rotação (RPM).
2. **Classificação (KNN — K-Nearest Neighbors)** — prever uma categoria (máquina **Estável** vs. **Alerta/Falha**) a partir da velocidade de rotação (RPM).

## 📊 Dataset

[AI4I 2020 Predictive Maintenance Dataset](https://raw.githubusercontent.com/SamyamoyRakshit/AI4I-2020-Predictive-Maintenance-Dataset__Linear-Regression/main/ai4i2020.csv) — carregado diretamente via `pandas.read_csv` a partir de um CSV público no GitHub. Colunas usadas:

| Coluna | Papel |
|---|---|
| `Rotational speed [rpm]` | Entrada (X) — usada nos dois modelos |
| `Torque [Nm]` | Saída (y) da Regressão Linear |
| `Machine failure` | Saída (y) da Classificação KNN (0 = estável, 1 = falha) |

## 🧠 O que foi feito, passo a passo

| Etapa | O que faz |
|---|---|
| **1. Preparação do dataset** | Carrega o CSV público, seleciona as 3 colunas relevantes (RPM, Torque, Machine failure) |
| **2. Regressão Linear** | Treina um `LinearRegression` do scikit-learn relacionando RPM → Torque, plota a reta de tendência sobre a nuvem de pontos reais e imprime coeficiente angular e intercepto |
| **3. Classificação KNN** | Treina um `KNeighborsClassifier(n_neighbors=3)` relacionando RPM → status da máquina, e testa o modelo com uma leitura de 3000 RPM, retornando o diagnóstico (Estável/Alerta) |
| **4. Ficha de Análise** | Perguntas de reflexão sobre erro residual, decisão do classificador, efeito do hiperparâmetro `n_neighbors` e integração dos dois modelos num cenário real (caldeira industrial) — **para o(a) aluno(a) responder**, não foram respondidas aqui |

## ⚠️ Observação sobre o enunciado

Os textos em markdown do notebook original mencionam "corrente elétrica (A)", "tensão (V)" e um teste em "175V" — provavelmente resquício de um template anterior sobre outro sistema (elétrico/caldeira). O **código de fato** usa as colunas `Rotational speed [rpm]` e `Torque [Nm]` do dataset AI4I 2020, e o teste real do KNN é com **3000 RPM**. Deixei essa observação registrada no próprio notebook (segunda célula) — vale ajustar os textos antes de entregar, ou até usar isso como ponto na pergunta 2 da Ficha de Análise.

## 🛠️ Como rodar

```bash
pip install -r requirements.txt
jupyter notebook Desafio01_ML_Regressao.ipynb
```

## 📁 Estrutura

```
.
├── Desafio01_ML_Regressao.ipynb   → notebook principal (comentado)
├── requirements.txt                → dependências Python
└── README.md                       → este arquivo
```

## 🚀 Como subir no GitHub

```bash
cd desafio01-ml-regressao-classificacao
git init
git add .
git commit -m "Organiza e comenta o Desafio 01 de Machine Learning (regressão + KNN)"
git branch -M main
git remote add origin https://github.com/JonHelrighel/desafio01-ml-regressao-classificacao.git
git push -u origin main
```
