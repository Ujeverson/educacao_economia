# Educação e crescimento econômico dos municípios goianos

Repositório de apoio à pesquisa em economia da educação e análise de indicadores públicos de Goiás, realizada por Ujeverson Tavares Sampaio no Mestrado Profissional em Economia do Setor Público da Universidade de Brasília (UnB).

## Pesquisa acadêmica

A dissertação [A contribuição da educação para o crescimento econômico do estado de Goiás](https://repositorio.unb.br/handle/10482/49980) (2023) analisa os 246 municípios goianos no período de 2010 a 2020. O estudo utiliza regressão linear múltipla por mínimos quadrados ordinários para examinar associações entre a variação do PIB per capita, escolaridade e desempenho educacional (SAEB). A análise é observacional: associações estatísticas não demonstram causalidade.

Este repositório reúne dados intermediários e notebooks de preparação. Não contém, na versão atual, todos os scripts econométricos necessários para reproduzir integralmente a dissertação. Para resultados, especificações e limitações, consulte o texto publicado.

## Organização

| Arquivo | Conteúdo |
|---|---|
| `painel.csv`, `dados2.csv` | Bases intermediárias da pesquisa |
| `dicionario_siglas.txt` | Definição das variáveis econômicas, educacionais e municipais |
| `censo_educacao.xlsx`, `educacao.csv`, `educacao.ipynb` | Conversão dos dados educacionais |
| `muni_exp.csv`, `muni_exportador.ipynb`, `export.csv` | Tratamento e agregação de exportações por município e ano |
| `rendimento_muni_2010_2020.csv`, `rendiMedio_2010_2020.ipynb`, `trabalho.csv` | Dados de rendimento e transformação de variáveis de trabalho |

## Fontes da pesquisa

- [Instituto Mauro Borges / BDE Goiás](https://www.imb.go.gov.br/): indicadores econômicos e municipais.
- [IBGE](https://www.ibge.gov.br/): dados demográficos e econômicos.
- [INEP](https://www.gov.br/inep/pt-br): indicadores educacionais (SAEB/IDEB).
- [Comex Stat](https://comexstat.mdic.gov.br/pt/municipio): exportações municipais, conforme referência no notebook.

As fontes e recortes exatos do estudo estão descritos na dissertação. Os arquivos intermediários são históricos; não constituem uma base oficial atualizada.

## Execução dos notebooks

```bash
git clone https://github.com/Ujeverson/educacao_economia.git
cd educacao_economia
python -m venv .venv
# Windows: .venv\Scripts\activate
# Linux/macOS: source .venv/bin/activate
pip install pandas openpyxl jupyterlab
jupyter lab
```

Abra os notebooks individualmente. O notebook de rendimento referencia um arquivo de entrada chamado `rendimento_salario.csv`, não presente com esse nome nesta versão; confirme o arquivo original antes de reexecutá-lo. Não substitua ausentes por zero sem verificar as definições das fontes.

## Referência

SAMPAIO, Ujeverson Tavares. *A contribuição da educação para o crescimento econômico do estado de Goiás*. Dissertação (Mestrado Profissional em Economia do Setor Público), UnB, 2023. [Repositório institucional](https://repositorio.unb.br/handle/10482/49980).

Documentação revisada com apoio de IA generativa; a pesquisa e os arquivos históricos são preservados.
