# segundo-cerebro-python-dados

Projeto final do desafio **Treinando uma IA de Aprendizagem: Explore o Poder do NotebookLM**, do bootcamp Accenture — Python para Análise e Automação de Dados.

## Tema e objetivo

**Tema:** análise exploratória e automação de tarefas com Python.

**Objetivo:** criar um segundo cérebro que explique, com base em fontes confiáveis, como usar Python e pandas para inspecionar, limpar, transformar e visualizar dados, além de automatizar tarefas repetitivas com arquivos, planilhas e relatórios.

A escolha do tema está alinhada ao bootcamp porque conecta programação Python, análise de dados, automação e boas práticas de estudo orientado por fontes.



## Link do notebook compartilhado

`https://notebook.google.com/notebook/214089fc-3b76-42a3-8650-0e83dc362364`



## Fontes selecionadas

As fontes foram escolhidas por quatro critérios: autoria identificável, acesso público, relação direta com o objetivo e possibilidade de conferir a informação na origem.

1. **Documentação oficial do Python — The Python Tutorial.** É a referência primária para fundamentos da linguagem, estruturas de dados, controle de fluxo, módulos, entrada e saída, tratamento de erros e biblioteca padrão. A documentação também explica que Python é adequado para scripts e desenvolvimento rápido. [1]
2. **Documentação oficial do pandas — Getting started tutorials.** É a referência primária para trabalhar com dados tabulares: leitura e escrita, seleção de subconjuntos, criação de colunas, estatísticas, combinação de tabelas, séries temporais e gráficos. [2]
3. **Automate the Boring Stuff with Python, de Al Sweigart.** Livro aberto, publicado sob licença Creative Commons, com exemplos práticos de automação de arquivos, planilhas, PDFs, documentos, e-mails, tarefas agendadas e outros fluxos repetitivos. [3]
4. **A Practical Guide to Introduce Exploratory Data Analysis with Python.** Guia em PDF do portal público datos.gob.es. Apresenta a análise exploratória como etapa anterior à análise estatística e organiza o processo em descrição, tipos, valores ausentes, outliers e relações entre variáveis. [4]
5. **Python para análise de dados — Projeto Prático: Case Unicórnios.** Vídeo em português que demonstra a leitura de CSV, inspeção de dados, renomeação de colunas, identificação de valores nulos e visualização inicial com pandas e bibliotecas gráficas. [5]

## Diretriz de comportamento usada no notebook

```text
Você é um especialista didático em análise exploratória e automação de dados com Python.

Responda em português do Brasil e utilize somente as fontes adicionadas neste notebook.

Para cada resposta:

1. explique o conceito com linguagem clara;

2. mostre um exemplo pequeno e reproduzível quando fizer sentido;

3. informe qual fonte foi utilizada;

4. cite o título da fonte e a seção, capítulo ou trecho relevante;

5. diferencie o que está diretamente nas fontes de qualquer recomendação prática;

6. se as fontes não sustentarem a resposta, diga que não há informação suficiente;

7. não invente funções, resultados, números, citações ou referências;

8. ao sugerir um fluxo de análise, priorize:

entender o contexto,

inspecionar os dados,

verificar tipos e valores ausentes,

tratar problemas,

analisar relações,

visualizar resultados e comunicar conclusões;

9. inclua alertas de qualidade, reprodutibilidade e privacidade quando forem pertinentes.
```

## Perguntas feitas ao notebook e respostas verificadas

### Pergunta 1

**Pergunta:** Qual é a ordem recomendada para iniciar uma análise exploratória de dados? Explique cada etapa e cite as fontes utilizadas.

**Resposta conferida:**

A Análise Exploratória de Dados (EDA) é uma etapa fundamental e prévia a qualquer modelagem estatística avançada, pois permite compreender a estrutura intrínseca dos dados e validar seus requisitos12.

Com base nos materiais do seu caderno, a ordem recomendada para conduzir a EDA é a seguinte:

---

**Etapa 1: Análise Descritiva e Inspeção Inicial**

- **Conceito:** Consiste no carregamento da base de dados e na inspeção preliminar de suas dimensões (quantidade de linhas e colunas), primeiras observações e resumo estatístico inicial das variáveis por meio de funções de diagnóstico e histogramas2more_horiz.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.1: *Descriptive Analysis*)26 e *Python para análise de dados - Projeto Prático: Case Unicórnios* (Trecho de inspeção inicial)78.
- **Exemplo Reproduzível:**

```
import pandas as pd
import matplotlib.pyplot as plt

# Carregamento e verificação das dimensões e estatísticas iniciais
df = pd.read_csv('dados.csv')
print(df.shape)       # Exibe (linhas, colunas)
print(df.head(2))     # Exibe as 2 primeiras linhas
print(df.describe()) # Resumo estatístico das variáveis numéricas
```

- **Diferenciação Prática:** A fonte em PDF demonstra a leitura de dados via URL com `pd.read_csv()` e a geração programática de histogramas com `matplotlib`910; no projeto prático *Case Unicórnios*, destaca-se a renomeação de colunas via `.rename()` logo no início para padronizar os cabeçalhos para o português11.

---

**Etapa 2: Ajuste dos Tipos de Variáveis**

- **Conceito:** Etapa voltada para confirmar e corrigir a codificação do tipo de dado de cada coluna (numéricas, categóricas e temporais), assegurando a consistência para operações e agrupamentos subsequentes2more_horiz.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.2: *Adjustment of Variable Types*)2more_horiz.
- **Exemplo Reproduzível:**

```
# Conversão de colunas temporais e categóricas
df['Fecha'] = pd.to_datetime(df['Fecha'], errors='coerce')
df['Provincia'] = df['Provincia'].astype('category')
```

