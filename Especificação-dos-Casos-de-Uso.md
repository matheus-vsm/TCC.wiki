## CSU01 - Atualizar Modelo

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

## CSU02 - Manutenção do Site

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

## CSU03 - Consultar/Monitorar Previsões de Mercado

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