# METTA X — como o sistema está montado

**Versão:** 1.0 (Supabase), novembro/2026
**Banco:** Supabase, projeto `metta-x` (região São Paulo, org ALS NEGOCIOS, plano gratuito)
**App:** um único `index.html` (HTML + JS) que conversa com o Supabase.
**Link:** https://andersonluiznegocios-code.github.io/metta-x/ (GitHub Pages, repositório `andersonluiznegocios-code/metta-x`, branch main)

## Perfis
| Perfil | O que pode |
|---|---|
| Administrador | Tudo: usuários, distribuição de leads, vendas, financeiro, fechamento, auditoria |
| Supervisor | Vê leads, vendas e pagamentos do seu departamento e a produção da equipe. Não vê valores de bônus e não confirma pagamentos |
| Consultor | Só os próprios leads, vendas e pagamentos. Registra feedback, venda e pagamento do cliente. Vê o próprio desafio e os bônus |
| Financeiro | Confirma, rejeita e estorna pagamentos; fecha o mês; registra o pagamento dos bônus. Não vê leads |

As permissões são conferidas **no banco**. As tabelas não podem ser lidas diretamente: tudo passa por funções que checam o perfil.

## Fluxo
1. O ADM distribui o lead (rodízio automático ou escolhendo o consultor). Telefone repetido em lead aberto é bloqueado.
2. O consultor ativa o lead (um atendimento por vez) e registra o feedback (obrigatório), com data de retorno.
3. Com o feedback "Venda realizada", o consultor cadastra a venda com o **valor do contrato**.
4. Cada pagamento do cliente é registrado como **Pendente**.
5. O financeiro confere o crédito e **confirma**. O pagamento entra na produção do consultor no mês aberto.
6. No último dia do mês, o financeiro **fecha o mês**: o bônus é calculado e fica **Liberado**.
7. Depois de transferir, o financeiro marca o bônus como **Pago**.

## Regra de bônus (desafio mensal)
- Produção do mês = soma dos pagamentos **confirmados** no mês (competência).
- Atingida uma faixa, o % vale **sobre toda a produção**. Exemplo: R$ 22.000 → faixa de 20% → R$ 4.400.
- Abaixo de R$ 10.000 não há bônus.

| Desafio | % |
|---|---|
| R$ 10.000 | 10% |
| R$ 11.000 | 11% |
| R$ 13.000 | 13% |
| R$ 15.000 | 16% |
| R$ 18.000 | 17% |
| R$ 20.000 | 20% |
| R$ 23.000 | 21% |
| R$ 25.000 | 23% |
| R$ 30.000 | 25% |
| R$ 40.000 | 27% |

A tabela fica em `faixas_desafio`. O bônus já fechado guarda a faixa e o % usados, então mudar a tabela não altera meses passados.

- Pagamento confirmado depois do fechamento entra no mês seguinte.
- O mês corrente só fecha no último dia, e cada mês fecha uma única vez.
- **Estorno** de pagamento num mês já fechado: o sistema recalcula o bônus daquele mês e lança a diferença como **Ajuste** (pode ser negativo), liberado no próximo fechamento.

## Proteções
- IDs sequenciais únicos: LD-000001, VD-000001, RC-000001, CM-000001.
- Clique duplo ou reenvio não duplica registro (cada ação leva um código de requisição).
- Operações críticas rodam com trava, para que duas pessoas não aprovem a mesma coisa ao mesmo tempo.
- Um pagamento não pode passar do saldo do contrato.
- Todas as ações ficam na **Auditoria** (tabela `historico`).
- Troca de senha obrigatória no primeiro acesso, com mínimo de 12 caracteres. Usuário inativo fica bloqueado no login.

## Pendências
- No Supabase: Authentication → desligar "Allow new users to sign up". Quem se cadastra sozinho já é barrado, mas fica mais limpo.
- Desativar os usuários "(teste)" quando a equipe real estiver cadastrada.
- Importar o histórico da planilha antiga, se necessário.