- **Diferenciação Prática:** Diretamente nas fontes, a conversão para `datetime` habilita funções temporais no ecossistema Python, enquanto a conversão para `category` reduz o consumo de memória e otimiza filtros15. Em recomendações práticas de engenharia de dados, é importante verificar se a conversão gerou valores `NaT`/`NaN` caso houvesse dados formatados incorretamente no arquivo original.

---

**Etapa 3: Detecção e Tratamento de Dados Ausentes (****Missing Data****)**

- **Conceito:** Localização de valores nulos (`NaN`) que possam distorcer estatísticas ou análises, seguida da aplicação de estratégias de tratamento, tais como descarte de variáveis com mais de 50% de nulos ou imputação por estatísticas descritivas (média/mediana)2more_horiz.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.3: *Detection and Treatment of Missing Data*)2more_horiz e *Case Unicórnios* (Visualização com heatmap)1920.
- **Exemplo Reproduzível:**

```
import seaborn as sns

# Identificação visual e contagem de nulos
print(df.isna().sum())
sns.heatmap(df.isna(), cbar=False) # Mapa de calor para ver a distribuição dos nulos

# Remoção de colunas com > 50% ausentes e preenchimento numérico pela média
df = df.loc[:, df.isna().mean() < 0.5]
cols_num = df.select_dtypes(include=['number']).columns
df[cols_num] = df[cols_num].fillna(df[cols_num].mean())
```

- **Diferenciação Prática:** A fonte ressalva expressamente que a imputação simples pela média representa uma abordagem didática e simplificada; em cenários reais complexos (como séries temporais ou meteorologia), devem-se avaliar médias móveis ou relações espaciais para não mascarar padrões cíclicos21.

---

**Etapa 4: Identificação e Tratamento de Outliers (Valores Atípicos)**

- **Conceito:** Identificação de observações com desvios acentuados em relação ao comportamento padrão do conjunto de dados, empregando gráficos de caixa (*box plots*) e a regra do Intervalo Interquartil (IQR: Q1 - 1.5 \times IQR a Q3 + 1.5 \times IQR) para variáveis contínuas, ou gráficos de frequência para categóricas2more_horiz.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.4: *Detection and Treatment of Outliers*)2more_horiz.
- **Exemplo Reproduzível:**

```
# Aplicação da regra do IQR para filtrar outliers numéricos
Q1 = df['O3'].quantile(0.25)
Q3 = df['O3'].quantile(0.75)
IQR = Q3 - Q1
df_limpo = df[(df['O3'] >= Q1 - 1.5 * IQR) & (df['O3'] <= Q3 + 1.5 * IQR)]

# Remoção de categoria atípica e limpeza do fator
df_limpo = df_limpo[df_limpo['Provincia'] != 'Madrid'].copy()
df_limpo['Provincia'] = df_limpo['Provincia'].cat.remove_unused_categories()
```

- **Diferenciação Prática:** O material reforça que nem todo outlier representa erro de digitação; picos podem indicar eventos reais e críticos (ex.: surtos de poluição), devendo qualquer remoção ser devidamente justificada e comparada com os resultados da base original2627.

---

**Etapa 5: Análise de Correlação e Relações entre Variáveis**

- **Conceito:** Exame numérico e visual do grau de associação linear entre as variáveis por meio da matriz de correlação de Pearson (r) e mapas de calor, auxiliando na identificação de redundâncias de dados2more_horiz.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.5: *Correlation Analysis Between Variables*)2more_horiz.
- **Exemplo Reproduzível:**

```
# Cálculo da matriz e exibição do mapa de calor
matriz_corr = df.select_dtypes(include=['number']).corr()
sns.heatmap(matriz_corr, annot=True, cmap='coolwarm', center=0)
plt.title('Matriz de Correlação')
plt.show()
```

- **Diferenciação Prática:** A fonte reforça que *correlação não implica causalidade*31. Em análises avançadas fora do escopo introdutório, podem ser aplicadas métricas não lineares como Spearman ou Kendall para capturar relações monotônicas não lineares32.

---

**Etapa 6: Automação e Comunicação das Conclusões**

- **Conceito:** Consolidação do relatório final e utilização de bibliotecas de perfilamento automático de dados (como `ydata-profiling`) para gerar um resumo interativo completo antes da tomada de decisão ou modelagem33more_horiz.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 3: *Automated Exploratory Data Analysis* e Seção 4: *Conclusions*)33more_horiz.
- **Exemplo Reproduzível:**

```
from ydata_profiling import ProfileReport

# Gerando o relatório automatizado em HTML
profile = ProfileReport(df, title="Relatório de EDA")
profile.to_file("relatorio_eda.html")
```

- **Diferenciação Prática:** Ferramentas de EDA automatizada aceleram o diagnóstico inicial, mas as fontes ressaltam que elas não substituem o julgamento crítico e o conhecimento do analista sobre o problema analisado36.

---

⚠️ **Alertas de Qualidade, Reprodutibilidade e Privacidade**

1. **Reprodutibilidade:** Priorize a leitura e transformação de dados por código em scripts automatizados (`pd.read_csv()`), evitando alterações manuais diretas nos arquivos de origem3738.
2. **Documentação e Rastreabilidade:** Documente todas as etapas de limpeza (remoção de nulos ou outliers) para que outros pesquisadores possam reproduzir as decisões e avaliar seu impacto2739.
3. **Privacidade e Segurança:** Ao distribuir relatórios gerados por scripts automatizados, confirme se variáveis contendo informações pessoais ou sensíveis foram devidamente mascaradas ou omitidas.

---

💡 Se desejar, podemos escrever um **script Python unificado e executável** no ambiente para demonstrar esse fluxo completo em um dataset de exemplo do seu caderno!

