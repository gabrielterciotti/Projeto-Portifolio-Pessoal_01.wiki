#Realizar Login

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





