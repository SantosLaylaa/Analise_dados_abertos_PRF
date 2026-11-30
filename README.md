# Análise Exploratória de Dados Abertos da PRF (2024)

Projeto desenvolvido para a avaliação **AV3**, com o objetivo de investigar os fatores associados à gravidade dos acidentes em rodovias federais brasileiras durante o ano de 2024, analisando variáveis como tipo e causa do acidente, condição meteorológica, rodovia (BR) e horário de ocorrência.

## Integrantes
* Alexsander Tavares
* Bruno Rodrigues
* Layla Matos
* Monique Messias
* Paulo Luiz Oliveira

---

## Organização dos Arquivos

* `AV3_BIGDATA.ipynb`: Notebook principal contendo todo o pipeline de análise — importação dos dados, limpeza, tratamento, engenharia de variáveis, análises estatísticas e visualizações gráficas.
* `datatran2024.csv`: Base de dados utilizada para execução direta via Google Colab.
* `requirements.txt`: Lista de bibliotecas Python e versões utilizadas para reprodução do ambiente.

---

## Fonte dos Dados

* **Instituição:** Polícia Rodoviária Federal (PRF) – Ministério da Justiça e Segurança Pública
* **Base de dados:** Dados Abertos da PRF – Acidentes de Trânsito (Agrupados por ocorrência – Datatran 2024)
* **Link específico do dataset original:** https://www.gov.br/prf/pt-br/acesso-a-informacao/dados-abertos/dados-abertos-da-prf *(Observação: na página, acessar a seção de Acidentes > Agrupados por ocorrência > Ano 2024)*
* **Data de acesso:** 26 de outubro de 2026
* **Arquivo utilizado:** `datatran2024.csv` (formato CSV, tamanho aproximado de **16,5 MB**, codificação `latin1`, separador `;`)
* **Dimensões originais:** `73.202` registros e `30` variáveis
* **Volume efetivamente processado (após limpeza):** `73.202` registros e `32` variáveis (incluindo as variáveis derivadas `grave_ou_fatal ` e 'hora')

---

## Ambiente e Instruções de Execução

O projeto foi desenvolvido em **Python 3** utilizando o ambiente **Google Colaboratory (Google Colab)**.

### Como reproduzir a análise:
1. **Via Google Colab:**
   * Abra o arquivo `.ipynb` deste repositório diretamente no Google Colab.
   * Como a base de dados está hospedada neste repositório, o código já realiza a leitura automática via URL do GitHub (ou você pode baixar o dataset pelo link original acima e carregá-lo na sessão do Colab).
   * Execute as células sequencialmente de cima para baixo (`Ambiente de execução > Executar tudo`).

2. **Via ambiente local:**
   * Clone este repositório:
     ```bash
     git clone [https://github.com/SantosLaylaa/Analise_dados_abertos_PRF.git](https://github.com/SantosLaylaa/Analise_dados_abertos_PRF.git)
     cd Analise_dados_abertos_PRF
     ```
   * Instale as dependências listadas:
     ```bash
     pip install -r requirements.txt
     ```
   * Abra o notebook no Jupyter Notebook ou VS Code e execute todas as células em ordem.

---

## Resultados e Visualizações

Todas as tabelas resumidas, métricas estatísticas e gráficos gerados encontram-se renderizados diretamente nas saídas das células do notebook (`.ipynb`), organizados nas seguintes etapas:
* **Seção 1 a 3:** Importação, inspeção inicial e limpeza/tratamento dos dados.
* **Seção 4:** Estatísticas descritivas gerais e criação do indicador de gravidade (`grave_ou_fatal`).
* **Seção 5:** Análises bivariadas e gráficos relacionando a taxa de gravidade por tipo de acidente, causa principal, condição meteorológica, rodovia (BR) e horário do dia.
* **Seção 6:** Síntese dos resultados e validação das hipóteses levantadas.
