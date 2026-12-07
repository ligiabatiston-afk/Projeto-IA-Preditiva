# Sentinel - Manutenção Preditiva Inteligente

## O problema que resolve
Máquinas quebram do nada e param a fábrica. Esse projeto prevê a falha **antes** dela acontecer, usando os sensores da máquina.

## O que o projeto faz
Analisa 10.000 registros de máquinas e prevê se vai ter falha, usando:
- Temperatura do ar e do processo
- Velocidade de rotação
- Torque
- Desgaste da ferramenta
- Tipo da máquina (L, M, H)

## Técnicas e Tecnologias
- **Linguagem:** Python
- **Bibliotecas:** Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn
- **Modelo:** Random Forest Classifier
- **Análise:** EDA, Correlação, Outliers, Feature Engineering (coluna `potencia`)
- **Métricas:** Acurácia, Precision, Recall, F1-Score, Matriz de Confusão, Curva ROC

## Resultado
- Acurácia: **97,2%**
- ROC-AUC: **0,96**

## Como executar
1. Clone o repositório:
```bash
git clone https://github.com/ligiabatiston-afk/Projeto-IA-Preditiva.git

