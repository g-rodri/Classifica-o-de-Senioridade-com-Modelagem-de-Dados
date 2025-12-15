Classificação de Senioridade em Vagas de TI

Modelo de Machine Learning para prever se uma vaga é Júnior ou Sênior com base nas habilidades listadas

__________________________________

Este projeto aplica Regressão Logística para prever a senioridade de vagas de Tecnologia da Informação (0 = Júnior, 1 = Sênior) utilizando exclusivamente as skills mencionadas no anúncio.

Ele utiliza uma base real do Kaggle com mais de 12 mil vagas de tecnologia, extraindo habilidades, transformando-as em variáveis binárias e treinando um modelo capaz de identificar padrões técnicos característicos de níveis júnior e sênior.

Também são analisadas as habilidades que mais influenciam a classificação, revelando tendências do mercado.

_______________

Objetivos

Processar dados textuais de habilidades técnicas.

Criar uma variável-alvo de senioridade a partir do nome da vaga.

Treinar um modelo de classificação para prever o nível da vaga.

Identificar as habilidades que mais sugerem senioridade.

Avaliar o modelo com múltiplas métricas.

Gerar gráficos de interpretação e desempenho.

_________

Estrutura do Código

1. Carregamento dos Dados

Importação das bibliotecas: pandas, numpy, pathlib, matplotlib.

Leitura do arquivo CSV com a base de recrutamento.

Inspeção inicial do dataset (shape, colunas e primeiras linhas).


2. Preparação da Base

Identificação automática da coluna alvo (HiringDecision).

Separação dos dados em:

X → matriz de características dos candidatos

y → variável alvo (decisão de contratação)

Salvamento de X e y em arquivos CSV para reutilização.

3. Cálculo dos Pesos (Álgebra Linear)

Conversão de X e y para arrays NumPy.

Cálculo do vetor de pesos w utilizando:

🔹 np.linalg.lstsq() — Mínimos Quadrados

🔹 np.linalg.pinv() — Pseudoinversa de Moore-Penrose

Comparação dos dois vetores de pesos.

Verificação de que os resultados são praticamente idênticos (diferença ≈ 1e-16).

4. Cálculo do Score

Cálculo do score de cada candidato:

Score = X · w


Criação de uma tabela contendo:

Score do candidato

Resultado real da contratação

5. Ranking dos Candidatos

Ordenação dos candidatos do maior para o menor score.

Seleção dos Top 5 candidatos.

Recuperação das informações originais desses candidatos na base.

6. Visualizações

Geração de gráficos para análise dos resultados:

Distribuição dos scores dos candidatos

Importância dos pesos (w) por feature

Relação entre score e HiringDecision


________________________

Principais Resultados
 Acurácia observada: ≈ 74%

Indica que as skills são bons preditores do nível da vaga.

 Equilíbrio entre Precisão, Recall e F1

Valores entre 0.65 e 0.68, mostrando bom desempenho geral.

 Matriz de confusão consistente

O modelo acerta bem tanto vagas júnior quanto sênior, com mais dificuldade nas sênior — esperado pela menor quantidade.

 Skills mais associadas ao nível Sênior

Exemplos:

systems engineering

data standardization

probabilistic graphs
Estão ligadas a arquitetura, IA, engenharia de dados e domínio técnico avançado.

 Skills associadas a Júnior

Exemplos:

url filtering

agile teams

technical training

Relacionadas a suporte, operações e funções iniciais.
_________
Dataste
bo_skills : https://www.kaggle.com/datasets/asaniczka/data-science-job-postings-and-skills
