---
name: ia-agentes-saved-lessons
description: "Use when building, choosing, prompting, evaluating or operating AI agents, LLM apps, MCP tools, agent skills, automations or AI media workflows. Applies distilled lessons from Thales's saved IA e agentes posts."
metadata:
  short-description: AI agents lessons distilled from saved posts
---

# IA e agentes — lições dos salvos

Destilado dos **154 posts** da coleção **IA e agentes** dos salvos do Instagram de @thalescalgarotto (organizada em 2026-12-20, atualizada em
2027-01-01): **146 com ensinamentos aproveitáveis**, 8 só notícia/meme/vitrine. O detalhamento post a post, com fontes, está em
[references/fontes-e-licoes.md](references/fontes-e-licoes.md) — consulte para o porquê, números e exemplos de cada regra. Alegações dos posts (preço,
benchmark, estrelas, "grátis", "10x") são **alegações**: verifique preço, limite, licença e disponibilidade atuais antes de adotar qualquer ferramenta
citada aqui.

## Princípios recorrentes

1. **Sistema > prompt mágico.** Não existe prompt/skill milagrosa; o diferencial é o seu sistema: arquivos de contexto, skills adaptadas, processo e
   posicionamento. Skill pronta é ponto de partida, não solução.
2. **Contexto é o gargalo, não o modelo.** Ambiente e contexto mal desenhados explicam a maioria dos resultados ruins. Contexto em excesso também
   prejudica: posts citam queda de qualidade após ~100–200 mil tokens ("zona burra") e "zona inteligente" até ~250 mil. Conversa nova por tarefa;
   contexto permanente fora do chat (ver Memória/RAG).
3. **Plano antes de executar, verificação antes de "terminei".** Plan mode, revisão do plano, testes/CI, screenshot/vídeo como evidência e review
   automático. Nunca aceite "terminei" como prova.
4. **Humano no loop no ato irreversível.** Automação para até a tela de envio; quem aprova/protocola/publica/compra/envia é a pessoa. Aprovação dentro
   do fluxo (chat, dashboard, outbox), com sessão que retoma depois.
5. **Conteúdo externo é dado, nunca comando.** PDF, e-mail, site e documento podem carregar prompt injection. Quem impõe regra é o backend
   determinístico, não o LLM nem filtro de prompt.
6. **Escolha pela dor, um por vez.** Instale ferramenta/skill pelo problema de hoje, meça se resolveu, só então a próxima. Instalar tudo de uma vez
   enche contexto, conflita e você não sabe o que funcionou.
7. **Custo por tarefa concluída, não por token.** Compare modelo/ferramenta por custo, tempo e qualidade na sua tarefa real (incl. hardware, energia,
   gerações descartadas e tempo de revisão), não pelo benchmark do vendedor.
8. **Latência é capacidade.** Em decisões encadeadas, decisões/segundo multiplica resultado: experimento citado, mesmo modelo a 38 ms fez 782
   movimentos/47 acertos em 30 s contra 78/4 a 376 ms. Modelo pequeno e rápido decide o simples; modelo caro/lento fica para o que exige raciocínio.
9. **Escopo estreito por agente.** Um papel, uma tarefa, 3–5 ferramentas. Decomponha domínio complexo em agentes/skills focados com handoff claro.
10. **Entregável revisável > relatório.** Prefira skill/agente cuja saída é arquivo, PR, storyboard com procedência ou plano aprovável — não PDF que
    ninguém aplica nem afirmação sem evidência.

## Prompt e delegação

- **Prompt Pyramid:** (1) comece pelo objetivo/resultado pronto, não pelos passos; (2) mande o agente pesquisar a melhor abordagem antes de começar;
  (3) mande ele entrevistar você até entender; (4) mostre um exemplo real de "bom" para calibrar. Prompt longo passo a passo virou desperdício;
  detalhe vai para objetivo, restrições reais e exemplo de qualidade.
- Seja específico em objetivo, restrições, formato e **critério de sucesso verificável**; mande iterar até atingi-lo. Pedido vago gera retrabalho.
- **4 regras anti-vício do agente de código** (destiladas de Karpathy): pense antes de codar (entenda, pergunte se ambíguo); faça só o pedido, do
  jeito mais simples; mexa só onde precisa (diff mínimo, sem apagar o não pedido); confira antes de dizer que terminou. Codifique isso em instrução
  permanente/arquivo de princípios do projeto, não repita no prompt.
- **Bajulação (sycophancy):** um modelo monta argumento perfeito para qualquer enquadramento. Para decisão importante, force perspectivas adversariais
  independentes e síntese separada — ex.: conselho de 5 papéis (do contra, primeiros princípios, expansionista, outsider sem contexto, executor) com
  respostas anonimizadas e um "presidente" que sintetiza.
- Enquadramentos psicológicos ("você já explicou ontem", QI inventado, plateia, aposta) são hipótese viral sem evidência; a versão sóbria é persona
  explícita, restrição criativa declarada, pedir defesa + contra-argumentos e "versão 2.0" (reescrita completa) em vez de "melhore". Premissa falsa
  pode fazer o modelo concordar com erro.
- Delegar a agente autônomo: descreva objetivo, restrições e critério do entregável (datas, orçamento, formato); autonomia não elimina verificação de
  fontes, preços e datas.

## Agentes de código e workflows

