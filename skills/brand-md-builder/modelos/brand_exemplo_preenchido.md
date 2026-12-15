# brand.md — Nexora Soluções (EXEMPLO FICTÍCIO)
> Versão: 1.0 | Atualizado em: 2026-12-13 | Responsável: Marketing
> Instrução para a IA: siga este documento em TODA entrega. Em caso de conflito, as regras da seção 6 (Proibições) prevalecem. Se faltar informação, pergunte antes de inventar.

## 1. Identidade estratégica
- **Nome da marca / empresa:** Nexora Soluções
- **Setor / segmento:** Software de integração empresarial (B2B), com foco em SAP
- **Propósito:** Fazer sistemas corporativos conversarem sem fricção, para que equipes foquem no negócio.
- **Missão:** Entregar integrações confiáveis e documentadas para médias e grandes empresas brasileiras, com prazos previsíveis.
- **Visão:** Ser a referência em integração empresarial na América Latina até 2030.
- **Valores:**
  - Clareza: documentamos tudo e explicamos sem jargão desnecessário.
  - Confiabilidade: cumprimos prazos; avisamos cedo quando algo muda.
  - Pragmatismo: preferimos a solução simples que funciona.
  - Colaboração: construímos junto com o cliente.
- **Slogan:** "Tudo conectado. Sem complicação."

## 2. Posicionamento e público
- **Proposta de valor:** Integrações SAP seguras e rastreáveis, entregues em semanas, não meses.
- **Diferenciais:** equipe sênior; documentação viva; arquitetura multi-tenant; suporte em português.
- **Público principal:** Gerentes e diretores de TI de empresas com 500+ funcionários; dores: legado, prazos, risco de migração.
- **Públicos secundários:** arquitetos e desenvolvedores; compras.
- **Concorrentes e diferença:** grandes consultorias (lentas e caras) e freelancers (sem garantia); somos o meio-termo especializado.
- **Sinais de confiança:** +120 integrações entregues; parceiro SAP; SLA de 99,9% (dados fictícios).

## 3. Personalidade e mensagens-chave
- **Personalidade:** técnica, direta, confiável, acessível.
- **Mensagens-chave:**
  1. Integração sem complicação.
  2. Especialistas que explicam, não escondem.
  3. Resultados mensuráveis.
- **Hierarquia:** slogan > proposta de valor > provas (números e casos).

## 4. Voz e tom
- **Idioma:** português do Brasil.
- **Pessoa gramatical:** primeira pessoa do plural ("nós") para a marca; segunda pessoa ("você") para o leitor.
- **Formalidade (1-5):** 3 — profissional, sem rigidez.
- **Tamanho:** frases de até 25 palavras; parágrafos de até 4 linhas.
- **Fazer:**
  - Começar pelo benefício para o cliente.
  - Usar voz ativa.
  - Explicar siglas na primeira ocorrência.
  - Incluir um número ou fato concreto sempre que possível.
- **Não fazer:**
  - Promessas absolutas ("100% garantido").
  - Jargão de marketing vazio.
  - Mais de uma exclamação por texto (preferencialmente nenhuma).
- **Preferidas:** "integrar", "conectar", "previsível", "rastreável".
- **Proibidas:** "revolucionário", "disruptivo", "melhor do mercado", "solução completa".
- **Glossário:** SAP HANA, SAP BTP, Cloud Foundry, multi-tenant (grafia exata).
- **Emojis:** nenhum em material B2B; no máximo 1 em redes sociais.
- **Exemplo bom:** "Conectamos seu SAP ao CRM em 6 semanas, com documentação completa."
- **Exemplo ruim:** "Somos a solução revolucionária e completa que vai transformar tudo!!!"

## 5. Identidade visual
### 5.1 Logo
- **Versões:** principal (horizontal), ícone "N", monocromática branca e preta.
- **Área de respeito:** altura do "N" ao redor.
- **Tamanho mínimo:** 24 px de altura (digital); 15 mm (impresso).
- **Usos proibidos:** distorcer, girar, alterar cores, aplicar sombra, usar sobre fundo de baixo contraste.