## Pergunta 2

**Pergunta:** Para que servem head(), info() e describe() em um DataFrame do pandas? Explique a finalidade de cada função e cite a fonte.

**Resposta conferida:**

As funções `head()`, `info()` e `describe()` são os três comandos principais utilizados na fase de **análise descritiva e inspeção inicial** de um DataFrame no pandas12. Elas oferecem um diagnóstico rápido sobre o conteúdo, a estrutura e a distribuição estatística dos dados antes de qualquer transformação ou limpeza23.

---

**1. Finalidade de cada função**

**head()**

- **Conceito e Finalidade:** Exibe as primeiras linhas do DataFrame (por padrão, as 5 primeiras observações ou a quantidade especificada no argumento)34. Serve para inspecionar visualmente a disposição das colunas, verificar os nomes dos cabeçalhos e entender o formato dos primeiros registros da base34.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.1.1: *Experiment*)35 e *Python para análise de dados - Projeto Prático: Case Unicórnios* (Trecho de inspeção de primeiros registros)4.

**info()**

- **Conceito e Finalidade:** Fornece um resumo técnico da estrutura interna do DataFrame3. Ela exibe o número total de linhas e colunas, a contagem de valores não nulos (`non-null count`) em cada coluna, os tipos de dados atribuídos automaticamente (`dtypes`, como `int64`, `float64` ou `object`) e o consumo aproximado de memória RAM36.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.1.1: *Experiment*)35 e *Python para análise de dados - Projeto Prático: Case Unicórnios* (Trecho de verificação do tipo de informação)6.

**describe()**

- **Conceito e Finalidade:** Apresenta uma síntese de estatísticas descritivas para todas as variáveis numéricas do DataFrame3. Inclui a contagem de elementos válidos (`count`), média (`mean`), desvio padrão (`std`), valores mínimo (`min`) e máximo (`max`), além dos quartis de 25% (Q1), 50% (mediana) e 75% (Q3)3.
- **Fonte:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.1.1: *Experiment*)35.

---

**2. Exemplo Pequeno e Reproduzível**

```
import pandas as pd

# Criando um DataFrame de exemplo
dados = {
    'Empresa': ['TechA', 'TechB', 'TechC', 'TechD'],
    'Valor_Bilhoes': [10.5, 5.0, 1.2, None],
    'Funcionarios': [7, 8]
}
df = pd.DataFrame(dados)

# 1. Visualizar as 2 primeiras linhas
print(df.head(2))

# 2. Inspecionar tipos de dados, não nulos e memória
print(df.info())

# 3. Gerar o resumo estatístico das colunas numéricas
print(df.describe())
```

---

**3. Diferenciação: Conteúdo das Fontes vs. Recomendação Prática**

- **Diretamente nas fontes:** Os materiais utilizam a combinação de `head()`, `info()` e `describe()` logo após a leitura do arquivo (`pd.read_csv()`) para detectar variáveis numéricas que foram lidas erroneamente como texto (`object`), identificar colunas com nulos e verificar a necessidade de padronizar ou renomear cabeçalhos3more_horiz.
- **Recomendação Prática:** Na rotina de engenharia e análise de dados, utilize o retorno de `info()` para planejar imediatamente a conversão explícita de tipos (ex.: passar colunas de datas para `datetime` ou textos repetitivos para `category`) e use `describe()` para identificar rapidamente se existem valores incoerentes ou discrepantes (como valores negativos em colunas que deveriam ser estritamente positivas).

---

⚠️ **Alertas de Qualidade, Reprodutibilidade e Privacidade**

1. **Reprodutibilidade:** Mantenha as chamadas de inspeção visíveis no início do seu script ou notebook para garantir a rastreabilidade das características originais do dataset58.
2. **Privacidade e Segurança:** Ao incluir a saída de `df.head()` em relatórios públicos ou relatórios HTML automatizados, assegure-se de que as primeiras linhas não contenham dados sensíveis ou informações pessoalmente identificáveis (PII).

---

📊 Gostaria de ver como utilizar a função `.isna().sum()` em conjunto com `info()` para mapear os valores ausentes por coluna?

## Pergunta 3

**Pergunta:** Como lidar com valores ausentes sem esconder um problema de qualidade dos dados? Apresente boas práticas baseadas nas fontes e cite os trechos correspondentes.

**Resposta conferida:**

Lidar com valores ausentes sem ocultar problemas estruturais de qualidade dos dados exige tratar o dado ausente (ou `NaN`) não como um simples espaço a ser preenchido, mas como um **sinal analítico relevante sobre a origem e a confiabilidade das medições**12. O gerenciamento inadequado ou o preenchimento automático pode distorcer resultados estatísticos, reduzir a precisão de modelos e mascarar falhas operacionais dos sistemas de coleta23.

---

**Boas Práticas de Tratamento (Baseadas nas Fontes)**

**1. Diagnosticar o Padrão de Ausência Antes de Imputação ou Descarte**

- **Métricas Quantitativas e Visualização:** O diagnóstico inicial deve calcular a porcentagem de nulos por coluna via `.isna().mean()` e inspecionar sua distribuição gráfica por mapas de calor (`sns.heatmap`)45.
- **Identificar Padrões Não Aleatórios:** Uma perda massiva de dados em variáveis específicas (como 77% em CO e 88% em PM2.5 no estudo de qualidade do ar) indica um **padrão não aleatório** decorrente da indisponibilidade ou falha nos sistemas de medição26. Analisar esse padrão sistemático antes de remover colunas evita esconder gargalos de manutenção dos sensores7.

**2. Preservar a Base de Dados Original (Rastreabilidade)**

