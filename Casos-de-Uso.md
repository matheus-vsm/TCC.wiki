![Casos de Uso](https://github.com/matheus-vsm/TCC/assets/65474084/ee21e376-9078-43e0-bc35-6f78b7023fa7)

## Especificação Dos Casos de Usos
<br>

| Identificação | CSU01 - Atualizar Modelo |
|-------------|-------------|
| Função: | O ator deve reajustar todos os modelos que não estão calibrados. |
| Atores: | Desenvolvedor |
| Prioridade:| Alta |
| Pré-Condição: | Pelo menos um modelo deve estar descalibrado. |
| Pós-Condição: | O modelo deve estar fornecendo estimativas probabilísticas confiáveis. |

#### Fluxo Principal

    1 - Ao verificar que backtest de um dos modelos não está mais batendo com a curva realizada.
    2 - O ator utiliza de técnicas de recalibração como: Calibração de Platt, Validação Cruzada, etc...
    3 - Modelo fica calibrado novamente. 

***
<br>

| Identificação | CSU02 - Manutenção do Site |
|-------------|-------------|
| Função: | O ator corrige os bugs encontrados no site. |
| Atores: | Desenvolvedor |
| Prioridade:| Alta |
| Pré-Condição: | Encontrar um bug no site. |
| Pós-Condição: | Bug corrigido. |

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

#### Fluxo Principal

    1 - O ator realiza o login/cadastro no site.
    2 - O ator faz a procura do ativo que deseja.
    3 - Ao encontrar, o ator consulta a previsão.

   
***
<br>

| Identificação | CSU04 - Realizar Feedback |
|-------------|-------------|
| Função: | O ator realiza o feedback na site. |
| Atores: | Usuário |
| Prioridade:| Alta |
| Pré-Condição: | Necessário utilizar a site. |
| Pós-Condição: | Conseguir realizar o feedback. |

#### Fluxo Principal

    1 - 
   
***
<br>

| Identificação | CSU05 - Obtém Feedback |
|-------------|-------------|
| Função: | O ator realiza o feedback na site. |
| Atores: | Desenvolvedor |
| Prioridade:| Alta |
| Pré-Condição: | O Desenvolvedor receber uma notificação de feedback. |
| Pós-Condição: | Visualizar e analisar o feedback. |

#### Fluxo Principal

    1 - 
   
***
<br>