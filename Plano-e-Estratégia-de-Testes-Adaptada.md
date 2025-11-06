
# Plano e Estratégia de Testes Adaptada
Baseado na ISO-29119-3  

---

## 1. Épico e Estimativa Geral de Esforço em Testes

**Épico:** Gerenciamento de Animais e Alimentações com Autenticação de Usuário  
**Estimativa Geral de Esforço:** Média — 10 dias de testes funcionais manuais

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|--------|------------|----------|
| US01 | Realizar login com autenticação de credenciais | 1 dia |
| US02 | Cadastro de Animal pelo Tutor | 1 dia |
| US03 | Visualizar lista de todos os animais cadastrados | 1 dia |
| US04 | Consultar animal específico | 1 dia |
| US05 | Alteração de dados de um animal cadastrado | 1 dia |
| US06 | Exclusão de animal | 1 dia |
| US07 | Registrar alimentação de animal | 1 dia |
| US08 | Visualizar histórico geral de alimentações | 1 dia |
| US09 | Visualizar histórico de alimentações de um animal | 1 dia |
| US10 | Exclusão de registro de alimentação | 1 dia |

---

## 3. Condições de Teste e Camadas

### US01: Realizar login com autenticação de credenciais
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT01 | Login com credenciais válidas | Retornar 200 e token de acesso | API |
| CT02 | Login com credenciais inválidas | Retornar 401 Unauthorized | API |

### US02: Cadastro de Animal pelo Tutor
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT03 | Cadastrar novo animal com nome único e idade válida | Retornar 201 Created | API |
| CT04 | Tentar cadastrar animal com nome duplicado | Retornar erro de validação | API |
| CT05 | Tentar cadastrar animal com idade inválida | Retornar erro de validação | API |

### US03: Visualizar lista de todos os animais
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT06 | Usuário autenticado lista animais | Retornar lista de animais | API |
| CT07 | Usuário não autenticado tenta listar | Retornar 401 Unauthorized | API |
| CT08 | Nenhum animal cadastrado | Retornar [] com 200 | API |

### US04: Consultar animal específico
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT09 | Consultar animal existente | Retornar dados do animal | API |
| CT10 | Consultar animal inexistente | Retornar 404 Not Found | API |
| CT11 | Usuário não autenticado tenta consultar | Retornar 401 Unauthorized | API |

### US05: Alteração de dados de animal
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT12 | Alterar dados válidos do animal | Retornar 200 OK | API |
| CT13 | Tentar alterar nome duplicado | Retornar erro de validação | API |
| CT14 | Usuário não autenticado tenta alterar | Retornar 401 Unauthorized | API |

### US06: Exclusão de animal
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT15 | Excluir animal existente | Retornar 204 No Content | API |
| CT16 | Excluir animal inexistente | Retornar 404 Not Found | API |

### US07: Registrar alimentação de animal
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT17 | Registrar alimentação válida | Retornar 201 Created | API |
| CT18 | Registrar alimentação duplicada no mesmo horário | Retornar erro de validação | API |
| CT19 | Registrar alimentação para animal inexistente | Retornar erro de validação | API |

### US08: Visualizar histórico geral de alimentações
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT20 | Listar alimentações autenticado | Retornar lista de alimentações | API |
| CT21 | Nenhuma alimentação cadastrada | Retornar [] com 200 | API |
| CT22 | Usuário não autenticado tenta listar | Retornar 401 Unauthorized | API |

### US09: Visualizar histórico de alimentações de um animal
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT23 | Animal existente com registros | Retornar lista de alimentações | API |
| CT24 | Animal existente sem registros | Retornar [] com 200 | API |
| CT25 | Animal inexistente | Retornar 404 Not Found | API |

### US10: Exclusão de registro de alimentação
| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| CT26 | Excluir alimentação existente | Retornar 204 No Content | API |
| CT27 | Excluir alimentação inexistente | Retornar 404 Not Found | API |

---

## 4. Missões de Teste Exploratório

**Missão 1:** Verificar consistência dos endpoints de autenticação, cadastro e listagem, validando restrições e mensagens de erro.  
**Missão 2:** Testar integridade das operações de CRUD de animais e alimentações simulando fluxo completo de uso.

---

## 5. Testes Não-Funcionais

| Tipo | Teste | Resultado Esperado |
|------|--------|--------------------|
| Usabilidade | Verificar clareza das mensagens de erro retornadas pela API | Mensagens claras e padronizadas |
| Compatibilidade | Testar consumo dos endpoints em diferentes clientes HTTP | Retorno consistente |

---

## 6. Automação de Testes

| ID | Condição | Resultado Esperado | Camada |
|----|-----------|--------------------|---------|
| AT01 | Validar login e autenticação via token | Retornar 200 com token válido | API |
| AT02 | CRUD completo de animal | Sucesso em todas as operações | API |
| AT03 | CRUD de alimentação | Sucesso em todas as operações | API |

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|------|------|--------------|---------|
| Usuário padrão autenticado | Mock | QA | Criado |
| Animais de teste (com e sem duplicidade) | Mock | QA | Criado |
| Alimentações de teste | Mock | QA | Criado |

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|----|----------|---------|
| DF01 | API não retorna mensagem específica em 401 | API |
| DF02 | Validação de duplicidade de nome de animal sensível a maiúsculas/minúsculas | API |
