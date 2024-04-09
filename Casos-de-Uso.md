![Casos de Uso](https://github.com/matheus-vsm/TCC/assets/65474084/b0cf516b-5d99-4028-8aaf-70f243472526)

## Especificação Dos Casos de Usos
<br>

| Identificação | CSU01 - Atualizar Modelo |
|-------------|-------------|
| Função: | O ator deve reajustar todos os modelos que não estão calibrados. |
| Atores: | Equipe de desenvolvimento |
| Prioridade:| Alta |
| Pré-Condição: | Pelo menos um modelo deve estar descalibrado. |
| Pós-Condição: | O modelo deve estar fornecendo estimativas probabilísticas confiáveis. |
***
#### Fluxo Principal

    1 - Ao verificar que backtest de um dos modelos não está mais batendo com a curva realizada.
    2 - O ator utiliza de técnicas de recalibração como: Calibração de Platt, Validação Cruzada, etc...
    3 - Modelo fica calibrado novamente. 

***
<br>

| Identificação | CSU02 - Manutenção do Site |
|-------------|-------------|
| Função: | A equipe de desenvolvimento corrige os bugs encontrados no site. |
| Atores: | Equipe de desenvolvimento |
| Prioridade:| Alta |
| Pré-Condição: | Encontrar um bug no site. |
| Pós-Condição: | Bug corrigido. |
***
#### Fluxo Principal

    1 - Algum bug é reportado.
    2 - O ator analisa o caso e monta um planejamento para corrigi-lo.
    3 - O ator corrige o problema.
    4 - Site é atualizado com a correção

***
<br>

| Identificação | CSU03 - Consultar/Monitorar Previsões |
|-------------|-------------|
| Função: | O ator consulta ou monitora a previsão do ativo. |
| Atores: | Usuário |
| Prioridade:| Alta |
| Pré-Condição: | Usuário necessitar da consulta de algum ativo. |
| Pós-Condição: | Usuário conseguir realizar a consulta desejada. |
***
#### Fluxo Principal

    1 - O ator realiza o login/cadastro no site.
    2 - O ator faz a procura do ativo que deseja.
    3 - Ao encontrar, o ator consulta a previsão.

   
***
<br>