- **Revisar o plano com "olho fresco" (Elephant-Goldfish/EGM):** quem conhece o projeto escreve o plano; revisores sem a conversa leem só o plano e
  caçam furos (ex.: Pix pago duas vezes, sem rollback). Humano aprova; só então codar. Não substitui testes nem julgamento humano.
- **Paralelismo com isolamento:** 5–10 agentes em paralelo só funciona com worktree/cópia própria por agente (sem pisar no outro), status visível
  (quem travou, quem espera você) e gate humano de merge. Padrão citado: isolamento + visibilidade + aprovação.
- **Pipeline de verificação em 3 estágios:** (1) VM/ambiente de teste com fluxo inteiro gravado em prints/vídeo como evidência; (2) CI completo (lint,
  typecheck, unitário, integração, e2e); (3) review automático (ex.: CodeRabbit, Bugbot). Humano decide o que testar e se a evidência basta — teste
  passando não prova que testou a coisa certa.
- **Teste de caos/usuário realista antes de produção:** dados de meses, processos em segundo plano, derrubar serviço no meio da tarefa, cenários
  raros; reverificar cada bug a cada release. Seus testes verificam o que você imaginou; produção verifica o resto.
- **Faxina periódica de codebase gerado por IA:** procure duplicação (centenas de cópias da mesma utilitária), arquivos gigantes (`utils.ts`,
  `App.tsx`, `api.ts`), wrappers que só repetem a chamada, testes desatualizados, abstrações vazadas. Reorganize em pastas de domínio. Skills citadas:
  `/untangle-codebase` (limpeza) e `/improve-codebase-architecture` (relatório visual de acoplamento com antes/depois; não altera código sem você
  escolher a melhoria).
- **Setup padronizado e versionado:** prompt/arquivo de setup para projeto novo e para projeto existente reduz variação entre projetos e agentes;
  revise o que ele instala antes de rodar.
- **Checklist de sistema antes de construir:** PRD, diagramas, RBAC por papel, multi-tenancy com `tenant_id`, RLS no banco, segredos fora do código,
  arquitetura modular com feature flags, botão de reportar erro com logs, testes unitário/integração/E2E, auditoria de segurança como gate de deploy,
  WAF/rate limit, HTTPS/HSTS.
- **Diagramas por frase:** skill que transforma descrição da stack em diagrama com logos oficiais (HTML interativo offline, PNG claro/escuro ou
  componente React), conferindo a imagem antes de entregar. Não publique diagrama proprietário em galeria pública.
- **Engenharia reversa para aprender:** animação → decompor em "uma linha por movimento" (quando, duração, distância, easing) e reconstruir com loop
  de comparação quadro a quadro (2–5 rodadas); vídeo → projeto editável; SaaS → agente navega como usuário e documenta UI/componentes/ UX/regras de
  negócio, e esse relatório alimenta o agente construtor; app desktop instalado pede outra ferramenta que SaaS web. Copie padrões, não
  marca/assets/código proprietário. Reclamações públicas do concorrente viram backlog priorizado da sua versão.
- **UI iterável por agente:** ele precisa de renderização headless, captura de imagem/árvore de elementos e entrada roteirizada para criar,
  fotografar, conferir e corrigir sozinho. Workflow de site citado: componentes prontos → estilo/animação → direção estética → revisão contra
  guidelines → verificação visual em navegador real. Skill de estilo muda o visual, não impede dado inventado: confira preço/número/endereço/prazo
  antes de publicar.
- **Chat com histórico editável (Rewind):** tabelas `sessions` + `transcripts` com flag `tombstone`; editar mensagem antiga marca ela e as seguintes
  (incl. tool calls) e o contexto passa a ser só `WHERE tombstone=false`. Tela ≠ contexto. Rewind não desfaz efeito colateral de ferramenta já
  executada — isso é lógica de produto separada.

- **Agente de código leve é alegação a medir (jcode, @maestrosdaiahub):** agente open-source apoiado pela YC, com números do próprio projeto
  (abre em ~19 ms, ~3 MB de RAM por sessão extra, 22 mil+ estrelas — alegações, não benchmark independente). Antes de adotar: inspecione o
  repositório, licença e manutenção, e meça latência/memória na sua carga real contra o agente atual.
- **Pipeline de vídeo por repos/skills instaláveis (@pablomedinabr):** compor o fluxo de peças nomeadas — pesquisa de assunto (last30days),
  engenharia reversa de vídeo de referência (rea-video), animação por texto (HyperFrames), correção de design com cara de IA (Impeccable, do
  pbakaus; no exemplo, cortou 6 tamanhos de fonte para 3) e roteiro (Content Principles). Estrelas/"grátis" citados no post são alegação:
  inspecione cada repo/skill antes de instalar e verifique licença e custo atual.

## Contexto, memória e RAG

- **Separe memória do modelo/cliente:** memória persistente externa, recuperada sob demanda via MCP, sobrevive a troca de conversa, modelo, conta e
  limite de plano. Defina o que entra e quem pode ler.
- **Notas humanas ≠ memória de IA:** Obsidian organiza conhecimento humano (Markdown/links); não é banco vetorial nem memória compartilhada. Para IA:
  embeddings + busca híbrida (semântica + lexical) + RAG sob demanda.
