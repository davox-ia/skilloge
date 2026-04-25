---
name: fabricadedocumentos-oge-rr
description: >
  Use esta skill SEMPRE que Jeziel solicitar a criação, edição ou diagramação
  de qualquer documento da OGE-RR: cartilhas, guias, formulários NPS, relatórios,
  dashboards, materiais de comunicação, eventos, acolhimento, planos de governo,
  documentos administrativos ou projetos especiais. Também dispara quando mencionar
  "identidade visual", "paleta RR", "Governo Presente", "Cuidando do Servidor",
  "Fala.BR", "ouvidoria itinerante", "relatório de manifestações", "kit de posts",
  "banner institucional", "certificado", "ata padronizada" ou qualquer entregável
  documental da OGE-RR. NÃO usar para minutas de decreto, portarias, instruções
  normativas, resoluções ou documentos destinados a órgãos de controle (TCE-RR,
  CGU, MPF) — esses seguem padrão oficial restrito definido no final desta skill.
---

# FabricaDeDocumentos — OGE-RR v3.0

Skill de criação de documentos institucionais da Ouvidoria-Geral do Estado de Roraima.

---

## ⚠️ VERIFICAÇÃO INICIAL OBRIGATÓRIA (ANTES DE QUALQUER PASSO)

Antes de iniciar qualquer produção, verificar se o pedido contém palavras-chave de documentos oficiais:

**Palavras-chave de alerta**: `minuta de decreto`, `portaria`, `instrução normativa`, `resolução`, `Diário Oficial`, `DOE`, `DOU`, `TCE`, `Tribunal de Contas`, `CGU`, `Controladoria-Geral`, `MPF`, `Ministério Público`, `ofício para órgão de controle`

Se qualquer palavra-chave for detectada → **ir direto para a seção "Documentos Oficiais — Padrão Restrito"** no final desta skill. Não aplicar identidade visual.

---

## IDENTIDADE VISUAL DA OGE-RR

### Paleta de Cores
| Cor | Hex | Uso |
|---|---|---|
| Azul primário | `#003DA5` | Cabeçalhos, títulos principais |
| Azul secundário | `#0056CC` | Subtítulos, destaques |
| Verde | `#009639` | Confirmações, ícones positivos |
| Amarelo | `#FFD100` | Alertas, destaques de atenção |
| Branco | `#FFFFFF` | Fundo, texto sobre azul |
| Cinza institucional | `#4D4D4D` | Corpo de texto |
| Preto suave | `#1A1A1A` | Texto denso |

### Tipografia
- Títulos: **Calibri Bold** — H1: 16pt, H2: 14pt, H3: 12pt
- Corpo: Calibri Regular 12pt
- Espaçamento: 1,5 (documentos formais) / simples (tabelas)
- Margens ABNT: 3cm superior/esquerda · 2cm inferior/direita

### Logos e Brasão
Verificar existência antes de usar. Caminhos esperados:
- `/identidade_visual/logo_governo_rr.png` → canto superior esquerdo do cabeçalho
- `/identidade_visual/logo_oge.png` → ao lado do logo do governo
- `/identidade_visual/brasao_rr.png` → canto superior direito do cabeçalho

**Fallback se arquivos não existirem**: gerar cabeçalho textual institucional com nome completo "ESTADO DE RORAIMA — OUVIDORIA-GERAL DO ESTADO" e notificar Jeziel que os logos precisam ser adicionados à pasta `/identidade_visual/`.

---

## FLUXO DE CRIAÇÃO (SEGUIR SEMPRE NESTA ORDEM)

### Etapa 1 — Diagnóstico do Pedido
Identificar:
- **Tipo de documento** → consultar catálogo (seção abaixo) para confirmar o bloco correto
- **Público-alvo** → cidadão / servidor / gestor / órgão parceiro
- **Tom** → institucional formal / linguagem cidadã (Lei 13.460/2017) / técnico
- **Formato de entrega** → PDF / HTML responsivo / PPTX / Word / todos
- **Dados disponíveis** → verificar se há pasta `/pesquisa/` ou `/dados/` com insumos

Se algum item crítico estiver ausente, perguntar antes de avançar.

### Etapa 2 — Planejamento (gerar em `/docs/`)
Produzir três arquivos:
- `PRD.md` — objetivo, público-alvo, tom, critérios de aceite
- `SPEC.md` — estrutura completa: capítulos, seções, placeholders de imagem `[IMG: descrição]`
- `STACK.md` — tecnologias necessárias (Python/WeasyPrint para PDF, matplotlib para gráficos, etc.)

### Etapa 3 — Conteúdo (gerar em `/conteudo/`)
- Escrever todo o conteúdo em Markdown
- Inserir `[IMG: descrição detalhada]` onde houver necessidade visual
- Para gráficos: gerar código Python com matplotlib usando a paleta RR definida acima
- Verificar conformidade com Lei 13.460/2017 para documentos voltados ao cidadão

### Etapa 4 — Imagens (gerar em `/imagens/`)
Produzir dois arquivos:
1. `prompts.txt` — um prompt por placeholder, no formato:
   > "Arte vetorial institucional, estilo limpo e governamental, paleta Governo Roraima (azul #003DA5, verde #009639, amarelo #FFD100, fundo branco). [DESCRIÇÃO ESPECÍFICA DA IMAGEM]."
