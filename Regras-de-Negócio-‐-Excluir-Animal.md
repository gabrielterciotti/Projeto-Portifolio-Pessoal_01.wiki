1. O animal só poderá ser excluído se existir no banco de dados. Caso o ID informado não corresponda a um animal cadastrado, a API deve retornar status 404 com uma mensagem de erro apropriada.
2. Ao excluir um animal, todas as alimentações relacionadas a ele também devem ser removidas.