- Antes de aplicar qualquer filtragem ou preenchimento, é indispensável salvar uma **cópia de segurança intacta do dataset original** em código (`df_original = df.copy()`)8. Isso assegura a reprodutibilidade e permite comparar os resultados obtidos antes e depois das transformações89.

**3. Estabelecer Critérios Claros para Remoção de Variáveis**

- A eliminação de colunas deve ser reservada para casos em que o percentual de nulos seja excessivamente alto (por exemplo, superior a 50%) e a variável não seja essencial, evitando o descarte desnecessário de linhas completas810.

**4. Reconhecer as Limitações dos Métodos de Imputação**

- **Imputação Descritiva:** Preencher pela média é adequado apenas para distribuições normais, enquanto a mediana reduz o impacto de outliers10. As fontes ressaltam que a substituição por estatísticas simples é uma **abordagem simplificada** que pode eliminar sazonalidades, tendências temporais ou variações geográficas dos dados7.
- **Proibição de Preenchimento por Zero:** Atribuir valor zero a dados numéricos ausentes é desaconselhado, pois introduz viés severo e altera drasticamente a distribuição da variável10.

**5. Documentação e Auditoria das Decisões**

- Todas as escolhas de limpeza e imputação precisam ser registradas explicitamente no script para garantir a **rastreabilidade do processo de EDA**, permitindo que outros analistas auditem os impactos de cada decisão911.

---

**Exemplo Pequeno e Reproduzível**

```
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt

# 1. Base hipotética com problemas de valores ausentes
dados = {
    'Sensor_Temp': [22.4, None, 21.8, 23.0, None],
    'Sensor_CO': [None, None, 0.5, None, None]  # 80% ausente (falha de medição)
}
df = pd.DataFrame(dados)

# 2. Rastreabilidade: Preservar a base original
df_original = df.copy()

# 3. Diagnóstico: Calcular percentual de valores ausentes por coluna
pct_ausentes = df.isna().mean()
print("Percentual de ausências por coluna:\n", pct_ausentes)

# 4. Tratamento transparente:
# - Remoção condicional de variáveis com mais de 50% de nulos
df_tratado = df.loc[:, df.isna().mean() < 0.5].copy()

# - Imputação por estatística descritiva (média) nas colunas mantidas
cols_num = df_tratado.select_dtypes(include=['number']).columns
df_tratado[cols_num] = df_tratado[cols_num].fillna(df_tratado[cols_num].mean())

print("\nBase Tratada:\n", df_tratado)
```

---

**Fontes Utilizadas e Trechos Relevantes**

1. **A Practical Guide to Introduce Exploratory Data Analysis with Python**
   - **Seção 2.3:** *Detection and Treatment of Missing Data* (Subseções 2.3.1 e 2.3.2).
   - **Trechos Relevantes:** Discussão sobre impacto dos nulos na qualidade do modelo3, cálculo do percentual de nulos com `isna().mean()`5, identificação de padrão não aleatório em 20% da base2, técnicas de imputação e regra de descarte para colunas com > 50% nulos810, ressalvas sobre imputação simples por média em dados temporais/espaciais7 e exigência de rastreabilidade e documentação das decisões11.
2. **Python para análise de dados - Projeto Prático: Case Unicórnios**
   - **Trechos Relevantes:** Aplicação prática de `base.isna().sum()` para diagnóstico e uso do mapa de calor `sns.heatmap(base.isna())` para visualização dos pontos nulos na base4more_horiz.

---

**Diferenciação: Fontes vs. Recomendação Prática**

- **Presente diretamente nas fontes:** O diagnóstico via `.isna().sum()` e `.isna().mean()`5, o mapa de calor com `sns.heatmap`4, a remoção de colunas com > 50% de nulos810, o alerta contra preenchimento por zero10, a preservação da cópia original (`copy()`)8 e a observação de que imputações simples podem ocultar sazonalidades reais7.
- **Recomendação prática de engenharia de dados (complementar):** Em sistemas de produção, é recomendável criar uma coluna indicadora binária (ex.: `Sensor_Temp_is_imputed = 1/0`) no momento da imputação. Essa sinalização mantém o dado utilizável em algoritmos sem esconder dos auditores quais valores foram medidos em campo e quais foram estimados artificialmente.

---

⚠️ **Alertas de Qualidade, Reprodutibilidade e Privacidade**

1. **Qualidade:** A imputação de dados por estatísticas simples altera a variância original do conjunto de dados714. Quando o volume de ausências for elevado, o preenchimento pode distorcer a realidade e criar uma base artificialmente estável.
2. **Reprodutibilidade:** Todo o fluxo de tratamento deve ser escrito em rotinas programáticas encadeadas, eliminando alterações manuais em planilhas para garantir auditabilidade completa.
3. **Privacidade:** Ao gerar relatórios automáticos de contagem de nulos, confirme se a presença de dados ausentes em colunas como IP ou localização não revela indiretamente informações pessoais de usuários.

---

🧩 Podemos construir uma função em Python para automatizar esse relatório de diagnóstico de dados ausentes e exportar o resumo estruturado?

## Pergunta 4

**Pergunta:** Qual é a contribuição do pandas para o fluxo de análise de dados? Liste as principais operações documentadas pelas fontes e informe de onde cada informação veio.

**Resposta conferida:**

O **pandas** é a biblioteca central no ecossistema Python para a **manipulação, estruturação, limpeza e análise de dados tabulares**1more_horiz. Sua principal contribuição para o fluxo de Análise Exploratória de Dados (EDA) é fornecer estruturas flexíveis e de alto nível (como *DataFrames* e *Series*) que transformam arquivos brutos em tabelas estruturadas, permitindo inspecionar, tratar e analisar relações estatísticas de forma programática e reprodutível1more_horiz.

