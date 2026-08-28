<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🤖 Machine Learning Aplicado — Preparação do Google Colab</h1><h2>📚 Sobre esta Wiki</h2><p>Este material apresenta, passo a passo, a preparação de um ambiente no <strong>Google Colab</strong> para desenvolver um primeiro projeto de <strong>Machine Learning utilizando Python</strong>.</p><p>O objetivo é compreender o fluxo básico de um projeto de Machine Learning:</p><p><strong>Dados → Preparação → Treinamento → Previsão → Avaliação</strong></p>

<p>O exemplo utilizado será baseado em dados fictícios de clientes, buscando prever se um cliente realizará ou não uma compra.</p><hr><h1>1. 🎯 Objetivos</h1><p>Ao finalizar esta atividade, o estudante deverá ser capaz de:</p><ul><li><p>Utilizar o Google Colab;</p></li><li><p>Importar bibliotecas de Python;</p></li><li><p>Criar e manipular um DataFrame com Pandas;</p></li><li><p>Separar características (<code inline="">X</code>) e variável-alvo (<code inline="">y</code>);</p></li><li><p>Dividir os dados em treinamento e teste;</p></li><li><p>Padronizar os dados;</p></li><li><p>Criar um modelo de Machine Learning;</p></li><li><p>Treinar um modelo de classificação;</p></li><li><p>Realizar previsões;</p></li><li><p>Avaliar o desempenho do modelo utilizando acurácia.</p></li></ul><hr><h1>2. 🛠️ Ferramentas utilizadas</h1><p>Neste projeto serão utilizadas:</p><ul><li><p><strong>Google Colab</strong> — ambiente para executar Python no navegador;</p></li><li><p><strong>Python</strong> — linguagem de programação;</p></li><li><p><strong>Pandas</strong> — manipulação e análise de dados;</p></li><li><p><strong>Scikit-learn</strong> — criação e avaliação de modelos de Machine Learning.</p></li></ul><p>Não é necessário instalar Python ou as bibliotecas no computador.</p><hr><h1>3. 🌐 Abrindo o Google Colab</h1><p>Acesse:</p><p><a href="https://colab.research.google.com/">https://colab.research.google.com/</a></p><p>Entre com sua conta Google.</p><p>Em seguida:</p><p><strong>Arquivo → Novo notebook</strong></p><p>Será aberto um novo ambiente para programação.</p><p>O arquivo poderá ser renomeado no canto superior esquerdo.</p><p>Sugestão de nome:</p><pre><code class="language-text">Machine_Learning_Aplicado_01
</code></pre><hr><h1>4. 🧩 Entendendo as células do Colab</h1><p>O Google Colab funciona utilizando células.</p><p>Existem principalmente dois tipos:</p><ul><li><p><strong>Código</strong> — utilizada para executar Python;</p></li><li><p><strong>Texto</strong> — utilizada para escrever explicações, títulos e observações.</p></li></ul><p>Para adicionar uma célula de código:</p><p><strong>+ Código</strong></p><p>Para adicionar uma célula de texto:</p><p><strong>+ Texto</strong></p><p>Para executar uma célula de código, clique no botão ▶️ ou pressione:</p><pre><code class="language-text">Shift + Enter
</code></pre><hr><h1>5. 📦 Importando as bibliotecas</h1><p>Na primeira célula de código, vamos importar as ferramentas necessárias:</p><pre><code class="language-python">import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score
</code></pre><h2>O que estamos importando?</h2><h3>Pandas</h3><pre><code class="language-python">import pandas as pd
</code></pre><p>O Pandas será utilizado para trabalhar com tabelas e dados.</p><p>Usaremos a abreviação:</p><pre><code class="language-text">pd
</code></pre><hr><h3>train_test_split</h3><pre><code class="language-python">from sklearn.model_selection import train_test_split
</code></pre><p>Será utilizada para dividir os dados em:</p><ul><li><p>treinamento;</p></li><li><p>teste.</p></li></ul><hr><h3>StandardScaler</h3><pre><code class="language-python">from sklearn.preprocessing import StandardScaler
</code></pre><p>Será utilizado para padronizar os dados.</p><hr><h3>LogisticRegression</h3><pre><code class="language-python">from sklearn.linear_model import LogisticRegression
</code></pre><p>Será utilizado para criar nosso primeiro modelo de classificação.</p><hr><h3>accuracy_score</h3><pre><code class="language-python">from sklearn.metrics import accuracy_score
</code></pre><p>Será utilizado para medir a acurácia do modelo.</p><hr><h1>6. 📊 Criando nosso conjunto de dados</h1><p>Para facilitar o aprendizado, vamos utilizar um pequeno conjunto de dados fictícios.</p><p>Crie uma nova célula e execute:</p><pre><code class="language-python">dados = {
    "idade": [22, 35, 41, 28, 52, 31, 45, 26, 38, 50],
    "renda": [1800, 4200, 5500, 2500, 7000, 3200, 6000, 2100, 4500, 6800],
    "compras_mensais": [2, 8, 10, 3, 12, 5, 9, 2, 7, 11],
    "tempo_cliente": [5, 24, 36, 8, 48, 18, 30, 6, 26, 42],
    "comprou": [0, 1, 1, 0, 1, 1, 1, 0, 1, 1]
}

