## Login do Usuário

**ID:** CT-RN1-001

**Título:** Verificar se o usuário pode realizar login apenas utilizando nome de usuário e senha válidos.

**Prioridade:** Alta

**Rastreabilidade:** 
- Requisito de Negócio: RN1
- Requisito Funcional: RF-Login-Usuário

**Pré-Condições:**
- O endpoint de autenticação (/auth/login) deve estar operacional.
- O usuário de teste deve existir no banco de dados com credenciais válidas.
- Os dados necessários para a requisição (JSON com username e password) devem estar disponíveis.

---

| Passo | Ação                                                                 | Resultados Esperados                               |
|-------|----------------------------------------------------------------------|----------------------------------------------------|
| 1     | Enviar requisição POST para o endpoint `/api/login`                  | O sistema recebe a requisição.                     |
|       | com o payload:                                                       |                                                    |
|       | `{ "username": "admin", "password": "admin" }`        |                                                    |
| 2     | Verificar o status da resposta HTTP                                  | Status HTTP 200 (OK) é retornado.                  |
| 3     | Validar a presença de token de autenticação na resposta              | O corpo da resposta contém um token válido.        |
| 4     | Enviar requisição POST com credenciais incorretas                    | Status HTTP 401 (Unauthorized) é retornado.        |

---

**Pós-Condições:**
- Usuário autenticado recebe um token de acesso válido.
- Tentativas inválidas de login retornam erro e não geram token.

## Validar retorno de erro ao informar credenciais inválidas

**ID:** CT-RN2-001

**Título:** Verificar se o sistema retorna o código de erro 401 ao tentar realizar login com credenciais inválidas.

**Prioridade:** Alta

**Rastreabilidade:** 
- Requisito de Negócio: RN2
- Requisito Funcional: RF-Login-Erro-Credenciais-Invalidas

**Pré-Condições:**
- O endpoint de autenticação `/api/login` deve estar operacional.
- O usuário de teste NÃO deve possuir as credenciais informadas no banco de dados.
- Os dados para execução do teste (JSON inválido: username ou password incorretos) devem estar preparados.

---

| Passo | Ação                                                                 | Resultados Esperados                               |
|-------|----------------------------------------------------------------------|----------------------------------------------------|
| 1     | Enviar requisição POST para o endpoint `/api/login`                  | O sistema recebe a requisição.                     |
|       | com o payload:                                                       |                                                    |
|       | `{ "username": "usuario_teste", "password": "senha_incorreta" }`     |                                                    |
| 2     | Verificar o status da resposta HTTP                                  | Status HTTP 401 (Unauthorized) é retornado.        |
| 3     | Validar o corpo da resposta para mensagem de erro apropriada         | O corpo da resposta contém a mensagem:             |
|       |                                                                      | "Credenciais inválidas" ou equivalente.            |

---

**Pós-Condições:**
- Nenhum token de autenticação é gerado.
- O usuário permanece não autenticado no sistema.


## Cadastro de animal com nome duplicado para o mesmo tutor

**ID:** CT-RN3-001

**Título:** Verificar que não é permitido cadastrar dois animais com o mesmo nome para o mesmo tutor.

**Prioridade:** Alta

**Rastreabilidade:**
- Requisito de Negócio: RN3
- Requisito Funcional: RF-Cadastro-Animal-Restricao-Nome

**Pré-Condições:**
- O endpoint de cadastro de animais (/api/animais) deve estar operacional.
- O tutor de teste deve existir no banco de dados.
- O animal com nome "Rex" já deve estar cadastrado para o tutor de teste.

---

| Passo | Ação                                                                           | Resultados Esperados                        |
|-------|--------------------------------------------------------------------------------|---------------------------------------------|
| 1     | Enviar requisição POST para o endpoint `/api/animais`                           | O sistema recebe a requisição.              |
|       | com o payload: `{ "nome": "Rex", "tutor_id": "tutor_teste" }`                  |                                             |
| 2     | Enviar nova requisição POST para o mesmo endpoint com mesmo nome e tutor        | O sistema recebe a requisição.              |
|       | `{ "nome": "Rex", "tutor_id": "tutor_teste" }`                                 |                                             |
| 3     | Verificar o status e mensagem da resposta da segunda requisição                 | Sistema retorna erro, como HTTP 400/409 com |
|       |                                                                                | mensagem: "Já existe um animal com esse nome para este tutor." |

---

**Pós-Condições:**
- O segundo animal com nome duplicado não é cadastrado para o mesmo tutor.
- O sistema impede a duplicidade, mantendo a integridade dos dados.