---

**Principais Operações Documentadas e Suas Fontes**

As fontes do caderno documentam as seguintes operações fundamentais do pandas ao longo do fluxo de análise:

**1. Leitura e Escrita de Dados Tabulares (****read_csv****, etc.)**

- **Operação:** Carregamento automatizado de bases de dados a partir de arquivos locais ou URLs remotas diretamente para a memória em formato de DataFrame1more_horiz.
- **Fonte e Trecho:**
  - *Getting started tutorials — pandas documentation* (Tutorial 02: *"How do I read and write tabular data?"*)1.
  - *A Practical Guide to Introduce Exploratory Data Analysis with Python* (Seção 2.1.1: *Experiment*)38.
  - *Python para análise de dados - Projeto Prático: Case Unicórnios*7.

**2. Inspeção Estrutural e Diagnóstico (****head()****,** **info()****,** **describe()****,** **.shape****)**

- **Operação:** Diagnóstico das dimensões da tabela (`.shape`), visualização dos primeiros registros (`head()`), checagem do consumo de memória, tipos de dados e contagem de não nulos (`info()`), e geração do resumo de estatísticas descritivas para variáveis numéricas (`describe()`)1more_horiz.
- **Fonte e Trecho:**
  - *Getting started tutorials — pandas documentation* (Tutorial 01: *"What kind of data does pandas handle?"* e Tutorial 06: *"How to calculate summary statistics"*)1.
  - *A Practical Guide to Introduce EDA with Python* (Seção 2.1.1: *Experiment*)311.
  - *Case Unicórnios*910.

**3. Ajuste de Tipos de Dados e Otimização (****pd.to_datetime()****,** **.astype('category')****)**

- **Operação:** Conversão explícita de colunas genéricas (`object`) para tipos específicos. A conversão de datas habilita o ecossistema de análise temporal do Python, enquanto a conversão para categorias reduz o consumo de memória RAM e agiliza agrupamentos e filtragens12more_horiz.
- **Fonte e Trecho:**
  - *A Practical Guide to Introduce EDA with Python* (Seção 2.2 / 2.2.1: *Adjustment of Variable Types*)12more_horiz.
  - *Getting started tutorials — pandas documentation* (Tutorial 09: *"How to handle time series data with ease"*)1.

**4. Detecção e Tratamento de Valores Ausentes (****isna()****,** **mean()****,** **fillna()****, descarte de colunas)**

- **Operação:** Mapeamento quantitativo de dados ausentes (`isna().sum()`, `isna().mean()`), eliminação de colunas com alta taxa de valores nulos (ex.: > 50%) e imputação estatística por média ou mediana (`fillna()`)10more_horiz.
- **Fonte e Trecho:**
  - *A Practical Guide to Introduce EDA with Python* (Seção 2.3: *Detection and Treatment of Missing Data*)15more_horiz.
  - *Case Unicórnios*10.

**5. Seleção, Filtragem e Renomeação (****rename()****, filtros booleanos,** **select_dtypes()****)**

- **Operação:** Isolamento de subconjuntos de dados com base em condições lógicas, seleção de colunas por tipo numérico (`select_dtypes(include=[np.number])`) e padronização dos nomes dos cabeçalhos (`rename(columns=...)`)1more_horiz.
- **Fonte e Trecho:**
  - *Getting started tutorials — pandas documentation* (Tutorial 03: *"How do I select a subset of a DataFrame?"* e Tutorial 05)1.
  - *Case Unicórnios*19.
  - *A Practical Guide to Introduce EDA with Python* (Seções 2.1.1 e 2.3.2.1)1820.

**6. Cálculo de Correlação e Remoção de Outliers (****corr()****, regra do IQR,** **drop()****)**

- **Operação:** Avaliação numérica da associação linear entre variáveis via matriz de correlação (`corr()`), identificação e descarte de outliers contínuos pelo Intervalo Interquartil (IQR) e eliminação de categorias atípicas com `cat.remove_unused_categories()`21more_horiz.
- **Fonte e Trecho:**
  - *A Practical Guide to Introduce EDA with Python* (Seção 2.4.2.1: *Categorical Variables* e Seção 2.5.1: *Variables Correlation*)2223.

---

**Exemplo Pequeno e Reproduzível**

```
import pandas as pd
import numpy as np

# 1. Carregamento e criação de estrutura tabular
dados = {
    'Empresa': ['StartupA', 'StartupB', 'StartupC'],
    'Data_Adesao': ['2021-01-15', '2021-06-20', '2022-03-10'],
    'Valor_USD': [1.5, None, 3.2]
}
df = pd.DataFrame(dados)

# 2. Ajuste de tipo para datetime
df['Data_Adesao'] = pd.to_datetime(df['Data_Adesao'])

# 3. Tratamento de valores ausentes por imputação de média
media_valor = df['Valor_USD'].mean()
df['Valor_USD'] = df['Valor_USD'].fillna(media_valor)

# 4. Inspeção do resultado
print(df.info())
print(df)
```

---

**Diferenciação: Conteúdo das Fontes vs. Recomendações Práticas**

- **Diretamente nas fontes:** O encadeamento de funções para carregar (`read_csv`), inspecionar (`head`, `info`, `describe`), converter tipos (`to_datetime`, `astype`), tratar nulos (`fillna`), filtrar outliers e calcular correlações (`corr`)1more_horiz.
- **Recomendação prática de engenharia:** Ao trabalhar com scripts de automação complexos no pandas, prefira utilizar operações vetorizadas e encadeamento de métodos (*method chaining*) com `.assign()` ou `.pipe()`. Isso evita a criação indevida de cópias temporárias na memória RAM e previne avisos do tipo `SettingWithCopyWarning`.

