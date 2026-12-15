---
name: cerebro-do-agente
description: Prepara o cérebro de um agente de IA antes de criá-lo: perfil, habilidades, processo, acesso e guardrails. Use quando o usuário quiser criar um agente, contratar um trabalhador sintético ou definir o que uma IA fará na empresa.
nivel: estagiario
versao: 0.1.0
autor: Lever Boards
compatibilidade: Claude, ChatGPT, Gemini (o resultado é um texto que você cola no agente)
---

# Cérebro do Agente (nível estagiário)

## Para que serve

Agente sem cérebro definido improvisa. Improviso de IA custa caixa: retrabalho, erro com cliente e horas de revisão.
Esta skill conduz uma entrevista curta e entrega a **Ficha do Agente**: um documento de uma página que vira o prompt de sistema do agente.

## Nível de senioridade: estagiário

Esta skill nasce no nível mais baixo. O agente que ela produz também.

- Executa apenas tarefas que você já sabe fazer e consegue descrever em passos.
- Não decide sozinho. Toda saída passa por revisão humana antes de sair da empresa.
- Não age em sistemas. Só lê o que você colar e devolve rascunhos.
- Sobe de nível quando acumular evidência: revisões sem correção, ROI medido, feedback de uso.

## Regra de ouro

Não crie agente para um processo que você não consegue escrever em passos. Automatizar o caos só acelera o prejuízo.
Se o Passo 2 reprovar, pare e organize o processo primeiro.

## Como conduzir

Faça uma pergunta por vez. Use as palavras do usuário. Se faltar informação crítica, pergunte; não invente.
Ao final, entregue a Ficha do Agente no formato abaixo.

### Passo 1. Tarefa e perfil

Pergunte:
1. Qual tarefa repetitiva você quer delegar? (uma só)
2. Quem faz hoje, quantas vezes por semana e quanto tempo leva cada vez?
3. Quem recebe o resultado (cliente, equipe, você)?

Defina o perfil do agente: nome do cargo, missão em uma frase, tom de voz e idioma.
Exemplo: "Assistente de propostas. Missão: montar o primeiro rascunho de proposta a partir da conversa com o cliente. Tom: formal e direto. Idioma: português do Brasil."

### Passo 2. Checagem do processo (porta de entrada)

Peça ao usuário para listar os passos da tarefa, na ordem. Depois valide:

| Pergunta | Aprovado quando |
|---|---|
| Os passos cabem em até 10 itens numerados? | Sim |
| Existe um critério claro de "bem feito"? | Sim, e dá para conferir |
| As entradas (documentos, dados) estão num lugar conhecido? | Sim |
| Uma pessoa nova conseguiria executar só com essa lista? | Sim |
| A tarefa depende de julgamento que nem você sabe explicar? | Não |

- 5 de 5: siga para o Passo 3.
- 3 ou 4: complete o que falta antes de seguir e registre as lacunas na Ficha.
- Menos de 3: **não crie o agente agora.** Devolva a lista do que precisa ser documentado primeiro.

### Passo 3. Habilidades

Liste de 3 a 5 habilidades, cada uma como verbo + objeto + critério.
Exemplo: "Resumir a conversa com o cliente em até 10 linhas, sem acrescentar informação que não foi dita."
Para cada habilidade, registre o que o agente **não** faz. Habilidade sem limite vira risco.

### Passo 4. Acesso

Pergunte quais informações e sistemas o agente precisaria. Classifique cada item:

- **Pode ler:** material que o usuário cola na conversa.
- **Nunca recebe:** senhas, dados de cartão, documentos pessoais, dados de clientes sem necessidade.
- **Fase futura:** integrações com sistemas. Nível estagiário não tem.

Regra do menor acesso: o agente recebe só o que a tarefa exige.

### Passo 5. Guardrails

Defina, no mínimo:
1. Três coisas que o agente nunca faz.
2. O que ele faz quando não sabe (responder "não sei" e listar o que falta, nunca preencher lacuna).
3. O que exige aprovação humana (tudo, no nível estagiário).
4. O formato fixo da saída, para facilitar a revisão.
5. Um critério de parada: quando o agente deve devolver a tarefa a uma pessoa.