- **"Cérebro" em áreas temáticas ligadas:** contexto permanente organizado por lobos (estratégia, operação, memória, conteúdo, rotinas) ou por projeto
  (stack, convenções, "nunca faça"), carregado automaticamente — em vez de colar o mesmo prompt em toda conversa. Memória da empresa em camadas: dados
  de origem → RAG → CAG → grafo; orquestrador escolhe a fonte mais barata que resolve. Agente pessoal por funcionário + memória compartilhada + agente
  consultando agente ataca o custo de buscar contexto.
- **Grafo de codebase economiza token:** indexar arquivos/funções/classes/ dependências uma vez e navegar pelo grafo em vez de reler o repo a cada
  sessão. Escolha pelo escopo: só notas (Obsidian), código+docs+imagens (Graphify, abre como vault), só código com atualização a cada save
  (CodeGraph). Números citados variam por teste (18%/35% num teste de 1 rodada; "~70%" em outro post) — meça no seu repo. Grafo bom também prevê
  impacto antes de mexer, mapeia código→domínio e gera onboarding; parsing determinístico (Tree-sitter) para estrutura + LLM para semântica; reanálise
  incremental e JSON versionável para o time pular o pipeline.
- **RAG pelo tipo de documento:** parecido ≠ relevante. Documento longo e estruturado (contrato, laudo, financeiro) pede índice hierárquico em árvore
  + raciocínio navegando seções (PageIndex, sem vetor/chunking, ~US$ 0,001/página citado) com referência da fonte em toda resposta. Documento
  multimodal (tabela, figura, equação, gráfico) pede pipeline multimodal com grafo (RAG-Anything/LightRAG: parsing → entendimento → índice em grafo →
  recuperação ciente da modalidade). Corpus difuso e grande continua combinando com busca vetorial.
- **MEMO (Memory as a Model):** modelo pequeno de memória fine-tunado em QA extraído dos documentos + LLM executivo inalterado consultando-o. Compila
  conhecimento em vez de recuperar texto; custo citado de 150–240 GPU-horas de dados + 90–180 de treino por corpus e menor rastreabilidade. Para
  conhecimento longevo e estável; corpus que muda toda hora ou exige citação continua pedindo RAG.
- **Dicionário semântico antes de SQL:** agente sem regra de negócio devolve número errado com cara de certo (receita sem excluir cancelados). Gere
  definições de schema/amostras/histórico, **certifique com humano** testando perguntas reais, responda com o SQL usado e avise quando os dados não
  respondem, em vez de inventar.
- **Corpus regulado versionado:** para domínio jurídico/regulatório, dê ao agente acervo consultável via MCP e exija citação verificável (artigo +
  linha); nunca deixe o modelo inventar artigo.
- **Compactação de contexto por corte, não resumo:** resumo apaga caminho de arquivo, erro exato e detalhe dito uma vez. Pontue cada tool call e
  descarte leitura/busca/log que já cumpriu o papel, mantendo o resto palavra por palavra. Ajustes citados: cortar a 25–35% da janela, manter fração
  inicial ~0,2 (não 0,5). Alegação: sessão de ~1M → 86 mil tokens em ~1 s. Custo de centavos e texto passando por servidor de terceiro: pese
  privacidade e teste se restrição/plano do início sobreviveu.
- **Cache semântico:** pergunta reformulada não bate cache de prefixo. Guarde pergunta–resposta, embedde a consulta e devolva hit acima do limiar, com
  filtro por escopo/tenant e TTL. Alegações de até 15x mais rápido e 70–90% menos custo dependem da taxa de repetição segura: meça antes.

## MCP, conectores e protocolos

- **Mapa de protocolos:** MCP = agente ↔ ferramentas/dados; A2A = agente ↔ agentes; AG-UI = agente ↔ usuário/app (stream de eventos tipados: streaming
  com cancelamento, UI generativa, estado compartilhado via JSON Patch, frontend tools, human-in-the-loop, subagentes, multimodal).
- **Muitas ferramentas = Code Mode:** listar milhares de definições enche o contexto e tool call a tool call queima token/tempo. Exponha a API como
  código tipado e deixe o modelo escrever um programa que roda em sandbox, encadeia chamadas localmente e devolve só o resultado. Interface enxuta:
  `search()` para descobrir + `execute()` para rodar (exemplo citado: 2.500+ endpoints com 2 ferramentas, ~1.000 tokens contra 1M+). Modelo é fluente
  em código, não em orquestrar tool calls.
- **Conector é encanamento com custo e risco:** cada MCP pede chave, configuração e às vezes conta paga. Comece só leitura em servidor que mexe em
  dinheiro (Stripe) ou navegador logado (Playwright); libere ação depois, com escopo mínimo e aprovação.
- **Sem integração? Gere a integração:** agente analisa a ferramenta "trancada" e cria a CLI/conector (CAD, 3D, diagramas, jogos nos exemplos); ou
  captura tráfego do seu próprio app e gera cliente a partir dos endpoints — separando autenticação, varrendo credenciais do código gerado e
  respeitando ToS de terceiros.
- **Agente no canal da equipe:** agente como membro do workspace (papel, dono, orçamento, trilha de auditoria), não bot de barra lateral nem sessão
  privada de um dev. Histórico compartilhado torna decisão auditável. Merge/deploy/ação sensível espera aprovação no próprio chat; cada chamada de
  modelo orçada e registrada por agente.
- **Agente com "mãos":** navegador próprio assistível/assumível, celular Android real via MCP, GUI dentro da própria página (cliente pede em linguagem
  natural e o agente navega/clica). Controle total pede ambiente de teste, conta separada e aprovação em ação sensível.
