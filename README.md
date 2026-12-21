# lever-skills-essenciais

Skills essenciais, em português do Brasil, para montar o "cérebro" de uma força de trabalho sintética: agentes de IA com perfil, regras e limites definidos antes de ganharem acesso. Uma skill por dia, começando no nível estagiário.

Mantido pela Lever Boards. Licença MIT (uso livre, inclusive comercial, mantendo o aviso de copyright).

## Skills

| Skill | O que faz | Nível | Versão | Status |
|---|---|---|---|---|
| [brand-md-builder](skills/brand-md-builder/SKILL.md) | Entrevista em 5 passos (cerca de 15 minutos) e entrega o `brand.md`, o arquivo que faz a IA seguir a sua marca | Estagiário | 1.2.0 | Não testada de ponta a ponta nas 3 IAs |
| [cerebro-do-agente](skills/cerebro-do-agente/SKILL.md) | Entrevista e entrega a Ficha do Agente: perfil, habilidades, processo, acesso, guardrails e ROI estimado | Estagiário | 0.1.0 | Rascunho, não testada |
| [extrator-de-sop](skills/extrator-de-sop/SKILL.md) | Converte relato informal, transcrição ou passo a passo gravado em SOP com gatilhos, responsabilidades, critérios de aceite e pontos de falha | Estagiário | — | Testada só com exemplo interno |
| [analise-de-concorrentes](skills/analise-de-concorrentes/SKILL.md) | Identifica os principais concorrentes e lê o mercado de uma empresa de qualquer setor a partir do nome, site ou descrição, com fontes públicas citadas, sem inventar dados e terminando em ações priorizadas | Estagiário | — | Não testada |
| [dre-montar-e-revisar](skills/dre-montar-e-revisar/SKILL.md) | Monta ou revisa a DRE no padrão brasileiro (Lei 6.404, CPC) a partir de balancete, extratos ou planilhas, sem inventar números e perguntando quando faltar dado | Estagiário | — | Testada só com exemplo fictício |
| [revisor-tributario-societario](skills/revisor-tributario-societario/SKILL.md) | Revisa o enquadramento tributário e societário com foco na reforma (CBS, IBS, Imposto Seletivo): organiza premissas, aponta riscos e monta uma proposta inicial para validar com o contador. Acelera, não decide | Estagiário | — | Não testada |

## Como usar

Escolha uma ferramenta. Os nomes dos menus mudam com frequência e não foram todos verificados: se não achar, procure por "instruções do projeto", "assistente personalizado" ou "skills" na sua ferramenta.

**Claude**
- Use `SKILL.md` da skill escolhida. Opção 1: carregue como skill, seguindo a documentação da Anthropic. Opção 2: cole o conteúdo nas instruções de um Projeto e anexe `modelos/` como arquivo.
- Depois de gerado, instale o `brand.md` nas instruções do Projeto para a IA ler em toda conversa.

**ChatGPT**
- Use `SKILL.compacta.md` (cabe no limite de 8.000 caracteres das instruções de um GPT personalizado, segundo a comunidade da OpenAI) e anexe o `brand.md` como arquivo de conhecimento.
- A skill `cerebro-do-agente` ainda não tem versão compacta.

**Gemini**
- Crie um Gem com `SKILL.compacta.md` nas instruções. Não encontrei limite de tamanho publicado para o Gem.

## Avisos
- O `brand.md` é contexto, não treinamento: a IA lê o arquivo, não aprende a marca. A revisão humana continua necessária.
- Os exemplos (como a empresa Nexora) são fictícios. Nada aqui é orientação jurídica, tributária ou financeira.
- Não coloque dados pessoais de clientes, senhas ou regras internas nos arquivos que você gerar.
- O Claude Duet, agente da Anthropic, herda memória e skills da conta Claude segundo a documentação oficial. Isso não foi testado com estas skills.

## Feedback
Abra uma Issue com três informações: quantos minutos levou, quantas correções o primeiro texto precisou e o que travou. Esse registro decide quando uma skill sobe de nível (estagiário, júnior, pleno, sênior).

## Estrutura
```
skills/
  brand-md-builder/
    SKILL.md
    SKILL.compacta.md
    modelos/
  cerebro-do-agente/
    SKILL.md
  extrator-de-sop/
    SKILL.md
  analise-de-concorrentes/
    SKILL.md
  dre-montar-e-revisar/
    SKILL.md
  revisor-tributario-societario/
    SKILL.md
```
