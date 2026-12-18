---
name: extrator-de-sop
description: Converte relato informal, transcrição de áudio ou passo a passo gravado em SOP com gatilhos, responsabilidades, critérios de aceite e pontos de falha. Use ao mapear um processo real.
---

# Extrator de SOP a partir de Processo Real

Transforma o jeito como alguém realmente faz um trabalho (relato solto, áudio transcrito, gravação de tela narrada, lista de passos) em um Procedimento Operacional Padrão (SOP) que uma pessoa nova, ou um agente de IA, consiga seguir sem perguntar nada.

O SOP gerado é a matéria-prima para virar skill do Claude, instrução de canal no Claude Duet ou CLAUDE.md de projeto no Claude Code. Esta skill NÃO cria a skill final: ela entrega o processo mapeado e pronto para ser convertido pela skill de criação de skills.

## Quando usar

- O usuário cola ou anexa um relato de "como eu faço X".
- Há transcrição de áudio, reunião ou vídeo explicando uma rotina.
- Existe um passo a passo informal (anotação, mensagem, checklist solto) que precisa virar padrão.
- Antes de transformar uma rotina em skill ou agente.

## Princípios

1. **Fiel ao processo real, não ao ideal.** Registre o que a pessoa faz. Melhorias vão numa seção separada, marcadas como sugestão.
2. **Nunca invente.** Tudo que não estiver no material vira `[A CONFIRMAR: ...]`. Prazo, responsável, sistema, valor ou regra não ditos não são preenchidos por suposição.
3. **Um passo = uma ação verificável**, começando por verbo no infinitivo ("Conferir", "Enviar", "Registrar").
4. **Linguagem simples.** Escreva para alguém no primeiro dia. Siglas e jargões do relato são explicados na primeira vez.
5. **Separe papel de pessoa.** Use o cargo/função ("Comprador", "Gestor") e cite o nome só se o usuário pedir.
6. **Dados sensíveis fora.** Não copie senhas, números de conta, documentos pessoais ou dados de clientes do relato para o SOP. Substitua por `[dado sensível omitido]`.

## Fluxo de trabalho

### 1. Ler e classificar o material

Identifique o tipo de entrada (relato, transcrição, gravação narrada, lista) e limpe o ruído: repetições, hesitações, conversas paralelas, "é, tipo assim". Guarde os exemplos concretos citados; eles viram casos de teste.

### 2. Extrair os elementos

Monte, internamente, esta lista antes de escrever:

- **Objetivo:** que resultado o processo entrega e para quem.
- **Gatilhos de entrada:** o que faz o processo começar (evento, data, pedido, mensagem, nível de estoque). Separe gatilho recorrente de gatilho por evento.
- **Entradas necessárias:** informações, documentos, acessos e ferramentas exigidos antes do passo 1.
- **Papéis:** quem executa, quem aprova, quem é informado.
- **Passos:** em ordem, com decisões (se/então) explícitas.
- **Saídas:** o que existe ao final e onde fica guardado.
- **Critérios de aceite:** como saber que foi bem feito (verificável, de preferência mensurável).
- **Pontos de falha:** onde dá errado, como perceber e o que fazer.
- **Lacunas:** tudo que ficou ambíguo ou ausente.

### 3. Perguntar antes de entregar, se houver lacunas críticas

Se faltar algo que impede o processo de rodar (gatilho, responsável pela aprovação, critério de "pronto"), faça no máximo 5 perguntas objetivas, numeradas, antes de gerar o SOP final. Se o usuário pedir para seguir mesmo assim, gere com os `[A CONFIRMAR]` visíveis.

Lacunas menores não bloqueiam: vão para a seção de pendências.

### 4. Escrever o SOP no modelo abaixo

### 5. Revisar com o checklist de qualidade (final deste arquivo) e entregar

Entregue o SOP e, em seguida, uma linha dizendo quantas lacunas ficaram e se o processo está pronto para virar skill.

## Modelo de saída