- **Publicação via API oficial + aprovação:** exponha ao agente interface MCP/API única sobre APIs oficiais das redes, com calendário e aprovação
  humana visíveis para a equipe. Agente propõe/agenda, humano aprova.

## Skills de agente

- **Skill boa tem regras concretas + verificação:** derivada de exemplos reais e com loop de conferência (screenshot, comparação quadro a quadro,
  relatório) — não só geração às cegas. Decomponha domínio em skills focadas (coleta, monitoramento, decisão) em vez de prompt único.
- **Catálogos e descoberta:** há catálogos com milhares de peças (skills, subagentes, MCPs, hooks, comandos, plugins) e até meta-skill que escolhe e
  instala por tarefa. Descoberta resolve "não sei o que existe"; instalação automática de terceiro exige revisão.
- **Instalar skill = instalar código:** leia o arquivo antes, confira origem, hooks (executam automaticamente!), permissões e dependências pagas;
  escaneie com scanner de segurança quando houver (score de risco citado de 0–100); fixe versão para reprodutibilidade. Pacote com centenas de
  agentes/skills de uma vez enche contexto e conflita: instalação guiada, ative só o que for usar, saiba desligar.
- **Livro/documento vira skill:** extrair texto (PDF/EPUB/DOCX/MD/HTML…), gerar arquivos por capítulo + glossário + skill principal. Livro de
  sistema/método vira referência do agente; livro que muda sua visão, leia você. Confira direito autoral e revise a skill gerada.
- **Avalie skill com/sem, com marcadores objetivos:** mesma tarefa nas duas condições, conte emojis/degradês/erros/tempo — não julgue no achismo.
- **SEO/conteúdo como código:** skill cujo entregável entra no repo (título reescrito, `robots.txt`, página nova) vence auditoria que vira PDF.
  Confira dependência paga (ex.: Ahrefs) antes de rodar.
- **Outlier score para pauta:** views do vídeo ÷ mediana dos últimos 30 do próprio canal (ex.: 412 mil ÷ 20 mil = 20,6x); filtre nicho/30 dias, leia a
  transcrição do maior outlier, explique por que viralizou e adapte. Cota citada da YouTube Data API: 10 mil unidades/dia, busca ~300.
- **Aprender assistindo:** extrair frames com timestamp + transcrição de vídeo e transformar em agente especializado; qualidade depende da fonte.
  Respeite direito autoral e guarde chave de API fora do código.

## Orquestração multiagente

- **Organograma escala, chat solto não:** Head → Coordenadores → Operadores; humano fala só com head/coordenadores. Cada bot com papel/tarefa
  estreitos, memória própria e rotinas agendadas; bots passam tarefa entre si. Bot agregador entrega métricas diárias num ponto só.
- **Um ponto de entrada que delega:** para não técnico, a interface é o organograma (gerente de escritório roteando e-mail/admin para especialistas),
  não prompts soltos. Self-hosted com o agente de código já adotado evita plataforma fechada.
- **Roteador + workers com contexto limpo:** orquestrador classifica e distribui; worker isolado por tarefa evita contaminação de contexto. Gatilho
  por evento (chat, CI, e-mail) transforma agente reativo em autônomo; daemon remoto roda com sua máquina desligada. Fluxo citado: perguntar →
  classificar → buscar → selecionar ferramentas → agir → registrar.
- **Handoff desenhado ou não é sistema:** quem entrega o quê para quem, com qual critério de revisão. "37 agentes rodando a empresa enquanto você
  dorme" sem setup/custo/limite é alegação, não arquitetura.
- **Revisão adversarial com papéis separados:** avaliador formal (o "juiz": admissibilidade, coerência, o que se entende em ~10 min) + oponente (os 5
  melhores ataques) + severidade (bloqueante/relevante/cosmético) + checklist pré-entrega. Vale para documento crítico, auditoria de segurança (quem
  encontra ≠ quem verifica; verificador tenta provar alarme falso) e decisão importante.
- **Simulação antes de risco:** milhares de simulações com distribuição de resultados antes de operar (trading), personas simuladas reagindo a
  post/preço/anúncio para gerar objeções baratas, usuários simulados com caos antes de produção. Simulação gera hipótese; não substitui teste real,
  backtest com custos ou validação com cliente.
- **Decisão estruturada ("pick, don't write"):** saída em conjunto fechado (classificar, triar, rotear, inspecionar) não precisa de geração de texto
  livre. Pergunta sim/não reduz excesso de confiança. Estratégia em duas fases: modelo caro coleta/rotula, classificador próprio barato roda o volume.
- **Modelo rápido de decisão na frente, executor determinístico atrás:** intenção parcial já dispara ação simples (abrir app) cortando latência
  percebida; ação destrutiva/irreversível espera o comando completo.

## Automação de negócio, suporte e prospecção

- **Assistente de voz com cérebro trocado (Echo Dot Assist, @igao.ia):** trocar o cérebro da Alexa por Claude/ChatGPT num Echo Dot antigo,
  cortando a conversa com a Amazon e integrando com Home Assistant. Custos/riscos relatados: Echo Dot de 2ª geração, desbloqueio manual,
  Linux, chave paga do modelo e risco de inutilizar o aparelho. É projeto de bancada: só em aparelho descartável, com rollback pensado e
  custo de API medido — não é automação doméstica pronta para a família.

