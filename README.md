# Regressão linear e KNN em dados de manutenção

Notebook da disciplina de Inteligência Artificial, do curso de Engenharia de Controle e Automação do IFSC Câmpus Chapecó. Usa dados de sensores de uma máquina para prever o torque e a ocorrência de falha a partir da velocidade de rotação.

<p align="center"><img src="midia/regressao.png" width="620" alt="Torque em função da rotação, com a reta da regressão"></p>

## Dados

O [AI4I 2020 Predictive Maintenance Dataset](https://raw.githubusercontent.com/SamyamoyRakshit/AI4I-2020-Predictive-Maintenance-Dataset__Linear-Regression/main/ai4i2020.csv) tem 10 mil leituras. O notebook baixa o arquivo sozinho e usa três colunas: rotação (RPM), torque (Nm) e falha (0 ou 1).

## Resultados

**Regressão linear.** A reta encontrada foi `torque = 114,86 - 0,0487 × rotação`, com R² de 0,77. Ela acompanha os dados até uns 2000 RPM. Acima disso os pontos fazem uma curva e a reta erra, chegando a prever torque negativo.

**KNN com 3 vizinhos.** Para 3000 RPM, o modelo indica falha. Esse valor está um pouco acima da maior rotação dos dados, que é 2886 RPM. As falhas são só 3,4% das leituras.

O enunciado da atividade fala em corrente e tensão. Troquei pela rotação e pelo torque, que são as colunas do conjunto de dados.

## Como rodar

```bash
pip install -r requirements.txt
jupyter notebook Desafio01_ML_Regressao.ipynb
```

As perguntas da ficha de análise, no fim do notebook, são as do enunciado e estão sem resposta.

## Autor

João Emiliano Helrighel Freitas ([@JonHelrighel](https://github.com/JonHelrighel))
