# Sistema PFC

Sistema de gestão do clube: sócios, mensalidades, catraca, financeiro, contratos, eventos, funcionários, caixa e bancos, DRE, diretoria e conselhos.

Endereço: https://rodolfomm84.github.io/PFC-System/

## Arquivos

| Arquivo | O que é |
| --- | --- |
| `index.html` | O sistema inteiro (telas, regras e escudo) |
| `config.js` | Conexão com o banco de dados (Supabase) |
| `.nojekyll` | Faz o GitHub Pages publicar os arquivos como estão |

## Acesso

- Cada pessoa entra com o próprio e-mail e senha.
- O administrador libera os e-mails em **Usuários e acessos**. A pessoa cria a senha em **Primeiro acesso**, na tela de entrada.
- Quem esquecer a senha usa **Esqueci minha senha**.

## Perfis

| Perfil | O que pode fazer |
| --- | --- |
| Administrador | Tudo, inclusive cadastrar usuários |
| Secretaria | Todas as telas, menos Usuários |
| Financeiro | Todas as telas, menos Usuários |
| Consulta | Só vê e imprime relatórios (ex.: conselho fiscal) |

## Atualizar o sistema

Troque o `index.html` no repositório. Os dados ficam no Supabase e não são afetados.

## Treinar sem mexer nos dados reais

Em uma cópia do sistema, troque `window.PFC_BACKEND = "supabase"` por `"teste"` no `config.js`. Assim os dados ficam só no navegador.
