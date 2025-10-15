# Projeto-Gato-Mestre
Um analista esportivo automatizado que lê as manchetes e prevê o time antes da escalação oficial.

🚧 Projeto em desenvolvimento — MVP em construção.

📖 Sobre o Projeto

O Gato Mestre é um sistema de análise automatizada de notícias esportivas.
Ele coleta matérias publicadas em portais de futebol, utiliza Inteligência Artificial (IA) para entender o conteúdo e gera um painel com a provável escalação e situação dos jogadores.

⚽️ O objetivo é criar uma ferramenta capaz de ler o noticiário esportivo e responder:

“Quem deve jogar no próximo jogo e qual o status de cada atleta?”

🎯 Objetivo do Projeto

Construir um pipeline inteligente que:

Coleta notícias esportivas (ex: Globo Esporte, ESPN, UOL);

Analisa o texto com IA para detectar nomes de jogadores e status (lesão, dúvida, titularidade, etc.);

Gera um arquivo com a situação atual do elenco;

Exibe tudo em uma interface interativa (ex: Streamlit ou dashboard).

⚙️ Tecnologias Utilizadas
Categoria	Tecnologias
Linguagem Principal	🐍 Python
Coleta de Dados	RSS, Web Scraping, Requests
Processamento de Texto	NLP, Gemini / GPT / Hugging Face
Estrutura e Armazenamento	JSONL, CSV
Visualização	Streamlit / Dash
Versionamento	Git + GitHub

🧩 Arquitetura do Projeto

gato-mestre/

│

├── dados/

│   ├── brutos/           # Notícias coletadas

│   ├── processados/      # Dados após análise da IA

│   └── sinais/           # Saídas finais (status do elenco)

│

├── src/

│   ├── coletar_noticias.py     # Script de coleta

│   ├── analisar_noticias.py    # Módulo de IA/NLP

│   ├── gerar_sinais.py         # Gera arquivo com status do elenco

│   └── utils.py                # Funções auxiliares

│

├── app.py                # Dashboard (Streamlit)

├── requirements.txt      # Dependências do projeto

└── README.md

🚀 Como Rodar o Projeto
1️⃣ Clonar o repositório:
git clone https://github.com/gstvMatos/Projeto-Gato-Mestre.git
cd gato-mestre

2️⃣ Criar o ambiente virtual:
python -m venv venv
venv\Scripts\activate   # (Windows)
source venv/bin/activate  # (Linux/Mac)

3️⃣ Instalar as dependências:
pip install -r requirements.txt

4️⃣ Executar o pipeline básico:
python src/coletar_noticias.py
python src/analisar_noticias.py
python src/gerar_sinais.py

5️⃣ Abrir o painel Streamlit:
streamlit run app.py

🧠 Como Funciona (Fluxo do Projeto)
graph TD;
    A[🗞️ Notícias da Globo e ESPN] --> B[🧹 Coletor de Notícias];
    B --> C[🧠 IA Analisa o Conteúdo];
    C --> D[🗃️ Extração de Jogadores e Status];
    D --> E[📊 Geração de Painel Streamlit];

💡 Principais Funcionalidades

✅ Coleta automática de notícias esportivas
✅ Análise semântica com IA
✅ Identificação de jogadores e status (lesionado, dúvida, etc.)
✅ Geração automática de base elenco_status.json
✅ Visualização em painel interativo

🧭 Próximos Passos

 Criar dataset inicial com 50 notícias

 Implementar análise de sentimentos e contexto

 Desenvolver o dashboard em Streamlit

 Adicionar ranking de menções por jogador

 Publicar demo online

📚 Aprendizados e Valor de Portfólio

Esse projeto demonstra habilidades práticas em:

Coleta e tratamento de dados (ETL com Python)

Processamento de linguagem natural (NLP / IA)

Estruturação de pipelines e modularização

Criação de dashboards e visualização de insights

Boas práticas de versionamento e documentação

👨‍💻 Autor

Gustavo Matos  
🔗 LinkedIn

💼 Portfólio / GitHub

🧩 Licença

Este projeto é de uso livre para fins acadêmicos e de portfólio.
Sinta-se à vontade para contribuir, adaptar ou sugerir melhorias.


“O Gato Mestre usa IA para entender o futebol como um comentarista — mas mais rápido e sem clubismo.”