---

⚠️ **Alertas de Qualidade, Reprodutibilidade e Privacidade**

1. **Qualidade:** Preencher dados faltantes no pandas usando estatísticas simples (como a média) altera a variância do conjunto original. Avalie se a alteração afeta a distribuição das variáveis2425.
2. **Reprodutibilidade:** Evite alterar os arquivos CSV diretamente em editores manuais. Mantenha todas as operações de limpeza registradas exclusivamente via código no pandas para permitir a auditoria por outros analistas524.
3. **Privacidade:** Antes de exportar DataFrames processados para arquivos CSV ou relatórios HTML, certifique-se de descartar ou mascarar colunas que contenham dados sensíveis.

---

💡 Se quiser, podemos gerar uma **matriz de correlação visual** combinando o pandas com o seaborn para analisar as relações numéricas da sua base!

## Pergunta 5

**Pergunta:** O que pode ser automatizado com Python em tarefas envolvendo arquivos, planilhas, documentos e relatórios? Responda somente com base nas fontes e cite os capítulos ou trechos utilizados.

**Resposta conferida:**

Com base nas fontes adicionadas ao seu caderno, o Python permite transformar rotinas manuais e repetitivas em rotinas programáticas que executam em minutos o que levaria horas para ser feito manualmente1.

---

**1. O que pode ser automatizado (segundo as fontes)**

**A. Organização e Manipulação de Arquivos do Sistema**

- **Aplicações:** Copiar, mover, renomear, organizar e compactar arquivos e pastas no computador, além de pesquisar, ler e escrever dados diretamente em arquivos de texto1more_horiz.
- **Fontes e Capítulos:** *Automate the Boring Stuff with Python* — **Capítulo 10** (*Reading and Writing Files*) e **Capítulo 11** (*Organizing Files*)3.

**B. Planilhas e Dados Tabulares (Excel, Google Sheets, CSV, JSON e XML)**

- **Aplicações:** Localizar, extrair, modificar e atualizar automaticamente centenas de células em planilhas, manipular arquivos do Microsoft Excel, atualizar dados no Google Sheets e processar arquivos estruturados em formatos CSV, JSON e XML1more_horiz.
- **Fontes e Capítulos:** *Automate the Boring Stuff with Python* — **Capítulo 14** (*Excel Spreadsheets*), **Capítulo 15** (*Google Sheets*) e **Capítulo 18** (*CSV, JSON, and XML Files*)3.

**C. Documentos de Texto e PDFs (Word e PDF)**

- **Aplicações:** Extrair textos de documentos do Microsoft Word e de arquivos PDF, além de realizar a divisão (*splitting*) e a fusão (*merging*) automatizada de arquivos PDF23.
- **Fontes e Capítulos:** *Automate the Boring Stuff with Python* — **Capítulo 17** (*PDF and Word Documents*)3.

**D. Relatórios de Análise Exploratória de Dados (EDA Automatizada)**

- **Aplicações:** Processar bases de dados brutos e gerar relatórios executivos e estatísticos interativos em formato HTML (utilizando bibliotecas como `ydata-profiling`). O relatório gerado consolida automaticamente resumos estatísticos, contagem de nulos, distribuições de variáveis e matrizes de correlação4more_horiz.
- **Fontes e Seções:** *A Practical Guide to Introduce Exploratory Data Analysis with Python* — **Seção 3** (*Automated Exploratory Data Analysis*) e **Seção 3.1** (*Experiment*)4more_horiz.

**E. Envio de Notificações e Comunicação**

- **Aplicações:** Gerenciar a caixa de entrada de e-mails, cancelar inscrições em listas e disparar notificações automatizadas por e-mail ou mensagens de texto23.
- **Fontes e Capítulos:** *Automate the Boring Stuff with Python* — **Capítulo 20** (*Sending Email, Texts, and Push Notifications*)3.

---

**2. Exemplo Pequeno e Reproduzível**

O código abaixo demonstra a automação da leitura de dados e a geração de um relatório interativo completo em formato HTML, conforme documentado no guia de EDA7:

```
import pandas as pd
from ydata_profiling import ProfileReport

# 1. Leitura automatizada de dados tabulares via URL
url_dados = 'https://datosabiertos.jcyl.es/web/jcyl/risp/es/medio-ambiente/calidad_aire_historico/1284212629698.csv'
df = pd.read_csv(url_dados, sep=';')

# 2. Automação do relatório interativo de análise de dados
relatorio = ProfileReport(df, title='Relatório Automático de Dados')

# 3. Exportação do relatório para um arquivo HTML
relatorio.to_file('relatorio_qualidade_dados.html')
```

---

**3. Fontes e Trechos Utilizados**

1. **Automate the Boring Stuff with Python (Al Sweigart)**
   - **Seção de Apresentação:** Descrição das tarefas automatizáveis12.
   - **Sumário do Livro:** **Capítulo 10** (*Reading and Writing Files*), **Capítulo 11** (*Organizing Files*), **Capítulo 14** (*Excel Spreadsheets*), **Capítulo 15** (*Google Sheets*), **Capítulo 17** (*PDF and Word Documents*), **Capítulo 18** (*CSV, JSON, and XML Files*) e **Capítulo 20** (*Sending Email, Texts, and Push Notifications*)3.
2. **A Practical Guide to Introduce Exploratory Data Analysis with Python**
   - **Seção 3:** *Automated Exploratory Data Analysis*45.
   - **Seção 3.1:** *Experiment* (código e explicação do uso da biblioteca `ydata-profiling` para relatórios HTML)67.

---

