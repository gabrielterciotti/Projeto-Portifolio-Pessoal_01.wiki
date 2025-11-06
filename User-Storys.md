# User Stories Baseadas nas Regras de Negócio

---

## 1. Realizar Login

### User Story — Realizar login com autenticação de credenciais
**Como** usuário cadastrado  
**Quero** realizar login utilizando nome de usuário e senha válidos  
**Para que** eu possa acessar o meu painel no sistema

**Critérios de Aceitação**
- O usuário só poderá realizar login se fornecer um nome de usuário e senha válidos.
- Caso o usuário informe credenciais inválidas, o sistema deve retornar um erro com o código de resposta 401 (Unauthorized).

---

## 2. Registrar Animal

### User Story — Cadastro de Animal pelo Tutor
**Como** tutor  
**Quero** cadastrar um novo animal com um nome único entre meus animais e uma idade válida  
**Para que** minhas informações fiquem organizadas e corretas no sistema

**Critérios de Aceitação**
- Não é permitido cadastrar dois animais com o mesmo nome para o mesmo tutor.
- A idade do animal deve ser um número inteiro positivo.

---

## 3. Listar Todos os Animais

### User Story — Visualizar Lista de Animais
**Como** usuário autenticado  
**Quero** visualizar a lista de todos os animais cadastrados  
**Para que** eu possa consultar os animais disponíveis no sistema

**Critérios de Aceitação**
- Usuários não autenticados não podem visualizar a lista de animais.
- Se não houver nenhum animal cadastrado, o endpoint deve retornar um array vazio ([]) com status 200, sem mensagem de erro.

---

## 4. Realizar Busca por Animal

### User Story — Consultar Animal Específico
**Como** usuário autenticado  
**Quero** consultar um animal específico pelo seu identificador  
**Para que** eu possa ver detalhes de determinado animal

**Critérios de Aceitação**
- Retornar erro caso o animal solicitado não exista.
- Usuários não autenticados não podem realizar a consulta por um animal.

---

## 5. Alterar Dados do Animal

### User Story — Alteração de Dados de Animal
**Como** usuário autenticado  
**Quero** alterar os dados de um animal cadastrado  
**Para que** as informações do animal estejam sempre atualizadas e corretas

**Critérios de Aceitação**
- Apenas usuários autenticados podem alterar os dados de um animal.
- Não é permitido alterar o nome do animal para um nome já existente para o mesmo tutor.

---

## 6. Excluir Animal

### User Story — Exclusão de Animal
**Como** tutor  
**Quero** excluir um animal cadastrado que pertence a mim  
**Para que** eu possa remover registros desnecessários ou incorretos

**Critérios de Aceitação**
- O animal só poderá ser excluído se existir no banco de dados. Caso o ID informado não corresponda a um animal cadastrado, a API deve retornar status 404 com uma mensagem de erro apropriada.
- Ao se informar um número de ID de animal válido, o sistema deverá permitir a sua exclusão.

---

## 7. Registrar Alimentação

### User Story — Registrar Alimentação de Animal
**Como** tutor de animal ativo  
**Quero** registrar alimentações para meus animais garantindo que não haja duplicidade de registros para o mesmo horário  
**Para que** o histórico alimentar do animal esteja correto

**Critérios de Aceitação**
- Só é possível registrar alimentação para animais existentes e ativos.
- Não é permitido registrar duas alimentações para o mesmo animal no mesmo horário.

---

## 8. Listar Todas as Alimentações

### User Story — Visualizar Histórico Geral de Alimentações
**Como** usuário autenticado  
**Quero** acessar o histórico de todas as alimentações registradas no sistema  
**Para que** eu possa monitorar a rotina alimentar dos animais

**Critérios de Aceitação**
- Se não houver nenhum registro de alimentação cadastrado, o endpoint deve retornar um array vazio sem exibir mensagem de erro.
- Apenas usuários autenticados podem acessar o histórico de alimentações.

---

## 9. Listar Alimentações de um Animal

### User Story — Visualizar Histórico de Alimentações de Um Animal
**Como** usuário autenticado  
**Quero** acessar o histórico de alimentações de um animal específico  
**Para que** eu possa monitorar sua rotina alimentar individualmente

**Critérios de Aceitação**
- O endpoint só retorna a lista de alimentações se o animal com o animalId informado existir. Caso contrário, a API deve retornar status 404 com uma mensagem de erro apropriada.
- Se o animal existir, mas não houver nenhum registro de alimentação para ele, o endpoint deve retornar um array vazio ([]) com status 200, sem mensagem de erro.

---

## 10. Excluir Alimentação

### User Story — Exclusão de Registro de Alimentação
**Como** tutor  
**Quero** excluir um registro de alimentação de animal pelo seu identificador  
**Para que** eu possa remover registros alimentares incorretos

**Critérios de Aceitação**
- O registro de alimentação só poderá ser excluído se existir no banco de dados. Caso o ID informado não corresponda a um registro cadastrado, a API deve retornar status 404 com uma mensagem de erro apropriada.
- Ao se informar um número de ID de alimentação válido, o sistema deverá permitir a sua exclusão.