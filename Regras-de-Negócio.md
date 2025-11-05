# Realizar Login

1. O usuário só poderá realizar login se fornecer um nome de usuário e senha válidos.
2. Ao se informar credenciais inválidas, deverá retornar um erro com o código de retorno 401.

# Registrar Animal

1. Não é permitido cadastrar dois animais com o mesmo nome para o mesmo tutor.
2. A idade do animal deve ser um número inteiro positivo.

# Listar Todos os Animais
1. Usuários não autenticados não podem visualizar a lista de animais.
2. Se não houver nenhum animal cadastrado, o endpoint deve retornar um array vazio ([]) com status 200, sem mensagem de erro.

# Realizar Busca por Animal
1. Retornar erro caso o animal solicitado não exista.
2. Usuários não autenticados não podem realizar a consulta por um animal.

# Alterar Dados do Animal

1. Apenas usuários autenticados podem alterar os dados de um animal.
2. Não é permitido alterar o nome do animal para um nome já existente para o mesmo tutor.

# Excluir Animal

1. O animal só poderá ser excluído se existir no banco de dados. Caso o ID informado não corresponda a um animal cadastrado, a API deve retornar status 404 com uma mensagem de erro apropriada.
2. Ao se informar um número de ID de animal válido, o sistema deverá permitir a sua exclusão.

# Registrar Alimentação

1. Só é possível registrar alimentação para animais existentes e ativos.
2. Não é permitido registrar duas alimentações para o mesmo animal no mesmo horário.

# Listar Todas as Alimentações

1. Se não houver nenhum registro de alimentação cadastrado, o endpoint deve retornar um array vazio sem exibir mensagem de erro
2. Apenas usuários autenticados podem acessar o histórico de alimentações.

# Listar Alimentações De um Animal

1. O endpoint só retorna a lista de alimentações se o animal com o animalId informado existir. Caso contrário, a API deve retornar status 404 com uma mensagem de erro apropriada.
2. Se o animal existir, mas não houver nenhum registro de alimentação para ele, o endpoint deve retornar um array vazio ([]) com status 200, sem mensagem de erro.

# Excluir Alimentação


1. O alimentação só poderá ser excluído se existir no banco de dados. Caso o ID informado não corresponda a um animal cadastrado, a API deve retornar status 404 com uma mensagem de erro apropriada.
2. Ao se informar um número de ID de animal válido, o sistema deverá permitir a sua exclusão.







