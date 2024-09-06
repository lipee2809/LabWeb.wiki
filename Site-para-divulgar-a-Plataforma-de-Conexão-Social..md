| Id | Descrição           | Entrada             | Saída             | Pré-condições            | 
|---- | ------------------- | ------------------- | ----------------- | -------------------------- |
| RF01   | Cadastro de doadores e ONGs                | Dados pessoais e informações da ONG          | Perfil criado                                | Usuário não deve ter um cadastro pré-existente |
| RF02   | Listagem de necessidades pelas ONGs        | Tipos de necessidade (alimentos, roupas etc.)| Necessidades publicadas no perfil da ONG     | ONG cadastrada                               |
| RF03   | Doações diretas                            | Valor da doação ou itens a serem doados      | Confirmação da doação                        | ONG com necessidade publicada                |
| RF04   | Mapa interativo de ONGs                    | Localização geográfica                       | Mapa mostrando ONGs e suas necessidades      | ONGs cadastradas com endereço registrado     |
| RF05   | Avaliação e comentários                    | Avaliação (nota) e comentário                | Avaliação publicada no perfil da ONG         | Doação realizada                             |
| RF06   | Notificações sobre novos pedidos ou ONGs   | Cadastro de usuário                          | Alerta de novo pedido ou nova ONG            | Perfil de usuário ativo                      |
| RF07   | Dashboard para ONGs                        | Dados da ONG e doações recebidas             | Relatórios e status atualizados              | ONG cadastrada                               |
| RF08   | Filtro de pesquisa                         | Localização, tipo de ajuda                   | Lista filtrada de ONGs                       | ONGs com perfis ativos                       |
| RF09   | Relatórios de transparência                | Dados sobre uso das doações                  | Relatório acessível no perfil da ONG         | Doações realizadas                           |
| RF10   | Sistema de mensagens entre doadores e ONGs | Mensagem de texto                            | Mensagem enviada/recebida                    | Usuário e ONG cadastrados                    |