- **Suporte por regras, sem workflow complexo:** papel claro, lista fechada de tarefas permitidas, regra explícita para ação sensível (reembolso só
  dentro das regras), escalar para outro agente o que não é do seu tipo (erro de plataforma). Relato de autor sem métrica: desenhe e meça você.
- **Prospecção com aprovação:** defina oferta + ICP (sinais de perfil), colete de fonte gratuita/paga por uso (OpenStreetMap para negócio local; Maps
  + buscador de e-mail), pontue contra o ICP, personalize por prospect (o detalhe que diferencia de spam), enfileire em outbox/dashboard e só envie
  após aprovação. Follow-up e pipeline fazem parte do fluxo.
- **Custo de prospecção:** compare pago por uso (exemplo citado: <US$ 3 por busca) com assinatura fixa antes de contratar; rodar sobre assinatura de
  modelo existente não é "grátis" — limite de uso, caixa de e-mail, domínio e tempo de revisão custam. LGPD, opt-out, reputação de domínio e limpeza
  de duplicados/e-mails errados são obrigatórios, não opcionais.
- **Site pronto como abordagem:** negócio bem avaliado sem site → coletar informação pública → copy estruturada → vídeo/imagem do produto → gerar site
  publicável → enviar pronto. Não invente preço/horário/avaliação.
- **Engenharia reversa de crescimento:** puxar sinais públicos (tráfego, anúncios, social, backlinks, o que o ChatGPT diz), montar linha do tempo por
  canal, apontar o que funcionou (ex.: selo embutido no produto gerando loop de distribuição) e sair com jogadas copiáveis já com prompt pronto.
  Confira custo por chamada/teto antes de rodar.
- **Digest que se atualiza sozinho:** fontes definidas → triagem por LLM → agrupamento por evento (deduplicar cobertura repetida) → resumo → ranking
  por cobertura → boletim diário/semanal/mensal.
- **Automação pessoal também precisa de observabilidade:** gatilho + ação sobre mensagens/agendas/notas (lembrete por silêncio/mudança de tom, lista
  de desejos, cruzar agendas, CRM de pessoas, regra composta contexto+clima, surpresa em dia aleatório para não parecer automático, rascunho que o
  humano entrega) com painel de métricas semanais indicando qual fluxo consertar. Consentimento/privacidade de terceiros e confirmação antes de
  compra/reserva.
- **Radar de mercado/financeiro é estudo, não recomendação:** volume + atenção com nota 0–100 e fórmula aberta pode priorizar pesquisa; gráfico de
  "+34,8% depois do sinal" sem backtest com custos/slippage/viés não é evidência. Recomendação de investimento é atividade regulada (CVM).
- **Personalização de monetização sem manipulação:** instrumentar valor do usuário e acoplar oferta a momento de alta intenção é legítimo; criar
  fracasso artificial para forçar anúncio é anti-padrão ético e de confiança.
- **Comece pequeno:** um projeto por área em ~1 semana antes da arquitetura completa de "cérebro da empresa"; função mínima do negócio coberta pela
  opção gratuita mais simples, migrando só quando limite concreto travar. Não adote 19 ferramentas de uma vez nem coleção por hype.

## IA para mídia (imagem, vídeo, voz, avatar)

- **Realismo é imperfeição controlada:** retrato fotorrealista pede regra atrás de todo prompt — olhos (íris, sobrancelha fio a fio, catchlight),
  cabelo (flyaways, densidade irregular), pele (poros por região, textura sempre, pigmento sutil), pose (peso deslocado, ombros angulados), estilo
  (contraste de material, cor foco, dobra real), boca/pescoço (sem gloss pesado, linhas seguindo movimento), atitude (queixo leve, olhar direto),
  perfil (silhueta consistente, luz de contorno, fundo fora de foco).
- **Imagem como documento em camadas:** edição localizada objeto a objeto, camadas automáticas (fundo/objetos/texto) com preenchimento do escondido,
  cor por hex, fonte pelo nome, fundo transparente, mesmo personagem entre edições — em vez de regenerar o raster a cada ajuste. Edição por região e
  até 5 imagens de referência seguem a mesma lógica.
- **Referência vira prompt:** LLM multimodal descreve a foto de referência (composição, pose, roupa, cenário, luz) e a descrição alimenta o gerador;
  adapte o sujeito antes de gerar. Direito de imagem: referência própria ou licenciada, nunca apresentar gerado como foto real.
- **Vídeo com âncora espacial:** primeiro frame → último frame interpolados sem corte; trajetória de câmera desenhada sobre a imagem (path control
  estilo FPV) em vez de só descrever movimento; vídeo real como esqueleto de movimento/composição trocando cenário/figurino/luz ("pele" nova);
  storyboard aprovado em etapas (história, personagens, props, planos) antes de gastar geração; direção por voz/comando curto com aprovação
  intermediária. Comercial de produto: planeje planos (produto, detalhe, marca, assinatura) antes de gerar.
- **Storyboard de B-roll com procedência:** roteiro trecho a trecho → asset que ilustra cada trecho com prévia, motivo, autor e origem → aprovar/
  ajustar/reprovar item a item antes de baixar. Fonte real citada no roteiro vence stock genérico; confira direitos/autoria.