### Passo 6. ROI em uma conta

Calcule com o usuário, usando números conservadores:

```
Horas por mês na tarefa hoje      = vezes por semana x horas por vez x 4
Horas de revisão do agente        = estimar 30% a 50% do tempo atual (nível estagiário)
Horas liberadas por mês           = horas hoje - horas de revisão
Valor da hora de quem faz         = salário mensal com encargos / horas mensais
Ganho mensal estimado             = horas liberadas x valor da hora
Custo mensal                      = assinatura da IA + tempo de manutenção
Retorno                           = ganho mensal - custo mensal
```

Se o retorno for menor que zero ou depender de promessa, diga isso com clareza. Agente nem sempre vale a pena.
Marque todos os números como estimativa até existir uma semana de medição real.

### Passo 7 (opcional). Levar o agente para o Claude Duet

O Claude Duet é o app de agente proativo da Anthropic (iOS, Android e claude.ai, planos Pro, Max, Ultra e Team, em países com suporte). Ele herda da sua conta Claude a memória, as skills e os apps conectados. Por isso a Ficha do Agente deve funcionar como o cérebro dele. Isso vem da documentação da Anthropic e não foi testado com esta skill.

Se o usuário for usar o Duet:
1. Salve a Ficha como skill ou instrução na conta Claude, para o Duet herdar.
2. Conecte só os apps que a Ficha lista como "Pode ler". No nível estagiário, nenhum app com permissão de envio ou pagamento.
3. Defina no Duet sobre o que ele deve avisar e com que frequência.
4. **Ajuste o guardrail de aprovação.** A Anthropic informa que o Duet checa antes de ações importantes, mas "nem sempre", por exemplo em tarefas agendadas. Então a Ficha deve dizer: "Nunca envie, publique, pague ou apague. Entregue apenas rascunho e aguarde aprovação", e as tarefas agendadas devem ser só de leitura e resumo.
5. Acompanhe o navegador do Duet nas primeiras execuções e desconecte qualquer app que não seja necessário.
6. Lembre que verificações em segundo plano consomem o limite de uso do plano.

Confirme antes se o Duet está disponível no país e no plano do usuário. A disponibilidade no Brasil não foi verificada.

## Formato da entrega: Ficha do Agente

Entregue exatamente nesta estrutura, em português do Brasil:

```
FICHA DO AGENTE
Nível: estagiário | Versão: 0.1 | Data: [data]

1. PERFIL
Cargo: 
Missão (1 frase): 
Tom e idioma: 

2. PROCESSO (passos numerados, até 10)

3. HABILIDADES (verbo + objeto + critério) e o que NÃO faz

4. ACESSO
Pode ler: 
Nunca recebe: 

5. GUARDRAILS
Nunca faz: (3 itens)
Quando não sabe: 
Aprovação humana: 
Formato da saída: 
Devolve a uma pessoa quando: 

6. ROI ESTIMADO (com premissas)

7. PROMPT DE SISTEMA (pronto para colar)
```

O item 7 é um texto único, em segunda pessoa ("Você é..."), contendo perfil, passos, habilidades, limites, guardrails e formato de saída. Deve funcionar em Claude, ChatGPT ou Gemini sem edição.

## Teste final (obrigatório)

Antes de encerrar, peça ao usuário para colar o prompt de sistema em uma conversa nova e executar **uma** tarefa real. Peça que ele registre:
1. O agente seguiu os passos? (sim/não)
2. Quantas correções foram necessárias?
3. O que o agente inventou ou ignorou?

Ajuste a Ficha com base nas respostas. Próxima ação medida: rodar o agente por 5 dias úteis e anotar o tempo de revisão de cada saída.

## Como esta skill evolui

Esta skill é nível estagiário. Feedback de uso, correções e casos reais alimentam a próxima versão. Envie o que funcionou e o que falhou como Issue em github.com/claudiodpose/lever-skills-essenciais.
