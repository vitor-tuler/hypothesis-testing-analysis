# A/B Testing & Hypothesis Prioritization

## 📋 Descrição
Análise estatística para testar hipóteses de aumento de receita usando frameworks 
ICE e RICE. Inclui testes A/B e priorização de experimentos.

## 📊 Dados
- `hypotheses_us.csv` - Hipóteses com scores de Impact, Confidence, Effort
- `orders_us.csv` - Log de pedidos
- `visits_us.csv` - Log de visitas

## 🚀 Como Executar
```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

## 📈 Análises Realizadas
- Framework ICE para priorização de hipóteses
- Framework RICE para priorização melhorada
- Testes estatísticos A/B
- Cálculo de impacto esperado

## 🛠️ Tecnologias
- Python 3.8+
- pandas, numpy, matplotlib, seaborn, scipy, statsmodels