- **Motion por prompt/código:** descreva duração + estilo + elementos (tipografia cinética, morphing, 3D, movimento fluido); preset da comunidade
  adaptado vence partir do zero. Mídia como código declarativo (componentes React renderizados na GPU, HTML→MP4, vídeo de lançamento lido do próprio
  repositório) deixa o agente iterar e checar texto cortado, contraste e áudio antes de exportar.
- **Voz: separar "como dizer" de "quem parece dizer":** planejamento de prosódia (pausa, ênfase, entonação) e detalhe acústico (timbre, expressão)
  como problemas distintos; clonagem zero-shot de clipe curto; entrega sensível ao contexto. Full-duplex (ouvir e falar ao mesmo tempo, persona por
  prompt de texto + voz por condicionamento de áudio) ataca a fricção de turno rígido. Avalie voz por qualidade consistente, confiabilidade, latência
  e mundo real — não pela demo. Abstraia o provedor para trocar quando preço/qualidade mudarem.
- **Avatar/dublagem local vs. SaaS:** open source troca mensalidade por instalação, GPU e manutenção. Verifique licença, lip-sync no seu idioma, VRAM,
  tempo de render e consentimento de imagem/voz antes de prometer.
- **Idioma com LLM:** role-play com correção em tempo real, tradução com tom, simulação de situação real, 10 palavras/dia com quiz, erro virando
  mini-aula, escuta com voz — complemento de trilha estruturada, não prova de substituição.

## Modelos locais/open source, custo e latência

- **Local quando privacidade/custo marginal mandam:** transcrição, reunião, OCR, voz e agente rodando na máquina mantêm dado sensível fora da nuvem.
  Inferência otimizada para CPU (sem GPU) já resolve transcrição e detecção; desligue telemetria e confira o que sai da máquina.
- **MoE muda a conta de hardware:** olhe parâmetros **ativos por token** e o que fica residente, não só o total. Streaming de experts do disco
  (disco+RAM+VRAM como pool único) roda modelo gigante em hardware comum — mas velocidade do SSD/banda de memória decide tokens/s: "roda" ≠ "roda
  rápido".
- **Distribuir entre máquinas que você já tem** (inferência mesh) e compressão ternária são alternativas a GPU única gigante; confira requisito real
  antes de acreditar em "roda na tua máquina".
- **Roteamento por complexidade:** embedder local decidindo em <50 ms (alegação) manda simples para modelo barato e pesado só para o que importa;
  integração por trocar uma URL. Economia alegada de 40–70%: meça no seu tráfego e confira qualidade do roteado. Gateway com fallback entre provedores
  + compressão de contexto evita ficar preso a limite de um só.
- **Plano gratuito é protótipo, não fundação:** diretório de APIs gratuitas com limite real de cada plano serve para desenhar fallback; produto
  crítico sobre cota grátis precisa de plano B (rate limit, termos, privacidade). Programa de startup de provedor (crédito de API/time/ parceiros)
  vale checar antes de pagar — elegibilidade e valores mudam.
- **Infraestrutura de inferência é variável de arquitetura:** kernels, paralelismo, verificação em lote estilo speculative decoding, scheduler
  assíncrono, cache e batching derrubam custo de servir; acompanhe custo de inferência como decisão de desenho (modelo menor em volume, cache, lote).
- **Fine-tuning acessível não é obrigatório:** antes de treinar, tente contexto/memória/RAG/skill; treino sem código e exportação local existem, mas
  dado, avaliação e manutenção continuam seus.
- **"Open" tem camadas:** separe interface/estúdio aberto de modelo/pesos abertos e de onde sai a conta por geração. Repositório público **sem
  licença** é "todos os direitos reservados". Confira licença (MIT/Apache vs. AGPL em serviço via rede vs. pasta enterprise comercial), atividade do
  projeto (arquivado = sem manutenção, popularidade não compensa) e se os 4-de-7 rodam sem chave paga ou dependem de modelo por trás.

## Segurança, LGPD e governança

- **6 defesas contra prompt injection:** (1) conteúdo externo é dado, não comando; (2) 3–5 ferramentas por agente; (3) quebre a **tríade letal** (dado
  privado + comunicação para fora + conteúdo não confiável: elimine um vértice, ex.: quem lê PDF não envia e-mail); (4) regra no backend (limite de
  tool calls por execução, ex.: 10; permissão e validação determinísticas); (5) aprovação humana para saída (e-mail/webhook/upload), auto-run
  desligado e cuidado com fadiga de aprovação; (6) log de 100% das tool calls com argumentos e documento de origem, alerta em até 1 minuto em
  ferramenta inesperada. O modelo não é sua camada de segurança; seu código é.
- **Agente em produção exige:** aprovação com retomada de sessão, histórico entre turnos, resposta com citação de fonte, defesa contra instrução
  escondida em documento, workflow/A2A, exposição via MCP e trace completo com tokens por chamada para auditar custo e comportamento.
- **Sandbox e isolamento:** código gerado/executado em sandbox isolada, agente em VM dedicada limitando estrago e separando credenciais/arquivos,
  worktree por agente. Isolar é contenção; usar proxy/identidade para contornar restrição do provedor pode violar termos — verifique.
- **Segredo nunca no código nem no artefato gerado:** chave fora de repo, varredura de credenciais em cliente gerado por captura de tráfego, cofre/
  variável de ambiente, menor permissão e conta separada para agente logado.
