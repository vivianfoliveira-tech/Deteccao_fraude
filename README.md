# Detecção de Fraudes em Transaçõess Bancárias

Modelo preditivo que identifica transções fraudulentas em cartões de crédito com 93% de precisão nos alertas gerados, analisando mais de 283 mil transações reais.

O principal desafio foi lidar com um desbalanceamento extremo: apenas 0,17% das transações eram fraudes. Foi testado SMOTE, Ensemble de modelos e ajuste de threshold, mas a solução mais eficaz foi calibrar o peso das classes diretamente no XGBoost. O modelo final detecta 75 de cada 95 fraudes com apenas 6 falsos alarmes em 56 mil transacoes, alcancando F1 de 0.85 e ROC-AUC de 0.98.

A análise de Feature Importance revelou que duas variáveis (V14 e V10, resultantes de PCA) concentram mais de 56% do poder preditivo. Em um cenário real, isso significa que o modelo aprendeu a reconhecer padrões específicos de comportamento fraudulento que essas componentes capturam.

**Tecnologias:** Python, XGBoost, Scikit-learn, SMOTE (imblearn), Pandas, Seaborn, Matplotlib.
