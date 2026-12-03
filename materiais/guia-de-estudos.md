### **Introdução**

Você sabia que a fase de Análise Exploratória de Dados (EDA), embora muitas vezes negligenciada em processos de reuso de dados, é o passo crítico que assegura a validade, a consistência e a robustez de qualquer análise estatística ou modelo preditivo posterior?

A seguir, confira os objetivos de aprendizagem estabelecidos para este guia prático:

- **Compreender** a sequência prioritária do fluxo de Análise Exploratória de Dados (EDA).
- **Executar** a inspeção estrutural de datasets, verificação de tipos e diagnóstico estatístico inicial com a biblioteca `pandas`.
- **Aplicar** técnicas de detecção e tratamento de valores ausentes e *outliers* utilizando amplitude interquartil (IQR) e imputação.
- **Analisar** a correlação entre variáveis numéricas por meio de matrizes estatísticas e mapas de calor.
- **Implementar** soluções de automação exploratória com `ydata-profiling` e rotinas em Python.

O Fluxo de Análise Exploratória de Dados (EDA) e Inspeção Inicial com Pandas

A Análise Exploratória de Dados (EDA) representa uma etapa fundamental anterior a qualquer análise estatística avançada. O fluxo de análise recomendado prioriza uma sequência lógica e bem definida: entender o contexto do problema, inspecionar a estrutura dos dados, verificar tipos de variáveis e valores ausentes, tratar problemas identificados, analisar relações entre variáveis, visualizar resultados e comunicar as conclusões obtidas.

Na primeira fase de inspeção, utilizamos a biblioteca `pandas` para obter um diagnóstico geral da tabela de dados. As funções essenciais para este primeiro reconhecimento incluem:

- `df.head()`: exibe as primeiras linhas do DataFrame para inspeção visual rápida.
- `df.info()`: apresenta a estrutura interna, indicando os tipos de dados atribuídos, a contagem de valores não nulos e o consumo de memória.
- `df.describe()`: gera um resumo estatístico das variáveis numéricas (incluindo média, desvio padrão, mínimo, quartis e máximo).
- `df.shape`: retorna o total de linhas e colunas do dataset.

Confira um exemplo mínimo e reproduzível de inspeção inicial:

```
import pandas as pd

# Carregar o dataset diretamente da fonte aberta
url = 'https://datosabiertos.jcyl.es/web/jcyl/risp/es/medio-ambiente/calidad_aire_historico/1284212629698.csv'
calidad_aire = pd.read_csv(url, sep=';')

# 1. Visualizar as primeiras linhas
print(calidad_aire.head(2))

# 2. Verificar a estrutura e tipos das colunas
print(calidad_aire.info())

# 3. Exibir resumo estatístico numérico
print(calidad_aire.describe())
```

**Fonte utilizada:** "A Practical Guide to Introduce Exploratory Data Analysis with Python" (Seções 1, 2.1 e 2.1.1) e "Python para análise de dados - #47 Projeto Prático - Case Unicórnios 01".

**Diferenciação:** O uso dos métodos `head()`, `info()` e `describe()` do `pandas` está descrito diretamente nas fontes como padrão de inspeção tabular. A recomendação prática de executar a inspeção imediatamente após a carga serve para evitar o processamento cego de dados corrompidos.

**Alerta de Qualidade e Reprodutibilidade:** Carregar dados via URLs diretas promove a reprodutibilidade da análise, contudo convém tratar exceções de rede e armazenar cópias locais caso o servidor externo sofra indisponibilidade ou alterações de estrutura.

stacked_bar_chart

Opção recomendada · Infográfico

### Estrutura e Fluxo de Inspeção Inicial de Dados

Infográfico detalhando o fluxo sequencial da Análise Exploratória de Dados (EDA) e os comandos essenciais da biblioteca pandas para a inspeção estrutural de conjuntos de dados.

Adicionar

close

Ajuste de Tipos de Variáveis e Tratamento de Valores Ausentes

Garantir a correta codificação do tipo de cada variável é essencial para manter a integridade analítica. Variáveis temporais (como datas) exigem conversão para o tipo `datetime` a fim de permitir cálculos de intervalo e sazonalidade. Variáveis qualitativas com um conjunto finito de categorias devem ser convertidas para o tipo `category`, otimizando a memória e habilitando operações de agrupamento eficientes.

