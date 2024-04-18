![Diagrama de Classe (1)](https://github.com/matheus-vsm/TCC/assets/65474084/4f6c8a3b-644e-445d-bede-5b90d3c52370)

# Especificação das Classes


### Pessoa
| Tipo       | Nome            | Descrição                          |
|------------|-----------------|------------------------------------|
| Atributo   | nome            | Nome completo da pessoa.           |
| Atributo   | email           | Endereço de e-mail da pessoa.      |
| Atributo   | cpf             | Número do CPF da pessoa.           |
| Atributo   | dataNascimento  | Data de nascimento da pessoa.      |

---

### Usuário
| Tipo       | Nome              | Descrição                              |
|------------|-------------------|----------------------------------------|
| Atributo   | idUsuario         | Identificador único do usuário.        |
| Método     | realizarLogin()   | Autentica o usuário no sistema.        |
| Método     | realizarCadastro()| Registra um novo usuário no sistema.   |
| Método     | consultarSite()   | Visualiza informações no site.         |
| Método     | enviarFeedback()  | Envio de feedback pelo usuário.        |

---

### Desenvolvedor
| Tipo       | Nome                | Descrição                                   |
|------------|---------------------|---------------------------------------------|
| Atributo   | idFuncionario       | Identificador único do funcionário.         |
| Método     | corrigirBugsSite()  | Corrige falhas no site.                      |
| Método     | calibrarModelo()    | Ajusta e otimiza modelos de previsão.        |
| Método     | validarModelo()     | Avalia a acurácia dos modelos.               |
| Método     | obterFeedbackSite() | Coleta feedback para melhorias no site.      |

---

### Site
| Tipo       | Nome          | Descrição                                |
|------------|---------------|------------------------------------------|
| Atributo   | versao        | Versão atual do site.                    |
| Atributo   | url           | URL do site.                             |
| Atributo   | feedback      | Feedbacks recebidos.                     |

---

### Modelo
| Tipo       | Nome                | Descrição                                |
|------------|---------------------|------------------------------------------|
| Atributo   | versao              | Versão do modelo de previsão.            |
| Método     | treinarModelo()     | Treina o modelo com dados de mercado.    |
| Método     | retornaClassificacao() | Retorna a classificação do modelo.   |

---

### Classificação
| Tipo       | Nome                  | Descrição                            |
|------------|-----------------------|--------------------------------------|
| Atributo   | data                  | Data da classificação.               |
| Atributo   | tipoClassificacao     | Tipo de classificação realizada.     |
| Atributo   | ativoRelacionado      | Ativo financeiro associado.          |
| Método     | retornaClassificacao()| Retorna a classificação.             |

---

### Dados
| Tipo       | Nome              | Descrição                              |
|------------|-------------------|----------------------------------------|
| Atributo   | data              | Data da coleta dos dados.              |
| Atributo   | valorMercado      | Valor de mercado do ativo.             |
| Atributo   | volume            | Volume de negociações do ativo.        |
| Atributo   | ativoRelacionado  | Ativo financeiro vinculado aos dados.  |
| Método     | obterDados()      | Capta novos dados do mercado.          |
| Método     | tratarDados()     | Processa os dados coletados.           |
| Método     | armazenarDados()  | Armazena os dados que alimentam o modelo. |

---

### Feedback do Usuário
| Tipo       | Nome            | Descrição                              |
|------------|-----------------|----------------------------------------|
| Atributo   | id              | Identificador único do feedback.       |
| Atributo   | comentario      | Comentário do usuário.                 |
| Atributo   | idUsuario       | Usuário que enviou o feedback.         |
| Atributo   | dataFeedback    | Data em que o feedback foi enviado.    |
