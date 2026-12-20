# MVP — Análise Exploratória, Efetividade Operacional e Pré-processamento de Solicitações de Serviço de TIC

Repositório do **Minimum Viable Product (MVP)** da disciplina de **Análise de Dados e Boas Práticas** (Pós-graduação em Ciência de Dados e Banco de Dados — PUC-Rio Digital).

[![Abrir no Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1qHhmqGacOWll7FmW_SOO4JTW24AVp7qT)

---

## Objetivo do Projeto

Realizar um diagnóstico exploratório aprofundado e o pré-processamento completo de uma base operacional anonimizada de **20.951 solicitações de serviço de TIC encerradas em 2026**, investigando:

1. **H1 — Nível de suporte e tempo de resolução:** assimetria e comportamento de cauda longa entre `N1`, `N2`, `N4` e `N5`.
2. **H2 — Efetividade operacional dos grupos:** proporção de chamados encerrados no **mesmo mês de abertura** versus passivo (*carry-over*) originado em **outros meses** (meses anteriores de 2026 e anos anteriores, 2024–2025).
3. **H3 — Prioridade interna e agilidade:** se prioridades mais críticas (`1` e `2`) resultam em menor tempo mediano e menor taxa de longa duração (`> 72 h`).
4. **H4 — Ausências mascaradas (`"Não Consta"`):** se lacunas em `origem`, `cod_solucao` e `prioridade_interna` ocorrem ao acaso ou seguem padrão estrutural por camada de suporte.

O trabalho conclui com a entrega de matrizes numéricas limpas e livres de vazamento de dados (`X_train_prep` e `X_test_prep`) prontas para um futuro modelo de **classificação binária** de risco de longa duração (`chamado_longa_duracao > 72 h`).

---

## Estrutura do Repositório

```text
MVP_MSF/
├── MVP_Analise_Dados_Boas_Praticas.ipynb   # Notebook-relatório completo (código, gráficos, decisões e checklist)
├── base_chamados_encerrados_anon.csv       # Base 100% anonimizada carregada diretamente via GitHub Raw
├── requirements.txt                        # Dependências Python com versões de referência
└── README.md                               # Documentação do projeto e instruções de reprodução
```

---

## Privacidade e Anonimização

A base provém de um ambiente corporativo real de Gestão de Serviços de TIC, utilizada com autorização para fins acadêmicos e **100% anonimizada antes da publicação**:

* Todos os identificadores (`id_chamado`, `id_solicitante`, `id_ativo`, `id_analista`, `id_criador`), códigos de serviço/solução (`cod_classificacao`, `cod_solucao`) e nomes/siglas de grupos (`grupo_solucionador`) foram substituídos por códigos pseudonimizados permutados (`seed=42`).
* Nenhuma informação pessoal, credencial ou nome de empresa/sistema corporativo consta nos arquivos deste repositório.
* A integridade estatística, a hierarquia genérica ITIL (`N1`, `N2`, `N4`, `N5`), os carimbos temporais e os defeitos reais de exportação foram preservados para garantir fidelidade à análise.

---

## Como Reproduzir

### Opção 1 — Google Colab (recomendada)
1. Clique no selo **Abrir no Google Colab** no topo deste README (ou abra `MVP_Analise_Dados_Boas_Praticas.ipynb` no Colab).
2. Execute **Ambiente de execução → Reiniciar sessão e executar tudo**.
3. O notebook carrega automaticamente o arquivo `base_chamados_encerrados_anon.csv` via URL `raw` deste repositório, sem necessidade de upload manual ou credenciais.

### Opção 2 — Execução local
```bash
git clone https://github.com/marcelsfonseca/MVP_MSF.git
cd MVP_MSF
pip install -r requirements.txt
jupyter notebook MVP_Analise_Dados_Boas_Praticas.ipynb
```

---

## Principais Decisões de Pré-processamento

* **D1 — Limpeza estrutural e preservação de extremos legítimos:** remoção das 5 colunas residuais `Unnamed: 12`–`16` e dos 2 erros de data (`duracao_horas < 0`); manutenção justificada dos 28 encerramentos instantâneos (`0,0 h` em `SELFSERVICE`) e da cauda longa real de passivo (2024–2025).
* **D2 — Ausências mascaradas (comparação efetiva no treino):** comparação quantitativa entre imputação pela moda (`SimpleImputer`) e categoria explícita `"AUSENTE"` + flags binárias, demonstrando que a imputação pela moda distorceria a taxa `> 72 h` de `SERVICECATALOG` em `-11,03 p.p.`.
* **D3 — Alta cardinalidade, codificação e escalonamento sem vazamento:** divisão temporal estrita (treino: jan–ago/2026; teste: set–nov/2026), exclusão de variáveis pós-encerramento (`cod_solucao`, `eh_outro_mes`, `duracao_horas`) e ajuste exclusivo no treino via `ColumnTransformer` (`min_frequency=30` reduzindo 651 para 133 colunas categóricas + `StandardScaler` nas variáveis numéricas derivadas).

---

## Autor

**Marcel da Silva Fonseca** — Pós-graduação em Ciência de Dados e Banco de Dados (PUC-Rio Digital).
