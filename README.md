🎯 Grupos de Interesse para Marketing com K-Means

Este projeto utiliza Machine Learning (Clusterização com K-Means) para segmentar usuários em grupos de interesse, com o objetivo de apoiar estratégias de marketing mais eficazes e personalizadas.

A aplicação foi desenvolvida com Streamlit, permitindo que o usuário envie um arquivo CSV e receba como saída a classificação dos registros em diferentes grupos de interesse.

📌 Objetivo

Aplicar um modelo de clusterização previamente treinado para:

Identificar padrões de comportamento

Segmentar usuários em grupos estratégicos

Apoiar campanhas de marketing direcionadas

Permitir previsão automática de novos dados

🧠 Modelo Utilizado

O projeto utiliza:

OneHotEncoder → Codificação da variável sexo

Scaler (MinMaxScaler ou StandardScaler) → Padronização dos dados

K-Means → Algoritmo de clusterização

Os modelos foram salvos com joblib e carregados na aplicação:

encoder = joblib.load('encoder.pkl')
scaler = joblib.load('scaler.pkl')
kmeans = joblib.load('kmeans.pkl')

👥 Descrição dos Grupos

Grupo 0 → Público jovem com forte interesse em moda, música e aparência.

Grupo 1 → Interesse em esportes (futebol americano, basquete) e cultura (banda, rock).

Grupo 2 → Perfil equilibrado com foco em música, dança e moda.

📂 Estrutura do Projeto
📁 projeto/
│
├── app.py
├── encoder.pkl
├── scaler.pkl
├── kmeans.pkl
├── requirements.txt
└── README.md

🚀 Como Executar o Projeto
1️⃣ Criar ambiente virtual
python -m venv venv
venv\Scripts\activate

2️⃣ Instalar dependências
pip install -r requirements.txt

3️⃣ Executar a aplicação
streamlit run app.py


A aplicação será aberta automaticamente no navegador.

📥 Como Usar

Faça upload de um arquivo CSV contendo os dados.

A aplicação irá:

Codificar a variável sexo

Escalar os dados

Aplicar o modelo K-Means

Exibir os 10 primeiros registros com o grupo previsto.

Permitir o download do CSV completo com a coluna grupos.

📊 Função Principal
def processar_prever(df):
    encoded_sexo = encoder.transform(df[['sexo']])
    encoded_df = pd.DataFrame(encoded_sexo, columns=encoder.get_feature_names_out(['sexo']))
    dados = pd.concat([df.drop('sexo', axis=1), encoded_df], axis=1)
        
    dados_escalados = scaler.transform(dados)
    cluster = kmeans.predict(dados_escalados)

    return cluster

🛠 Tecnologias Utilizadas

Python

Pandas

Scikit-learn

Streamlit

Joblib

📌 Observações Importantes

O CSV enviado deve conter a coluna sexo.

O modelo já está treinado — a aplicação apenas realiza a previsão.

A padronização deve seguir exatamente o mesmo padrão usado no treinamento.

📈 Possíveis Melhorias Futuras

Exibição de gráficos interativos dos clusters

Dashboard com métricas de distribuição

Implementação de autenticação

Deploy em Streamlit Cloud ou Docker

🧾 Licença

Este projeto foi desenvolvido para fins educacionais e demonstração de aplicação prática de clusterização em marketing.