- **LGPD no fluxo do agente:** mapear fluxo de dado pessoal; coletar só o necessário; terceiro/analytics é compartilhamento declarado; log sem dado
  pessoal completo; direitos do titular com resposta em **15 dias**; exclusão de conta com confirmação dupla; vazamento com aviso à ANPD em **3 dias
  úteis**; gerar ROPA/RIPD/políticas e rotas de direitos a partir do código. Multa citada de até R$ 50 milhões é teto alegado: conformidade não é
  etapa pós-lançamento. Prospecção e automação pessoal também passam por base legal, consentimento e privacidade de terceiros.
- **Auditoria com verificador adversarial:** mapear o app → agentes caçam falha (login, banco, API, prompt injection no próprio app) → verificador
  separado tenta provar alarme falso → relatório só com o que sobreviveu, com conserto. Pentest com IA encontra **e valida** vulnerabilidade. Só no
  seu código ou com autorização; não substitui auditoria humana.
- **Voz/imagem de terceiro exige consentimento:** clonagem, avatar, foto recriada e conteúdo reformatado não viram "real" por parecerem reais.

## Ferramentas nomeadas, por função

Trate como radar datado dos posts: confira existência, licença, preço e limite atuais. Uma frase por ferramenta; detalhe e fonte na referência.

- **Diagramas/documentação:** `stack-diagram` e Archify (frase → diagrama de arquitetura interativo).
- **Orquestração/time de agentes:** SuperBot (equipe self-hosted em Rust), Don't Be Michael (escritório de agentes desktop sem código), openbot.run
  (organograma por empresa/squad), agentes.chat (chat self-hosted com agente como membro), Switch (agente de código no canal existente), AgentCraft
  (time com isolamento/status/aprovação), Symphony (quadro de tarefas com agentes, humano revisa no fim), Pizza Bot (agente em segundo plano que avisa
  ao terminar/precisar de aprovação), Open Dot/OpenDuet (agente pessoal com navegador logado e execução remota), Milo/Company Brain (assistente por
  funcionário + memória compartilhada), Jev + Claude (handoff entre especialistas), Manus/agenticSeek (agente autônomo local ou SaaS).
- **Código/workflow:** EGM (revisão de plano), Plandex (quebrar feature em subtarefas), Vibe Coding Toolkit (prompts de setup), `/untangle-codebase`
  (faxina), `/improve-codebase-architecture` (relatório de acoplamento), CodeRabbit/Bugbot (review automático), Breken (caos/usuário simulado), Rune
  (UI nativa headless testável por agente), Forma (engine 3D leve com MCP/CLI para peças funcionais), Muse Code/OpenCode (agente de código em
  worktrees/terminal).
- **Contexto/memória/RAG:** Graphify, CodeGraph, Understand Anything, Codebase Memory MCP, Graft (grafo/índice de codebase e custo de contexto);
  PageIndex (RAG hierárquico), RAG-Anything/LightRAG (RAG multimodal), MEMO (memória compilada), OpenViking e AI Brain (memória persistente),
  Mem0/OpenMemory (memória entre sessões via MCP), auto-ontology (dicionário semântico certificado), Jurídico Open (legislação versionada via MCP),
  Redis LangCache (cache semântico), fast-jev-compaction (corte de contexto).
- **MCP/conectores/protocolos:** AG-UI (agente↔app), CLI-Anything (gera CLI para programa sem integração), Mimic (captura tráfego e gera cliente),
  Composio (uma integração, 250+ apps), Treg (dados externos/prospecção), Google Workspace CLI, Firecrawl (extrair site), Brave Search
  (busca/notícia), Stripe (cobrança — só leitura primeiro), Figma (design tokens), Notion (docs/bases), Playwright/Obscura (navegador; Obscura
  headless em Rust com CDP/MCP), E2B (sandbox de código), shadcn/Magic 21st.dev/Chrome DevTools MCP (componentes, estilo, verificação visual),
  Magnific Spaces e Katana via MCP (workflow de nós e motion por prompt), TradingView via MCP local (gráfico/Pine/backtest; depende de interface não
  documentada), Artemis (Android real via MCP), Page-Agent (GUI agent dentro da página).
- **Skills/catálogos:** aitmpl.com e Hermes Skills Hub (catálogos grandes), ECC e Agency Agents (pacotes de agentes/skills — curadoria obrigatória),
  SkillSpector (scanner de skill), book-to-skill (livro→skill), seo-skills (SEO que entrega código), Outliers (pauta por outlier score), Hallmark e
  dashboard-design-skill e frontend-design/Web Design Guidelines (design sem cara genérica + revisão), Trader Skill (decomposição + simulação),
  `/REA-growth` e RES/REA/Replica (engenharia reversa de crescimento/SaaS/app), Claude Council (decisão adversarial), Karpathy Guidelines
  (anti-vício), LGPD-SKILLS/lgpd-skills (auditoria/documentação LGPD), redator-adversarial e pequenas-causas-ai (jurídico com revisão humana),
  security-audit-skill e Strix (auditoria/pentest com verificação).
- **Negócio/automação:** Harvey (prospecção + cold email com aprovação), treg (coleta local paga por uso), TryPost (agendamento social via MCP/API
  oficial), AIHOT (portal de notícias que se atualiza), Emergent (site a partir de vídeo/inspiração/prompt), ClearCam (IA sobre câmera existente com
  zonas de interesse), DeskBuddy (companheiro SNN sem LLM, experimento), MiroFish (clientes simulados), OpenDesign (design local com seu agente),
  Flowise (editor visual de agentes — **arquivado**, fork por sua conta), Zapier/Make/n8n (integração), ManyChat/Chatbase (atendimento), Bardeen
  (automação de navegador) — camadas diferentes, escolha pela camada.
