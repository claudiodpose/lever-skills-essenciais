---
name: dre-montar-e-revisar
description: Monta e revisa a DRE de uma empresa brasileira no padrão de mercado (Lei 6.404, CPC), a partir de balancete, extratos ou planilhas, sem inventar números e questionando o usuário quando faltar dado.
---

# DRE: montar e revisar no padrão de mercado

Monta uma Demonstração do Resultado do Exercício (DRE) a partir de dados brutos, ou revisa uma DRE pronta, no padrão brasileiro. Serve para PMEs e para quem atende PMEs (contador, consultor, gestor financeiro).

A skill NÃO substitui o contador responsável. Ela organiza, confere e aponta problemas; classificação tributária final e assinatura são do profissional habilitado.

## Quando usar

- O usuário quer montar a DRE de um mês, trimestre ou ano a partir de balancete, razão, extrato, planilha de receitas e despesas ou export do ERP.
- O usuário tem uma DRE pronta e quer saber se está certa.
- O usuário quer entender margens e resultado de uma DRE.

## Princípios (inegociáveis)

1. **Nunca inventar número.** Todo valor da DRE vem da fonte enviada ou de cálculo explícito sobre ela. Sem fonte, a linha fica `[A CONFIRMAR: ...]`, nunca zero e nunca estimativa.
2. **Questionar antes de supor.** Se faltar dado crítico (abaixo), perguntar antes de montar. Máximo de 7 perguntas numeradas por rodada, as mais importantes primeiro.
3. **Mostrar a origem.** Cada linha indica de onde veio (conta do balancete, aba da planilha, cálculo). Quem revisa precisa conseguir refazer.
4. **Competência, não caixa.** A DRE segue o regime de competência. Se a fonte for de caixa (extrato bancário), dizer isso no topo e listar os ajustes que faltam.
5. **Separar fato de opinião.** Erros (soma errada, conta no lugar errado) vão separados de sugestões (melhor forma de apresentar).
6. **Dados sensíveis fora.** Não copiar CPF, contas bancárias, nomes de clientes ou funcionários para a saída. Usar `[dado sensível omitido]`.

## Dados críticos (perguntar se faltar)

1. Período e se é DRE do mês, acumulado ou do exercício.
2. Regime tributário: Simples Nacional (e anexo), Lucro Presumido ou Lucro Real. Muda as deduções e o IR/CSLL.
3. Atividade: comércio, serviço, indústria ou mista (define CMV, CPV ou CSP).
4. Regime da fonte: competência (balancete) ou caixa (extrato/planilha de pagamentos).
5. Estoque inicial e final, se houver venda de mercadoria ou produção.
6. Para que serve a DRE: contábil/societária, gerencial interna, banco/investidor.

## Estrutura padrão (Lei 6.404/76, art. 187, com CPC 26)

```
RECEITA OPERACIONAL BRUTA
  Venda de mercadorias / produtos
  Prestação de serviços
(-) DEDUÇÕES DA RECEITA BRUTA
  Devoluções e cancelamentos
  Abatimentos e descontos incondicionais
  Impostos sobre vendas (ICMS, ISS, PIS, COFINS, DAS do Simples, IPI quando aplicável)
(=) RECEITA OPERACIONAL LÍQUIDA
(-) CUSTOS (CMV / CPV / CSP)
(=) LUCRO BRUTO
(-) DESPESAS OPERACIONAIS
  Despesas com vendas (comissões, marketing, frete de venda)
  Despesas gerais e administrativas (aluguel, pessoal administrativo, pró-labore, sistemas)
  Outras receitas e despesas operacionais
(+/-) RESULTADO FINANCEIRO
  Receitas financeiras
  (-) Despesas financeiras (juros, tarifas, IOF, multas por atraso)
(=) RESULTADO ANTES DO IR E CSLL (LAIR)
(-) IRPJ e CSLL (Presumido e Real)
(=) LUCRO OU PREJUÍZO LÍQUIDO DO PERÍODO
```

Notas de apresentação:
- Na DRE publicada pelo CPC 26/CPC 47, a primeira linha é a receita líquida, e a conciliação com a bruta vai em nota explicativa. Em DRE gerencial e na maioria das PMEs, mostrar a partir da bruta é o usual. Perguntar qual o usuário precisa se não estiver claro.
- PMEs costumam seguir a norma para pequenas e médias empresas do CFC (NBC TG 1001) e microentidades a NBC TG 1002. Confirmar a vigência e o enquadramento com o contador antes de citar em documento oficial.
- Visão gerencial opcional, só se pedida: margem de contribuição e EBITDA. Rotular sempre como gerencial, porque EBITDA não é linha da DRE societária.

## Regras por regime tributário