**4. Diferenciação: Conteúdo das Fontes vs. Recomendação Prática**

- **Diretamente nas fontes:** A descrição das operações de automação em arquivos locais, planilhas Excel/Google Sheets, documentos PDF e Word, envio de e-mails, e a geração automatizada de relatórios estatísticos HTML usando a classe `ProfileReport` do `ydata-profiling`2more_horiz.
- **Recomendação Prática:** Em ambientes corporativos de automação, recomenda-se agendar a execução periódica dos scripts usando agendadores de tarefas (como o Cron no Linux ou o Agendador de Tarefas no Windows) e armazenar senhas de e-mail e chaves de acesso em variáveis de ambiente, nunca diretamente no código-fonte.

---

⚠️ **Alertas de Qualidade, Reprodutibilidade e Privacidade**

1. **Qualidade:** Embora a automação de relatórios acelere a visualização preliminar, as fontes reforçam que ferramentas automáticas não substituem o diagnóstico crítico e a interpretação contextual do analista sobre a qualidade dos dados8.
2. **Reprodutibilidade:** Garanta que os caminhos de arquivos e chamadas de dados estejam estruturados no script para que o fluxo de automação possa ser reexecutado sem intervenções manuais910.
3. **Privacidade e Segurança:** Ao automatizar o envio de relatórios em HTML ou e-mails contendo anexos, verifique previamente se as planilhas processadas não contêm dados pessoais sensíveis ou informações protegidas.

---

🔔 Deseja que eu elabore um **script em Python focado na automação e organização de arquivos e planilhas** baseado nos capítulos do *Automate the Boring Stuff*?

## Pergunta 6

**Pergunta:** Como escolher visualizações para comunicar os resultados de uma análise exploratória? Explique quando utilizar gráficos de distribuição, evolução temporal, comparação e relação entre variáveis, citando as fontes.

**Resposta conferida:**

A escolha das visualizações em uma Análise Exploratória de Dados (EDA) deve ser orientada pela **natureza da variável** (numérica contínua, categórica ou temporal) e pelo **objetivo da comunicação** (entender o formato dos dados, identificar tendências, comparar grupos ou examinar associações)12.

Abaixo, cada tipo de gráfico é explicado com base no fluxo e nas recomendações documentadas nas fontes do seu caderno:

---

**1. Quando Utilizar Cada Tipo de Gráfico**

**A. Gráficos de Distribuição (Histogramas e Boxplots)**

- **Quando utilizar:** Para compreender a forma, a tendência central, a variabilidade, a assimetria e a presenção de valores atípicos (*outliers*) em variáveis numéricas contínuas3more_horiz.
- **Aplicações e Diferenças segundo as Fontes:**
  - **Histograma:** Agrupa variáveis numéricas em intervalos (*bins*) para revelar se a distribuição é simétrica, se possui assimetria positiva (cauda longa à direita, típica de poluentes ou variáveis financeiras) ou se é multimodal3more_horiz.
  - **Boxplot (Gráfico de Caixa e Bigotes):** Exibe a dispersão com base nos quartis (Q1, Mediana, Q3) e destaca graficamente os *outliers* que ultrapassam os limites de Q1 - 1.5 \times IQR e Q3 + 1.5 \times IQR57.

**B. Evolução Temporal (Gráficos de Linha)**

- **Quando utilizar:** Para acompanhar o comportamento de variáveis contínuas ao longo de datas ou intervalos de tempo sequenciais18.
- **Aplicações segundo as Fontes:** Permitem identificar tendências de crescimento/queda, variações sazonais e ciclos temporais que ocorrem em séries históricas (como dados meteorológicos ou registros diários de medições)18.

**C. Comparação entre Categorias (Gráficos de Barras)**

- **Quando utilizar:** Para comparar frequências, contagens ou percentuais entre categorias discretas e qualitativas19.
- **Aplicações segundo as Fontes:** Em variáveis categóricas, os gráficos de barras revelam a distribuição de frequências entre diferentes classes e auxiliam na identificação de categorias atípicas ou incorretas (como uma cidade/província que não pertence à região analisada)9more_horiz.

**D. Relação e Correlação entre Variáveis (Mapas de Calor e Dispersão)**

- **Quando utilizar:** Para avaliar a força, a direção e o padrão de associação entre duas ou mais variáveis numéricas1213.
- **Aplicações segundo as Fontes:**
  - **Mapa de Calor (Heatmap) de Correlação:** Utiliza códigos de cores para resumir numericamente a matriz de coeficientes de Pearson (r) entre múltiplas variáveis simultaneamente, permitindo identificar redundâncias e dependências1214.
  - **Gráfico de Dispersão (Scatterplot):** Recomendado para examinar a relação bivariada direta e detectar padrões não lineares ou agrupamentos não capturados apenas pelo coeficiente de correlação1315.
  - **Heatmap de Diagnóstico:** Também é utilizado para visualizar graficamente os pontos onde ocorrem valores ausentes (`NaN`) no DataFrame1617.

---

**2. Exemplo Pequeno e Reproduzível**

O código abaixo ilustra a criação de três visualizações essenciais (distribuição, comparação e correlação) utilizando `matplotlib` e `seaborn`:

