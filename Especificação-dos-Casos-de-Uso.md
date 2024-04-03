## CSU01 - Coletar Dados do Mercado

***
|| Resumo |
|----------|----------|
| Atores: | Sistema. |
| Pré-condição:  | Mais dados históricos para os modelos estarem disponíveis. |
| Pós-condição:  | Mais dados históricos dentro do modelo. |
| Descrição: | O Ator coleta mais dados para os modelos e os trata para colocar na base. |
***
#### Fluxo Principal

    1 - O ator verifica se tem mais dados para coleta no site especifico.
    2 - O ator coleta esses dados por meio de um Web-Scraping.
    3 - Os dados são tratados (normalização, tipagem, etc...).
    4 - A base que alimenta o modelo é incrementada com os dados mais recentes.


#### Fluxo Alternativo

1°

    1 - O ator verifica se tem mais dados para coleta no site especifico.
    2 - Não possui dados mais recentes.

***
<br>

## CSU02 - Analisar os dados

***
|| Resumo |
|----------|----------|
| Atores: | Sistema. |
| Pré-condição:  | Os dados precisam estar atualizados. |
| Pós-condição:  | Gera a análise de previsões das ações. |
| Descrição: | O Sistema coleta os dados e insere no modelo. |
***
#### Fluxo Principal

    1 - O ator coleta os dados da base.
    2 - O ator alimenta o modelo com esses dados.
    3 - As análises são geradas a partir desses modelos.

***
<br>

## CSU03 - Atualizar Modelo

***
|| Resumo |
|----------|----------|
| Atores: | Equipe de desenvolvimento. |
| Pré-condição:  | Pelo menos um modelo deve estar descalibrado. |
| Pós-condição:  | O modelo deve estar fornecendo estimativas probabilísticas confiáveis. |
| Descrição: | O ator deve reajustar todos os modelos que não estão calibrados.  |
***
#### Fluxo Principal

    1 - Ao verificar que backtest de um dos modelos não está mais batendo com a curva realizada.
    2 - O ator utiliza de técnicas de recalibração como: Calibração de Platt, Validação Cruzada, etc...
    3 - Modelo fica calibrado novamente. 

***
<br>

## CSU04 - Manutenção do Site

***
|| Resumo |
|----------|----------|
| Atores: | Equipe de desenvolvimento. |
| Pré-condição:  | Encontrar um bug no site. |
| Pós-condição:  | Bug corrigido. |
| Descrição: | A equipe de desenvolvimento corrige os bugs encontrados no site.  |
***
#### Fluxo Principal

    1 - Algum bug é reportado.
    2 - O ator analisa o caso e monta um planejamento para corrigi-lo.
    3 - O ator corrige o problema.
    4 - Site é atualizado com a correção

***
<br>

## CSU05 - Consultar/Monitorar Previsões de Mercado

***
|| Resumo |
|----------|----------|
| Atores: | Usuário. |
| Pré-condição:  | Usuário necessitar da consulta de algum ativo. |
| Pós-condição:  | Usuário conseguir realizar a consulta desejada. |
| Descrição: | O ator consulta ou monitora a previsão do ativo. |
***
#### Fluxo Principal

    1 - O ator realiza o login/cadastro no site.
    2 - O ator faz a procura do ativo que deseja.
    3 - Ao encontrar, o ator consulta a previsão.


#### Fluxo Alternativo

1°

    1 - O ator realiza o login/cadastro no site.
    2 - O ator faz a procura do ativo que deseja.
    3 - O ativo não é encontrado.

***
<br>