Em relação aos valores ausentes (`NaN` ou *Not a Number*), sua presença sem tratamento adequado pode introduzir viés ou falhas nos modelos estatísticos. O diagnóstico é feito com as funções `isna().sum()` (para contagem) e `isna().mean()` (para percentual de ausência).

Para o tratamento de dados faltantes, as principais abordagens incluem:

- **Eliminação de colunas:** recomendada quando a variável apresenta um percentual excessivo de dados ausentes (por exemplo, acima de 50%).
- **Imputação por estatística descritiva:** substituição dos valores ausentes pela média (em distribuições simétricas) ou mediana (na presença de assimetria ou *outliers*).
- **Preenchimento por valores adjacentes:** métodos de imputação para frente (*forward*) ou para trás (*backward*), úteis em séries temporais.

Exemplo prático de ajuste de tipos e tratamento de nulos:

```
import pandas as pd
import numpy as np

# Ajustar tipos de dados
calidad_aire['Fecha'] = pd.to_datetime(calidad_aire['Fecha'], errors='coerce')
calidad_aire['Provincia'] = calidad_aire['Provincia'].astype('category')

# Identificar percentual de ausentes por coluna
print(calidad_aire.isna().mean().round(2))

# Eliminar colunas com mais de 50% de valores ausentes
calidad_aire_filtrado = calidad_aire.loc[:, calidad_aire.isna().mean() < 0.5]

# Preencher ausentes das colunas numéricas restantes com a média
cols_num = calidad_aire_filtrado.select_dtypes(include=[np.number]).columns
calidad_aire_filtrado[cols_num] = calidad_aire_filtrado[cols_num].fillna(calidad_aire_filtrado[cols_num].mean())
```

**Fonte utilizada:** "A Practical Guide to Introduce Exploratory Data Analysis with Python" (Seções 2.2, 2.2.1, 2.3, 2.3.1 e 2.3.2).

**Diferenciação:** Conforme explicitado na fonte, no conjunto de dados de qualidade do ar de Castilla y León foram identificados 1.163.037 valores ausentes (20% do total de observações), sendo que as variáveis CO e PM25 apresentavam 77% e 88% de dados faltantes, respectivamente, justificando sua remoção no experimento demonstrativo. A ressalva prática é que a imputação por média simples é uma técnica simplificada; em cenários complexos de dados ambientais, deve-se considerar a correlação espacial e temporal.

**Alerta de Privacidade e Rastreabilidade:** Qualquer decisão tomada na etapa de tratamento de nulos deve ser devidamente documentada para garantir a rastreabilidade do processo. Ao manusear dados contendo informações sensíveis ou pessoais, assegure o anonimato dos registros antes de publicar a base.

cards_star

Opção recomendada · Cartões de estudo

### Cartões de Memorização: Tipagem e Valores Ausentes

Conjunto de flashcards cobrindo conceitos de conversão de tipos no pandas, identificação de valores ausentes e estratégias de imputação estatística.

Adicionar

close

Detecção de Outliers e Análise de Correlação

Um *outlier* (ou valor atípico) é uma observação que se afasta significativamente do padrão geral dos dados. Em variáveis contínuas numéricas, a identificação é frequentemente realizada por meio do gráfico de caixas e bigotes (*box plot*) e pelo método da Amplitude Interquartil ($IQR = Q3 - Q1$).

Os limites de detecção do *box plot* são estabelecidos pelas fórmulas:

- **Limite Inferior:** $Q1 - 1,5 \times IQR$
- **Limite Superior:** $Q3 + 1,5 \times IQR$

Valores fora desse intervalo são sinalizados como potenciais *outliers*. Para variáveis categóricas, o diagnóstico de anomalias (como nomes incorretos ou categorias fora do escopo) é feito por gráficos de barra de frequência.

Após o saneamento básico dos dados, realiza-se a **análise de correlação**, que mede a força e a direção da relação linear entre variáveis numéricas por meio do coeficiente de correlação de Pearson ($r$), variando de $-1$ (correlação negativa perfeita) a $+1$ (correlação positiva perfeita), com $0$ indicando ausência de relação linear.

Demonstração prática de detecção de *outliers* e mapa de calor de correlação:

