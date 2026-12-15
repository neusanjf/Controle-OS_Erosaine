# Controle de Ordens de Serviço — Erosaine Máquinas

Aplicativo web (uma página) para lançamento e análise das ordens de serviço da Erosaine Máquinas
(Matriz — Primavera do Leste e Filial 1 — Campo Verde).

- **Hospedagem:** GitHub Pages (arquivos estáticos deste repositório).
- **Banco de dados e login:** Supabase (projeto `erosaine-pos-vendas`).

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O aplicativo completo |
| `config.js` | Endereço do projeto Supabase e chave pública (publishable) |
| `logo.png` | Logo Cultive Negócios |
| `cliente.png` | Logo Erosaine / Jacto |

## Segurança

A chave em `config.js` é a **publishable key**: ela pode ficar pública. Quem protege os dados é o
login (Supabase Auth) e as regras de segurança (RLS) do banco, que limitam cada usuário ao seu perfil e loja.
**Nunca** coloque a *secret key* / *service_role* neste repositório.

## Perfis

| Perfil | Lojas | Pode |
|---|---|---|
| Administrador | as duas | tudo, inclusive Acessos e alterar OS faturadas |
| Gestor | as duas | ver |
| Analista | a sua | ver e editar |
| Coordenador | a sua | ver |

Usuários são criados pelo Administrador na aba **Acessos**.