df = pd.DataFrame(dados)
</code></pre><p>Aqui estamos criando uma tabela chamada:</p><pre><code class="language-python">df
</code></pre><hr><h1>7. 🔎 Visualizando os dados</h1><p>Para visualizar a tabela inteira:</p><pre><code class="language-python">df
</code></pre><p>Para visualizar apenas as primeiras linhas:</p><pre><code class="language-python">df.head()
</code></pre><p>Podemos também utilizar:</p><pre><code class="language-python">df.head(3)
</code></pre><p>Nesse caso, serão apresentadas somente as três primeiras linhas.</p><hr><h1>8. 📐 Conhecendo o tamanho dos dados</h1><p>Para descobrir quantas linhas e colunas existem:</p><pre><code class="language-python">df.shape
</code></pre><p>O resultado será:</p><pre><code class="language-text">(10, 5)
</code></pre><p>Isso significa:</p><pre><code class="language-text">10 linhas
5 colunas
</code></pre><hr><h1>9. 🏷️ Conhecendo as colunas</h1><p>Execute:</p><pre><code class="language-python">df.columns
</code></pre><p>Teremos:</p><pre><code class="language-text">idade
renda
compras_mensais
tempo_cliente
comprou
</code></pre><p>Podemos interpretar essas informações da seguinte forma:</p>
Coluna | Significado
-- | --
idade | Idade do cliente
renda | Renda do cliente
compras_mensais | Quantidade de compras mensais
tempo_cliente | Tempo como cliente
comprou | Indica se realizou a compra

<hr><h1>27. 🧪 Código completo</h1><p>Depois de compreender cada etapa, podemos reunir todo o processo em uma única célula:</p><pre><code class="language-python"># ==========================================
# MACHINE LEARNING APLICADO
# CLASSIFICAÇÃO COM REGRESSÃO LOGÍSTICA
# ==========================================

# 1. Importar bibliotecas
import pandas as pd

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score


# ==========================================
# 2. Criar os dados
# ==========================================

dados = {
    "idade": [22, 35, 41, 28, 52, 31, 45, 26, 38, 50],
    "renda": [1800, 4200, 5500, 2500, 7000, 3200, 6000, 2100, 4500, 6800],
    "compras_mensais": [2, 8, 10, 3, 12, 5, 9, 2, 7, 11],
    "tempo_cliente": [5, 24, 36, 8, 48, 18, 30, 6, 26, 42],
    "comprou": [0, 1, 1, 0, 1, 1, 1, 0, 1, 1]
}

