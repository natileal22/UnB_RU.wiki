# Wiki - Sprint 2

**Grupo:** Grupo 08

**Sprint Entregue:** Sprint 2

**Integrantes:**

* Natália Leal - 221021581
* Pedro de Paula - 231036050
* Kassio Gandara de Souza - 180140540
* Isabela de Souza - 190088931
* Adriano Lopes - 170097960

**Links:** [Aplicação no ar](https://unb-ru.onrender.com) · [Repositório do grupo](https://github.com/natileal22/UnB_RU) · [Kanban da Sprint 2](https://github.com/users/Kassio-Souza/projects/3) · [README com instruções de execução](https://github.com/natileal22/UnB_RU/blob/feat/sprint2-kassio/README.MD) · [Wiki da Sprint 1](Sprint-1) · [Detalhes da Sprint 2](Sprint-2)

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

## 4. Tecnologias e infraestrutura

A aplicação está no ar em https://unb-ru.onrender.com. O primeiro acesso depois de um tempo parado leva de 30 a 60 segundos, porque o plano gratuito do Render hiberna após 15 minutos sem acesso. O endereço `/up` é o health check.

* **Linguagem e framework:** Ruby 3.3.12 e Rails 8.1, com Puma como servidor.
* **Assets:** Propshaft com importmap.
* **Banco de dados:** PostgreSQL gerenciado no Supabase, conectado pelo Session Pooler (IPv4, porta 5432, SSL obrigatório). Os testes usam um PostgreSQL local.
* **Hospedagem:** Render, web service gratuito, região Oregon, branch `sprint-2`.
* **CI e CD:** GitHub Actions. O `ci.yml` roda RSpec, Cucumber e RuboCop, e o `cd.yml` dispara o deploy no Render pelo deploy hook quando o CI passa na `main`.
* **Testes e qualidade:** RSpec e Cucumber com Capybara (rack_test), e RuboCop.
* **Protótipo:** telas no Figma.
* **Acesso:** estudantes entram em `/login`, e funcionários e administradores em `/operador/entrar` (o administrador também é funcionário, então a porta de entrada é a mesma).
