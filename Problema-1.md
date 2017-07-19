# Problema 1: processamento de resultados de RNA-seq

## Objetivos

1. Calcular estatísticas a partir dos dados de expressão (RPKM)

Requerimentos:
- Comprimento dos genes
- Tamanho da biblioteca (número de fragmentos sequenciados e mapeados)
- Número de amostras
- Dispersão

2. Visualização de dados de expressão.



## Desenvolvimento de código

Códigos deverão usar as seguintes bibliotecas de **python 3.6 (Jupyter Notebook no Anaconda)**:

1. matplotlib
2. pandas

### Usando o editor do Jupyter notebook



### Rodando um exemplo de script no Jupyter notebook



### A tabela com dados de expressão

O arquivo usado durante a prática está disponível como material suplementar do artigo:

[Mortazavi et al, 2008](http://www.nature.com/nmeth/journal/v5/n7/full/nmeth.1226.html)

* nmeth.1226-S3

O cabeçalho da tabela:

`gid	RNAkb	gene	firstRPKM	expandedRPKM	finalRPKM	fractionMulti`

Linhas seguintes:

`100008564	17.422	RP23-273B19.1	0.05	0.05	0.27	0.84`

As informações em colunas são separadas por `tab` (tabulação). O arquivo pode ser visualizado no Excel.

## Informações adicionais

Tipos de normalização
- **CPM**: ( número de reads / número de framentos sequenciados ) * 1000000
- **TPM** (entre genes): 
- **RPKM** (entre genes): 
- **FPKM** (entre genes): 
- **TMM** (entre amostras):


## Referências

Ching, Travers, Sijia Huang, and Lana X. Garmire. "[Power analysis and sample size estimation for RNA-Seq differential expression.](http://rnajournal.cshlp.org/content/20/11/1684.short)" Rna 20.11 (2014): 1684-1696.

Mortazavi, Ali, et al. "[Mapping and quantifying mammalian transcriptomes by RNA-Seq.](https://www.nature.com/nmeth/journal/v5/n7/full/nmeth.1226.html)" Nature methods 5.7 (2008): 621-628.

[Python for Data Science](http://wesmckinney.com/)

## Páginas de interesse

Blog do Dr. Harold Pimentel: "[What the FPKM? A review of RNA-Seq expression units](https://haroldpimentel.wordpress.com/2014/05/08/what-the-fpkm-a-review-rna-seq-expression-units/)"

Blog do Dr. Harold Pimentel: "[In RNA-Seq, 2 != 2: Between-sample normalization](https://haroldpimentel.wordpress.com/2014/12/08/in-rna-seq-2-2-between-sample-normalization/)"