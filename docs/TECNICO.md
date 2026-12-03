# Documentação técnica

HTML, CSS e JavaScript sem dependências nem compilação.

## Ficheiros
| Ficheiro | Função |
|---|---|
| `index.html` | Interface e lógica |
| `sw.js` | Service worker: primeiro a rede, cache quando offline |
| `manifest.webmanifest`, `icon.png` | Instalação como app |
| `v1/` | Versão 1, independente |

Executar localmente: `python3 -m http.server` e abrir http://localhost:8000.

## Dados
Guardados em `localStorage`, chave `financas.v1` (usada pelas duas versões). Valores em cêntimos (inteiros), datas `AAAA-MM-DD`.

| Campo | Conteúdo |
|---|---|
| `tx[]` | `id, type (exp, inc, inv, trf), amount, date, cat, sub, place, notes, account, to, method, irs, ticker, isin, recId` |
| `rec[]` | `id, freq (semanal, mensal, anual), start, count, tpl` |
| `accounts[]` | `name, initial` |
| `cats` | `exp, inc, inv`: categoria → subcategorias |
| `vals` | ativo → `{v, d}` (valor atual e data) |
| `budgets` | categoria → valor mensal |
| `lang`, `lastBackup`, `v` | idioma, última cópia, versão do formato |

`ticker`, `isin` e `lang` surgiram na versão 2. As categorias de origem são guardadas em português e traduzidas ao mostrar.

O armazenamento é por origem: outras páginas em `obopt.github.io` partilham essa origem. O navegador pode apagar dados locais, por isso as cópias de segurança são importantes.

## Ligação futura a uma base de dados
O acesso aos dados está no objeto `Store` (`load` e `save`). Uma base remota (por exemplo, Supabase) exigirá também chamadas assíncronas, autenticação, regras de acesso por utilizador, migração dos dados locais e resolução de conflitos.

Modelo sugerido: `transactions`, `accounts`, `categories`, `recurring`, `budgets`, `assets` (nome, ticker, ISIN, valor atual).

## Publicar alterações
Ao alterar a app, mude o nome da cache em `sw.js` e registe a alteração no `CHANGELOG.md`.
