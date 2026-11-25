# Sprint 3 - Refatoração e documentação

**Grupo:** Grupo 08 · **Repositório:** https://github.com/natileal22/UnB_RU · **Aplicação:** https://unb-ru.onrender.com

## Foco da Sprint 3

Nesta sprint o grupo não criou funcionalidade nova. O foco foi refatorar o código que já existia e documentar, seguindo o capítulo 9 do ESaaS (código legado, métricas de qualidade e refatoração). As features do Cucumber e os testes de RSpec continuam os mesmos, então o comportamento da aplicação não muda: só a forma como o código está escrito.

## Critérios do PDF

| Critério | Meta | Ferramenta |
|---|---|---|
| Complexidade (ABC/flog) | menor que 20 por método | RubyCritic |
| Cobertura de testes | maior que 90% por controller e por model | SimpleCov |
| Happy e sad path | features do Cucumber inalteradas e passando | Cucumber |
| Documentação | RDoc com descrição, argumentos, retorno e efeito colateral | RDoc |

**Orientação do monitor:** não usar o Saikuro. Em vez disso, olhar a complexidade geral do projeto (a nota do RubyCritic e a distribuição dos arquivos por nota) e não só a complexidade método a método.

## Ferramentas e como repetir as medições

Rodar na raiz do projeto:

```
bundle exec rubycritic --no-browser --format console app
bundle exec rspec
bundle exec rdoc --output tmp/rdoc app
```

- O `bundle exec rspec` já gera o relatório do SimpleCov em `coverage/index.html`.
- O RDoc gera a documentação em `tmp/rdoc/index.html`.
- As features do Cucumber rodam com `bundle exec cucumber`.

## Antes da refatoração

Medido na `main` (commit `e1a2153`) em 25/11/2026, antes de qualquer mudança da sprint.

**Visão geral**

| Medida | Valor |
|---|---|
| Nota geral do RubyCritic | 91,1 |
| Arquivos analisados | 47 (35 com nota A, 9 com B e 3 com C) |
| Métodos com flog maior ou igual a 20 | 8 |
| Cobertura geral (SimpleCov) | 89,53% |
| RSpec | 268 exemplos, 0 falhas |

**Métodos com flog maior ou igual a 20** (meta: menor que 20)

| Flog | Método | Arquivo |
|---|---|---|
| 27,4 | `CardapioApi::Cliente.ler_arquivo_env` | `app/salvaguarda/cardapio_api/cliente.rb` |
| 25,5 | `SessionsController#create` | `app/controllers/sessions_controller.rb` |
| 22,6 | `ValidacaoEntrada#call` | `app/services/validacao_entrada.rb` |
| 22,4 | `CardapioApi::Cliente.salvar_refeicao` | `app/salvaguarda/cardapio_api/cliente.rb` |
| 22,3 | `CardapioApi::Cliente.para_cardapio_json` | `app/salvaguarda/cardapio_api/cliente.rb` |
| 22,0 | `CardapioApi::Cliente.carregar_env` | `app/salvaguarda/cardapio_api/cliente.rb` |
| 21,8 | `CardapioApi::Cliente.executar_get` | `app/salvaguarda/cardapio_api/cliente.rb` |
| 21,2 | `CardapioApi::Cliente.buscar` | `app/salvaguarda/cardapio_api/cliente.rb` |

Outros métodos ficaram perto do limite (entre 15 e 20): `GeradorPdf#montar` (19,8), `CardapioDoDia#semana` (19,4), `PontosAcessoController#create` (19,1), `CardapioApi::Cliente.ajustar_bloco` (17,9), `RecargasController#processar_cartao` (16,7), `ExportacaoRelatorio#gerar` (16,0) e `InicioController#mostrar_carteira` (15,3).

**Arquivos com nota C no RubyCritic:** `app/salvaguarda/cardapio_api/cliente.rb` (flog total 195,4), `app/controllers/admin/restaurantes_controller.rb` e `app/controllers/admin/catracas_controller.rb`.

**Controllers e models com cobertura abaixo de 90%** (meta: maior que 90%)

| Cobertura | Arquivo |
|---|---|
| 34,5% | `app/salvaguarda/cardapio_api/cliente.rb` |
| 80,0% | `app/controllers/sessions_controller.rb` |
| 86,2% | `app/controllers/admin/catracas_controller.rb` |
| 86,5% | `app/controllers/admin/restaurantes_controller.rb` |

Todos os outros controllers e models já estavam com 93,3% ou mais (a maioria com 100%).

## Depois da refatoração

A PREENCHER

## O que foi refatorado por integrante

A PREENCHER

## Observações

A PREENCHER