```markdown
# SOP: [Nome do processo, verbo + objeto, ex.: "Emitir pedido de compra de material de escritório"]

**Versão:** 0.1 (rascunho extraído de [tipo de fonte] em [data])
**Dono do processo:** [papel]
**Frequência:** [diária / semanal / sob demanda / A CONFIRMAR]

## 1. Objetivo
[Uma ou duas frases: resultado entregue e para quem.]

## 2. Gatilhos de entrada
| Gatilho | Tipo | Exemplo |
|---|---|---|
| [o que dispara] | recorrente / evento | [caso real do relato] |

## 3. Pré-requisitos
- **Informações:** ...
- **Acessos e ferramentas:** ...
- **Documentos:** ...

## 4. Responsabilidades (RACI)
| Papel | Responsabilidade | R/A/C/I |
|---|---|---|
| [papel] | [o que faz] | R |

R = executa, A = aprova e responde pelo resultado, C = é consultado, I = é informado.

## 5. Procedimento
| # | Passo | Responsável | Ferramenta/Sistema | Saída do passo |
|---|---|---|---|---|
| 1 | [Verbo + ação] | [papel] | [sistema] | [o que existe depois] |
| 2 | **Decisão:** [condição]? Se sim, ir ao passo X. Se não, ir ao passo Y. | ... | ... | ... |

## 6. Saídas e registro
- [O que é entregue, para quem, e onde fica guardado.]

## 7. Critérios de aceite
- [ ] [Condição verificável, ex.: "Pedido aprovado pelo gestor antes do envio ao fornecedor"]
- [ ] [Prazo, se houver: "Concluído em até X horas após o gatilho"]

## 8. Pontos de falha e tratamento
| Ponto de falha | Como perceber | Impacto | O que fazer |
|---|---|---|---|
| [onde quebra] | [sinal] | baixo / médio / alto | [ação de correção ou escalonamento] |

## 9. Exceções
- [Casos fora do fluxo normal citados no relato e como são tratados.]

## 10. Pendências (lacunas)
1. [A CONFIRMAR: ...]

## 11. Sugestões de melhoria (não fazem parte do processo atual)
- [Opcional. Marcadas como sugestão.]

## 12. Prontidão para virar skill
- **Pode ser automatizado por um agente:** [passos X, Y]
- **Precisa de pessoa (aprovação, pagamento, assinatura, julgamento):** [passos Z]
- **Casos de teste sugeridos:** [2 ou 3 exemplos reais do relato, com entrada e saída esperada]
```

## Como identificar pontos de falha

Procure no relato:

- Palavras de dor: "sempre esquecem", "às vezes dá problema", "tem que lembrar de", "aí volta", "retrabalho".
- Passagens de bastão entre pessoas ou sistemas (handoff): é onde a informação se perde.
- Passos que dependem da memória de alguém, sem registro.
- Esperas sem prazo ("espero o fornecedor responder").
- Cópia manual de dados entre sistemas.
- Aprovações sem substituto quando o aprovador está ausente.

Se o relato não cita nenhuma falha, liste os 2 ou 3 riscos mais prováveis pelos critérios acima e marque como `(inferido)`.

## Como escrever critérios de aceite

Um bom critério responde "como alguém de fora confere que foi bem feito?". Evite "fazer com qualidade". Prefira:

- Existência: "Planilha atualizada com a linha do pedido".
- Prazo: "Resposta enviada em até 1 dia útil".
- Conformidade: "Valor dentro da alçada do aprovador".
- Completude: "Todos os campos obrigatórios preenchidos".

## Checklist de qualidade antes de entregar

- [ ] Todo passo começa com verbo e tem um responsável.
- [ ] Todo gatilho tem pelo menos um exemplo real.
- [ ] Decisões estão explícitas (se/então), sem "depende" solto.
- [ ] Nenhum dado foi inventado; o que faltou está em Pendências.
- [ ] Nenhum dado sensível foi copiado.
- [ ] Critérios de aceite são verificáveis.
- [ ] Cada ponto de falha tem como perceber e o que fazer.
- [ ] Sugestões de melhoria estão separadas do processo atual.
- [ ] A seção 12 diz o que um agente pode fazer e o que exige pessoa.

## Exemplo curto

**Entrada (transcrição):**
> "Toda segunda eu olho o armário, vejo o que tá acabando, papel, caneta, café. Aí faço a lista no WhatsApp e mando pro Jorge aprovar. Se ele aprova eu compro no site da papelaria. Às vezes ele não vê e aí fica sem café na quarta."

**Trechos do SOP gerado:**

- Gatilho: recorrente, toda segunda-feira (horário `[A CONFIRMAR]`).
- Papéis: Assistente administrativo (R), Gestor (A).
- Passo 3: Enviar a lista ao Gestor para aprovação. Saída: lista enviada.
- Passo 4: **Decisão:** aprovado? Se sim, passo 5 (comprar). Se não houver resposta, ver ponto de falha 1.
- Critério de aceite: itens comprados até `[A CONFIRMAR: prazo]` após a aprovação.
- Ponto de falha 1: aprovação não vista. Como perceber: sem resposta até `[A CONFIRMAR]`. Impacto: médio (falta de insumo). O que fazer: `[A CONFIRMAR: lembrete ou aprovador substituto]`.
- Pendências: horário da conferência, limite de valor sem aprovação, aprovador substituto, quem paga e com qual meio.
- Prontidão: agente pode montar a lista e lembrar o gestor; aprovação e pagamento ficam com pessoas.
