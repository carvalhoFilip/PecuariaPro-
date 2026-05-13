# PecuáriaPro

> O controle financeiro da sua fazenda, sem planilha.

O **PecuáriaPro** é um SaaS de gestão financeira para pecuaristas. O produtor registra suas vendas de gado, e o sistema calcula arrobas, faturamento, custos e lucro real automaticamente — tudo em um painel simples e direto.

---

## O problema

O pecuarista vende o lote, recebe o pagamento e não sabe ao certo quanto lucrou. Os custos do mês ficam espalhados — ração, vacina, funcionário, medicamento — e no final o controle é feito de cabeça ou em caderno. Sem número real, não tem gestão.

## A solução

O PecuáriaPro centraliza vendas e custos em um único lugar. O produtor registra os dados da venda e o sistema faz todos os cálculos. O painel mostra faturamento, custos e lucro do mês em tempo real.

**O que o sistema entrega:**

- Registro de vendas com cálculo automático de arrobas e valor total
- Controle de custos por categoria (ração, vacina, medicamento, funcionários, outros)
- Dashboard com faturamento, custos e lucro do mês
- Histórico completo com filtros por período e categoria
- Relatório mensal consolidado
- Médias por animal e por lote

---

## Cálculo de arroba

```
arrobas = peso_líquido / 15
valor_total = arrobas × preço_da_arroba
lucro = faturamento_total - custos_totais
```

---

## Stack

- **Frontend:** Next.js 14, TypeScript, Tailwind CSS
- **Backend:** Next.js API Routes
- **Banco de dados:** PostgreSQL (via Prisma)
- **Autenticação:** NextAuth.js
- **Pagamentos:** Stripe
- **Deploy:** Vercel

---

## Modelo de negócio

| Plano | Valor | Inclui |
|-------|-------|--------|
| Único | R$ 39/mês | Vendas ilimitadas, controle de custos, dashboard completo, histórico total, relatórios mensais |

Teste gratuito de 7 dias. Sem cartão de crédito.

---

## Status

🟢 Em produção

---

## Repositório

Este repositório é público para fins de portfólio. O código-fonte completo é privado.

Para conhecer o produto: **[pecuariapro.online](https://pecuariapro.online)**
