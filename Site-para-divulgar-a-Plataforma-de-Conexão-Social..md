Requisitos funcionais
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


Requisitos não funcionais

Tipo | Descrição
-- | --
Escalabilidade | A plataforma deve suportar um aumento no número de usuários e ONGs cadastradas sem perda de desempenho.
Segurança | Implementação de criptografia e autenticação para proteger dados dos usuários e das ONGs.
Desempenho | As páginas devem carregar em menos de 3 segundos para garantir uma boa experiência do usuário.
Acessibilidade | Conformidade com as diretrizes WCAG para garantir acessibilidade a pessoas com deficiência.
Compatibilidade | Suporte a múltiplos navegadores (Chrome, Firefox, Safari) e dispositivos (desktop, tablets, smartphones).
Backup e Recuperação | Sistema automático de backup de dados e capacidade de recuperação em caso de falhas.
Alta Disponibilidade | A plataforma deve estar disponível pelo menos 99,9% do tempo, minimizando o tempo de inatividade.
Manutenibilidade | Estrutura de código organizada para permitir fácil manutenção e atualização sem interrupções.
Privacidade | Conformidade com a LGPD para garantir proteção de dados pessoais e sensíveis.
Usabilidade | Interface intuitiva, fácil de navegar, com uma experiência fluida para todos os tipos de usuários.
