
## 1. Épico e Estimativa Geral de Esforço em Testes

**Épico:** Gerenciamento de Animais e Alimentações com Autenticação de Usuário  
**Estimativa Geral de Esforço:** Esforço mediano para execução dos testes funcionais

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|--------|------------|----------|
| US01 | Realizar login com autenticação de credenciais | 2 sp |
| US02 | Cadastro de Animal pelo Tutor | 2 sp |
| US03 | Visualizar lista de todos os animais cadastrados | 1 sp |
| US04 | Consultar animal específico | 1 sp |
| US05 | Alteração de dados de um animal cadastrado | 2 sp |
| US06 | Exclusão de animal | 1 sp |
| US07 | Registrar alimentação de animal | 2 sp |
| US08 | Visualizar histórico geral de alimentações | 1 sp |
| US09 | Visualizar histórico de alimentações de um animal | 1 sp |
| US10 | Exclusão de registro de alimentação | 1 sp |

---

## 3. Condições de Teste e Camadas



### US01: Realizar login com autenticação de credenciais

- **CT01 → CT-RN1-001:** Verificar se o usuário pode realizar login apenas utilizando nome de usuário e senha válidos.  
  **Camada:** API  
  **Resultado Esperado:** Login será realizado e será gerado um token válido.

- **CT02 → CT-RN2-001:** Verificar se o sistema retorna o código de erro 401 ao tentar realizar login com credenciais inválidas.  
  **Camada:** API  
  **Resultado Esperado:** Retornar 401 Unauthorized com mensagem de erro apropriada.

---

### US02: Cadastro de Animal pelo Tutor

- **CT03 → CT-RN3-001:** Verificar que não é permitido cadastrar dois animais com o mesmo nome para o mesmo tutor.  
  **Camada:** API  
  **Resultado Esperado:** Retornar erro HTTP 400 e não realizar o cadastro do animal de mesmo nome para o mesmo tutor.

- **CT04 → CT-RN4-001:** Validar que não é permitido cadastrar um animal cuja idade não seja um número inteiro positivo.  
  **Camada:** API  
  **Resultado Esperado:** Retornar erro HTTP 400 com mensagem de validação de idade caso seja tentado cadastrar um animal cuja idade não seja um número inteiro positivo.  

---

### US03: Visualizar lista de todos os animais

- **CT05 → CT-RN5-001:** Verificar que o sistema impede usuários não autenticados de visualizar a lista de animais.  
  **Camada:** API  
  **Resultado Esperado:** Retornar erro HTTP 401 Unauthorized e não permitir a visualização da lista

- **CT06 → CT-RN6-001:** Verificar que o endpoint retorna um array vazio e status 200 quando não há animais cadastrados.  
  **Camada:** API  
  **Resultado Esperado:** Retornar [] e status 200 OK caso não haja animais cadastrados

---

### US04: Consultar animal específico

- **CT07 → CT-RN7-001:** Verificar que o sistema retorna erro ao tentar buscar um animal que não existe.  
  **Camada:** API  
  **Resultado Esperado:** Retornar 404 Not Found com mensagem apropriada.

- **CT08 → CT-RN8-001:** Verificar que o sistema impede usuários não autenticados de realizar consulta por animal.  
  **Camada:** API  
  **Resultado Esperado:** Retornar 401 Unauthorized com mensagem de acesso não autorizado.

---

### US05: Alteração de dados de animal

- **CT09 → CT-RN9-001:** Verificar que apenas usuários autenticados podem alterar os dados de um animal.  
  **Camada:** API  
  **Resultado Esperado:** Retornar 401 Unauthorized ao tentar alterar os dados de um animal sem autenticação.

- **CT10 → CT-RN10-001:** Verificar que o sistema impede que o nome de um animal seja alterado para um nome já existente para o mesmo tutor.  
  **Camada:** API  
  **Resultado Esperado:** Retornar erro HTTP 400 Bad Request ao usuário.

---

### US06: Exclusão de animal

- **CT11 → CT-RN11-001:** Verificar que o sistema retorna erro ao tentar excluir um animal inexistente.  
  **Camada:** API  
  **Resultado Esperado:** Retornar 404 Not Found e não permitir a exclusão do animal

- **CT12 → CT-RN12-001:** Verificar que o sistema permite a exclusão de um animal ao informar um número de ID válido.  
  **Camada:** API  
  **Resultado Esperado:** Retornar 200 e realizar a exclusão do animal

---

### US07: Registrar alimentação de animal

- **CT13 → CT-RN13-001:** Verificar que o sistema permite registrar alimentação apenas para animais existentes e ativos.  
  **Camada:** API  
  **Resultado Esperado:** Criar o registro da alimentação e retornar 201 Created

- **CT14 → CT-RN14-001:** Verificar que o sistema impede o registro de duas alimentações para o mesmo animal no mesmo horário.  
  **Camada:** API  
  **Resultado Esperado:** Retornar mensagem de erro 400 e não realizare o registro da alimentação.

---

### US08: Visualizar histórico geral de alimentações

- **CT15 → CT-RN15-001:** Verificar que o endpoint retorna um array vazio e status 200 quando não há registros de alimentação cadastrados.  
  **Camada:** API  
  **Resultado Esperado:** Retornar um array vazio e o código de retorno 200.

- **CT16 → CT-RN16-001:** Verificar que o sistema impede usuários não autenticados de acessar o histórico de alimentações de um animal.  
  **Camada:** API  
  **Resultado Esperado:** Não permitir o acesso às alimentações dos animais e retornar 401 Unauthorized.

---

### US09: Visualizar histórico de alimentações de um animal

- **CT17 → CT-RN17-001:** Verificar que o endpoint retorna erro ao tentar acessar a lista de alimentações de um animal inexistente.  
  **Camada:** API  
  **Resultado Esperado:** Retornar na resposta da requisição o código 404 Not Found.

- **CT18 → CT-RN18-001:** Verificar que o endpoint retorna array vazio e status 200 quando o animal existe mas não há registros de alimentação.  
  **Camada:** API  
  **Resultado Esperado:** Retornar um array vazio e status 200 OK.

---

### US10: Exclusão de registro de alimentação

- **CT19 → CT-RN19-001:** Verificar que o sistema retorna erro ao tentar excluir um registro de alimentação inexistente.  
  **Camada:** API  
  **Resultado Esperado:** Retornar 404 Not Found.

- **CT20 → CT-RN20-001:** Verificar que o sistema permite a exclusão de um registro de alimentação ao informar um número de ID válido.  
  **Camada:** API  
  **Resultado Esperado:** Sistema realizar a exclusão e retornar 200 OK.

---

## 4. Missões de Teste Exploratório

**Missão 1:** Verificar consistência dos endpoints de autenticação, cadastro e listagem, validando restrições e mensagens de erro.  
**Missão 2:** Testar integridade das operações de CRUD de animais e alimentações simulando fluxo completo de uso.

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|--------|--------------------|
| Performance| Verificar se a API suporta a utilização por múltiplos usuários simultâneos | API processar as informações dentro do intervalo de tempo esperado |


---