```
import matplotlib.pyplot as plt
import seaborn as sns
import numpy as np

# 1. Cálculo de quartis e limite de outliers para a variável O3
Q1 = calidad_aire['O3 (ug/m3)'].quantile(0.25)
Q3 = calidad_aire['O3 (ug/m3)'].quantile(0.75)
IQR = Q3 - Q1
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

# Filtrar dados sem os outliers da variável O3
calidad_aire_NoOut = calidad_aire[
    (calidad_aire['O3 (ug/m3)'] >= lower_bound) & 
    (calidad_aire['O3 (ug/m3)'] <= upper_bound)
]

# 2. Matriz de correlação e visualização com Mapa de Calor (Heatmap)
num_vars = calidad_aire_NoOut.select_dtypes(include=[np.number])
correlacion = num_vars.corr()

plt.figure(figsize=(8, 6))
sns.heatmap(correlacion, annot=True, cmap='coolwarm', center=0, square=True)
plt.title('Matriz de Correlación entre Variables')
plt.show()
```

**Fonte utilizada:** "A Practical Guide to Introduce Exploratory Data Analysis with Python" (Seções 2.4, 2.4.1, 2.4.2 e 2.5).

**Diferenciação:** De acordo com o documento, a análise do poluente O3 revelou 91.163 observações atípicas acima do limite superior. Na correlação, observou-se forte associação positiva entre NO e NO2 ($r = 0,73$). A diretriz prática fundamental é ressaltar que **correlação não implica causalidade**; duas variáveis correlacionadas não possuem necessariamente uma relação direta de causa e efeito.

**Alerta de Qualidade:** Descartar *outliers* sem justificativa técnica ou de domínio pode eliminar episódios reais relevantes (como picos legítimos de poluição atmosférica).

flowchart

Opção recomendada · Mapa mental

### Mapeamento Mental: Outliers e Correlação em EDA

Diagrama ramificado conectando as métricas do método IQR (quartis e limites) com as táticas de análise de correlação estatística e representação em mapas de calor.

Adicionar

close

Automação da Análise de Dados e Relatórios Automáticos

Conforme conjuntos de dados crescem em volume e complexidade, a automação de tarefas rotineiras de manipulação de arquivos e análise exploratória torna-se um diferencial indispensável de produtividade. Escrever programas para processar arquivos e gerar resumos reduz drasticamente o trabalho manual repetitivo.

No ecossistema Python, ferramentas de **AED Automatizado** (como a biblioteca `ydata-profiling`) permitem gerar relatórios interativos completos em formato HTML com poucas linhas de código. Esses relatórios incluem estatísticas univariadas, análise bivariada de correlações, diagnóstico automático de valores nulos e detecção gráfica de anomalias.

Confira como gerar um relatório automático com `ydata-profiling`:

```
# Instalação dos pacotes necessários (em ambiente Jupyter/Colab)
# !pip install ydata-profiling

from ydata_profiling import ProfileReport

# Criar e salvar o relatório de análise exploratória automática
profile = ProfileReport(calidad_aire_original, title="AED Automático de Qualidade do Ar")
profile.to_file("reporte_calidad_aire.html")
```

**Fonte utilizada:** "Automate the Boring Stuff with Python" (Introdução e Visão Geral) e "A Practical Guide to Introduce Exploratory Data Analysis with Python" (Seções 3 e 3.1).

**Diferenciação:** A automação via `ydata-profiling` entrega rapidamente estatísticas globais e alertas sobre a base (como indicado na Figura 18 da fonte). No entanto, a recomendação prática enfatiza que a automação não substitui o julgamento crítico do cientista de dados, sendo fundamental interpretar os relatórios à luz do contexto específico do problema.

**Alerta de Desempenho:** A geração de relatórios automáticos em bases extremamente volumosas pode consumir grandes quantidades de memória RAM. Recomenda-se realizar uma amostragem ou pré-filtragem dos dados em computadores de menor capacidade.

tablet

Opção recomendada · Apresentação de slides

### Apresentação: Automação de Tarefas e Profiling de Dados

Apresentação estruturada demonstrando os conceitos de automação de tarefas em Python e a utilização da biblioteca YData Profiling para geração de relatórios de dados.

Adicionar

close

Glossário e Perguntas de Revisão

Para consolidar os aprendizados adquiridos neste guia, consulte o glossário de termos centrais e responda às perguntas de revisão baseadas nas fontes estudadas.

Glossário de Termos