### 5.2 Design tokens
```json
{
  "color": {
    "primary":   {"hex": "#0057FF", "rgb": "0,87,255", "cmyk": "100,66,0,0", "uso": "botões, links, títulos de destaque"},
    "secondary": {"hex": "#0B1F3A", "rgb": "11,31,58", "cmyk": "81,47,0,77", "uso": "cabeçalhos, fundos escuros"},
    "accent":    {"hex": "#FF6B35", "uso": "no máximo 1 vez por peça, para chamada à ação"},
    "background":{"hex": "#FFFFFF"},
    "surface":   {"hex": "#F4F6F9"},
    "text":      {"hex": "#212529"},
    "success":   {"hex": "#1E9E5A"},
    "warning":   {"hex": "#F2A900"},
    "error":     {"hex": "#D93025"}
  },
  "typography": {
    "heading": {"family": "Inter", "weight": 700, "sizes": {"h1": "40px", "h2": "28px", "h3": "20px"}},
    "body":    {"family": "Inter", "weight": 400, "size": "16px", "lineHeight": "1.5"},
    "fallback": "Arial, sans-serif"
  },
  "spacing": {"unit": "8px", "scale": [4, 8, 16, 24, 32, 48]},
  "radius": {"sm": "4px", "md": "8px", "lg": "12px"},
  "shadow": {"card": "0 2px 8px rgba(11,31,58,0.10)"},
  "layout": {"maxWidth": "1200px", "columns": 12, "breakpoints": {"sm": "640px", "md": "1024px", "lg": "1280px"}}
}
```
- **Regras de cor:** 60% neutros (fundo/superfície), 30% secundária e primária, 10% ou menos de destaque.

### 5.3 Imagem e iconografia
- **Estilo:** fotografia editorial, ambientes de trabalho reais, luz natural; ilustrações geométricas simples.
- **Iconografia:** ícones de linha (2 px), sem preenchimento, cantos arredondados.
- **Evitar:** fotos de banco de imagens genéricas com apertos de mão, efeitos neon, gradientes pesados.
- **Referências:** pasta /referencias com notas do que imitar e do que evitar.

## 6. Proibições
- Nunca usar laranja como cor dominante.
- Nunca citar clientes sem autorização.
- Nunca inventar números, certificações ou casos.
- Erros comuns: usar fonte diferente de Inter; tom informal demais em e-mails a diretoria.

## 7. Regras por canal e formato
| Canal | Objetivo | Tom/formalidade | Tamanho/estrutura | Observações |
|---|---|---|---|---|
| Site | Gerar contato | 3 | Títulos curtos, blocos de 3 benefícios | CTA único por página |
| E-mail | Nutrir leads | 3 | Até 150 palavras, 1 CTA | Assunto até 60 caracteres |
| LinkedIn | Autoridade | 3 | 600-900 caracteres, abertura com dado | Até 3 hashtags |
| Apresentação | Vendas | 4 | 1 ideia por slide, máx. 30 palavras | Fundo claro, título em #0B1F3A |
| Proposta comercial | Fechar negócio | 4 | Escopo, prazo, investimento, riscos | Sem adjetivos promocionais |

## 8. Templates e componentes aprovados
- **Templates:** /templates/apresentacao.pptx, /templates/proposta.docx, /templates/post-linkedin.fig
- **Componentes de UI:** botão primário, card, tabela, alerta (biblioteca do design system v2).

## 9. Acessibilidade e restrições legais
- **Contraste:** mínimo 4,5:1 para texto; fonte mínima de 14 px.
- **LGPD:** não incluir dados pessoais reais em exemplos; usar dados fictícios.
- **Declarações proibidas:** garantias de resultado, comparações nominais com concorrentes.

## 10. Checklist de revisão da saída
- [ ] Tom conforme a seção 4
- [ ] Cores e fontes exatamente conforme os tokens
- [ ] Nenhuma proibição da seção 6 violada
- [ ] Adequado ao canal (seção 7)
- [ ] Acessibilidade e aspectos legais OK (seção 9)

## 11. Biblioteca de prompts testados
| Data | Tarefa | Prompt | Resultado esperado |
|---|---|---|---|
| 2026-12-13 | Post LinkedIn | "Siga o brand.md. Escreva um post sobre integração SAP em até 900 caracteres, abrindo com um dado." | Tom 3, 1 CTA, sem proibidas |

## 12. Narrativa da marca
Fundada por arquitetos que viveram a dor de integrações mal documentadas, a Nexora nasceu para tornar a integração previsível. (Texto fictício)
