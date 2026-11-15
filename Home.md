# Wiki - Sprint 2

**Grupo:** Grupo 08

**Sprint Entregue:** Sprint 2

**Integrantes:**

* Natália Leal - 221021581
* Pedro de Paula - 231036050
* Kassio Gandara de Souza - 180140540
* Isabela de Souza - 190088931
* Adriano Lopes - 170097960

**Links:** [Repositório do grupo](https://github.com/natileal22/UnB_RU) · [Kanban da Sprint 2](https://github.com/users/Kassio-Souza/projects/3) · [README com instruções de execução](https://github.com/natileal22/UnB_RU/blob/feat/sprint2-kassio/README.MD) · [Wiki da Sprint 1](Sprint-1) · [Detalhes da Sprint 2](Sprint-2)

---

## 1. Papéis da Equipe
* **Scrum Master:** Isabela de Souza
* **Product Owner (PO):** Adriano Lopes

## 2. Funcionalidades da Sprint 2 e responsáveis

Na Sprint 2 as funcionalidades especificadas em BDD na Sprint 1 foram implementadas em Rails, com testes RSpec e Cucumber rodando no CI do GitHub Actions. As regras de negócio de cada funcionalidade estão na página [Sprint 1](Sprint-1), e o que foi feito em cada uma está na página [Sprint 2](Sprint-2).

| # | Funcionalidade | Responsável | Status | Rota principal | Perfil |
|---|---|---|---|---|---|
| 1 | Cadastro de usuário | Adriano Lopes | Implementada | `/cadastro/new` | Visitante |
| 2 | Recarga de saldo | Natália Leal | Implementada | `/recarga` | Estudante |
| 3 | Extrato e histórico | Kassio Gandara de Souza | Implementada | `/extrato` | Estudante |
| 4 | Autenticação do funcionário | Pedro de Paula | Implementada | `/operador/entrar` | Funcionário e administrador |
| 5 | Configuração do ponto de acesso | Isabela de Souza | Implementada | `/ponto-de-acesso` | Funcionário |
| 6 | Validação de entrada | Isabela de Souza | Implementada | `/catracas/:id` | Funcionário |
| 7 | Histórico local da catraca | Kassio Gandara de Souza | Implementada | `/operador/historico` | Funcionário |
| 8 | Gestão de restaurantes e catracas | Kassio Gandara de Souza | Implementada | `/admin/restaurantes` | Administrador |
| 9 | Relatório global de acessos | Adriano Lopes | Implementada | `/admin/relatorio` | Administrador |
| 10 | Cardápio da refeição atual | Natália Leal | Implementada | `/cardapio` | Todos |
| 11 | Exportação em PDF do histórico do estudante | Pedro de Paula | **Não implementada** (só o cenário BDD) | | Estudante |
| 12 | Exportação em PDF do relatório de operação | Kassio Gandara de Souza | Implementada | `/admin/relatorio/exportar` | Administrador |

As funcionalidades de FastPass (turnos, cotas e sorteio) são bônus e ficaram fora do escopo da Sprint 2.

## 3. Padrões Adotados pelo Grupo
* **Padrão de Commits:** Conventional Commits, com prefixos como `feat:`, `fix:`, `docs:` e `test:`, para manter o histórico organizado.
* **Política de Branching:** A partir da branch da sprint (`sprint-2`), cada membro cria uma branch isolada de feature ou fix. Ao terminar, abre um Pull Request de volta para a branch da sprint, e no fim o grupo abre o Pull Request da sprint para a `main` do repositório principal.
* **Política de Revisão:** Todo Pull Request é revisado e aprovado por pelo menos um membro diferente do grupo antes do merge.
* **Testes:** cada funcionalidade tem cenários BDD (Cucumber, com Capybara) e testes RSpec de model, service e request. O CI roda todos eles e o RuboCop a cada push.