## Cadastro de animal com idade não inteira ou não positiva

**ID:** CT-RN4-001

**Título:** Validar que não é permitido cadastrar um animal cuja idade não seja um número inteiro positivo.

**Prioridade:** Alta

**Rastreabilidade:**
- Requisito de Negócio: RN4
- Requisito Funcional: RF-Cadastro-Animal-Restricao-Idade

**Pré-Condições:**
- O endpoint de cadastro de animais (/api/animais) deve estar operacional.
- O tutor de teste deve existir no banco de dados.

---

| Passo | Ação                                                                                  | Resultados Esperados                        |
|-------|---------------------------------------------------------------------------------------|---------------------------------------------|
| 1     | Enviar requisição POST para o endpoint `/api/animais` com idade negativa              | Sistema retorna erro (HTTP 400/422)         |
|       | Payload: `{ "nome": "Bidu", "tutor_id": "tutor_teste", "idade": -2 }`                | Mensagem: "A idade deve ser um inteiro positivo." |
| 2     | Enviar requisição POST para o endpoint `/api/animais` com idade zero                  | Sistema retorna erro (HTTP 400/422)         |
|       | Payload: `{ "nome": "Bidu", "tutor_id": "tutor_teste", "idade": 0 }`                 | Mensagem: "A idade deve ser um inteiro positivo." |
| 3     | Enviar requisição POST para o endpoint `/api/animais` com idade decimal ou texto      | Sistema retorna erro (HTTP 400/422)         |
|       | Payload: `{ "nome": "Bidu", "tutor_id": "tutor_teste", "idade": 3.5 }`               | Mensagem: "A idade deve ser um inteiro positivo." |
|       | Payload: `{ "nome": "Bidu", "tutor_id": "tutor_teste", "idade": "cinco" }`           | Mensagem: "A idade deve ser um inteiro positivo." |

---

**Pós-Condições:**
- Nenhum animal é cadastrado com idade inválida.
- O sistema garante que somente animais com idade inteira positiva são aceitos.


## Usuário não autenticado não pode visualizar a lista de animais

**ID:** CT-RN5-001

**Título:** Verificar que o sistema impede usuários não autenticados de visualizar a lista de animais.

**Prioridade:** Alta

**Rastreabilidade:**
- Requisito de Negócio: RN5
- Requisito Funcional: RF-Restricao-Visualizacao-Animais

**Pré-Condições:**
- O endpoint de listagem de animais (/api/animais) deve estar operacional.
- Não deve ser fornecido token de autenticação válido na requisição.

---

| Passo | Ação                                                         | Resultados Esperados                           |
|-------|--------------------------------------------------------------|------------------------------------------------|
| 1     | Enviar requisição GET para o endpoint `/api/animais`         | O sistema recebe a requisição.                 |
|       | sem qualquer informação/transmissão de credenciais            |                                                |
| 2     | Verificar o status da resposta HTTP                          | Sistema retorna erro HTTP 401 (Unauthorized)   |
| 3     | Validar o corpo da resposta para mensagem de acesso negado    | Corpo da resposta contém mensagem de erro:     |
|       |                                                              | "Usuário não autenticado" ou equivalente       |

---

**Pós-Condições:**
- Nenhuma informação da lista de animais é exibida ao usuário não autenticado.
- O sistema mantém a restrição de acesso.

## Retorno de array vazio quando não há animais cadastrados

**ID:** CT-RN6-001

**Título:** Verificar que o endpoint retorna um array vazio e status 200 quando não há animais cadastrados.

**Prioridade:** Alta

**Rastreabilidade:**
- Requisito de Negócio: RN6
- Requisito Funcional: RF-Lista-Animais-ArrayVazio

**Pré-Condições:**
- O endpoint de listagem de animais (/api/animais) deve estar operacional.
- Nenhum animal deve estar cadastrado no banco de dados.
- O usuário deve estar autenticado e possuir permissão para consultar a lista.

---

| Passo | Ação                                                         | Resultados Esperados                           |
|-------|--------------------------------------------------------------|------------------------------------------------|
| 1     | Enviar requisição GET autenticada para o endpoint `/api/animais` | O sistema recebe a requisição.             |
| 2     | Verificar o status da resposta HTTP                          | Sistema retorna HTTP 200 (OK).                 |
| 3     | Validar o corpo da resposta                                  | Corpo da resposta contém um array vazio: `[]`. |
|       |                                                              | Nenhuma mensagem de erro deve estar presente.  |