df = pd.DataFrame(dados)


# ==========================================
# 3. Separar X e y
# ==========================================

X = df[[
    "idade",
    "renda",
    "compras_mensais",
    "tempo_cliente"
]]

y = df["comprou"]


# ==========================================
# 4. Separar treino e teste
# ==========================================

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42
)


# ==========================================
# 5. Padronizar os dados
# ==========================================

scaler = StandardScaler()

X_train_scaled = scaler.fit_transform(X_train)

X_test_scaled = scaler.transform(X_test)


# ==========================================
# 6. Criar o modelo
# ==========================================

modelo = LogisticRegression()


# ==========================================
# 7. Treinar
# ==========================================

modelo.fit(X_train_scaled, y_train)


# ==========================================
# 8. Fazer previsões
# ==========================================

previsoes = modelo.predict(X_test_scaled)


# ==========================================
# 9. Avaliar
# ==========================================

acuracia = accuracy_score(y_test, previsoes)


# ==========================================
# 10. Exibir resultados
# ==========================================

print("Valores reais:", y_test.values)

print("Previsões:    ", previsoes)

print(f"Acurácia: {acuracia * 100:.2f}%")
</code></pre><hr><h1>28. 🚨 Problemas comuns</h1><h2>Erro: <code inline="">NameError: name 'df' is not defined</code></h2><p>Significa que o DataFrame <code inline="">df</code> ainda não foi criado ou que a célula responsável por criá-lo não foi executada.</p><p>Execute novamente:</p><pre><code class="language-python">df = pd.DataFrame(dados)
</code></pre><hr><h2>Erro: <code inline="">NameError: name 'modelo' is not defined</code></h2><p>Significa que o modelo ainda não foi criado.</p><p>Execute:</p><pre><code class="language-python">modelo = LogisticRegression()
</code></pre><p>Antes de:</p><pre><code class="language-python">modelo.fit(...)
</code></pre><hr><h2>Erro utilizando <code inline="">transform()</code></h2><p>Não execute:</p><pre><code class="language-python">transform()
</code></pre><p>sozinho.</p><p>O correto é:</p><pre><code class="language-python">X_test_scaled = scaler.transform(X_test)
</code></pre><p>Primeiro precisamos criar o <code inline="">scaler</code>:</p><pre><code class="language-python">scaler = StandardScaler()
</code></pre><hr><h2>Erro no <code inline="">modelo.fit()</code></h2><p>Verifique se você executou anteriormente:</p><pre><code class="language-python">modelo = LogisticRegression()
</code></pre><p>E se está utilizando os dados padronizados:</p><pre><code class="language-python">modelo.fit(X_train_scaled, y_train)
</code></pre><hr><h1>29. 🧹 Se tudo ficar confuso</h1><p>Uma excelente opção no Google Colab é reiniciar o ambiente.</p><p>No menu:</p><p><strong>Ambiente de execução → Reiniciar sessão</strong></p><p>Depois execute novamente as células <strong>de cima para baixo</strong>.</p><p>Essa prática é importante porque o Colab mantém na memória as variáveis que foram criadas.</p><hr><hr><h1>📌 Conclusão</h1><p>Neste primeiro projeto, construímos um fluxo completo e simplificado de Machine Learning.</p><p>O mais importante neste momento não é decorar todos os comandos.</p><p>É compreender a lógica:</p><blockquote><p><strong>Eu tenho dados → preparo os dados → separo treino e teste → escolho um modelo → treino → faço previsões → avalio o resultado.</strong></p></blockquote>
[Código completo da Professora](https://colab.research.google.com/drive/1w-ks_nugHrmaWclIYlO-hjDqCoVew817?usp=sharing)

<p>Esse fluxo será utilizado novamente em praticamente todos os próximos projetos de Machine Learning.</p></body></html><!--EndFragment-->
</body>
</html>