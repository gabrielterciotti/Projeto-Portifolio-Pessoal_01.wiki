## Login do Usuário (RN1)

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

## Validar retorno de erro ao informar credenciais inválidas (RN2)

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


## Cadastro de animal com nome duplicado para o mesmo tutor (RN3)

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