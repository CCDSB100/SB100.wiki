# 👋 Olá, boas-vindas ao Squad 2!
> 🎯 Responsável pela **conversão de documentos PDF científicos**, **estruturação de dados**, **chunking**, **vetorização híbrida (densa + esparsa)** e **EBR (Embedding Based Retrieval)**.

|  Contribuidores | Função | GitHub |
| :---: | :---: | :---: |
| 🚩 Dionísio Gava Junior | `Pesquisador Visitante` | @Perfil do GitHub |
| Nicolas Alves Witzel da Silva | `Aluno Bolsista (Iniciação Científica)` | [@nicolasaws1](https://github.com/nicolasaws1) |
| Leonardo Ricci Santos Oliveira  | `Aluno Bolsista (Iniciação Científica)` | [@leonardoricci-tsi](https://github.com/leonardoricci-tsi) |
---

## 🛠️ Tecnologias Utilizadas

- **Python**
- **Docling**
- **Tesseract OCR (Português)**
- **SentenceTransformers**
- **SPLADE (Sparse Encoding)**
- **Qdrant**
- **Torch**
- **Transformers**

---

## 🔗 Links Úteis

- [Documentação Docling](https://docling-project.github.io/)
- [Documentação Qdrant](https://qdrant.tech/documentation/)
- [Documentação SentenceTransformers](https://www.sbert.net/)
- [Tesseract OCR – Instalação (macOS e Windows)](https://github.com/UB-Mannheim/tesseract/wiki)

> Certifique-se de ter o Tesseract instalado no sistema:
> - **macOS:** `brew install tesseract`
> - **Windows:** Instalação pelo link acima (UB Mannheim build)

---

## 📄 Documentação Técnica
> Documentação detalhada do pipeline de conversão, estruturação e vetorização de PDFs científicos.

<details>
  <summary><b>📁 Estrutura Geral do Projeto</b></summary>

### `data/`
Pasta com os arquivos PDF originais utilizados como entrada no pipeline.  
Cada arquivo é processado individualmente para geração de markdown e posterior indexação vetorial.

### `data_md/`
Armazena os arquivos markdown finais gerados a partir dos PDFs.  
Esses arquivos já passaram por:

- OCR  
- Estruturação  
- Limpeza de tabelas  

Servem como base para o processo de chunking e vetorização.

### `md_images/`
Armazena as imagens extraídas dos PDFs durante a conversão com Docling.  
As imagens são referenciadas dentro do markdown final.

### `venv/`
Ambiente virtual contendo as dependências instaladas via `requirements.txt`, garantindo isolamento e reprodutibilidade.

</details>

<details>
  <summary><b>📜 Script Principal</b></summary>

### `pipelineExtractorPdf.py`

Script central responsável por todo o pipeline de processamento.

### Principais responsabilidades:

- Configuração do ambiente Tesseract para OCR em português  
- Conversão de PDF para markdown utilizando Docling  
- Extração de imagens e tabelas  
- Limpeza de artefatos de encoding  
- Tratamento e reconstrução de tabelas  
- Geração de chunks estruturados  
- Criação e gerenciamento da coleção no Qdrant  
- Geração de vetores densos  
- Geração de vetores esparsos  
- Inserção dos chunks no banco vetorial com metadados  

</details>

<details>
  <summary><b>🔎 Funções Principais</b></summary>

### `clean_text`
Remove artefatos de glyph e problemas de codificação gerados durante a conversão do PDF.

### `pass_to_markdown_docling`
Executa a conversão do PDF para markdown utilizando Docling com:

- OCR em português  
- Extração de imagens  
- Detecção de estrutura de tabelas  
- Exportação estruturada  

### `docling_chunking`
Realiza chunking estruturado utilizando HybridChunker do Docling.

### `extract_markdown_tables`
Identifica tabelas no markdown e aplica limpeza avançada:

- Remoção de resíduos de OCR  
- Normalização técnica  
- Correção estrutural  

### `extract_full_markdown_with_clean_tables`
Reconstrói o markdown final substituindo tabelas por versões limpas e removendo arquivos intermediários.

</details>

<details>
  <summary><b>✂️ Processo de Chunking Manual</b></summary>

Implementação complementar ao chunking estruturado:

- Leitura linha a linha do markdown  
- Remoção de linhas vazias ou separadores isolados  
- Agrupamento até limite de 1024 caracteres  
- Preservação de tabelas como unidade única  
- Geração de lista final de chunks prontos para vetorização  

</details>

<details>
  <summary><b>🧠 Integração com Qdrant</b></summary>

### Coleção: `sb100`

### Configuração:

- Vetores densos com similaridade cosseno  
- Vetores esparsos com índice interno  
- Indexação híbrida (Dense + Sparse)

### Modelos utilizados:

- Embeddings densos com modelo Qwen  
- Embeddings esparsos com OpenSearch Neural Sparse Encoding (SPLADE)

### Metadados armazenados:

- Conteúdo textual  
- Nome do arquivo  
- Índice do chunk  
- Tamanho  
- Tipo  
- Data de ingestão  

</details>

<details>
  <summary><b>🎯 Fluxo Geral do Pipeline</b></summary>

1. Entrada do PDF  
2. Conversão para Markdown com OCR  
3. Extração de imagens e tabelas  
4. Limpeza estrutural  
5. Chunking estruturado e manual  
6. Geração de embeddings densos  
7. Geração de embeddings esparsos  
8. Indexação híbrida no Qdrant  
9. Disponibilização para recuperação semântica  

</details>

---

## 📦 Arquivos Auxiliares

<details>
  <summary><b>📄 requirements.txt</b></summary>

### `requirements.txt`

Lista completa de dependências do projeto, garantindo reprodutibilidade do ambiente e execução padronizada do pipeline.

```txt
accelerate==1.11.0
annotated-types==0.7.0
antlr4-python3-runtime==4.9.3
anyio==4.11.0
attrs==25.4.0
beautifulsoup4==4.14.2
certifi==2025.11.12
charset-normalizer==3.4.4
click==8.3.0
colorlog==6.10.1
Cython==3.2.0
dill==0.4.0
docling==2.61.2
docling-core==2.51.0
docling-ibm-models==3.10.2
docling-parse==4.7.1
et_xmlfile==2.0.0
exceptiongroup==1.3.0
Faker==38.0.0
filelock==3.20.0
filetype==1.2.0
fsspec==2025.10.0
grpcio==1.76.0
h11==0.16.0
h2==4.3.0
hf-xet==1.2.0
hpack==4.1.0
httpcore==1.0.9
httpx==0.28.1
huggingface-hub==0.36.0
hyperframe==6.1.0
idna==3.11
Jinja2==3.1.6
joblib==1.5.2
jsonlines==4.0.0
jsonref==1.1.0
jsonschema==4.25.1
jsonschema-specifications==2025.9.1
latex2mathml==3.78.1
lxml==6.0.2
markdown-it-py==4.0.0
marko==2.2.1
MarkupSafe==3.0.3
mdurl==0.1.2
mpire==2.10.2
mpmath==1.3.0
multiprocess==0.70.18
networkx==3.4.2
numpy==2.2.6
nvidia-cublas-cu12==12.8.4.1
nvidia-cuda-cupti-cu12==12.8.90
nvidia-cuda-nvrtc-cu12==12.8.93
nvidia-cuda-runtime-cu12==12.8.90
nvidia-cudnn-cu12==9.10.2.21
nvidia-cufft-cu12==11.3.3.83
nvidia-cufile-cu12==1.13.1.3
nvidia-curand-cu12==10.3.9.90
nvidia-cusolver-cu12==11.7.3.90
nvidia-cusparse-cu12==12.5.8.93
nvidia-cusparselt-cu12==0.7.1
nvidia-nccl-cu12==2.27.5
nvidia-nvjitlink-cu12==12.8.93
nvidia-nvshmem-cu12==3.3.20
nvidia-nvtx-cu12==12.8.90
omegaconf==2.3.0
opencv-python==4.12.0.88
opencv-python-headless==4.12.0.88
openpyxl==3.1.5
packaging==25.0
pandas==2.3.3
pathlib==1.0.1
pdf2image==1.17.0
pillow==11.3.0
pluggy==1.6.0
polyfactory==2.22.4
portalocker==3.2.0
protobuf==6.33.0
psutil==7.1.3
pyclipper==1.3.0.post6
pydantic==2.12.4
pydantic-settings==2.12.0
pydantic_core==2.41.5
Pygments==2.19.2
pylatexenc==2.10
pypdfium2==4.30.0
pytesseract==0.3.13
python-dateutil==2.9.0.post0
python-docx==1.2.0
python-dotenv==1.2.1
python-pptx==1.0.2
pytz==2025.2
PyYAML==6.0.3
qdrant-client==1.15.1
rapidocr==3.4.2
referencing==0.37.0
regex==2025.11.3
requests==2.32.5
rich==14.2.0
rpds-py==0.28.0
rtree==1.4.1
safetensors==0.6.2
scikit-learn==1.7.2
scipy==1.15.3
semchunk==2.2.2
sentence-transformers==5.1.2
shapely==2.1.2
shellingham==1.5.4
six==1.17.0
sniffio==1.3.1
soupsieve==2.8
sympy==1.14.0
tabulate==0.9.0
tesseract-ocr==0.0.1
threadpoolctl==3.6.0
tokenizers==0.22.1
torch==2.9.1+cpu
torchvision==0.24.1+cpu
tqdm==4.67.1
transformers==4.57.1
tree-sitter==0.23.2
tree-sitter-c==0.23.6
tree-sitter-java==0.23.5
tree-sitter-javascript==0.23.1
tree-sitter-python==0.23.6
tree-sitter-typescript==0.23.2
triton==3.5.1
typer==0.19.2
typing-inspection==0.4.2
typing_extensions==4.15.0
tzdata==2025.2
urllib3==2.5.0
xlsxwriter==3.2.9
```

Garante reprodutibilidade completa do ambiente de execução.

</details>

---

## 🎯 Objetivo do Pipeline

Automatizar a conversão de documentos PDF científicos em representações estruturadas e vetorizadas, permitindo:

- Busca semântica avançada  
- Recuperação eficiente de informação  
- Indexação híbrida densa e esparsa  
- Escalabilidade para grandes volumes documentais  

---

## 🗂️ Páginas Squad 2

### [Pipeline de Extração](https://drive.google.com/file/d/17Q4Wm8069bWoCVuB7OYRU_g2Am-w27VJ/view?usp=sharing)

### [Testes de Chunking e Vetorização](https://github.com/nicolasaws1/ChunkVectorizationTest)

> Página técnica dedicada à análise e comparação de estratégias de chunking
> e impacto direto na qualidade dos embeddings e do retrieval.

---

## 🚀 Progresso

### ✅ Implementado
- [X] Extração de imagens e tabelas  
- [X] Conversão de PDF → Markdown com OCR em português  
- [X] Limpeza e reconstrução estrutural de tabelas  
- [X] Implementação de chunking manual e estruturado  
- [X] Vetorização híbrida (Dense + Sparse)  
- [X] Integração com Qdrant para indexação vetorial  
- [X] Armazenamento de metadados estruturados  

---

### 🔄 Em Validação e Aprimoramento
- [ ] Validação com PDFs científicos complexos (múltiplas colunas e gráficos densos)  
- [ ] Garantia de leitura integral sem perda estrutural  
- [ ] Padronização da qualidade do OCR  
- [ ] Monitoramento e tratamento avançado de erros  
- [ ] Vetorização de Gráficos  
- [ ] Vetorização de Imagens
---

### 🚧 Próximas Etapas

- [ ] Implementação de API de consulta  
- [ ] Testes automatizados  
- [ ] Containerização (Docker)  
- [ ] Pipeline pronto para ambiente de produção  

---

<details>
<summary><b>📚 Estudos Posteriores e Pesquisa Exploratória (2024-LLM-AGRONOMO-VIRTUAL)</b></summary>

<br>

> Ambiente de experimentação técnica e validação avançada de estratégias de leitura, estruturação e vetorização de documentos científicos.
>  
> ⚠️ Esta seção representa pesquisas ainda não integradas oficialmente ao pipeline principal.

---

## 🎯 Objetivo dos Estudos

Avaliar e comparar diferentes abordagens para:

- Leitura de PDFs científicos complexos  
- Extração de texto em PDFs digitais e escaneados  
- Aplicação avançada de OCR  
- Estratégias de chunking estrutural e semântico  
- Impacto da vetorização na qualidade do Retrieval (RAG)  
- Redução de ruído gerado por OCR  

---

## 🧪 Linhas de Experimento

### 🔎 Extração de Conteúdo

- Testes com Docling  
- Testes com Tesseract OCR (Português)  
- Comparação Docling OCR vs OCR externo  
- Extração isolada de tabelas  
- Extração isolada de imagens  
- Processamento por página vs documento completo  

---

### ✂️ Estratégias de Chunking

- Chunking manual baseado em limite de caracteres  
- Chunking estruturado via Docling HybridChunker  
- Preservação de tabelas como unidade semântica  
- Separação por seção científica  
- Avaliação de impacto no embedding  

---

### 🧠 Vetorização Experimental

- Comparação entre modelos de embeddings densos  
- Avaliação de embeddings esparsos (SPLADE)  
- Testes de indexação híbrida  
- Avaliação da influência da limpeza textual no vetor final  

---

### 📊 Avaliação de PDFs Científicos Complexos

Testes focados em documentos com:

- Múltiplas colunas  
- Gráficos densos  
- Tabelas extensas  
- Fórmulas matemáticas  
- Layout não linear  

---

## 🧠 Objetivo Estratégico

Esses estudos visam:

- Maximizar a qualidade semântica da recuperação  
- Minimizar perda estrutural durante OCR  
- Aumentar precisão no Embedding-Based Retrieval  
- Criar base sólida para evolução do pipeline  

---

## 🔬 Status

🚧 Em desenvolvimento contínuo  
📊 Resultados em análise comparativa  
🧠 Parte do laboratório técnico do projeto  

---

> Esta seção funciona como ambiente de inovação do projeto, permitindo evolução técnica controlada antes da integração definitiva ao pipeline principal.

</details>

---