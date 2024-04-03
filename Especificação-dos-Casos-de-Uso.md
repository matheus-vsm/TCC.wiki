## CSU01 - Coletar Dados do Mercado

***
|| Resumo |
|----------|----------|
| Atores: | Sistema |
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