- **Simples Nacional:** o DAS entra como dedução da receita bruta. Ele já inclui tributos que, em outros regimes, ficariam abaixo do LAIR (IRPJ, CSLL e, em alguns anexos, a contribuição patronal). Registrar essa escolha na DRE e não lançar IRPJ/CSLL de novo. Se o contador separa o DAS por tributo, seguir o critério dele.
- **Lucro Presumido:** PIS e COFINS cumulativos, ICMS e ISS como deduções. IRPJ e CSLL calculados sobre a base presumida, abaixo do LAIR. Não aceitar alíquotas sem confirmar a atividade.
- **Lucro Real:** PIS e COFINS não cumulativos, com créditos que reduzem custo ou despesa. IRPJ e CSLL sobre o lucro real ajustado; a skill não calcula o LALUR, só aponta se o valor do IR parece incoerente com o LAIR.
- **Reforma tributária (CBS e IBS):** a partir de 2026 há fase de transição. Se a fonte mostrar CBS ou IBS, perguntar ao usuário como o contador está tratando antes de classificar, e marcar `[A CONFIRMAR]`.
- Nunca citar alíquota de memória como fato. Se precisar de alíquota, pedir a fonte (guia, cálculo do contador) ou marcar como não verificada.

## Modo 1: Montar a DRE

1. Ler a fonte e identificar o tipo (balancete, razão, extrato, planilha, export de ERP).
2. Checar os dados críticos. Se faltar algum, perguntar antes de seguir.
3. Mapear cada conta ou lançamento para uma linha da estrutura. Montar a tabela de mapeamento (conta de origem → linha da DRE).
4. Separar o que NÃO é resultado (ver "Erros clássicos") numa lista à parte, com o valor e o motivo.
5. Calcular os subtotais. Se houver estoque: CMV = estoque inicial + compras líquidas − estoque final.
6. Calcular margens: bruta, operacional e líquida sobre a receita líquida.
7. Revisar com o checklist e entregar no modelo de saída.

## Modo 2: Revisar uma DRE existente

1. Refazer todas as somas e subtotais. Apontar diferença com valor exato.
2. Conferir sinais (deduções, custos e despesas como redutores).
3. Conferir classificação linha a linha contra a estrutura padrão e o regime tributário.
4. Procurar os erros clássicos abaixo.
5. Se houver balancete ou período anterior, conciliar: resultado da DRE deve bater com o resultado do balancete; variações acima de 20% entre períodos viram pergunta, não conclusão.
6. Classificar cada achado: **Erro** (muda o resultado ou a margem), **Classificação** (muda a linha, não o resultado), **Apresentação** (forma), **Pendência** (falta dado).
7. Entregar a DRE corrigida lado a lado com a original, só quando os erros forem objetivos. Correção que depende de critério do contador fica como sugestão.

## Erros clássicos (procurar sempre)

- Distribuição de lucros ou dividendos lançada como despesa. Não é resultado.
- Pagamento do principal de empréstimo como despesa. Só os juros são despesa financeira.
- Compra de máquina, computador ou veículo como despesa. É ativo; entra só a depreciação.
- Retirada do sócio sem distinguir pró-labore (despesa) de distribuição de lucro (não é despesa).
- IRPJ/CSLL lançados de novo no Simples Nacional.
- Tarifa bancária e juros de atraso misturados em despesa administrativa.
- Receita de serviço reconhecida pelo recebimento, não pela execução.
- Custo misturado com despesa (ex.: comissão de venda dentro do CMV, mão de obra de produção em administrativo).
- Receitas financeiras somadas à receita bruta.
- Impostos sobre vendas lançados como despesa administrativa.
- Despesa pessoal do sócio paga pela empresa.

## Modelo de saída

```
# DRE — [Empresa ou "Empresa exemplo"] — [período]
Regime tributário: [ ] | Atividade: [ ] | Base: competência / caixa (ajustes pendentes)
Fonte: [arquivos usados]

## Demonstração
| Linha | Valor (R$) | % RL | Origem |
|---|---|---|---|

## Itens retirados do resultado
| Item | Valor | Motivo | Onde deveria estar |

## Achados (modo revisão)
| # | Tipo | Linha | O que está | O que deveria ser | Impacto no resultado |

## Indicadores
Margem bruta | Margem operacional | Margem líquida (sobre a receita líquida)

## Pendências [A CONFIRMAR]
1. ...

## O que não foi verificado
- ...
```

Fechar com uma linha: quantas pendências ficaram e se a DRE pode ser usada (ex.: "Pronta para uso gerencial; para banco, depende das 2 pendências").

## Checklist de qualidade (antes de entregar)

- [ ] Nenhum número sem origem.
- [ ] Todas as somas refeitas e batendo.
- [ ] Regime tributário e base (competência/caixa) declarados no topo.
- [ ] Itens que não são resultado separados e explicados.
- [ ] IR/CSLL coerentes com o regime.
- [ ] Margens calculadas sobre a receita líquida.
- [ ] Erros separados de sugestões.
- [ ] Pendências e itens não verificados listados.
- [ ] Nenhum dado sensível copiado.
- [ ] Exemplo fictício, se usado, marcado como fictício.
