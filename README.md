# Limpeza e Padronização de Base de E-commerce no Excel

Diagnóstico e tratamento de uma base de pedidos de e-commerce com problemas de qualidade: valores ausentes, linhas duplicadas, nomes de cidades fora do padrão, totais inconsistentes e datas inválidas.

**Ferramenta:** Microsoft Excel (fórmulas, formatação condicional e remoção de duplicatas)

**Base:** 450 pedidos e 15 colunas (pedido, cliente, produto, categoria, quantidade, preço, total, cidade, datas, pagamento, status, desconto, frete e nota)

**Contexto:** exercício prático da pós-graduação em Análise de Dados com IA (CESAR School)

**Autor:** Julio Teles de Carvalho Neto · [LinkedIn](https://www.linkedin.com/in/juliocarvalho85)

---

## O problema

A base original tinha muitos dados faltando e vários campos fora do padrão, o que impede uma análise confiável de vendas, prazos e clientes.

## O que foi feito

| Etapa | Ação | Resultado |
|---|---|---|
| Diagnóstico | Formatação condicional nas colunas críticas e contagem de vazios com `COUNTBLANK` | Quantidade e preço identificados como as colunas mais sensíveis, por serem base dos cálculos |
| Valores ausentes | Contagem por coluna e escolha de estratégia de imputação | Ver tabela abaixo |
| Duplicatas | Remoção de linhas 100% idênticas, preservando clientes com vários pedidos | **50 linhas removidas**: base passou de 450 para **400 pedidos** |
| Cidades | Padronização com `TRIM`, `PROPER`, `SUBSTITUTE`; conferência com `EXACT` e `COUNTIF` | **13 grafias** (ex.: RECIFE, recife, Recife) reduzidas a **10 cidades** |
| Total do pedido | Recálculo `(quantidade × preço) − desconto + frete` e comparação com `IF` e `ABS` | **312 linhas** com total inconsistente |
| Datas | Teste `IF(entrega < pedido, "Erro", "OK")` | **175 entregas** com data inválida (anterior ao pedido) |
| Categorias | Verificação de grafias | Nenhuma correção necessária: 8 categorias já padronizadas |

## Valores ausentes (base de 450 linhas)

| Coluna | Vazios | % | Estratégia definida |
|---|---|---|---|
| shipping_cost | 233 | 51,8% | Mediana |
| quantity | 228 | 50,7% | Mediana |
| review_score | 219 | 48,7% | Moda (escala ordinal de 1 a 5) |
| discount | 214 | 47,6% | Mediana |
| price | 209 | 46,4% | Mediana |
| delivery_date | 58 | 12,9% | Manter vazio |

**Por que essas escolhas**

- Mediana nas colunas numéricas: preserva a tendência central sem ser distorcida por valores extremos.
- Moda na nota: a nota é uma escala ordinal, e a média geraria valores sem significado.
- Data de entrega mantida vazia: significa "entrega não informada", sem inventar datas. Além disso, a coluna já é inconsistente (171 das 352 linhas com pedido e entrega preenchidos têm entrega anterior ao pedido).

## Fórmulas e recursos usados

`COUNTBLANK` · `MEDIAN` · `MODE.SNGL` · `IF` · `ABS` · `EXACT` · `COUNTIF` · `TRIM` · `PROPER` · `SUBSTITUTE` · formatação condicional · Remover Duplicatas · abas de apoio com perguntas e respostas documentadas

## Estrutura do arquivo

- **Base original:** os 450 pedidos como recebidos
- **Dados tratado:** cópia de trabalho com a coluna de preço ajustado
- **Dados sem duplicata:** 400 pedidos, com colunas de verificação (total recalculado, cidade corrigida, data inválida)
- **Abas de apoio:** diagnóstico, análise de valores ausentes e contagem de variações de cidade

## Possíveis causas dos problemas

- Preço, total, desconto e frete com datas ou texto no lugar de números, sugerindo erro de digitação ou troca de campo.
- Se a entrada for manual: treinar a equipe de digitação. Se for sistêmica: revisar o relacionamento entre as tabelas do banco de dados.

## Limitações e próximos passos

- As estratégias de imputação estão **definidas e justificadas**, mas ainda não aplicadas aos vazios da base de 400 linhas.
- Parte dos campos numéricos ainda contém datas ou texto e precisa de conversão antes de calcular medianas confiáveis.
- Os 312 totais inconsistentes e as 175 datas inválidas foram **identificados**; a correção em lote ainda está pendente.
- Evolução natural: repetir o tratamento em Power Query ou Python, para automatizar e documentar cada passo.

## Aprendizados

- Diagnosticar antes de tratar: contar vazios e inconsistências mostra por onde começar.
- Remover duplicatas exige cuidado: só linhas idênticas saem, e vários pedidos do mesmo cliente ficam.
- Documentar cada decisão (por que mediana, por que manter vazio) é tão importante quanto o tratamento em si.
