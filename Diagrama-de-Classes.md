![Diagrama de Classe (1)](https://github.com/matheus-vsm/TCC/assets/65474084/4f6c8a3b-644e-445d-bede-5b90d3c52370)

## Especificação das Classes
<br>
## Classes do Sistema

### Classe: Pessoa
#### Atributos
| Atributo        | Tipo   | Descrição                          |
|-----------------|--------|------------------------------------|
| nome            | String | Nome completo da pessoa.           |
| email           | String | Endereço de e-mail da pessoa.      |
| cpf             | String | Número do CPF da pessoa.           |
| dataNascimento  | Date   | Data de nascimento da pessoa.      |

### Classe: Usuário (Herda de Pessoa)
#### Atributos
| Atributo        | Tipo   | Descrição                              |
|-----------------|--------|----------------------------------------|
| idUsuario       | String | Identificador único do usuário.        |

#### Métodos
| Método              | Descrição                                   |
|---------------------|---------------------------------------------|
| realizarLogin()     | Autentica o usuário no sistema.             |
| realizarCadastro()  | Registra um novo usuário no sistema.        |
| consultarSite()     | Visualiza informações no site.              |
| enviarFeedback()    | Envio de feedback pelo usuário.             |

### Classe: Desenvolvedor (Herda de Pessoa)
#### Atributos
| Atributo        | Tipo   | Descrição                          |
|-----------------|--------|------------------------------------|
| idFuncionario   | String | Identificador único do funcionário.|

#### Métodos
| Método              | Descrição                                   |
|---------------------|---------------------------------------------|
| corrigirBugsSite()  | Corrige falhas no site.                     |
| calibrarModelo()    | Ajusta e otimiza modelos de previsão.       |
| validarModelo()     | Avalia a acurácia dos modelos.              |
| obterFeedbackSite() | Coleta feedback para melhorias.             |

### Classe: Site
#### Atributos
| Atributo        | Tipo   | Descrição                                |
|-----------------|--------|------------------------------------------|
| versao          | float  | Versão atual do site.                    |
| url             | String | URL do site.                             |
| feedback        | String | Feedbacks recebidos.                     |

### Classe: Modelo
#### Atributos
| Atributo        | Tipo   | Descrição                                |
|-----------------|--------|------------------------------------------|
| versao          | float  | Versão do modelo de previsão.            |

#### Métodos
| Método                 | Descrição                                |
|------------------------|------------------------------------------|
| treinarModelo()        | Treina o modelo com dados de mercado.    |
| retornaClassificacao() | Retorna a classificação do modelo.       |

### Classe: Classificação
#### Atributos
| Atributo           | Tipo   | Descrição                            |
|--------------------|--------|--------------------------------------|
| data               | Date   | Data da classificação.               |
| tipoClassificacao  | String | Tipo de classificação realizada.     |
| ativoRelacionado   | String | Ativo financeiro associado.          |

#### Métodos
| Método                 | Descrição                            |
|------------------------|--------------------------------------|
| retornaClassificacao() | Retorna a classificação.             |

### Classe: Dados
#### Atributos
| Atributo           | Tipo   | Descrição                            |
|--------------------|--------|--------------------------------------|
| data               | Date   | Data da coleta dos dados.            |
| valorMercado       | float  | Valor de mercado do ativo.           |
| volume             | int    | Volume de negociações do ativo.      |
| ativoRelacionado   | String | Ativo financeiro vinculado aos dados.|

#### Métodos
| Método            | Descrição                               |
|-------------------|-----------------------------------------|
| obterDados()      | Capta novos dados do mercado.           |
| tratarDados()     | Processa os dados coletados.            |
| armazenarDados()  | Salva os dados para referência futura.  |

### Classe: Feedback do Usuário
#### Atributos
| Atributo           | Tipo   | Descrição                            |
|--------------------|--------|--------------------------------------|
| id                 | String | Identificador único do feedback.     |
| comentario         | String | Comentário do usuário.               |
| idUsuario          | String | Usuário que enviou o feedback.       |
| dataFeedback       | Date   | Data em que o feedback foi enviado.  |