---

**Pós-Condições:**
- Nenhuma informação de animais é retornada.
- O sistema apresenta o array vazio e status 200, sem mensagem de erro.

## Retorno de erro ao consultar animal inexistente

**ID:** CT-RN7-001

**Título:** Verificar que o sistema retorna erro ao tentar buscar um animal que não existe.

**Prioridade:** Alta

**Rastreabilidade:**
- Requisito de Negócio: RN7
- Requisito Funcional: RF-Consulta-Animal-Inexistente

**Pré-Condições:**
- O endpoint de consulta de animal (/api/animais/{id}) deve estar operacional.
- O usuário deve estar autenticado e possuir permissão para consultar animais.
- O ID de animal informado na requisição não deve existir no banco de dados.

---

| Passo | Ação                                                                                                  | Resultados Esperados                              |
|-------|-------------------------------------------------------------------------------------------------------|---------------------------------------------------|
| 1     | Enviar requisição GET autenticada para o endpoint `/api/animais/{id_inexistente}`                     | O sistema recebe a requisição.                    |
| 2     | Verificar o status da resposta HTTP                                                                   | Sistema retorna HTTP 404 (Not Found) ou equivalente|
| 3     | Validar o corpo da resposta para mensagem de erro apropriada                                          | Corpo da resposta contém mensagem de erro:        |
|       |                                                                                                       | "Animal não encontrado" ou equivalente            |

---

**Pós-Condições:**
- Nenhuma informação de animal é retornada.
- Sistema retorna erro e indica ausência do animal solicitado.

## Usuário não autenticado não pode consultar animal

**ID:** CT-RN8-001

**Título:** Verificar que o sistema impede usuários não autenticados de realizar consulta por animal.

**Prioridade:** Alta

**Rastreabilidade:**
- Requisito de Negócio: RN8
- Requisito Funcional: RF-Restricao-Consulta-Animal

**Pré-Condições:**
- O endpoint de consulta de animais (/api/animais/{id}) deve estar operacional.
- O ID de um animal válido deve existir no banco de dados.
- A requisição deve ser realizada sem transmitir token de autenticação válido.

---

| Passo | Ação                                                                    | Resultados Esperados                       |
|-------|-------------------------------------------------------------------------|--------------------------------------------|
| 1     | Enviar requisição GET para o endpoint `/api/animais/{id_valido}`        | O sistema recebe a requisição.             |
|       | sem qualquer informação/transmissão de credenciais                      |                                            |
| 2     | Verificar o status da resposta HTTP                                     | Sistema retorna erro HTTP 401 (Unauthorized)|
| 3     | Validar o corpo da resposta para mensagem de acesso negado              | Corpo da resposta contém mensagem de erro: |
|       |                                                                         | "Usuário não autenticado" ou equivalente   |

---

**Pós-Condições:**
- Nenhuma informação do animal consultado é exibida ao usuário não autenticado.
- O sistema mantém a restrição de acesso.

## Usuário não autenticado não pode alterar dados de animal

**ID:** CT-RN9-001

**Título:** Verificar que apenas usuários autenticados podem alterar os dados de um animal.

**Prioridade:** Alta

**Rastreabilidade:**
- Requisito de Negócio: RN9
- Requisito Funcional: RF-Restricao-Alteracao-Animal

**Pré-Condições:**
- O endpoint de atualização de animal (/api/animais/{id}) deve estar operacional.
- O ID de um animal válido deve existir no banco de dados.
- A requisição de alteração deve ser realizada sem transmitir token de autenticação válido.

---

| Passo | Ação                                                                  | Resultados Esperados                       |
|-------|-----------------------------------------------------------------------|--------------------------------------------|
| 1     | Enviar requisição PUT/PATCH para o endpoint `/api/animais/{id_valido}`| O sistema recebe a requisição.             |
|       | sem qualquer informação/transmissão de credenciais                    |                                            |
|       | com um payload para alteração (ex: `{ "nome": "NovoNome" }`)          |                                            |
| 2     | Verificar o status da resposta HTTP                                   | Sistema retorna erro HTTP 401 (Unauthorized)|
| 3     | Validar o corpo da resposta para mensagem de acesso negado            | Corpo da resposta contém mensagem de erro: |
|       |                                                                       | "Usuário não autenticado" ou equivalente   |

---

**Pós-Condições:**
- Nenhuma alteração é realizada nos dados do animal.
- O sistema mantém a restrição de acesso para alteração.