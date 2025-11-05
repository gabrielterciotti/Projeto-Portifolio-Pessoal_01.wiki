## # Caso de Teste: Login do Usuário (RN1)

**ID:** CT-RN1-001

**Título:** Verificar se o usuário pode realizar login apenas utilizando nome de usuário e senha válidos.

**Prioridade:** Alta

**Rastreabilidade:** 
- Requisito de Negócio: RN1
- Requisito Funcional: RF-Login-Usuário

**Pré-Condições:**
- O endpoint de autenticação (/api/login) deve estar operacional.
- O usuário de teste deve existir no banco de dados com credenciais válidas.
- Os dados necessários para a requisição (JSON com username e password) devem estar disponíveis.

---

| Passo | Ação                                                                 | Resultados Esperados                               |
|-------|----------------------------------------------------------------------|----------------------------------------------------|
| 1     | Enviar requisição POST para o endpoint `/api/login`                  | O sistema recebe a requisição.                     |
|       | com o payload:                                                       |                                                    |
|       | `{ "username": "usuario_teste", "password": "senha_valida" }`        |                                                    |
| 2     | Verificar o status da resposta HTTP                                  | Status HTTP 200 (OK) é retornado.                  |
| 3     | Validar a presença de token de autenticação na resposta              | O corpo da resposta contém um token válido.        |
| 4     | Enviar requisição POST com credenciais incorretas                    | Status HTTP 401 (Unauthorized) é retornado.        |

---

**Pós-Condições:**
- Usuário autenticado recebe um token de acesso válido.
- Tentativas inválidas de login retornam erro e não geram token.