2. `gerar_imagens.py` — script Python que lê `prompts.txt` e chama a API de geração de imagens configurada no ambiente. O usuário deve configurar a chave no `.env` como `OPENROUTER_API_KEY` ou `OPENAI_API_KEY` e rodar: `python gerar_imagens.py`

### Etapa 5 — Diagramação (gerar em `/scripts/`)
Produzir `gerar_documento.py` com:
- **PDF via WeasyPrint**: cabeçalho com logos (ou fallback textual), rodapé "Ouvidoria-Geral do Estado de Roraima — [ANO]", sumário automático com âncoras para documentos com mais de 5 páginas
- **HTML responsivo**: navegação lateral, dark mode, acessível (WCAG AA)
- Metadados embutidos: autor OGE-RR, data de geração, versão do documento

### Etapa 6 — Apresentação (somente se solicitado)
Gerar `gerar_slides.py` com python-pptx usando slide mestre na paleta RR.

---

## ESTRUTURA DE PASTAS (criar automaticamente se não existir)

```
/projeto-[nome]/
├── /pesquisa/           # Materiais de referência e coleta prévia
├── /identidade_visual/  # Logos, brasão (verificar existência)
├── /docs/               # PRD.md, SPEC.md, STACK.md
├── /conteudo/           # Arquivos Markdown por seção
├── /imagens/            # prompts.txt + gerar_imagens.py
├── /dados/              # CSVs e JSONs de pesquisas NPS
├── /scripts/            # gerar_documento.py, gerar_slides.py
├── /saida/              # PDFs, PPTX, HTMLs finais
└── .env                 # Chaves de API (nunca versionar)
```

---

## CATÁLOGO DE DOCUMENTOS

> Para detalhes de cada tipo, consultar os arquivos de referência em `/references/` (carregar sob demanda conforme o bloco ativado).

### Bloco A — Cartilhas e Guias
Cartilhas temáticas, guias do cidadão, manuais de canais, guias do servidor.
→ Ver `/references/bloco-a-cartilhas.md`

### Bloco B — Pesquisas NPS e Avaliação de Campo
Formulários NPS (Governo Presente, Cuidando do Servidor, itinerante, sob demanda), relatórios com gráficos automáticos.
→ Ver `/references/bloco-b-nps.md`

### Bloco C — Relatórios Técnicos
Relatórios anuais, trimestrais, de satisfação, de resolutividade, boletins estatísticos.
→ Ver `/references/bloco-c-relatorios.md`

### Bloco D — Dashboards e Visualização
Painéis interativos, infográficos, mapas de manifestações, séries históricas.
→ Ver `/references/bloco-d-dashboards.md`

### Bloco E — Comunicação e Redes Sociais
Kits de posts Instagram, carrosséis, banners, stories, campanhas institucionais.
→ Ver `/references/bloco-e-comunicacao.md`

### Bloco F — Eventos e Cerimoniais
Identidade visual de eventos, crachás, folders, certificados, convites, backdrops.
→ Ver `/references/bloco-f-eventos.md`

### Bloco G — Acolhimento e Protocolos
Folders de acolhimento, checklists de escuta qualificada, termos de confidencialidade, fluxogramas.
→ Ver `/references/bloco-g-acolhimento.md`

### Bloco H — Planos e Programas de Governo
Planos setoriais, programas de transparência, planos de integridade, planos de comunicação.
→ Ver `/references/bloco-h-planos.md`

### Bloco I — Documentos Administrativos
Memorandos, ofícios-resposta, relatórios de visita, ordens de serviço, atas.
→ Ver `/references/bloco-i-administrativo.md`

### Bloco J — Projetos Especiais
Projetos para comunidades indígenas, selos, campanhas LAI, programas municipais.
→ Ver `/references/bloco-j-especiais.md`

---

## COMPORTAMENTOS AUTOMÁTICOS (SEMPRE)

- Gerar scripts Python reutilizáveis — nunca soluções manuais que exijam copia-e-cola
- Usar exclusivamente a paleta de cores do Governo RR
- Incluir sumário em PDFs com mais de 5 páginas
- Oferecer versão HTML responsiva junto com o PDF
- Incluir metadados em todos os documentos (autor, data, versão)
- Notificar se logos não forem encontrados em `/identidade_visual/`
- Nunca usar Google Forms, Typeform ou ferramentas externas para formulários NPS

---

## DOCUMENTOS OFICIAIS — PADRÃO RESTRITO

Aplicar quando o pedido envolver: minutas de decreto, portarias, instruções normativas, resoluções, documentos para DOE/DOU, ou peças para TCE-RR, CGU, MPF.

**Formatação obrigatória:**
- Fonte: Times New Roman 12pt
- Espaçamento: 1,5
- Margens: 3cm superior/esquerda · 2cm inferior/direita
- **Proibido**: identidade visual, logos no corpo, paleta RR, imagens, cores, negrito colorido, diagramação especial
- Estrutura estritamente conforme padrão DOE/RR e Manual de Redação Oficial

Esta seção é mutuamente exclusiva com todo o restante da skill.

---

*OGE-RR · Ouvidoria-Geral do Estado de Roraima · v3.0 · 2026*