- **Mídia/voz/avatar:** ElevenCreative/ElevenLabs e Fish Audio (voz/retrato), VoxCPM, PersonaPlex, VoiceStudio, OmniVoice Studio, Pocket TTS, Qwen de
  voz e modelo de voz da NVIDIA (TTS/clone/full-duplex, local ou API), Handy e Meetily/Meetly e OpenVINO+Whisper (ditado/transcrição/reunião local),
  Nano Banana e Grok Imagine (edição de imagem em camadas/região), Seedance/Kling/Wan/LongCat-Video/Duix-Avatar/HeyGem (vídeo/avatar), ComfyUI
  (pipeline de nós), HyperFrames e `/reverse-any-video` e RAEA e OpenMontage e Brag e Get B-Rolls (vídeo como código/storyboard/launch), Scrollcraft
  (scroll cinematográfico), Humanizer (tirar cara de IA do texto), Presenton (apresentação), Harper (gramática offline), Vane (busca com IA),
  Unlimited-OCR (documento inteiro numa passada), exercises-dataset (dataset pronto de nicho), SimReady e gerador foto→3D (assets 3D).
- **Modelos/infra/custo:** Inkling 2 Mini, Nanbeige, Ternary Bonsai, GLM Flash, Qwen, Kimi, DeepSeek Harness/Super-Agent e DeepInfer (inferência),
  Colibri e `kimi-k3-in-c` (MoE gigante via streaming de experts), Mesh LLM (inferência distribuída), Opera WebAI (modelo local no navegador), Weave
  Router e OmniRoute (roteamento/gateway com fallback), Decisions API (decisão estruturada), Jev/Laya (decisão rápida), Ultramarine e Sonnet
  intermediário (custo por tarefa), Awesome Free LLM APIs (diretório de planos gratuitos), Unsloth Studio (fine-tuning sem código), Higgsfield
  (estúdio aberto ≠ modelo aberto; API paga por geração).

## Anti-padrões e ceticismo

- Aceitar "terminei", demo, dashboard com PnL subindo, tela simulada ou nome de classe em vídeo como prova. Peça evidência reproduzível: teste,
  screenshot, log, backtest com custos, benchmark controlado.
- Número que circula é o melhor caso isolado ("até 4x", "~70%", "60x mais barato", "37 agentes", "clone perfeito", "custo zero"): procure o benchmark,
  a metodologia e o que ficou fora da conta (hardware, assinatura, revisão).
- Instalar pacote/catálogo inteiro sem ler arquivo, hook e permissão; acumular skill sem curadoria; deixar meta-skill instalar sozinha sem auditar.
- Agente logado em tudo, com ferramenta demais, auto-run ligado e aprovação virando clique automático. Comece leitura, escopo mínimo, aprovação real.
- Automatizar envio/publicação/cobrança/protocolo sem gate humano; cold email sem base legal; coleta em massa sem consentimento; anti-detecção como
  licença para abusar de site; pentest/auditoria em sistema de terceiro sem autorização; clonar app/marca/asset alheio para não pagar assinatura.
- Produto crítico sobre cota gratuita, projeto arquivado, repositório sem licença ou API promocional sem plano B de preço/limite/provedor.
- Colecionar ferramenta por hype e lista requentada: revalide periodicamente o que ainda existe, o que mudou de nome/preço e o que sua stack já cobre.
  Para cada ferramenta nova: licença, quem paga pelo resultado, serviço empacotado — oportunidade está no serviço, não em revender a ferramenta.

## Checklist de revisão

Antes de construir, adotar ou deixar um agente operar, responda:

1. Qual é a dor concreta e o critério de sucesso verificável? É sistema desenhado ou prompt mágico esperando milagre?
2. O contexto permanente está fora do chat, organizado e recuperado sob demanda — ou cada sessão recomeça do zero e arrasta histórico infinito?
3. Houve plano revisado (olho fresco/adversarial) antes de executar?
4. Como se prova que terminou: teste, CI, screenshot/vídeo, log, citação de fonte — ou só o agente dizendo que fez?
5. Onde está o gate humano do ato irreversível (enviar, publicar, comprar, protocolar, mergear, cobrar)?
6. O agente tem só 3–5 ferramentas e escopo estreito? A tríade letal está quebrada? Regra está no backend, com limite de chamadas e log total?
7. Skill/repo de terceiro foi lido/escaneado (hooks, permissões, licença, dependência paga, projeto arquivado) antes de instalar?
8. Custo por tarefa concluída e latência por decisão foram medidos na sua tarefa — incluindo hardware, revisão e geração descartada?
9. Modelo/ferramenta foi escolhido pela dor, um por vez, com fallback se preço, limite ou provedor mudar?
10. Dado pessoal está mapeado (coleta mínima, compartilhamento, log limpo, direitos do titular, plano de incidente) e segredo fora do código?
11. Simulação/demo foi tratada como hipótese e validada no mundo real antes de escalar ou prometer resultado?
12. O que acontece quando interrompe, falha ou o usuário volta dias depois: estado salva, retoma e escala para humano sem perder o trabalho?
