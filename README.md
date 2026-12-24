# Pipeline ETL: fusão de dados de duas empresas

Pipeline em Python puro que junta os produtos de duas empresas, que chegam em formatos e com nomes de colunas diferentes, em uma única base.

Projeto de estudo de engenharia de dados.

## O problema

A empresa A entrega os dados em JSON e a empresa B em CSV. As colunas dizem a mesma coisa com nomes diferentes, e só a empresa B informa a data da venda. Para analisar as duas juntas, é preciso um formato único.

## Como funciona

1. **Extração:** lê o JSON e o CSV com a mesma classe, `Dados`.
2. **Transformação:** renomeia as colunas da empresa B para o padrão da empresa A e une as duas bases. O que não existe na origem é marcado como `Indisponivel`.
3. **Carga:** salva o resultado em `data_processed/dados_combinados.csv`.

## Resultado

| Base | Formato | Linhas |
|---|---|---:|
| Empresa A | JSON | 3.123 |
| Empresa B | CSV | 1.323 |
| **Combinada** | CSV | **4.446** |

Nenhuma linha se perde na união. As 3.123 linhas da empresa A ficam sem data da venda, porque a origem não tem esse campo.

## Como rodar

Só precisa do Python 3.10 ou mais novo, sem instalar bibliotecas.

```bash
git clone https://github.com/Wesley-Alexsander/Pipeline_ETL.git
cd Pipeline_ETL
python Scripts/fusao_mercado_fev.py
```

## Estrutura

```text
Scripts/processamento_dados.py   classe que lê, transforma e salva
Scripts/fusao_mercado_fev.py     execução do pipeline
data_raw/                        dados de origem
data_processed/                  base combinada
notebooks/                       exploração e testes
```

## Licença

GPL-3.0