```
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns

# Base hipotética de exemplo
dados = {
    'Setor': ['Tecnologia', 'Financeiro', 'Tecnologia', 'Saúde', 'Financeiro'],
    'Valor_Mercado': [12.5, 8.0, 15.0, 3.2, 9.5],
    'Receita': [5.0, 3.5, 6.2, 1.1, 4.0]
}
df = pd.DataFrame(dados)

# 1. Gráfico de Distribuição (Histograma)
plt.figure(figsize=(4, 3))
plt.hist(df['Valor_Mercado'], bins=5, edgecolor='black')
plt.title('Distribuição do Valor de Mercado')
plt.show()

# 2. Gráfico de Comparação Categórica (Barras)
plt.figure(figsize=(4, 3))
sns.barplot(x=df['Setor'].value_counts().index, y=df['Setor'].value_counts().values)
plt.title('Frequência por Setor')
plt.show()

# 3. Gráfico de Relação (Heatmap de Correlação)
plt.figure(figsize=(4, 3))
sns.heatmap(df.select_dtypes(include=['number']).corr(), annot=True, cmap='coolwarm')
plt.title('Matriz de Correlação')
plt.show()
```

---

**3. Fontes Utilizadas e Seções Relevantes**

1. **A Practical Guide to Introduce Exploratory Data Analysis with Python**
   - **Seção 2.1.1:** *EXPERIMENT* (Discussão sobre a importância da visualização gráfica, uso de histogramas e análise de distribuições como a do NO_2)1more_horiz.
   - **Seção 2.4.1.1:** *CONTINUOUS VARIABLES* (Uso de boxplots e IQR para distribuição e identificação de outliers)57.
   - **Seção 2.4.1.2:** *CATEGORICAL VARIABLES* (Uso de gráficos de barras para contagem de frequências categóricas)918.
   - **Seção 2.5 e 2.5.1:** *CORRELATION ANALYSIS BETWEEN VARIABLES / EXPERIMENT* (Utilização de mapas de calor e scatterplots para análise bivariada e multivariada)12more_horiz.
2. **Python para análise de dados - Projeto Prático: Case Unicórnios**
   - **Trechos de Código/Análise:** Uso de `sns.heatmap(base.isna())` para a representação visual da distribuição de valores nulos na base1617.
3. **Getting started tutorials — pandas documentation**
   - **Tutorial 04:** *"How do I create plots in pandas?"* (Integração do pandas com bibliotecas de plotagem)1920.

---

**4. Diferenciação: Fontes vs. Recomendações Práticas**

- **Diretamente nas fontes:** A indicação técnica de cada gráfico para a fase de exploração de dados (ex.: histogramas para checar assimetria, boxplots para limites de IQR, barras para categorias únicas e heatmaps para coeficientes r)1more_horiz.
- **Recomendação Prática de Comunicação:** Na fase final de comunicação para públicos executivos (em vez da exploração interna), simplifique os gráficos: adicione títulos que explicem a conclusão principal em linguagem de negócios (ex.: *"60% das startups concentram-se no setor de tecnologia"*) em vez de apenas nomear as variáveis nos eixos.

---

⚠️ **Alertas de Qualidade, Reprodutibilidade e Privacidade**

1. **Qualidade:** Escalas cortadas no eixo Y ou a escolha de intervalos (*bins*) muito largos no histograma podem distorcer visualmente a percepção da variabilidade real dos dados.
2. **Reprodutibilidade:** Sempre configure a geração de gráficos por meio de scripts reproduzíveis em vez de ajustes manuais no ambiente gráfico, permitindo que a imagem seja atualizada automaticamente caso novos dados sejam adicionados.
3. **Privacidade:** Ao plotar gráficos de dispersão (*scatterplots*) individuais com coordenadas geográficas ou medições sensíveis, certifique-se de que observações individuais não revelem informações pessoalmente identificáveis.

---

📊 Gostaria de gerar um relatório estatístico completo em HTML usando a biblioteca de visualização automatizada `ydata-profiling`?

## Evidências do notebook

O arquivo [`evidencias/perguntas-e-respostas.md`](evidencias/perguntas-e-respostas.md) contém a transcrição organizada das perguntas acima e suas fontes. Para atender integralmente ao critério visual da plataforma, adicione nessa pasta capturas reais do seu NotebookLM mostrando pelo menos:

- a pergunta e a resposta;
- as citações ou referências exibidas pelo notebook;
- a abertura de uma citação apontando para a fonte correspondente.

## Materiais gerados

- [`materiais/mapa-mental-notebooklm.png`](materiais/mapa-mental-notebooklm.png): visão geral do fluxo de análise exploratória e automação.
- [`materiais/guia-de-estudos.md`](materiais/guia-de-estudos.md): roteiro de revisão com conceitos, prática e checklist.
- [`materiais/Slides_AEA_Python.pdf`](materiais/Slides_AEA_Python.pdf): versão em PDF do roteiro de slides.
- [`fontes.md`](fontes.md): lista completa das fontes, formato e justificativa de seleção.

## Como reproduzir o estudo

1. Abra o notebook compartilhado e confirme que todas as fontes estão acessíveis.
2. Faça as seis perguntas deste README, uma por vez.
3. Abra as citações sugeridas e confira se elas realmente sustentam cada resposta.
4. No Estúdio, gere um mapa mental, um guia de estudos e um resumo em slides.
5. Baixe os materiais permitidos e coloque-os em `materiais/`.
6. Faça capturas do chat com as citações e coloque-as em `evidencias/`.
7. Revise os links e publique o repositório como público.

## 

## Referências

[1]: https://docs.python.org/3/tutorial/index.html "The Python Tutorial — Python Documentation"
[2]: https://pandas.pydata.org/docs/getting_started/intro_tutorials/ "Getting started tutorials — pandas documentation"
[3]: https://automatetheboringstuff.com/ "Automate the Boring Stuff with Python — Al Sweigart"
[4]: https://datos.gob.es/sites/default/files/doc/file/guide_eda_python.pdf "A Practical Guide to Introduce Exploratory Data Analysis with Python"
[5]: https://www.youtube.com/watch?v=06FqGFRd4Ck "Python para análise de dados — Projeto Prático: Case Unicórnios"
