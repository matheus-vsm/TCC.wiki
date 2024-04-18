![Diagrama de Classe (1)](https://github.com/matheus-vsm/TCC/assets/65474084/4f6c8a3b-644e-445d-bede-5b90d3c52370)

## Especificação das Classes
<br>

### Classe: Pessoa
| Atributo        | Tipo  | Descrição                                 |
|-----------------|-------|-------------------------------------------|
| nome            | String | Nome completo da pessoa.                  |
| email           | String | Endereço de e-mail da pessoa.             |
| cpf             | String | Número do CPF da pessoa.                  |
| dataNascimento  | Date   | Data de nascimento da pessoa.             |

### Classe: Usuário
| Atributo/Método     | Tipo      | Descrição                              |
|---------------------|-----------|----------------------------------------|
| idUsuario           | String    | Identificador único do usuário.        |
| realizarLogin()     | Método    | Autentica o usuário no sistema.        |
| realizarCadastro()  | Método    | Registra um novo usuário no sistema.   |
| consultarSite()     | Método    | Visualiza informações no site.         |
| enviarFeedback()    | Método    | Envio de feedback pelo usuário.        |

### Classe: Desenvolvedor
| Atributo/Método     | Tipo      | Descrição                              |
|---------------------|-----------|----------------------------------------|
| idFuncionario       | String    | Identificador único do funcionário.    |
| corrigirBugsSite()  | Método    | Corrige falhas no site.                |
| calibrarModelo()    | Método    | Ajusta e otimiza modelos de previsão.  |
| validarModelo()     | Método    | Avalia a acurácia dos modelos.         |
| obterFeedbackSite() | Método    | Coleta feedback para melhorias.        |

### Classe: Site
| Atributo        | Tipo    | Descrição                                |
|-----------------|---------|------------------------------------------|
| versao          | float   | Versão atual do site.                    |
| url             | String  | URL do site.                             |
| feedback        | String  | Feedbacks recebidos. *Obs: a ser revisado.* |

### Classe: Modelo
| Atributo/Método     | Tipo     | Descrição                             |
|---------------------|----------|---------------------------------------|
| versao              | float    | Versão do modelo de previsão.         |
| treinarModelo()     | Método   | Treina o modelo com dados de mercado. |
| retornaClassificacao() | Método | Retorna a classificação do modelo.    |

### Classe: Classificação
| Atributo/Método     | Tipo    | Descrição                             |
|---------------------|---------|---------------------------------------|
| data                | Date    | Data da classificação.                |
| tipoClassificacao   | String  | Tipo de classificação realizada.      |
| ativoRelacionado    | String  | Ativo financeiro associado.           |
| retornaClassificacao() | Método | Retorna a classificação.              |

### Classe: Dados
| Atributo/Método   | Tipo    | Descrição                              |
|-------------------|---------|----------------------------------------|
| data              | Date    | Data da coleta dos dados.              |
| valorMercado      | float   | Valor de mercado do ativo.             |
| volume            | int     | Volume de negociações do ativo.        |
| ativoRelacionado  | String  | Ativo financeiro vinculado aos dados.  |
| obterDados()      | Método  | Coleta novos dados do mercado.         |
| tratarDados()     | Método  | Processa os dados coletados.           |
| armazenarDados()  | Método  | Salva os dados para referência futura. |

### Classe: Feedback do Usuário
| Atributo/Método   | Tipo    | Descrição                             |
|-------------------|---------|---------------------------------------|
| id                | String  | Identificador único do feedback.      |
| comentario        | String  | Comentário do usuário.                |
| idUsuario         | String  | Usuário que enviou o feedback.        |
| dataFeedback      | Date    | Data em que o feedback foi enviado.   |