- **EDA / AED (Exploratory Data Analysis / Análise Exploratória de Dados):** Fase preliminar crítica para compreender a estrutura, distribuições e inter-relações dos dados antes de aplicar modelos formais.
- **DataFrame:** Estrutura tabular bidimensional da biblioteca `pandas`, composta por linhas e colunas rotuladas.
- **Outlier:** Observação atípica que apresenta desvio significativo em relação ao padrão das demais observações.
- **Amplitude Interquartil (IQR):** Intervalo estatístico calculado por $Q3 - Q1$, correspondente aos 50% centrais da distribuição de dados.
- **Heatmap (Mapa de Calor):** Representação gráfica visual que utiliza variações de cores para indicar a intensidade de valores numa matriz (como coeficientes de correlação ou presença de nulos).
- **YData Profiling:** Biblioteca Python voltada à geração automatizada de relatórios estatísticos e visuais interativos de profiling de dados.
- **Unicórnio:** Termo do ecossistema de startups que designa empresas inovadoras que atingiram um valor de mercado de 1 bilhão de dólares (ou reais, a depender da moeda do estudo).

Perguntas e Respostas de Revisão

**Pergunta 1:** Qual é a função das rotinas `df.info()` e `df.describe()` na fase de inspeção inicial? **Resposta 1:** A função `df.info()` fornece um diagnóstico estrutural (tipos de dados, contagem de valores não nulos e uso de memória), enquanto `df.describe()` apresenta o resumo estatístico descritivo (média, desvio padrão, mínimo, quartis e máximo) das variáveis numéricas (*Fonte: "A Practical Guide to Introduce Exploratory Data Analysis with Python", Seção 2.1.1*).

**Pergunta 2:** Como são determinados os limites inferior e superior para sinalização de *outliers* pelo método IQR? **Resposta 2:** O limite inferior é calculado por $Q1 - 1,5 \times IQR$ e o limite superior por $Q3 + 1,5 \times IQR$, onde $IQR = Q3 - Q1$ (*Fonte: "A Practical Guide to Introduce Exploratory Data Analysis with Python", Seção 2.4.1.1*).

**Pergunta 3:** Por que variáveis de data devem ser convertidas explicitamente para o tipo `datetime` no `pandas`? **Resposta 3:** A conversão habilita funcionalidades avançadas de séries temporais, como cálculos de duração, agrupamentos por período e análise de sazonalidade, superando as limitações do tipo genérico `object` (*Fonte: "A Practical Guide to Introduce Exploratory Data Analysis with Python", Seção 2.2.1*).

**Pergunta 4:** O que significa um coeficiente de correlação de Pearson de $+0,73$ entre as variáveis NO e NO2? **Resposta 4:** Indica uma relação linear positiva de força considerável, significando que aumentos nas concentrações de NO acompanham aumentos em NO2 (*Fonte: "A Practical Guide to Introduce Exploratory Data Analysis with Python", Seção 2.5.1*).

cards_star

Opção recomendada · Cartões de estudo

### Flashcards de Revisão Geral

Cartões de estudo interativos contendo os principais termos do glossário e perguntas de fixação para revisão rápida dos conteúdos abordados.

Adicionar

close

Sumário

A Análise Exploratória de Dados (EDA) integrada à automação em Python constitui a espinha dorsal do trabalho rigoroso com dados, permitindo diagnosticar problemas estruturais, tratar inconsistências e extrair insights confiáveis antes de qualquer modelagem preditiva.

**Principais Pontos de Aprendizado:**

- **O fluxo estruturado de EDA** demanda uma sequência que vai da inspeção básica e tratamento de dados até a análise visual e comunicação dos achados.
- **Inspeção eficaz:** O uso combinado de `head()`, `info()`, `describe()` e `isna()` permite mapear rapidamente o estado de saúde do dataset.
- **Tipagem adequada:** Converter dados para `datetime` e `category` é indispensável para garantir a precisão e a eficiência computacional.
- **Tratamento consciente:** *Outliers* (via IQR) e valores ausentes devem ser analisados sob o contexto do problema antes de qualquer remoção ou substituição.
- **Automação estratégica:** O uso de scripts Python e ferramentas como `ydata-profiling` agiliza o processo exploratório sem eliminar a necessidade da análise crítica humana.

quiz

Opção recomendada · Teste

### Quiz de Compreensão Geral: EDA e Automação com Python

Questionário prático para avaliar a assimilação dos conceitos de inspeção de dados, limpeza de nulos, detecção de outliers, correlação e automação.

Adicionar
