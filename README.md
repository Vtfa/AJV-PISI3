# AJV-PISI3

Repositório pras entregas da disciplina Projeto Interdisciplinar para Sistemas de Informação 3.

Aplicação interativa em **Streamlit** para análise e predição de evasão acadêmica no ensino superior a partir de dados socioeconômicos, de cursos e de desempenho dos estudantes.

## Pré-requisitos

- **Python 3.8 a 3.10** (recomendado devido às versões fixadas em `requirements.txt`, como `numpy==1.23.4`, `pandas==1.5.1`, `pandas_profiling==3.5.0` e `streamlit==1.14.1`)
- `pip`

## Como executar

1. **Clone o repositório e acesse a pasta do projeto:**

   ```bash
   git clone <url-do-repositorio>
   cd AJV-PISI3
   ```

2. **Crie e ative um ambiente virtual (recomendado):**

   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .\.venv\Scripts\Activate.ps1
     ```
   - **Windows (CMD):**
     ```cmd
     python -m venv .venv
     .venv\Scripts\activate.bat
     ```
   - **Linux / macOS:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Instale as dependências:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Execute a aplicação Streamlit:**

   ```bash
   streamlit run Home.py
   ```

   Após executar o comando, a aplicação será aberta automaticamente no navegador em `http://localhost:8501`.

## Observações

- Execute o comando `streamlit run Home.py` sempre a partir da **pasta raiz do repositório**, pois o projeto carrega arquivos por caminhos relativos (`data/dropout.csv` e `docs/glossary_00.pdf`).
- Durante o uso das páginas com modelos de Machine Learning, os modelos treinados são salvos em cache no diretório `models/`. Caso precise reiniciar os filtros ou limpar os modelos salvos, utilize o botão **Limpar dados** na página inicial.
- As páginas da aplicação ficam disponíveis no menu lateral do Streamlit (pasta `pages/`).

