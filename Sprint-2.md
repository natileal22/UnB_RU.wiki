# Sprint 2: o que foi implementado

Esta página resume a implementação da Sprint 2. As regras de negócio e as histórias de usuário de cada funcionalidade estão em [Sprint 1](Sprint-1), e o resumo com responsáveis está na [página inicial](Home).

**Kanban da Sprint 2 (Backlog, Doing, Done e Accepted): https://github.com/users/Kassio-Souza/projects/3**

## Funcionalidades do Kassio Gandara de Souza

### Extrato e Histórico (#3)
* Uma tela só, em `/extrato`, com o extrato de recargas (todas, com o status de cada uma) e o histórico de refeições (só acessos liberados do usuário logado), mais o filtro de período (dd/mm/aaaa) e três cartões de resumo.
* Cada estudante vê apenas os próprios dados. Quem não está logado é redirecionado para o login, e funcionário e administrador recebem 403.
* Fora do escopo, por não estarem nos cenários: filtros por tipo de refeição, restaurante e forma de acesso, paginação, recibo e o botão de PDF do extrato (issue #11).

### Histórico Local da Catraca (#7)
* Em `/operador/historico`, lista os acessos das catracas vinculadas ao funcionário, com cartões de passagens e arrecadação, filtro de período e de status, e o motivo da recusa nas linhas bloqueadas.
* Para isso a catraca ganhou o responsável (`responsavel_id`).

### Gestão de Restaurantes e Catracas (#8)
* Em `/admin/restaurantes`: cadastro, edição, inativação, reativação e remoção de restaurantes, e cadastro, edição e remoção de catracas, com cartões de totais e um bloco por unidade.
* O restaurante guarda localização, capacidade e horário de abertura e fechamento. A catraca pode ter a própria janela de funcionamento, dentro do horário do restaurante.
* Uma catraca com acessos registrados não muda de código nem de restaurante, para não perder o histórico.
* Fora do escopo: o piso da catraca e os corredores FastPass do protótipo.

### Exportação em PDF do Relatório de Operação (#12)
* Em `/admin/relatorio/exportar`, exporta o relatório global do período, com filtro opcional de restaurante e de catraca, em um PDF gerado sem gem.
* Avisa quando não há registros, quando as datas são inválidas ou a geração falha, e nega o acesso a quem não é administrador.

## Telas, navegação e cardápio completo

As telas do Figma seguiram o spike (`etapa2_entregas/SPIKE_VIEWS_RAILS_FIGMA.md` no repositório). O que ainda não existia nas funcionalidades dos outros integrantes foi feito na pasta `app/salvaguarda`, que funciona como reserva: se um integrante entregar o arquivo real, ele passa a valer no lugar do arquivo da reserva, sem conflito.

* **Porta de entrada** em `/`, com os acessos de estudante, operador e administrador, o login e o cadastro.
* **Home do estudante**, com saldo, tarifa, turno atual e cardápio.
* **Menu por perfil** em todas as telas do layout básico.
* **Cardápio completo** em `/cardapio/hoje` (refeição em serviço marcada) e `/cardapio/semana`, que usa uma API própria do cardápio do RU e cai nos dados importados do cardápio quando a API falha.

## Banco de dados e migrações
* Foram acrescentadas três migrações: `responsavel_id` em `catracas`, os dados do restaurante (localização, capacidade e horários) e o horário de funcionamento da catraca. As colunas novas são opcionais e só acrescentam à tabela `catracas`, sem alterar o que as outras funcionalidades usam.
* O projeto usa PostgreSQL. O banco de produção fica no Supabase (Session Pooler, porta 5432, SSL obrigatório), e os testes rodam em um PostgreSQL local.

## Deploy

A aplicação está no ar em https://unb-ru.onrender.com. O `GET /up` é o health check, e o primeiro acesso depois de um tempo parado leva de 30 a 60 segundos, porque o plano gratuito do Render hiberna após 15 minutos sem acesso.

* **Render:** web service gratuito, região Oregon, branch `sprint-2`. O `render.yaml` descreve o serviço, e o `bin/render-build.sh` instala as gems, compila os assets, roda as migrations e importa o cardápio.
* **Supabase:** guarda o banco de produção. A conexão é pelo Session Pooler (IPv4, porta 5432, SSL obrigatório).
* **CD:** o `cd.yml` do GitHub Actions chama o deploy hook do Render quando o CI passa na `main`. Também dá para disparar à mão em Actions > CD > Run workflow.
* **Variáveis do serviço:** `RAILS_ENV`, `SECRET_KEY_BASE`, `DATABASE_URL`, `RUBY_VERSION`, `RU_API_TOKEN`, `RU_API_URL` e `SEED_DEMO`. Os valores ficam só no painel do Render, nunca no repositório.

## Contas de demonstração

O site https://unb-ru.onrender.com tem dados fictícios para a avaliação, com todas as contas e senhas na seção "Contas de demonstração" da [página inicial](Home). Em resumo, estudantes entram em `/login` (matrículas `241012345` a `241012349`, senha `Aluno@2026`), funcionários em `/operador/entrar` (`1234567` e `2345678`, senha `Funcionario@2026`) e o administrador também em `/operador/entrar` (`7654321`, senha `Admin@2026`). A Carla Mendes (`241012347`) tem saldo zero e serve para testar a recusa por saldo insuficiente. O primeiro acesso pode levar de 30 a 60 segundos, porque o plano gratuito hiberna.

## Testes e CI
* O workflow `CI` do GitHub Actions roda o RSpec completo, todos os arquivos `.feature` do Cucumber e o RuboCop em cada push. Depois que o CI passa na `main`, o workflow `CD` publica no Render.
* Cada funcionalidade tem pelo menos um cenário feliz e os cenários tristes aplicáveis (valores abaixo do limite, acima do máximo, não numéricos, datas inválidas e violações de regra de negócio).

## Pendências conhecidas
* A exportação em PDF do histórico do estudante (#11) ainda não foi implementada, só os cenários BDD.
* O logout do estudante e os redirecionamentos depois do login do operador dependem de ajustes na autenticação, que a reserva apenas contorna.
