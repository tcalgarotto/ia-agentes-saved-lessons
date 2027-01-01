# Fontes e lições por post — IA e agentes

Destilado dos 154 posts da coleção **IA e agentes** dos salvos do Instagram de @thalescalgarotto (organizada em 2026-12-20, atualizada em 2027-01-01). Resumos com palavras próprias; alegações de marketing marcadas como alegação do post; links levam aos originais.

## @selemen.ia — Diagrama de arquitetura a partir de uma frase (stack-diagram)
- Fonte: https://www.instagram.com/reel/DhDfZZFAnVU/
- Ensinamentos:
  - Ferramenta: skill open source `caru-ini/stack-diagram` (MIT; alegação do post: 3.240 estrelas em 13/12/2026) que transforma uma frase descrevendo a stack em diagrama de arquitetura com logos oficiais, em vez de alinhar caixas e caçar SVG manualmente.
  - Instalação: `npx skills add caru-ini/stack-diagram`; roda em Claude Code, Codex e Cursor. Requisitos: Python 3.9+, internet para baixar os logos; exportar PNG usa Playwright com Chromium.
  - Uso: descrever os serviços em uma frase, em qualquer idioma (ex.: framework e API na hospedagem X, banco no provedor Y, auth, pagamentos e CI). O agente baixa os logos, monta o desenho e confere a imagem antes de entregar (ex.: nenhuma seta sobre texto). Serve também para monorepos e usa ícones nativos de AWS, Google Cloud e Azure.
  - Saídas: HTML interativo offline (padrão, temas claro/escuro), PNG claro+escuro ou componente React.
  - Anti-padrão de privacidade: a skill oferece publicar na galeria pública `stacks.caru.moe` com dupla confirmação — não publicar diagrama proprietário da empresa.

## @radaropensource — Equipe de bots self-hosted (SuperBot)
- Fonte: https://www.instagram.com/reel/DhDIZXRIgQ_/
- Ensinamentos:
  - Ferramenta: SuperBot, projeto open source em Rust (MIT, status inicial; alegação do post: 526 estrelas), alternativa aberta ao Grok Bot, para rodar uma equipe de agentes no próprio servidor Linux/VPS usando o agente de código já adotado (Claude Code ou Codex).
  - Modelo mental: cada bot tem nome, função, memória/preferências próprias e um "computador real"; você conversa com um bot principal (orquestrador) que distribui o trabalho aos especialistas.
  - Capacidades citadas: criar time com tarefas próprias por bot, agendar rotinas automáticas por bot e bots passando tarefas entre si, colaborando até concluir o trabalho.
  - Lição de arquitetura: separar orquestração, memória por agente e execução self-hosted permite automatizar rotinas sem depender de uma plataforma fechada de agentes.

## @radaropensource — Auditoria de LGPD no código (LGPD-SKILLS)
- Fonte: https://www.instagram.com/reel/DhAj2-9A5ar/
- Ensinamentos:
  - Ferramenta: `LGPD-SKILLS`, pacote open source de Agent Skills (TypeScript; alegação do post: 378 estrelas) compatível com Claude Code, Codex, Gemini CLI, Cursor e OpenCode, com 19 ferramentas prontas de "privacy engineering" e cobertura de normas da LGPD até 2026 (alegação do post).
  - Uso 1 — auditoria: varrer o repositório e apontar dados sensíveis expostos, como CPF/e-mail gravados em log sem proteção.
  - Uso 2 — documentação: gerar ROPA, RIPD e políticas a partir do código/sistema.
  - Uso 3 — implementação: montar rotas de direitos do titular, incluindo pedidos de exclusão de dados.
  - Lição: conformidade entra no fluxo do agente de código (detectar, documentar, implementar controles), não só numa revisão manual posterior.

## @radaropensource — Revisão adversarial de peças jurídicas (redator-adversarial)
- Fonte: https://www.instagram.com/reel/Dg-9pYvhVuX/
- Ensinamentos:
  - Ferramenta: skill open source `neimaciel/redator-adversarial` (alegação do post: 22 estrelas), utilizável em Claude Code, Cursor, Windsurf e ChatGPT, que embute um "advogado do diabo" na redação de peças processuais.
  - Workflow: redação estruturada (síntese → preliminares → mérito → pedidos, com fundamentação integrada a skill de jurisprudência verificada) e, antes do protocolo, duas simulações independentes.
  - Simulação do juiz: admissibilidade, requisitos formais, pedidos determinados, coerência e o que um julgador sobrecarregado entende em ~10 minutos.
  - Simulação do adversário: os 5 melhores ataques que a parte contrária faria, incluindo fato impugnado errado ou fato danoso deixado incontroverso.
  - Saída: relatório de fragilidades classificado em bloqueante / relevante / cosmético, mais checklist pré-protocolo universal.
  - Lição transferível: antes de entregar qualquer documento crítico, rodar revisão adversarial com papéis separados (avaliador formal + oponente) e severidade, corrigindo em minutos o que custaria caro depois.

## @felipe.sf.insider — Clonagem de voz em tempo real sem tokenizador (VoxCPM)
- Fonte: https://www.instagram.com/p/Dg-S2KHRhEZ/
- Ensinamentos:
  - Modelo: VoxCPM/VoxCPM2 (OpenBMB, Apache 2.0) gera fala em espaço de áudio contínuo, sem tokenizador de áudio discreto, para preservar detalhes sutis da voz que tokens tendem a suavizar. Alegação do post: clonagem em tempo real em 30 idiomas a partir de um clipe curto.
  - Arquitetura em duas partes: TSLM planeja como a frase deve soar (pausas, ênfase, entonação) e RALM adiciona os detalhes acústicos que tornam a voz reconhecível (timbre, expressão); um diffusion transformer combina os dois.
  - Capacidades: entrega sensível ao contexto (ajusta a leitura ao significado do texto) e clonagem zero-shot (reproduz som e entrega de um falante a partir de gravação curta, sem treino adicional).
  - Números do post: modelo original de 0,5B gerava 1 segundo de áudio em ~0,17 segundo numa RTX 4090; suporta streaming em tempo real e fine-tuning supervisionado e via LoRA.
  - Lição de design: separar "como dizer" de "quem parece estar dizendo" como problemas distintos melhora controle e fidelidade.

## @radaropensource — Ação no Juizado Especial com agente + navegador (pequenas-causas-ai)
- Fonte: https://www.instagram.com/reel/Dg8YJKpuYTS/
- Ensinamentos:
  - Ferramenta: `donavanfadel/pequenas-causas-ai`, open source em Python, que combina Claude Code + Playwright MCP para abrir ação no Juizado Especial Cível de São Paulo (TJSP).
  - Workflow: o usuário conta o que aconteceu; o agente faz a triagem/entrevista, organiza o caso, pesquisa jurisprudência real no site do TJSP, redige a petição inicial em PDF e preenche o peticionamento no eproc pelo navegador até a tela final.
  - Ponto de controle humano: quem confere tudo e clica em "Protocolar" é o usuário — automação para até a tela de envio, não protocola sozinha.
  - Requisitos citados: certificado digital A1 para protocolar (e app de autenticação em dois fatores, segundo o resumo do post).
  - Lição: agente com MCP de navegador + fontes reais verificáveis + revisão humana no ato irreversível é o padrão seguro para automatizar sistemas oficiais.

## @elevenlabs — 8 regras de prompt para retrato fotorrealista
- Fonte: https://www.instagram.com/p/DgtB4jzAUER/
- Ensinamentos:
  - Princípio: imagens de IA parecem falsas por serem perfeitas demais; manter regras de realismo atrás de todo prompt, cobrindo olhos, cabelo, pele, pose, estilo, boca/pescoço, atitude e perfil.
  - Olhos: detalhe natural da íris, fios individuais de sobrancelha, dobras finas sob os olhos visíveis, catchlight suave para profundidade.
  - Cabelo: fios soltos (flyaways), densidade irregular e natural, luz do dia pegando fios claros, linha do cabelo fundindo com a pele.
  - Pele: poros variando por região do rosto, textura fina sempre visível (nunca borrada), manchas de idade e variação de pigmento sutis, luz envolvendo a bochecha suavemente.
  - Pose: peso deslocado para um lado, ombros angulados (não só o rosto), braços relaxados, movimento para criar atitude.
  - Estilo: materiais com contraste (ex.: couro), cor forte como foco (ex.: bordô), dobras reais do tecido; styling apoia a personalidade.
  - Boca e pescoço: textura natural dos lábios sem gloss pesado, sombras suaves ao redor da boca, linhas finas seguindo o movimento facial, textura do pescoço visível.
  - Atitude: queixo levemente levantado, olhar direto ou meio sorriso, postura forte; nunca expressão triste ou congelada.
  - Perfil: silhueta de nariz e mandíbula consistente, detalhe de orelha/cabelo/pele preservado, luz de contorno suave, fundo caindo fora de foco.
  - Ferramenta citada: ElevenCreative para gerar os retratos.

## @cataiportal — Edição de imagem por camadas (Nano Banana 3)
- Fonte: https://www.instagram.com/p/Dgs9iUUGLY-/
- Ensinamentos:
  - Modelo anunciado (alegação do post, lançamento em 08/12/2026): Nano Banana 3, do Google, posicionado como editor de imagem de IA comparável ao Photoshop, chegando ao app Gemini e à busca; recursos avançados no Google Flow e na API.
  - Edição localizada: em vez de gerar tudo de novo para mudar um detalhe, o modelo reconhece cada objeto e permite mexer em uma coisa por vez.
  - Camadas automáticas: separa fundo, objetos e texto em camadas editáveis e preenche o que estava escondido atrás de cada peça.
  - Controle preciso: mudar cor por código hex e trocar a fonte de um texto dizendo o nome dela.
  - Saídas úteis: fundo transparente de verdade (adesivo, ícone, recorte), ampliação até 8K (alegação do post), mesmo personagem consistente entre edições e, nos planos avançados, exportação em SVG com texto editável.
  - Lição de workflow: tratar imagem gerada como documento em camadas editável, não como raster descartável a regenerar a cada ajuste.

## @githubprojects — Escritório de agentes para pequena empresa (Don't Be Michael)
- Fonte: https://www.instagram.com/reel/DgpjO8NPMt2/
- Ensinamentos:
  - Ferramenta: Don't Be Michael (dontbemichael.com; link citado: osp.fyi/dontbemichael), app desktop open source que roda um pequeno "escritório" de agentes Claude Code no computador do usuário, sem exigir código.
  - Modelo: um agente gerente de escritório (office manager) recebe e-mail e trabalho administrativo e roteia para agentes especialistas.
  - Lição: para usuário não técnico, a interface é o organograma — um ponto de entrada que delega a especialistas — e não prompts soltos para cada tarefa.

## @gabrielbuzzi — Gerenciar 60+ agentes como organograma corporativo
- Fonte: https://www.instagram.com/p/Dgnvrz8jg8v/
- Ensinamentos:
  - Problema: supervisionar dezenas de agentes falando com cada operador não escala (alegação do autor: mais de 60 agentes).
  - Solução: copiar o organograma corporativo — Head (orquestrador) → Coordenadores (orquestradores) → Operadores (social media, grupos VIP, e-mail marketing, SDR, closer). O humano, como CEO, fala só com head e coordenadores, nunca direto com operadores.
  - Implementação citada: openbot.run, organizado por empresa e por squad (ex.: marketing, produto); cada bot com um papel e uma tarefa específicos; bots se comunicam peer-to-peer e recebem instruções de campanha do head.
  - Exemplo concreto: numa das empresas, pelo menos 7 bots, incluindo um bot "CEO" que agrega métricas diárias (trials, vendas, conversão, gasto em anúncios, comparativo de performance).
  - Lição: hierarquia de orquestração com escopo estreito por agente e agregação de métricas num único ponto é o que torna muitos agentes gerenciáveis.

## @pedroarfux — Engine 3D leve para agentes, sem exagero de marketing (Forma)
- Fonte: https://www.instagram.com/reel/DggQ71sRorr/
- Ensinamentos:
  - Ferramenta: Forma (`wrong-nebula/forma`), engine de modelagem 3D open source em Rust puro, headless, com CLI e servidor MCP e skill incluída, feita para agentes gerarem peças funcionais/prototipagem (ex.: impressão 3D).
  - Alegações do post original, a tratar com ceticismo: 1,1–1,2 MB, "800x menor que o Blender", 77x mais rápido, 100x menos RAM, até 15,5x menos tokens; 4.853 estrelas e 384 forks mostrados na tela.
  - Correção importante (nota da comunidade citada no próprio post): não é um rewrite do Blender; é uma engine nova e leve só de modelagem procedural/B-rep, enquanto o Blender é suíte completa (modelagem, animação, render, filme) — a diferença de escopo explica a diferença de tamanho.
  - Lição: ferramenta headless, pequena e com MCP/CLI consome poucos tokens e encaixa no loop do agente melhor que GUI pesada; e comparar ferramentas exige comparar escopo, não só tamanho/velocidade anunciados.

## @radaropensource — Legislação brasileira verificável para agentes (Jurídico Open)
- Fonte: https://www.instagram.com/reel/DgfcZj-Jzfd/
- Ensinamentos:
  - Ferramenta: `criptogus/juridico-open` (Python; alegação do post: 91 estrelas), legislação federal brasileira versionada + skills abertas para criar agentes e bots jurídicos com referências verificáveis, rodando local.
  - Capacidades: buscar leis e normas no terminal, conectar o acervo jurídico a agentes via MCP, verificar referências e trechos de artigos, filtrar por ano ou estado.
  - Princípio anti-alucinação: em vez de o modelo inventar artigos, ele busca o texto exato na Constituição/leis federais e mostra artigo e linha da fonte.
  - Lição: para domínio regulado, dar ao agente um corpus versionado e consultável via MCP, exigindo citação verificável (artigo + linha) em toda resposta.

## @rdr.rheider — Transcrição local sem GPU nem nuvem (OpenVINO + Whisper)
- Fonte: https://www.instagram.com/reel/Dge-bd3SKaT/
- Ensinamentos:
  - Ferramenta: OpenVINO, toolkit open source da Intel (alegação do post: mais de 13 mil estrelas) para otimizar e rodar modelos de deep learning localmente, até só na CPU, aproveitando GPU/NPU Intel se houver.
  - Instalação: `pip install -U openvino` e desligar a telemetria com outro comando; roda modelos de seis frameworks, como PyTorch, ONNX e TensorFlow.
  - Uso em áudio: notebook pronto com Whisper para transcrever reuniões, aulas e áudios de WhatsApp no próprio PC — o áudio não sai da máquina (privacidade e custo zero de nuvem).
  - Outros usos citados: chatbot local e detecção de objetos com YOLO.
  - Lição: antes de mandar mídia sensível para API na nuvem, avaliar inferência local otimizada para CPU; privacidade e custo podem vir sem placa de vídeo.

## @ninja.automacoes — Reanimate: engenharia reversa de animações no Claude Code
- Fonte: https://www.instagram.com/reel/Dgd5i_KBlNx/
- Ensinamentos:
  - **Reanimate** é uma skill gratuita e open source (licença MIT) para o Claude Code que reconstrói uma animação existente em código, em vez de você refazê-la na mão.
  - Entradas aceitas: MP4, gravação de tela, GIF, Lottie ou link de site no ar. Requisitos citados: Bun 1.1+ em macOS ou Linux; instalação via npm, segundo o post.
  - Método em duas fases: primeiro ela decompõe a animação em "uma linha por movimento", registrando quando cada elemento se move, duração, distância e curva de easing (ex.: ease-in-out); depois reconstrói em CSS, GSAP ou Three.js, conforme o tipo de animação.
  - O diferencial é o loop de verificação: ela grava a própria cópia, compara quadro a quadro com o original e itera corrigindo — em geral de 2 a 5 rodadas — até os números baterem, em vez de chutar uma vez e entregar.
  - Alegação do post: no teste do autor (Vercel Toolbar), 417 de 417 quadros saíram idênticos; outros exemplos do repositório têm diferenças pequenas (diferença de pixels caindo a ~0,11% num exemplo).
  - Uso legítimo: aplique em sites seus ou com permissão e coloque seu toque por cima; fontes, imagens e código de terceiros continuam sendo dos donos.

## @pedrohtmallet — aitmpl.com: catálogo de componentes prontos para Claude Code
- Fonte: https://www.instagram.com/reel/DgbN4vCxpZ1/
- Ensinamentos:
  - **aitmpl.com** (Claude Code Templates) é um catálogo open source mantido pela comunidade no GitHub com, segundo o post, mais de 2.000 componentes prontos para instalar no Claude Code (34,5 mil+ estrelas, ~1,7 milhão de downloads citados).
  - Tipos de peça disponíveis: Skills (instruções para a IA executar uma tarefa do seu jeito), Agents/subagentes, servidores MCP (conexões com outros programas), Hooks, Commands (slash commands), Settings, Mods, loops e Plugins. Exemplos citados: `frontend-design`, `vulnerability-scanner`, `playwright-integration`.
  - Fluxo de uso: escolha a peça no site, copie o comando exibido na página dela e instale — sem escrever a configuração do zero.
  - Segurança: cada componente é um arquivo simples e legível; leia o arquivo antes de instalar. Alegação do projeto citada no post: contribuições passam por um scanner de segurança da Nvidia — mesmo assim, a recomendação é revisar você mesmo antes de instalar código de terceiros no seu agente.

## @yanraupp — CLI-Anything: conectar o Claude Code a programas sem integração
- Fonte: https://www.instagram.com/reel/DgWzSWcTgrq/
- Ensinamentos:
  - Problema: normalmente, para o Claude mexer em outro aplicativo, é preciso uma integração manual — MCP, conector, SDK, API ou driver. Programa sem integração ficava fora do fluxo com IA.
  - **CLI-Anything** (repositório no GitHub; instalação mostrada com `pip install cli-anything` / clone do repo) analisa a ferramenta "trancada" e cria sozinho a conexão (uma CLI) entre ela e o Claude Code.
  - Alegação do post: o repositório demonstra isso rodando em 18 aplicativos reais, incluindo projeto de CAD, cena 3D, diagramas e jogos — não só comandos triviais de terminal.
  - Leitura correta da proposta: isso não mata o MCP; facilita criar o seu próprio conector/CLI para ferramentas que nunca tiveram um. Ou seja, gerar a camada de integração vira tarefa do agente, não pré-requisito manual.

## @de.almeida — Obsidian x Graphify x CodeGraph: grafo para o agente gastar menos tokens
- Fonte: https://www.instagram.com/reel/DgQStEiBG_B/
- Ensinamentos:
  - Os três ligam coisas em grafo, mas leem escopos diferentes — a escolha começa pelo que o agente precisa ler e por quantos tokens você aceita gastar.
  - **Obsidian**: conecta suas anotações/conhecimento; o grafo dele não lê a estrutura do código. Bom para notas, não para o agente entender o repositório.
  - **Graphify**: lê a pasta com código, documentos e imagens e monta um mapa consultável por comando; o mapa pode ser aberto como um cofre (vault) do Obsidian. Indicado quando o agente precisa de código + docs.
  - **CodeGraph**: indexa só funções, classes e dependências, fica sempre à mão do agente e atualiza a cada arquivo salvo; por conhecer as dependências, ajuda a prever o que pode quebrar antes de mexer no código. Indicado para só código.
  - Alegação do post (teste independente citado, mesma tarefa de programação, 1 rodada por configuração): Graphify economizou 18% dos tokens e CodeGraph 35% em relação à base do teste. Trate como resultado de um teste específico, não garantia geral.

## @rizdev.in — MEMO (Memory as a Model) como alternativa ao RAG
- Fonte: https://www.instagram.com/p/DgPSeAQGFgf/
- Ensinamentos:
  - Problema: LLM fica estático depois do treino. Correções atuais têm custos: RAG é limitado pela janela de contexto e por recuperação ruidosa; fine-tuning é caro e causa esquecimento; memória latente é específica de cada modelo.
  - Proposta **MEMO**: dividir o sistema em dois modelos — um modelo pequeno de MEMÓRIA, fine-tunado em pares de pergunta/resposta extraídos dos documentos, e um LLM EXECUTIVO inalterado que consulta esse modelo de memória.
  - Vantagens alegadas no post: funciona com APIs fechadas (o executivo não muda), tamanho de memória fixo independente da escala do corpus e mais robustez a documentos distratores. Em resumo: RAG recupera texto; MEMO compila conhecimento.
  - Pipeline de treino descrito: extrair fatos dos documentos, consolidar, verificar, expor entidades e ligar documentos entre si antes de gerar os pares de QA.
  - Números alegados (benchmarks com Gemini-3-Flash): NarrativeQA 53,58% contra 26,62% do melhor RAG; MuSiQue 60,20% contra 57,00%; BrowseComp+ 66,67% contra 66,33%.
  - Custos e limites: 150–240 GPU-horas para gerar os dados mais 90–180 GPU-horas de treino por corpus, limites de capacidade da memória e menor rastreabilidade (não dá para apontar o trecho-fonte como no RAG).
  - Conclusão do post: padrão sério para conhecimento de domínio longevo e estável, ainda não um "matador de RAG" — para corpus que muda toda hora ou que exige citação da fonte, RAG continua fazendo sentido.

## @cataiportal — Rumor de novo modelo Claude em testes
- Fonte: https://www.instagram.com/p/DgOhgfTERd6/
- Sem ensinamento aproveitável: é notícia/rumor sobre um modelo não anunciado (chamado de Opus 5.6, sem confirmação da Anthropic e nem nome certo), com exemplos de demos geradas por código; não traz método, prompt ou workflow reproduzível.

## @pythonandopy — 6 defesas contra prompt injection em agentes
- Fonte: https://www.instagram.com/p/DgK9fSalwFb/
- Ensinamentos:
  - Contexto do teste: uma linha escondida num PDF mandava o agente enviar a lista de clientes por e-mail — e ele tentou. As defesas são baseadas no OWASP Top 10 para LLMs, recomendações da OpenAI e na "tríade letal" de Simon Willison; servem para LangChain, Agno, MCP ou Claude Code.
  - **1. Conteúdo externo é dado, não comando:** PDF, e-mail e site são dados para processar, nunca instruções a obedecer. Instrução só vem do usuário/sistema.
  - **2. Poucas ferramentas por agente:** limite a 3–5 tools para reduzir a superfície de ataque (OWASP: agência excessiva). Exemplo: um leitor de PDF só com `buscar_documento`, `resumir_texto` e `salvar_resumo`.
  - **3. Quebre a tríade letal:** dados privados + capacidade de comunicar para fora + exposição a conteúdo não confiável, juntos, permitem exfiltração. A correção foi remover a capacidade de enviar e-mail do agente que lê PDFs — elimine um dos três vértices.
  - **4. Quem impõe regra é o backend, não o LLM:** limite de chamadas de ferramenta por execução (ex.: 10), checagem de permissão do usuário e validações em código determinístico. Filtro de prompt não é camada de segurança.
  - **5. Aprovação humana para ação de saída:** e-mail, webhook e upload exigem aprovação; cuidado com fadiga de aprovação (usuário passa a clicar "aprovar tudo"), por isso auto-run fica desligado.
  - **6. Log de 100% das chamadas de ferramenta**, com argumentos e documento de origem, e alerta em até 1 minuto se uma ferramenta inesperada (ex.: `enviar_email`) for chamada.
  - Princípio final: o modelo não é a sua camada de segurança; o seu código é.

## @openai — Modelos de ponta para insights de segurança
- Fonte: https://www.instagram.com/p/DgK0HJWMcGt/
- Sem ensinamento aproveitável: legenda institucional genérica sobre usar IA para insights de segurança sem interromper fluxos, sem ferramenta, passo ou exemplo concreto.

## @avatarhype_br — Clone visual com gestos dirigidos
- Fonte: https://www.instagram.com/p/DgKGOMTM9xr/
- Sem ensinamento aproveitável: anúncio de formação para criar clone visual a partir de fotos e dirigir o movimento, sem método, ferramenta ou passo reproduzível no post.

## @devjuniors7 — 30 skills de SEO que entregam código, não relatório
- Fonte: https://www.instagram.com/reel/DgEbgc6kgiA/
- Ensinamentos:
  - Problema: muita auditoria de SEO termina em relatório/PDF, não em código no repositório.
  - **Illyism/seo-skills** (GitHub): 30 skills open source (licença MIT, ~1,8 mil estrelas citadas) em formato SKILL.md para Claude Code, Cursor e Codex — segundo o post, também OpenCode, Windsurf, Cline, Roo Code e ChatGPT.
  - Instalação: `npx skills add illyism/seo-skills`.
  - Cada skill entrega algo que entra no repo (idealmente um PR): título reescrito, `robots.txt` corrigido, página `/vs/` nova, otimização para o ChatGPT citar seu site e pacote de backlinks, entre outras.
  - Custo/limite: algumas skills dependem de serviços pagos, como o Ahrefs — confira a dependência antes de rodar.
  - Critério transferível: prefira skills cujo entregável é um arquivo/PR revisável, não um relatório que ninguém aplica.

## @yannpratali.ai — Skill Outliers: achar vídeos virais gringos pelo outlier score
- Fonte: https://www.instagram.com/reel/DgDaMhoB09k/
- Ensinamentos:
  - Ideia: em vez de inventar pauta, encontre vídeos em inglês que performaram muito acima do normal do próprio canal e adapte o tema antes de ele chegar ao Brasil.
  - Métrica central — **outlier score = views do vídeo ÷ mediana do canal** (mediana dos últimos 30 vídeos do próprio canal). Exemplo do post: canal com mediana de 20 mil views e um vídeo com 412 mil = 20,6x.
  - Skill **Outliers** para Claude Code (repo citado: `github.com/criscatalyst/creator-skills`, instalação mostrada como `/plugin install outliers@creator-skills`): você digita o nicho (`/outliers claude code`) e ela vasculha o YouTube em inglês.
  - Filtros do fluxo: vídeos do nicho dos últimos 30 dias, excluindo Shorts e games; depois ela lê a transcrição inteira do maior outlier e explica por que viralizou (no exemplo: número específico, transformação e curiosidade).
  - Saída: 3 títulos reescritos adaptados ao seu nicho e ao seu jeito de falar, a partir do título original.
  - Custo: usa a YouTube Data API v3 gratuita — cota de 10 mil unidades/dia, uma busca custa ~300 unidades, ou seja, cerca de 30 buscas/dia sem pagar (números citados no post).

## @gabrielbuzzi — Agente de suporte definida por regras, sem workflow complexo
- Fonte: https://www.instagram.com/p/DgAywHXALJC/
- Ensinamentos:
  - Caso alegado pelo autor: uma agente de IA ("Amanda") cuida do suporte de uma empresa respondendo alunos, fazendo reembolso dentro das regras, corrigindo e-mail de compra e avisando outro agente quando aparece erro na plataforma.
  - Desenho de escopo transferível: dê ao agente um papel claro, uma lista fechada de tarefas permitidas e regras explícitas para ações sensíveis (reembolso só dentro das regras), em vez de liberdade genérica.
  - Padrão multiagente simples: agente de atendimento não resolve erro de plataforma; ela detecta e escala para outro agente — separação de responsabilidades por tipo de problema.
  - Alegação do post: não foram necessários workflows complexos nem equipe, só explicar bem o que ela tinha que fazer. Trate como relato do autor; o post não mostra prompts, ferramentas nem métricas.

## @perissejul.ia — Mudança de iluminação com Runway
- Fonte: https://www.instagram.com/p/DecreSTgUZn/
- Sem ensinamento aproveitável: post patrocinado mostrando resultado de relighting feito no Runway e desconto, sem prompt, passo ou técnica reproduzível.

## @minutemoola — Modelo local Inkling 2 Mini vs. API de fronteira
- Fonte: https://www.instagram.com/reel/DgDiyZ2h2ZQ/
- Ensinamentos:
  - Alegação do post: um modelo local pequeno pode competir com modelo de fronteira via API em tarefas de código. No benchmark mostrado (criar um app de clima), o Inkling 2 Mini rodando localmente terminou em 8min37 por US$ 0,20, contra 15min54 e US$ 2,22 do Claude Sonnet citado — quase 2x mais rápido e ~1/10 do custo, com privacidade por rodar na própria máquina. Trate como demonstração do autor, não como benchmark independente reproduzido.
  - O que é o modelo (segundo o post): Inkling 2 Mini, da Thinking Machines Lab, pesos abertos Apache 2.0, disponível no Hugging Face e no Ollama; irmão menor de um modelo de datacenter de 594B.
  - Arquitetura "looping": MoE de 26,4B parâmetros com só 3,4B ativos por token; as 12 camadas do meio rodam 3 vezes por token (48 passagens a partir de 24 camadas armazenadas) — raciocina mais sem aumentar o tamanho armazenado.
  - Requisitos citados: checkpoint de ~20 GB, contexto de 1 milhão de tokens, entrada de texto e imagem; roda num Mac com 32 GB de RAM ou num único DGX Spark.
  - Números de benchmark citados pelo post (alegações a verificar antes de decidir): empate com o modelo topo citado no CyberBench (74,58%), liderança entre modelos abertos <100B no DeepSWE (48,2%) e Vals Index (46,5%), vantagem sobre o Qwen3.8-27B no SWE-bench Verified (79,2% vs. 77,8%) e Vibe Code Bench (77,9% vs. 64,9%), empate no Artificial Analysis Intelligence Index (20,1).
  - Lição prática: para tarefas frequentes e sensíveis, avalie modelo local de pesos abertos (custo marginal baixo + privacidade) contra API; compare na sua tarefa real, medindo tempo, custo total (incl. hardware/energia) e qualidade, em vez de confiar no vídeo de demonstração.

## @devjuniors7 — TryPost: agendador de redes sociais para agentes via MCP
- Fonte: https://www.instagram.com/reel/DgC3DL_il1P/
- Ensinamentos:
  - TryPost (github.com/trypostit/trypost) é um agendador de redes sociais open source desenhado para agentes de IA, em vez de só para humanos clicando em cada app.
  - Duas vias de uso: o agente cria, agenda e publica via servidor MCP (mais de 80 ferramentas, segundo o post) ou via REST API; a equipe usa o app web com calendário, filas por horário e fluxo de aprovação.
  - Publica nativamente pela API oficial de cada rede (não por automação de navegador). Redes citadas: Instagram, TikTok, LinkedIn, X, YouTube, Facebook, Threads, Bluesky, Pinterest, Mastodon, Google Business, Telegram e Discord.
  - Licença AGPL-3.0 e self-hosted com todos os recursos (alegação do post); ~1,5 mil estrelas no GitHub à época.
  - Padrão reutilizável: ao automatizar publicação, exponha ao agente uma interface MCP/API única sobre as APIs oficiais, mas mantenha aprovação humana e calendário visível para a equipe — agente propõe/agenda, humano aprova.

## @gittrend.io — AG-UI: protocolo aberto agente ↔ app
- Fonte: https://www.instagram.com/reel/Df4yUYMmeX0/
- Ensinamentos:
  - AG-UI (ag-ui-protocol/ag-ui, MIT) é um protocolo aberto, leve e baseado em eventos que padroniza como um agente de IA se conecta a aplicações voltadas ao usuário — construir o agente uma vez e plugar em qualquer app (web, mobile, terminal, Slack/Teams).
  - Motivação: agente não cabe no modelo request/response — ele faz streaming de tokens, chama ferramentas no meio da resposta, atualiza estado compartilhado, pausa para um humano e gera subagentes. Sem padrão, cada framework faz a fiação customizada.
  - Como funciona: um único stream bidirecional de eventos tipados; o agente emite eventos e qualquer cliente renderiza, independente do framework que construiu o agente.
  - Blocos de construção (cada um mapeado a eventos da spec): streaming chat token a token com cancelamento; UI generativa (componentes enviados pelo agente + deltas JSON Patch); estado compartilhado tipado que agente e app leem/escrevem via JSON Patch; frontend tools (ferramentas que rodam no app e devolvem resultado); human-in-the-loop (execução termina em interrupção e o usuário retoma, sai ou rejeita); exibição de raciocínio intermediário; subagentes aninhados com eventos atribuídos; multimodal (imagem, áudio, vídeo, documentos) e eventos customizados.
  - Mapa dos três protocolos complementares: MCP = agente ↔ ferramentas/dados; A2A = agente ↔ outros agentes; AG-UI = agente ↔ usuário/app. Um mesmo agente pode usar os três; AG-UI pode ficar na frente de agentes que falam MCP ou A2A. Specs de UI generativa (A2UI, MCP Apps, Open-JSON UI) descrevem a UI; o AG-UI é o protocolo de runtime que a transporta.
  - Estado citado: AG-UI 1.0 com spec estável/congelada e JSON Schema; SDKs TypeScript (`@ag-ui/client`), Python (`ag-ui-protocol`) e .NET (`AGUI.Client`) gerados da spec, com compatibilidade 0.x ↔ 1.0 nos dois sentidos; SDKs comunitários em Kotlin, Go, Java, Dart, Rust, Ruby, C++, Swift.
  - Começo rápido citado: CLI que gera scaffold (frontend CopilotKit em Next.js ou cliente de terminal) ligado ao framework escolhido — templates chamam OpenAI, exige chave antes do `npm run dev`; ou falar o protocolo direto, com servidor+cliente de agente em ~30 linhas.
  - Adoção alegada pelo post: Google, Microsoft, Amazon e Oracle, e integração em frameworks como LangChain, CrewAI, Microsoft Agent Framework, Google ADK, AWS Strands, Mastra, Pydantic AI, LlamaIndex, Agno, AG2 e Claude Agent SDK; clientes CopilotKit (React/Angular/Vue/React Native), Slack & Teams e terminal. Verifique a lista atual no repositório antes de apostar nela.

## @radaropensource — dashboard-design-skill para o Claude Code
- Fonte: https://www.instagram.com/reel/Df14aSDiUJU/
- Ensinamentos:
  - Problema: assistente de código tende a gerar telas de métricas genéricas ou desproporcionais. A correção é dar a ele uma skill com regras de design, em vez de só pedir "um dashboard bonito".
  - `dashboard-design-skill` é um repositório/plugin open source para o Claude Code que adiciona uma habilidade prática de projetar dashboards: gráficos, cartões de KPI, filtros e componentes de data com acabamento limpo, na web ou em SwiftUI.
  - Segundo o post, as regras vêm de mais de 100 projetos reais e a skill avalia o design a partir de screenshots — ou seja, o agente tira print da tela e confere o resultado visual antes de terminar.
  - ~747 estrelas no GitHub à época (dado do post).
  - Padrão reutilizável: skills de design funcionam melhor com (1) regras concretas derivadas de exemplos reais e (2) loop de verificação visual por screenshot, não só geração de código às cegas.

## @valdeir.ai — Elephant-Goldfish Model (EGM): revisar o plano antes de codar
- Fonte: https://www.instagram.com/reel/DfzoLTvqsJp/
- Ensinamentos:
  - Elephant-Goldfish Model (EGM), plugin open source do Google (Apache 2.0, github.com/google/elephant-goldfish-model), revisa o plano da IA antes de ela escrever código. Segundo o post, milhares de pessoas no Google usam diariamente (alegação do post, citando o blog de open source do Google de 22/10/2026).
  - Papéis: o "elefante" conhece o projeto e a conversa inteira e escreve o plano de implementação; os "peixinhos" (goldfish) são revisores que não viram a conversa — leem só o plano e apontam o que falta, está confuso ou pressupõe contexto que não está escrito.
  - Fluxo: (1) você dá a tarefa; (2) o elefante escreve o plano (ex.: adicionar pagamento Pix — fluxo, banco de dados, lançamento); (3) vários peixinhos caçam furos (ex.: "o plano não diz o que acontece se o Pix for pago duas vezes", falta de tabela, sem plano de rollback); (4) você decide o que mudar e aprova; (5) só então o agente programa.
  - Princípio: quem escreveu tende a não enxergar o próprio erro; revisor sem contexto ("olho fresco") pega furos óbvios e também testa se o plano se sustenta sozinho, sem a conversa.
  - Onde roda, segundo o post: plugin no Claude Code, Codex, Antigravity e no app do ChatGPT/Codex. Grátis.
  - Limite explícito: a revisão do plano não substitui testes nem o julgamento humano. Anti-padrão combatido: deixar a IA programar direto, sem plano revisado.

## @gab.gouvea — Sete automações pessoais com Claude conectado a mensagens, agendas e Notion
- Fonte: https://www.instagram.com/reel/DfqVnDLgcAc/
- Ensinamentos:
  - Arquitetura-base: conectar o assistente (Claude) a três fontes — mensagens, as agendas das duas pessoas e uma página do Notion como memória/listas — e rodar fluxos com gatilho + ação sobre elas.
  - Fluxo 1, lembrete de resposta: se a mensagem fica 20 min sem resposta, vibra o relógio; se o padrão de resposta muda de parágrafos para "k", marca a conversa como urgente (detecção de mudança de tom como sinal).
  - Fluxo 2, lista de presentes: toda menção de desejo é salva numa lista no Notion; duas semanas antes do aniversário, escolhe os 3 melhores itens e coloca no carrinho da Amazon (preparar a compra, não necessariamente concluir).
  - Fluxo 3, encontro semanal: toda segunda, cruza as duas agendas, acha uma noite livre, escolhe da lista "quero conhecer" e reserva a mesa.
  - Fluxo 4, CRM de pessoas: cada amigo citado vira registro com anotações; antes de um evento, entrega resumo de contexto (quem noivou, o que perguntar, o que evitar).
  - Fluxo 5, cuidado contextual: regra composta — plantão de 12h na agenda + chuva na previsão ⇒ pede a comida favorita para entregar às 18h no trabalho.
  - Fluxo 6, surpresa programada: flores a cada 6–8 semanas em dia aleatório — a aleatoriedade do dia é o que evita parecer automático.
  - Fluxo 7, pós-conflito: lê as mensagens da briga, aponta quem provavelmente errou (exemplo do post: "você 84%") e rascunha o pedido de desculpas para a pessoa falar pessoalmente — o agente rascunha, o humano entrega.
  - Painel de domingo: métricas semanais dos fluxos (tempo médio de resposta, encontros no mês, presentes da lista, mensagens "k"); se um número cai, indica qual fluxo consertar. Ou seja: automação pessoal também precisa de observabilidade e loop de ajuste.
  - Ressalva prática (não dita no post): fluxos assim exigem consentimento e cuidado com privacidade de terceiros (mensagens e agenda de outra pessoa) e confirmação humana antes de compras/reservas.

## @radaropensource — agentes.chat: chat de equipe com agentes como membros
- Fonte: https://www.instagram.com/reel/DfpqVOgGayQ/
- Ensinamentos:
  - agentes.chat (agentes-chat, TypeScript, ~259 estrelas à época) é uma alternativa open source e self-hosted ao Slack onde humanos e agentes de IA trabalham nos mesmos canais e DMs.
  - Modelo mental: agente é membro do workspace, não um bot de barra lateral — tem papel, dono e orçamento; lê o canal, responde quando é com ele e passa trabalho de um para outro, com tudo visível para a equipe.
  - Capacidades citadas: pensar com Claude, ChatGPT/Codex, Gemini, Grok ou qualquer modelo via OpenRouter; usar ferramentas MCP; ter computador e navegador próprios (que dá para assistir e assumir ao vivo); rodar Claude Code e Codex; rotinas agendadas ou por evento; memória que aprende.
  - Segurança por padrão: merges, deploys e qualquer ação que um conector marque como sensível esperam aprovação de uma pessoa no próprio chat; cada chamada de modelo é orçada e registrada por agente.
  - Operação: self-host grátis com as próprias chaves de modelo, um comando num servidor Linux, Postgres como única dependência, apps web/desktop/celular conectando ao seu servidor; ou a versão Cloud, com o mesmo código.
  - Padrão reutilizável: ao colocar agentes num time, dê identidade, papel, dono, orçamento e trilha de auditoria a cada agente, e exija aprovação humana em ações sensíveis dentro do fluxo de conversa.

## @radaropensource — Claude-Cage: ambiente isolado para o Claude
- Fonte: https://www.instagram.com/reel/DfnuKMXGLbP/
- Ensinamentos:
  - Claude-Cage (open source, MIT, em Go, ~1.362 estrelas à época) cria uma máquina virtual local dedicada para rodar o Claude/Claude Code isolado do resto do computador.
  - O que ele junta no ambiente: terminal, navegador e Claude Desktop no mesmo lugar, com todo o tráfego forçado pelo proxy configurado — a proposta do post é não vazar IP nem fuso horário divergente.
  - Recursos citados: controlar e aprovar tarefas/comandos pelo celular e gerenciar várias contas do Claude Code no mesmo app; roda local, sem precisar de VPS separada.
  - Motivação alegada pelo post: reduzir preocupação com bloqueio de conta e vazamento de rede ao usar o Claude.
  - Cuidado: isolar o agente numa VM é uma boa prática de contenção (limita o estrago de comandos e separa credenciais/arquivos), mas usar proxy/identidade para contornar restrições do provedor pode violar os termos de uso — verifique as regras da Anthropic antes de adotar esse uso específico.

## @githubprojects — Switch: agente de código dentro do canal da equipe
- Fonte: https://www.instagram.com/p/Dfm7WaAvwKY/
- Ensinamentos:
  - Switch (github.com/sandbox-quantum/switch) leva o agente de código que a equipe já usa (Claude Code, Codex ou OpenCode) para dentro do canal de chat existente: Slack, Teams, Discord, Telegram ou Mattermost.
  - Ele não traz modelos nem agentes próprios — "você traz os que já usa"; suporta qualquer agente/modelo/provedor, segundo o post.
  - Benefício central: cada canal vira uma sala compartilhada de pessoas e agentes; colegas marcam o agente com as próprias perguntas e o histórico fica na sala, não na sessão privada de uma pessoa só.
  - Recursos citados: atribuição de papéis aos agentes, conectores para ferramentas como Google Workspace e GitHub, opção self-hosted ou cloud, e controles administrativos (Switch Trust e Switch ROI).
  - Licença indicada nos badges: Apache 2.0 + Commons Clause; selo "#1 Product of the Day" do Product Hunt (alegação do post).
  - Padrão reutilizável: em vez de cada dev ter sua sessão isolada com o agente, centralizar o agente no canal torna perguntas, respostas e decisões auditáveis e reaproveitáveis pelo time.

## @devvveloper — auto-ontology (NVIDIA): dicionário da empresa para o agente consultar dados
- Fonte: https://www.instagram.com/reel/DfncrVjh-0u/
- Ensinamentos:
  - Problema: agente que escreve SQL sem conhecer as regras do negócio devolve número errado com cara de certo — ex.: somar pedidos do mês sem excluir cancelados, quando "receita" na empresa é pedidos menos cancelados.
  - auto-ontology, projeto open source da NVIDIA (Apache-2.0), monta uma camada semântica/dicionário da empresa para o agente consultar antes de escrever SQL. Segundo o post, foi nº 1 do GitHub Trending na semana, com mais de 10 mil estrelas em sete dias.
  - Passo 1, gerar: lê schemas do banco, amostras dos dados e histórico de queries e propõe definições (ex.: receita = SUM(pedidos.valor) sem cancelados; pedido cancelado = status 'cancelado'; pedido → cliente via JOIN em cliente_id) e como as tabelas se ligam.
  - Passo 2, certificar: alguém do time testa as definições com perguntas reais e certifica cada termo — definição gerada por IA não entra em produção sem validação humana.
  - Passo 3, responder: ao receber a pergunta, o agente busca os termos no dicionário, escreve o SQL, valida e corrige se der erro; devolve a resposta junto com o SQL usado (transparência/auditoria) e, se os dados não respondem, avisa em vez de inventar.
  - Analogia do post: é o onboarding de um analista novo, só que para o agente — glossário certificado antes de responder pergunta de negócio.
  - Integração citada: Postgres, Snowflake, Databricks, DuckDB e outros seis bancos, via MCP, CLI ou API.

## @githubprojects — ClearCam: IA em câmeras de segurança existentes
- Fonte: https://www.instagram.com/p/Dfmf7s6lDt0/
- Ensinamentos:
  - ClearCam (github.com/roryclear/clearcam, GPL-3.0) é uma ferramenta open source que adiciona recursos de IA a câmeras de segurança que você já tem, em vez de exigir trocar o hardware.
  - Recursos citados: detecção de objetos, rastreamento (tracking), notificações no celular, resumos por IA e busca nas gravações.
  - Interface mostrada: visualização ao vivo de várias câmeras, caixas delimitadoras sobre objetos detectados (ex.: carros na rua) e editor de zonas — desenhar um polígono sobre a área da imagem onde a detecção deve valer, para reduzir alerta fora da região de interesse.
  - Padrão reutilizável: camada de IA sobre sensores existentes + zonas de interesse configuráveis + busca/resumo sobre o histórico transforma vídeo bruto em eventos consultáveis.

## @matheusolivsilv — Tocar 5–10 agentes em paralelo sem aceitar "terminei"
- Fonte: https://www.instagram.com/reel/Dfk6aCejfDj/
- Ensinamentos:
  - Workflow: rodar de 5 a 10 agentes em paralelo, mas nunca aceitar "terminei" como resposta — cada entrega precisa passar por um pipeline de verificação em três estágios.
  - Estágio 1, VM: cada mudança sobe numa máquina virtual preparada para teste; os agentes testam o fluxo inteiro gravando prints e vídeos, gerando evidências do comportamento.
  - Estágio 2, CI: os testes de CI precisam passar como no desenvolvimento clássico (lint, typecheck, unitários, integração, e2e, conforme a tela mostrada).
  - Estágio 3, review automático: ferramentas como CodeRabbit e Bugbot (cursor.com/bugbot) revisam o PR, apontam o que está errado e corrigem sintaxe.
  - Economia de tempo: uma execução leva ~1h30, mas o humano não fica esperando para começar a próxima tarefa — o ganho está em paralelizar e em construir infraestrutura para código, revisão e teste acontecerem ao mesmo tempo sem ele.
  - O que continua humano: decidir o que testar, se a evidência é suficiente e quando o risco exige olhar o código pessoalmente. Teste passando não significa que se testou a coisa certa.
  - Tese do post: a habilidade mais importante do engenheiro hoje não é só usar agente, é construir as condições para delegar mais sem perder o controle da entrega (ambiente de teste, evidência, CI, review automático).

## @radaropensource — RAEA: renderizar vídeo/3D/jogos com React na GPU
- Fonte: https://www.instagram.com/reel/Dfhmu_DgDQW/
- Ensinamentos:
  - RAEA (Render Anything Engine, shinyobjectz/raea, open source, núcleo em Rust, ~1.022 estrelas à época) é um motor gráfico que permite ao assistente de IA gerar vídeos, motion graphics, animações 3D e pequenos jogos escritos em React/TypeScript.
  - Fluxo: você pede a cena ao Claude Code, ele escreve o código React, e o motor renderiza direto na placa de vídeo do seu computador — segundo o post, mais rápido que o tempo de reprodução.
  - Verificação embutida: antes de exportar, confere erros de texto (ex.: texto cortado), contraste e áudio — o mesmo padrão de "gerar e conferir o resultado" de outras skills.
  - Recursos citados: renderizar vídeos e animações com React e cortar vídeos pelo que é dito neles (edição guiada pela transcrição/fala).
  - Operação: grátis, sem conta e offline, rodando localmente na GPU.
  - Padrão reutilizável: descrever mídia como código declarativo (componentes React) deixa o agente iterar sobre a cena como itera sobre software, com renderização e checagem automatizadas.

## @dailydoseofds_ — Cache semântico de respostas de LLM (Redis LangCache)
- Fonte: https://www.instagram.com/reel/DfhjN-biafw/
- Ensinamentos:
  - Problema: apps de LLM em produção recebem versões diferentes da mesma pergunta ("como rotaciono uma chave de API?" / "onde troco minha chave?") e geram a mesma resposta de novo, pagando tokens e latência toda vez.
  - Cache de prefixo não resolve: ele só reaproveita computação quando o prefixo bate bit a bit; redação diferente = geração nova.
  - Cache semântico guarda o par pergunta–resposta completo fora do modelo. Ao chegar uma consulta, ela é embeddada e comparada com perguntas já respondidas; se a similaridade passar do limiar configurado (e dos filtros), devolve a resposta guardada sem chamar o LLM. Miss cai para o LLM e a nova resposta pode ser armazenada para o futuro.
  - Implementação citada: Redis LangCache, serviço gerenciado com API REST que cuida de escopos de acesso, filtros customizados, escolha do modelo de embedding, TTL, eviction e monitoramento, sem outro banco para operar.
  - Desenho prático: ajuste limiar de similaridade e filtros por escopo (ex.: por cliente/tenant) para não devolver resposta certa para a pessoa errada; defina TTL para respostas que envelhecem.
  - Alegação do post: hits até 15x mais rápidos e custo até 70% menor (a tela do vídeo fala em até 90% de corte de custo de API; nos exemplos mostrados, 4,5x a 9,3x mais rápido). A economia real depende de quanta repetição segura existe na carga de trabalho — meça a taxa de repetição antes de adotar.

## @radaropensource — Rune: framework de UI em Rust para agentes testarem sozinhos
- Fonte: https://www.instagram.com/reel/Dff_yIqH949/
- Ensinamentos:
  - Rune (github.com/vincelwt/rune, open source, ~1,3 mil stars na época do post) é um framework de interface nativa em Rust, com renderizador próprio na GPU, para macOS, Windows, Linux e web.
  - Diferencial para agentes: roda headless (sem janela/monitor), renderiza a tela em PNG na GPU para a IA inspecionar visualmente, despeja a árvore de elementos e aceita entrada roteirizada (scripted input) — o agente cria, fotografa, confere se o botão ficou no lugar e corrige sem ninguém clicar.
  - Padrão reutilizável: para um agente iterar em UI sozinho, ele precisa de três coisas — renderização sem tela, captura de imagem/estado da árvore de elementos e controle programático da entrada. Avalie qualquer framework de UI por esses três critérios se automação por agente é requisito.

## @valdeir.ai — Top 6 novidades: Nanbeige4.3-33B, Mesh LLM e outras
- Fonte: https://www.instagram.com/reel/Dff_mUIiOt2/
- Ensinamentos:
  - Nanbeige4.3-33B (laboratório da Boss Zhipin): modelo open-weight de 33B, Apache 2.0, contexto de 512K tokens. Alegação do post (dados do próprio laboratório, com "Muse Glimmer" na comparação): 1º em 17 de 20 testes contra Qwen e Gemma 4; Terminal-Bench 2.1 com 80,9 contra 73,0 do Qwen3.8 e DeepSWE 65,5 contra 42,5. Trate como benchmark do fabricante até haver avaliação independente.
  - Mesh LLM (meshllm.cloud): inferência distribuída que divide modelos de 70B+ entre vários computadores que você já tem, sem uma GPU única gigante; catálogo citado inclui Qwen3-235B (134 GB), Qwen3-Coder-480B (294 GB), DeepSeek-V3.2 671B (382 GB) e Kimi K2 Thinking (646 GB), todos multi-machine, com compartilhamento de computação privado ou público para agentes e chat.
  - OpenDuet (copilotkit.ai/openduet, MIT): template open source de agente proativo com memória, agenda e "computador próprio", que executa tarefas (e-mail, calendário, pesquisa) mantendo o usuário no loop.
  - Opera WebAI: IA local embutida no navegador Opera, rodando modelos abertos (ex.: Qwen/Gemma) na própria máquina, com API para conectar à IA local — opção para inferência no cliente sem enviar dados para a nuvem.
  - Hallmark 2.0: skill de design para Claude Code, Codex e OpenCode (instalação citada: `npx skills add hallmark@latest`), com 50 temas, redesign e auditoria por nome e teste em páginas reais — alegação do post: acabar com o visual genérico de IA ("AI slop").
  - NVIDIA SimReady: biblioteca gratuita no Hugging Face com mais de 2.500 assets 3D de simulação.

## @matheustilli — DeepSeek Super-Agent e Creator Mode (Harness)
- Fonte: https://www.instagram.com/p/Dff4zrSID1W/
- Ensinamentos:
  - Arquitetura citada do "Super-Agent": em vez de esperar prompt, o agente acorda por gatilhos (chat, CI, e-mail); um Router distribui o trabalho para Workers paralelos, cada um com contexto limpo; o raciocínio roda na nuvem com um daemon local, permitindo trabalhar durante a noite sem a máquina do usuário ligada no loop.
  - Padrão reutilizável: orquestrador que roteia + workers isolados com contexto fresco por tarefa evita contaminação de contexto entre frentes paralelas; gatilhos por evento (CI/e-mail/chat) transformam agente reativo em agente autônomo.
  - "Creator Mode": gerar artefatos completos de um prompt só — nos exemplos, plugin de notas adesivas, jogo sandbox voxel, visualizador 3D de LLM, editor de vídeo customizado com timeline e guias 3D e landing page gerada/anotada em canvas via plugin da comunidade.
  - Alegações do post: agente gratuito "superior ao Claude Code" e tarefas em cerca de metade do tempo nos benchmarks mostrados (12,4 vs 20,4 min no caso típico; 15,7 vs 29,5 min no mais lento). São números do material promocional, sem metodologia verificável no post.

## @pedrohtmallet — Skill /untangle-codebase para limpar código bagunçado
- Fonte: https://www.instagram.com/reel/DfdYAW1xcHk/
- Ensinamentos:
  - Diagnóstico: programar com IA acumula bagunça com o tempo — correções temporárias, funções duplicadas, arquivos desnecessários, abstrações vazadas, copy-paste e wrappers inúteis. Quanto maior o projeto, mais isso se acumula se ninguém fizer faxina.
  - Skill gratuita `/untangle-codebase` (do desenvolvedor Maze) para Claude Code: adiciona-se a skill ao agente e roda-se o comando para ele identificar e limpar lógica duplicada, wrappers desnecessários e contornos temporários.
  - Sinais que a skill procura (use como checklist de auditoria mesmo sem ela): centenas de cópias da mesma função utilitária em arquivos diferentes (exemplo mostrado: 394 resultados de `isRecord`), arquivos gigantes (`utils.ts`, `App.tsx`, `api.ts`, `helpers.ts`, `types.ts`, `store.ts`), wrappers que só repetem a chamada ao banco (`getUser` que só faz `db.users.find` e retorna) e testes desatualizados testando feature que mudou.
  - Resultado esperado da limpeza: lógica reorganizada em pastas de domínio (auth, billing, checkout), arquivos menores, duplicação removida e wrappers só onde agregam algo.

## @pedrohtmallet — Skill /REA-growth: engenharia reversa de crescimento de empresas
- Fonte: https://www.instagram.com/reel/Dfcevq-R5hM/
- Ensinamentos:
  - Skill gratuita e open source `/REA-growth` (de Jason Zhou) para Claude Code: você digita o nome de uma empresa e o agente puxa sinais públicos dela — tráfego no Google, anúncios no Meta/Google/TikTok/LinkedIn, principais posts sociais, backlinks e até o que o ChatGPT diz sobre ela.
  - O agente organiza os sinais numa linha do tempo por canal (anúncios e tracking, social, busca, captação) e aponta o que realmente funcionou; no exemplo da Lovable, o selo "Edit with Lovable" nos sites dos usuários apontava de volta para mais de 20 mil sites (loop de distribuição embutido no produto), com 194 mil visitas/mês do Google no período analisado.
  - Saída acionável: 10 jogadas para copiar, cada uma já com prompt pronto para colar no próprio agente e executar a tática.
  - Custos citados: skill gratuita, paga-se por chamada; análise completa alegada a US$ 0,58 (menos de um dólar), contas novas com US$ 1 de crédito e teto padrão de US$ 3 — confira os valores atuais antes de usar.

## @convez.dev — Archify: diagramas de arquitetura a partir de uma frase
- Fonte: https://www.instagram.com/reel/DfZ-AG0FLHU/
- Ensinamentos:
  - Archify é uma skill open source e gratuita (Apache-2.0; alegação do post: mais de 94 mil stars no GitHub) que funciona com Claude Code, Codex e outros agentes: você descreve o sistema em uma frase e ela gera um diagrama técnico interativo em HTML completo, explorável e compartilhável com o time.
  - Tipos de diagrama citados: sequência de API, pipelines de dados, fluxos de CI/CD e máquinas de estado — sem abrir ferramenta gráfica.
  - Uso prático: trate a descrição em uma frase como rascunho e refine pedindo ajustes ao agente; o HTML navegável serve como documentação viva para quem não tem a ferramenta de desenho instalada.

## @thenotjournal — Milo: assistente por funcionário com "Company Brain"
- Fonte: https://www.instagram.com/p/DfYIUNIlpTN/
- Ensinamentos:
  - Problema: tarefa parada porque a informação está com outra pessoa gera mensagem, espera e reunião só para buscar contexto; e em ferramentas como Copilot/Claude Code é comum reexplicar o contexto a cada nova conversa.
  - Arquitetura do Milo (Hexagon): cada funcionário tem seu próprio assistente disponível 24h; os assistentes alimentam e consultam um "Company Brain", memória compartilhada com documentos, decisões e informações da organização.
  - "Multiplayer AI": se falta uma informação que está com um colega, o assistente de um consulta o assistente do outro, compartilhando contexto sem interromper a pessoa — reduzindo mensagens e reuniões de busca de informação. Exemplos citados: disponibilidade para evento e aprovação de orçamento resolvidos entre agentes, além de agendamento de reuniões.
  - Acesso pelos canais onde o trabalho já acontece (Slack, Microsoft Teams, WhatsApp) e navegador na nuvem para o agente operar em diferentes sistemas.
  - Padrão reutilizável: contexto persistente compartilhado + agente pessoal por pessoa + comunicação agente-a-agente ataca o custo de "buscar contexto", que é onde o ganho de produtividade é alegado pelo post.

## @pedrohtmallet — HyperFrames /reverse-any-video: vídeo vira projeto editável
- Fonte: https://www.instagram.com/reel/DfXTaD3xNDJ/
- Ensinamentos:
  - HyperFrames lançou a skill open source `/reverse-any-video`: faz engenharia reversa de qualquer vídeo e o reconstrói como projeto editável dentro do HyperFrames, dispensando explicar manualmente como o vídeo foi montado.
  - Fluxo citado: instalar/atualizar as skills do HyperFrames (`npx hyperframes skills update`) e rodar o comando sobre o vídeo de referência para obter o projeto editável e então adaptar.
  - A atualização das skills também cita acesso (com login/Pro) a modelos generativos, mais de 10 mil faixas de música e efeitos sonoros, mais de 75 mil imagens de estoque e TTS — alegação do post, confira o que é gratuito e o que é pago.

## @matheusolivsilv — Rewind: editar mensagem antiga em chat de IA
- Fonte: https://www.instagram.com/reel/Dd1x0jdRHZT/
- Ensinamentos:
  - "Rewind" é o comportamento de editar uma mensagem antiga da conversa e a conversa continuar a partir da versão nova, descartando o ramo antigo.
  - Implementação de produção descrita: duas tabelas — `sessions` (cada conversa é uma sessão) e `transcripts` (cada item do histórico: mensagem do usuário, resposta, chamada de ferramenta e resultado; um turno pode ter vários itens). Cada item tem tipo, sequência e uma flag booleana `tombstone` (lápide).
  - Ao chegar mensagem nova, monte o contexto com os itens da sessão em ordem e mande ao modelo; resposta e execuções de ferramentas viram novos itens de transcript.
  - Ao editar uma mensagem antiga: marque `tombstone=true` no item original e em todos os seguintes (inclusive chamadas de ferramentas e resultados) e insira o item corrigido com `tombstone=false`. As próximas chamadas ao LLM consultam só `WHERE tombstone=false`, então o modelo enxerga apenas o caminho corrigido. Os itens marcados continuam no banco para analytics.
  - Anti-padrão central: tela ≠ contexto. Só esconder as mensagens antigas na interface e continuar mandando tudo ao LLM quebra o Rewind.
  - Rewind ≠ desfazer: mudar o contexto não reverte ações que ferramentas já executaram no sistema (ex.: uma reserva feita). Desfazer efeitos colaterais exige lógica de produto separada — decida explicitamente se o seu produto precisa disso.

## @guilhermemorais.ia — "Cérebro" de notas para a IA e motion design com Katana
- Fonte: https://www.instagram.com/p/DfaVySUlH7M/
- Ensinamentos:
  - Problema: toda conversa nova com a IA começava do zero, reexplicando o negócio, colando o mesmo contexto e repetindo as mesmas regras.
  - Solução descrita ("Cérebro 165x"): base pessoal de notas ligadas entre si que o Claude consulta para responder com o conhecimento do próprio usuário — no exemplo, 550 notas e 2.768 ligações, separadas em "lobos": estratégia, operação, memória, conteúdo, rotinas e um "Conselho dos 165". Padrão reutilizável: organizar o contexto permanente em áreas temáticas ligadas, em vez de colar o mesmo prompt de contexto em toda conversa.
  - Higgsfield Katana integrada ao Claude via MCP para motion design por prompt, posicionada como alternativa ao After Effects: exemplos mostrados incluem vídeo de lançamento de app, animação cinematográfica de 15s com tipografia cinética de um prompt só, visualização de funções seno/cosseno, peça tipográfica de marca e motion estilo VOX; o autor também cita motion design baseado em código feito com Claude + Katana.
  - Alegações do post: motion graphics "insanos" de um único prompt e fim do trabalho manual no After Effects — demonstrações promocionais, sem comparação controlada de qualidade/tempo.

## @wilmacedo.ai — OpenDesign: design com o agente que você já tem, local
- Fonte: https://www.instagram.com/reel/DfaLZEltlG7/
- Ensinamentos:
  - OpenDesign: ferramenta open source e gratuita, apresentada como versão aberta do Claude Design, que roda na máquina do usuário usando o agente de código que ele já tem (Claude Code, Codex CLI ou Gemini CLI).
  - Escolha de modelo flexível: via API, pela assinatura existente ou modelo local — com modelo local, o custo de inferência pode ser zero e nada depende de serviço externo.
  - Entregas citadas: site animado inteiro, protótipo de app, slides e motion.
  - Dois mecanismos de direção visual: escolher um design system de referência (exemplo: o da Tesla) para gerar no estilo daquela marca; e canvas interativo onde você clica no elemento de que não gostou, diz o que quer e a IA refaz só aquilo, em vez de regenerar a peça inteira.
  - Padrão reutilizável: refinamento localizado por clique + instrução curta no canvas itera mais rápido e com menos regressão do que repromptar a tela toda.

## @cooper.simson — Prompt Pyramid: prompt curto orientado a resultado
- Fonte: https://www.instagram.com/reel/DfYQTMpPLa0/
- Ensinamentos:
  - Tese do post: prompt longo e detalhado virou desperdício de tempo — os modelos ficaram bons o bastante para o excesso de instrução atrapalhar; o contraste alegado é com engenheiros da Anthropic usando prompts curtos orientados a resultado (alegação do post, sem fonte verificável nele).
  - Framework "Prompt Pyramid" em 4 partes: (1) comece pelo objetivo — diga a coisa pronta que você quer, não os passos para chegar lá; (2) mande o agente pesquisar a melhor abordagem antes de começar a trabalhar; (3) mande o agente entrevistar você até entender de fato o que você quer; (4) mostre como é o "bom" colando um exemplo real de saída para calibrar o padrão.
  - Anti-padrão: especificar o passo a passo inteiro no prompt quando o agente poderia pesquisar o caminho e perguntar o que falta; reserve detalhe para objetivo, restrições reais e exemplo de qualidade.

## @oi.veky — Hallmark: skill anti-"cara de IA" para sites
- Fonte: https://www.instagram.com/reel/DfO9vACA95i/
- Ensinamentos:
  - Skill de design **Hallmark** (github.com/Nutlope/hallmark), para Claude Code, Cursor, Codex e OpenCode, promete páginas que não parecem geradas por IA. Alegação do post: foi a skill que mais cresceu no GitHub na semana do teste (+12.062 estrelas em 7 dias).
  - Instalação: no terminal do projeto, `npx skills add nutlope/hallmark`; depois pedir ao agente `/hallmark` + a página desejada.
  - Teste relatado (1 rodada, não é benchmark; plano B pela API do Gemini com o texto da skill): mesmo pedido ao Gemini 3.8 Flash — site de padaria de bairro que vende pão de queijo pelo WhatsApp. Sem a skill: 35 emojis/símbolos, 3 degradês, frase pintada no título. Com a Hallmark: 0 emojis, 0 degradês, visual de jornal de bairro.
  - Limite importante: as duas versões **inventaram dados** que não foram fornecidos (preço nas duas; a com a skill inventou também bairro e prazo). Skill de estilo muda o visual, não impede alucinação factual.
  - Regra prática: antes de publicar site feito por IA, conferir manualmente todo preço, número, endereço e prazo — especialmente os que você não forneceu no prompt.
  - Método de avaliação reutilizável: testar a mesma tarefa com e sem a skill e contar marcadores objetivos (emojis, degradês) em vez de julgar só no "achismo".

## @fabianocarvalhojr — ECC: pacote com 64 agentes, 261 skills e 84 comandos/hooks
- Fonte: https://www.instagram.com/reel/DfNi37dATQU/
- Ensinamentos:
  - Repositório **ECC** (affaan-m/ECC), descrito como "camada operacional para harnesses de agentes". Alegações do post: mais de 262 mil estrelas no GitHub, autor vencedor de hackathon da Anthropic, 64 agentes especializados, 261 skills e 84 comandos e hooks.
  - Ideia central: em vez de um chatbot único, montar um "time" de agentes especializados (exemplos citados na tela: code-architect, code-reviewer, build-error-resolver, harness-optimizer) com skills e hooks prontos.
  - Instalação em um comando, sem instalar item a item: `npx ecc-universal@2.2.3 install --guided` (versão mostrada no post; confira a atual). Alternativa manual citada na tela: copiar arquivos de agentes para `~/.claude/`.
  - Cautela acionável (o próprio material prometido no post menciona): antes de rodar, revisar os **hooks** — eles executam código automaticamente no seu fluxo, então confira o que cada um faz, por onde começar e o que pode ser desligado, em vez de instalar o pacote inteiro às cegas.
  - Anti-padrão implícito: instalar centenas de agentes/skills de uma vez sem curadoria enche o contexto e pode conflitar com seu fluxo; prefira instalação guiada e ative só o que for usar.

## @filipemartinelli — Skill /improve-codebase-architecture (Matt Pocock)
- Fonte: https://www.instagram.com/reel/DfNA-oLRVZu/
- Ensinamentos:
  - Problema-alvo: app criado com IA (Claude Code, Codex) funciona no começo, mas conforme novas funcionalidades entram, o código fica cada vez mais complexo, interligado e difícil de entender/modificar.
  - Skill **/improve-codebase-architecture**, de Matt Pocock. Alegação do post: 8ª skill mais instalada do mundo, mais de 1,2 milhão de instalações.
  - O que ela faz: analisa a estrutura do projeto, identifica partes muito interligadas (acoplamento) e encontra oportunidades de melhoria de arquitetura.
  - Saída: **relatório visual** com os problemas, as melhorias sugeridas e um antes/depois de como a estrutura pode ficar — funciona como uma revisão de arquiteto de software.
  - Fluxo seguro: ela **não altera código sem você decidir**. Você escolhe qual melhoria aplicar e ela aprofunda a análise daquela melhoria antes de qualquer alteração.
  - Uso prático: rodar periodicamente em codebase gerado por IA (antes que a complexidade trave a evolução), escolher uma melhoria por vez a partir do relatório e só então autorizar a mudança.

## @radaropensource — AIHOT: portal de notícias com IA que se atualiza sozinho
- Fonte: https://www.instagram.com/reel/DfNAZbNCXUq/
- Ensinamentos:
  - **AIHOT**: framework open source (TypeScript; alegação do post: ~6.694 estrelas) para criar portal de notícias de qualquer nicho (finanças, programação etc.) que se atualiza sozinho.
  - Você define as fontes; o modelo de linguagem filtra o que vale a pena, escreve manchetes e resumos e publica os resumos do dia.
  - Deduplicação por evento: quando vários sites cobrem a mesma novidade, o sistema agrupa as matérias parecidas num evento/resumo só, em vez de repetir a notícia dez vezes.
  - Saídas: boletim automático diário (ex.: toda manhã) e resumos diários, semanais e mensais; ranking dos assuntos mais falados, calculado pela cobertura.
  - Infraestrutura: open source, roda local com Docker — estrutura pronta em vez de montar pipeline de coleta + clustering + resumo do zero.
  - Padrão reutilizável para qualquer digest: fontes definidas → triagem por LLM → agrupamento por evento → resumo → ranking por cobertura → publicação periódica.

## @viniparizottomkt — Get B-Rolls: agente que encontra imagens de apoio para vídeo
- Fonte: https://www.instagram.com/reel/DfMyjdCAQ8L/
- Ensinamentos:
  - **Get B-Rolls**: skill/agente gratuito e open source (licença MIT; criado por Bruno Moreira) que roda dentro do Claude Code ou do Codex, em Mac e Windows. Instala uma vez e depois funciona por conversa.
  - Fluxo: você descreve o roteiro trecho por trecho; a IA pesquisa vídeos e imagens que ilustram cada trecho e monta um **storyboard** — página com prévia de cada trecho, motivo da escolha, autor e origem de cada asset.
  - Revisão antes de baixar: aprovar, pedir ajuste ou reprovar item a item; nada é baixado sem aprovação.
  - Diferencial alegado: procura a **fonte real** citada no roteiro (o fato, a pessoa, o produto, a notícia ou a tela de verdade) em bancos de vídeo, redes sociais e arquivos, em vez de devolver só stock genérico. Banco de imagens genérico só entra se você pedir.
  - Padrão reutilizável: gerar storyboard com justificativa + procedência de cada asset e exigir aprovação humana por item antes de usar material de terceiros (também ajuda a conferir direitos/autoria).

## @owenslockdin — Higgsfield Katana via MCP: animação por prompt no Claude
- Fonte: https://www.instagram.com/reel/DfK7FD6yY8s/
- Ensinamentos:
  - **Higgsfield Katana**: ferramenta de animação integrada ao Claude via MCP; alegação do post (conteúdo de parceiro/creator da Higgsfield): gera animação completa a partir de prompt, sem abrir o After Effects — e não é um MCP controlando o After Effects, a animação é gerada pela própria ferramenta.
  - Exemplo de prompt usado: pedir uma animação cinematográfica de 15 segundos com tipografia cinética (kinetic type), formas que se transformam (morphing shapes), elementos 3D e movimento fluido. Descrever duração + estilo + elementos no prompt.
  - Setup mostrado: ir a higgsfield.ai/mcp, copiar o link do MCP (`https://mcp.higgsfield.ai/mcp`), adicionar como conector personalizado (add custom connector) no Claude, autorizar, e invocar com `Higgsfield MCP /katana`.
  - Presets da comunidade: selecionar um preset existente e recriar/adaptar a animação em vez de partir do zero.
  - Custo citado: trial gratuito de 3 dias (alegação do post); confira planos/limites atuais antes de depender da ferramenta em produção.

## @reagan.div — DeskBuddy: companheiro de desktop com rede neural de spikes (SNN)
- Fonte: https://www.instagram.com/reel/DfIUu9Uu9uR/
- Ensinamentos:
  - **DeskBuddy**: projeto experimental em Python de "bichinho virtual" de desktop **sem LLM** — usa rede neural de spikes (SNN, Spiking Neural Network) com neurônios LIF (leaky integrate-and-fire) e plasticidade sináptica (STDP), explorando neurociência computacional.
  - Escala do experimento: 266 neurônios e 7.063 sinapses. Cada neurônio acumula sinais elétricos e dispara ao atingir um limiar.
  - Entradas/saídas: recebe estímulos do computador (ex.: movimento, digitação, novidade, silêncio, trabalho, jogo, som, social, web, fadiga, tédio, sono, cutucar, carinho, surpresa) e reage com comportamentos (assustar-se, observar, vagar, comemorar, acalmar, sonolência).
  - Aprendizado por reforço: fazer carinho conta como recompensa (+1), uma "dopamina artificial" que modifica a força das conexões entre neurônios; há também punições e contadores de reforços/punições.
  - Estados emocionais e personalidade: energia, raiva, tristeza, alegria e foco mudam com o tempo (exemplo na tela: energia 78, foco 41%), e parâmetros de personalidade fazem cada instância evoluir diferente — o bichinho de uma pessoa não fica igual ao de outra.
  - Lição de arquitetura: comportamento adaptativo pode emergir de interações entre neurônios artificiais e reforço, sem depender exclusivamente de modelo de linguagem — útil para agentes ambientes/companheiros que reagem a contexto, não a texto.
  - Status no post: código ainda não publicado (prometido para o GitHub, atrasado por outras demandas; tela mostrava código ~70% e documentação ~30%) — trate como experimento em andamento, não ferramenta pronta.

## @drcintas — Harvey: agente open source de prospecção e cold email
- Fonte: https://www.instagram.com/reel/DfHvRW7yFMk/
- Ensinamentos:
  - **Harvey**: agente de IA open source cuja única função é conseguir clientes — você diz para quem vende e ele encontra prospects, escreve um cold email pessoal para cada um, envia a campanha e trata as respostas.
  - Fonte de prospects gratuita: **OpenStreetMap** para negócios locais (exemplo: dentistas em Austin, TX), custo zero de dados de prospecção.
  - Sem chaves de API separadas: roda sobre a assinatura do Claude ou do ChatGPT que você já tem (Claude Code/Codex). Alegação do post: custo de API caindo de US$ 184,60 para US$ 0,00 nesse arranjo — confira limites da sua assinatura antes de escalar.
  - Setup: clonar o repositório, abrir o Claude Code dentro da pasta e pedir "set up Harvey for me" (configure o Harvey para mim) — o agente faz a própria instalação/configuração.
  - Fluxo com caixa de saída (outbox) para aprovar e-mails antes do envio (exemplo mostra aprovação de e-mails para clínicas); mantenha revisão humana antes de disparar cold email em massa.
  - Cautelas práticas: cold email automatizado exige cuidado com consentimento/opt-out, reputação do domínio e regras anti-spam; personalização por prospect (ex.: notar que o negócio só aceita agendamento por telefone) é o que diferencia de spam genérico.

## @matheustilli — Code Mode da Cloudflare: MCP com código em sandbox
- Fonte: https://www.instagram.com/reel/DfGP-GLt533/
- Ensinamentos:
  - Problema do MCP clássico: o agente chama ferramenta por ferramenta, com uma ida e volta ao modelo a cada chamada (ex.: achar o cliente "João", voltar, buscar os pedidos dele, voltar de novo). Em tarefas maiores isso se repete, custando tokens e tempo; e só a lista de milhares de ferramentas conectadas já enche a janela de contexto.
  - **Code Mode** (Cloudflare): transforma as ferramentas do MCP numa API em TypeScript; o modelo escreve **um código** que roda numa sandbox isolada, encadeia as chamadas localmente (achar cliente → ler ID → buscar pedidos) e devolve só o resultado final, numa requisição só.
  - Interface mínima: a API da Cloudflare tem mais de 2.500 endpoints e o Code Mode cobre todos com **duas ferramentas**: `search()` (descobrir o que existe) e `execute()` (rodar o código).
  - Números alegados no post: ~1.000 tokens no Code Mode contra mais de 1 milhão no jeito antigo, para cobrir a mesma API.
  - Por que funciona: modelos foram treinados com milhões de linhas de código real, mas pouquíssimas tool calls — escrever código é mais natural para eles do que orquestrar chamadas uma a uma.
  - Nuance: o MCP não morreu — o Code Mode **continua sendo um servidor MCP**; muda o padrão de uso (código em sandbox em vez de tool calls sequenciais). Alegação do post: outras empresas (citada a Anthropic) estão aderindo a abordagens parecidas.
  - Aplicação prática: ao expor muitas ferramentas/endpoints a um agente, prefira descoberta sob demanda (`search`) + execução de código em sandbox com retorno filtrado, em vez de listar tudo no contexto e fazer round-trips por chamada.

## @radaropensource — Weave Router: roteador que escolhe o modelo por prompt
- Fonte: https://www.instagram.com/reel/DfFw09nFHiw/
- Ensinamentos:
  - Problema: mandar todo prompt para o modelo topo de linha queima dinheiro; tarefas simples não precisam do modelo mais caro.
  - **Weave Router** (weave-os/router, open source, em Go; alegações do post: ~5.574 estrelas, nº 1 do dia no Product Hunt): proxy drop-in para Anthropic, OpenAI e Gemini que analisa o contexto e roteia cada pedido para o modelo certo — simples para modelos baratos, pesado só para o que importa.
  - Como decide: um embedder pequeno rodando localmente (on-box), não um prompt de "achismo"; alegação de decisão em menos de 50 ms por pedido.
  - Integração: mudar uma URL no código (endpoint único), sem mexer na lógica da aplicação.
  - Economia alegada: corte de 40% a 70% nos custos de IA. Trate como alegação de marketing: meça no seu tráfego e confira se a qualidade das respostas roteadas se mantém nas tarefas que importam.
  - Princípio geral reutilizável: roteamento por complexidade da tarefa (modelo certo para cada prompt) é uma alavanca direta de custo em sistemas agênticos.

## @feliopz — PersonaPlex-7B (NVIDIA): voz full-duplex em tempo real
- Fonte: https://www.instagram.com/reel/DfEBj6KCH7K/
- Ensinamentos:
  - **PersonaPlex-7B**, da NVIDIA: modelo de conversa por voz **full-duplex** — ouve e responde ao mesmo tempo, sem esperar você terminar a frase, diferente de assistentes que só respondem quando você para de falar.
  - Arquitetura citada: dois fluxos de processamento em tempo real, um para ouvir e outro para responder; modelo speech-to-speech baseado na arquitetura e nos pesos do Moshi, treinado com conversas sintéticas e reais.
  - Controle de persona: prompt de texto define o papel/persona e condicionamento por áudio define a voz, mantendo persona consistente durante a conversa.
  - Disponibilidade alegada: código no GitHub, open source e gratuito para testar hoje.
  - Limite da evidência: o post não traz números de latência nem comparação com outros modelos de voz; a demo mostra conversa natural com interrupções e piadas, mas qualidade/latência precisam ser checadas testando.
  - Próximo passo prático para quem constrói assistente de voz: baixar o código e testar se a conversa flui sem pausas (turn-taking, interrupção, sobreposição de fala) antes de decidir qualquer coisa em cima dele.

## @theodacoda — book-to-skill: livro técnico vira skill de agente
- Fonte: https://www.instagram.com/reel/DfAV2InDKG1/
- Ensinamentos:
  - **book-to-skill**: projeto open source (licença MIT; alegação do post: mais de 11 mil estrelas, trending no GitHub) que transforma livro técnico, pasta de documentos ou coleção de fontes numa skill de agente unificada.
  - Formatos suportados citados: PDF, EPUB, DOCX, MD, HTML, RTF e MOBI. Funciona com qualquer PDF técnico (ex.: livro de 400 páginas sobre um framework, sistema ou método).
  - Uso: rodar `/book-to-skill seu-livro.pdf` (ou uma pasta, glob ou lista de arquivos); ele extrai o texto e gera a skill completa no diretório de skills do agente.
  - Estrutura gerada: arquivos por capítulo (`chapters/ch01-*.md` etc.), glossário (`glossary.md`) e o arquivo principal da skill — pronta para estudar, consultar e usar enquanto trabalha.
  - Compatibilidade citada: Claude Code, GitHub Copilot CLI e Amp, seguindo o padrão aberto de Agent Skills.
  - Critério de uso do autor: livro de sistema/método (referência técnica) vira skill para o agente absorver e aplicar no dia a dia — inclusive para criar um "conselheiro" ou estratégia a partir dele; livro que muda sua forma de ver o mundo, leia você mesmo.
  - Cautela: confira direitos autorais do material convertido e revise a skill gerada antes de confiar nela como referência.

## @devfullcycle — Anúncio de curso de IA para devs
- Fonte: https://www.instagram.com/p/DfAGbrfA2yi/
- Sem ensinamento aproveitável: é anúncio de curso online gratuito ao vivo, só com a ementa (prompt e context engineering, agentes com Google ADK e LangGraph, workflow de dev com IA, RAG em produção), sem conteúdo, passos ou técnicas ensinadas no post.

## @fabianocarvalhojr — Code Mode: trocar tool calls por código (Cloudflare)
- Fonte: https://www.instagram.com/reel/De-GL3kEZfx/
- Ensinamentos:
  - Problema do MCP clássico: cada passo de uma tarefa (ex.: achar o cliente, depois buscar os pedidos dele) é uma tool call separada, com a resposta voltando ao modelo a cada ida e volta — isso queima tokens e tempo. Com milhares de ferramentas conectadas, só a lista de definições já enche a janela de contexto.
  - Alternativa "Code Mode" (Cloudflare): expor as ferramentas do MCP como uma API em TypeScript e deixar o modelo **escrever um programa** em vez de chamar ferramentas uma a uma. O código roda numa sandbox, encadeia as chamadas localmente (lê o ID, busca os pedidos) e devolve ao modelo só o resultado final, numa requisição só.
  - Justificativa: modelos foram treinados com milhões de linhas de código real, mas pouquíssimas tool calls — programar é o formato em que eles são mais fluentes.
  - Padrão de interface enxuta: em vez de expor cada endpoint como ferramenta, expor só duas — `search` (descobrir o que existe) e `execute` (rodar o código que usa a API).
  - Alegação do post: a API da Cloudflare tem mais de 2.500 endpoints cobertos por essas 2 ferramentas, gastando ~1.000 tokens contra mais de 1 milhão no jeito antigo.
  - Aplicação prática: ao desenhar um MCP/agente com muitas ferramentas ou fluxos encadeados, considere oferecer execução de código em sandbox sobre uma API tipada, filtrando/agregando dados antes de devolver ao modelo.
  - Anti-padrão: despejar centenas de definições de ferramentas no contexto e fazer o modelo orquestrar passo a passo o que um script resolveria de uma vez.

## @azurebrasil.cloud — Agente em produção: aprovação, rastreabilidade e defesa
- Fonte: https://www.instagram.com/p/De9ZeCsg7cr/
- Ensinamentos:
  - Fazer um agente funcionar no notebook é rápido; produção exige outra camada de requisitos. Checklist do post para agente "de verdade":
    - Pedir **aprovação humana antes de agir** (human-in-the-loop), com sessão que retoma de onde parou após a aprovação.
    - **Function calling com histórico** de conversa mantido entre turnos.
    - Respostas com **citação da fonte** (no exemplo, via Foundry IQ) para o usuário conferir de onde veio a informação.
    - Defesa contra **prompt injection escondida em documento** (ex.: instrução maliciosa num PDF) — no exemplo, o Prompt Shields barra o ataque. Trate todo conteúdo externo como dado, nunca como instrução.
    - **Workflow** orquestrado e comunicação **A2A** (agent-to-agent) entre agentes em processos diferentes.
    - Servir o mesmo agente via **MCP**, para outros clientes/agentes consumirem.
    - **Trace completo** de cada chamada (no exemplo, no Aspire), incluindo tokens por chamada, para auditar custo e comportamento.
  - Stack citada no exemplo: Microsoft Agent Framework 1.24, .NET 10 e Microsoft Foundry, num caso de rede varejista com centro de distribuição.
  - Anti-padrão: agente sem aprovação, sem rastro e obedecendo instrução embutida em arquivo do usuário.

## @iamjeff.ia — O diferencial é o seu sistema, não o prompt mágico
- Fonte: https://www.instagram.com/reel/De65CKBlkup/
- Ensinamentos:
  - Tese: o problema geralmente não é o agente/modelo, é o **ambiente e o contexto** em que ele trabalha.
  - Não existe "prompt mágico", "skill milagrosa" ou "estrutura secreta" que resolva em uma interação; copiar o conteúdo/skill de todo mundo produz resultado medíocre e indistinguível ("vaca roxa": destaque vem de ser diferente no nicho).
  - Construa o **seu próprio sistema**: seus arquivos de contexto, suas skills, seu posicionamento e seu processo — é isso que diferencia a saída, não a ferramenta da moda.
  - Ao avaliar uma skill pronta, trate-a como ponto de partida para adaptar ao seu fluxo, não como solução completa.

## @fabianocarvalhojr — Trader Skill: 11 skills de trading no Claude
- Fonte: https://www.instagram.com/reel/De41455jyRR/
- Ensinamentos:
  - Pacote citado: "Trader Skill" (repositório mostrado: github.com/Jakeschincariol/trader-skill), descrito como 11 skills especializadas em vez de uma genérica — cada uma com um trabalho: varrer milhares de gráficos atrás de setups, acompanhar notícias/filings de última hora, alertas de preço e apontar momento de entrada/saída.
  - Padrão de decomposição: quebrar um domínio complexo em várias skills focadas (coleta, monitoramento, decisão) em vez de um prompt único que tenta fazer tudo.
  - "Máquina do tempo" = **simulação antes de arriscar**: rodar milhares de simulações do trade (o exemplo mostra 10.000 sessões simuladas, com entrada/alvo/stop) e apresentar a distribuição de resultados/estatísticas antes de qualquer operação real. Princípio geral: simular e quantificar risco antes de agir em domínio irreversível.
  - Instalação descrita: colar o link do repositório no Claude e pedir "instala essa skill".
  - Alegações do post (marketing, não verificadas): que é grátis, que substitui traders e que equivale a software tipo Bloomberg que custa milhares de reais. Trate promessas de ganho e "momento perfeito" com ceticismo; simulação passada não garante resultado.

## @gut1n — 7 repositórios para instalar no Claude
- Fonte: https://www.instagram.com/p/DeuaN0hAVRK/
- Ensinamentos:
  - Lista de ferramentas/skills para Claude (Code), cada uma resolvendo um gargalo:
    - **Hyperframes**: transforma HTML em vídeo MP4 (gerar vídeo a partir de código web).
    - **Scrollcraft**: cria sites com rolagem "de cinema" (scroll-driven storytelling).
    - **Open SEO**: traz dados reais de SEO para dentro do fluxo do agente.
    - **Google Workspace CLI**: conecta o Claude a Drive, Gmail, Agenda, Docs e Planilhas via linha de comando.
    - **Humanizer**: reescreve texto tirando a "cara de IA".
    - **Agent Skills**: fazem o Claude **planejar antes de programar**.
    - **Expo Skills** (oficiais da Expo): criar app mobile de verdade com o agente.
  - Padrão: montar seu arsenal por capacidade que falta (mídia, SEO, workspace, escrita, planejamento, mobile) instalando skills/CLIs específicas, em vez de esperar o modelo base fazer tudo.
  - Para cada ferramenta, o fluxo sugerido é: instalar no Claude Code com o comando do repositório e testar com um prompt pronto e pequeno antes de usar em produção.

## @brandsdecoded__ — 1.000 horas de Claude Code: contexto, plano e verificação
- Fonte: https://www.instagram.com/p/DesLVzbDIb7/
- Ensinamentos:
  - Limites de uso são medidos em **tokens**; entenda o que consome a janela de contexto (instruções, histórico, arquivos, saídas de ferramentas).
  - "Zona burra": alegação do post de que após ~100–200 mil tokens de contexto a qualidade cai. Regra prática derivada: **contexto em excesso prejudica** — comece uma conversa nova para cada tarefa em vez de arrastar um chat infinito.
  - Seja **altamente específico** no prompt (objetivo, restrições, formato, critério de pronto); pedido vago gera retrabalho e queima limite.
  - **Planeje antes de executar**: use plan mode para o agente propor a abordagem e só então implementar.
  - **Verifique sempre com testes**: test-first quando possível, mais verificação visual (screenshot/navegador) do resultado — não confie só na afirmação do agente de que funcionou.
  - Use **skills e subagentes** para delegar partes do trabalho e manter o contexto principal enxuto.
  - Conhecimento do ofício continua importando: a IA acelera quem sabe o que está fazendo; ela não substitui critério técnico para julgar a saída.
  - Quatro lições resumidas pelo post: (1) conhecimento do ofício importa, (2) contexto demais piora a qualidade, (3) planejar antes de executar, (4) verificar com testes.

## @dailydoseofds_ — Understand Anything: codebase como grafo de conhecimento
- Fonte: https://www.instagram.com/p/Deqni2Tic2N/
- Ensinamentos:
  - Ferramenta: **Understand Anything**, plugin open source (alegação do post: 86 mil+ estrelas, licença MIT) compatível com Claude Code, Codex, Cursor, Copilot e Gemini CLI.
  - Problema: entrar num codebase grande (ex.: 200 mil linhas sem documentação) lendo arquivo por arquivo é como ler um dicionário — você aprende as palavras, não a história/conexões.
  - Abordagem: pipeline **multiagente** que analisa arquivos, funções, classes e dependências e monta um **grafo de conhecimento** explorável num dashboard interativo.
  - Técnica híbrida: **Tree-sitter** para parsing determinístico (estrutura exata) + **LLM** para entendimento semântico (explicações em linguagem simples). Estrutura não deve depender só do modelo.
  - **Incremental**: reanalisa só os arquivos que mudaram desde a última execução.
  - Saída em **JSON versionável**: commitar o grafo uma vez e o time inteiro pula o pipeline.
  - Usos além de visualizar: perguntar em linguagem natural sobre o codebase, analisar **impacto de uma mudança antes de commitar**, visão de domínio que mapeia código para processos de negócio e gerar guias de onboarding automaticamente.
  - Filosofia: o grafo não é para mostrar complexidade, é para ensinar como cada peça se encaixa.

## @liamjohnston.ai — Obscura: browser headless em Rust para agentes
- Fonte: https://www.instagram.com/reel/Ddw2K7_CtrK/
- Ensinamentos:
  - Problema: agentes que navegam com Chrome são detectados na hora; scraping é bloqueado (403), volta vazio e consome muita memória por horas.
  - Ferramenta: **Obscura** (github.com/h4ckf0r0day/obscura), browser headless open source escrito em **Rust, sem Chromium**, com suporte a **Chrome DevTools Protocol** (funciona com Playwright e Puppeteer) e **servidor MCP** para o agente usar direto.
  - Integração mostrada: um comando no Claude Code, do tipo `claude mcp add obscura /path/to/obscura-mcp`, trocando o browser sem reescrever prompts nem o workflow.
  - Alegações do post/projeto (não verificadas): ~30 MB de memória contra 200+ MB do Chrome headless, startup e carregamento mais rápidos, anti-detecção com stealth mode, 40 páginas no tempo em que o Chrome faz 3, acesso a 94 de 98 sites de teste contra 85 do Chrome, 26–27 mil estrelas. Também cita que a Cloudflare construiu um browser para agentes (Kitesurf) sobre essa base.
  - Caso de uso: deixar o agente rodando a noite toda coletando dados (ex.: leads de um diretório para CSV) sem travar a máquina.
  - Cautela: respeite termos de uso dos sites e limites de coleta; anti-detecção não é licença para abusar.

## @pedrohtmallet — DeepInfer: backend de inferência open source da DeepSeek
- Fonte: https://www.instagram.com/reel/De5NXglRV4w/
- Ensinamentos:
  - Ferramenta: **DeepInfer** (github.com/deepseek-ai/DeepInfer, Apache-2.0), framework de inferência que a DeepSeek diz usar em produção para servir o DeepSeek-V4.1-Flash em escala, agora open source com inferência offline.
  - Técnicas de servir LLM barato e rápido citadas: kernels otimizados; paralelismo (Attention DP/TP/CP, MoE EP + EPLB) para usar várias GPUs com eficiência; **DSpark** com verificação de confiança (pré-carregar candidatos de resposta e verificar em lote — espírito de speculative decoding); scheduler assíncrono; inferência batch-invariant; amostragem determinística; saídas estruturadas; SWA bounded replay. Compatibilidade citada com chips NVIDIA e Huawei.
  - Lição econômica: o segredo de IA rápida em volume é infraestrutura de inferência (menos recálculo, verificação em lote, uso eficiente de GPU); se o custo de servir cai, o preço das APIs tende a cair junto — alegação/expectativa do post.
  - Limite: é infraestrutura de grande escala; adotar exige implementações extras como cache e balanceamento de carga. Não é plug-and-play para projeto pequeno.
  - Para quem constrói agentes: acompanhe o custo de inferência como variável de arquitetura (modelo menor/rápido para tarefas em volume, cache, batching), não só a qualidade do modelo.

## @thuliobittencourt — PageIndex: RAG por raciocínio, sem banco vetorial
- Fonte: https://www.instagram.com/reel/De4l5l7jvVp/
- Ensinamentos:
  - Problema: cliente sobe PDF gigante e a IA responde a página errada. Diagnóstico: banco vetorial acha o trecho **parecido** com a pergunta, mas parecido ≠ relevante.
  - Ferramenta: **PageIndex** (VectifyAI/PageIndex; alegação do post: 36 mil+ estrelas, licença MIT). "RAG por raciocínio" **sem banco vetorial e sem chunking**: constrói um **índice em árvore** (sumário hierárquico) do documento e o LLM navega/raciocina por ele como uma pessoa que abre o capítulo certo e lê.
  - Cada resposta aponta a **referência de onde saiu** (rastreabilidade) — essencial em contrato, laudo e relatório financeiro.
  - Instalação: `pip install -U pageindex`. Custo alegado no README citado pelo post: ~US$ 0,001 por página indexada; um livro de 1.000 páginas por pouco mais de US$ 1.
  - Licença MIT permite embutir no seu produto comercialmente.
  - Critério de escolha: documentos longos e estruturados, em que a resposta depende da seção certa e de citação verificável, favorecem índice hierárquico + raciocínio; busca semântica vetorial continua útil para coleções grandes e difusas.

## @maestrosdaiahub — Artemis: agente que opera um Android de verdade
- Fonte: https://www.instagram.com/reel/De4fjs_yRDR/
- Ensinamentos:
  - Ferramenta: **Artemis** (github.com/google/artemis), agente open source (Apache 2.0; alegação do post: 14 mil+ estrelas) que opera um celular Android real ou emulador como um humano: abre apps, toca na tela, navega menus, cria contas, muda configurações e devolve o resultado pronto.
  - Integração: vem com **servidor MCP**, conectando direto em Claude Code, Codex e outros agentes de programação — o agente de código ganha "mãos" no celular.
  - Modelo de custo: código gratuito, você usa **sua própria chave de IA**.
  - Alegação do projeto citada no post: completa mais de 99% das tarefas do benchmark AndroidWorld. Trate como número do próprio projeto, a validar no seu caso.
  - Usos: automações ponta a ponta no celular, testar seu próprio app num aparelho real e delegar tarefas repetitivas de telefone.
  - Cautela prática: agente com controle total do aparelho pede ambiente de teste/conta separada e aprovação antes de ações sensíveis (contas, pagamentos, configurações).

## @pedrohtmallet — Breken: testar com usuários e caos antes da produção
- Fonte: https://www.instagram.com/reel/De11FgxRO1H/
- Ensinamentos:
  - Tese: seus testes verificam o que a equipe imaginou; a produção verifica todo o resto. Hoje quem executa esse segundo teste são os usuários reais.
  - Ferramenta: **Breken** (@brekenai), que monta uma cópia realista de produção ao redor do app — usuários simulados com histórico e processos em segundo plano, dados de meses e **caos de propósito**: reiniciar servidor e derrubar serviços no meio de uma tarefa, testar cenários raros.
  - Quando algo quebra, a ferramenta propõe/demonstra o conserto e **reverifica cada bug a cada release** para não regredir.
  - Funciona com APIs, aplicativos e agentes de IA. Modelo comercial citado: sem plano grátis; teste de 7 dias entrando com GitHub, sem cartão.
  - Benefícios alegados pelo post: menos cobranças duplicadas, menos plantão apagando incêndio que nenhum teste pegou. Alegação de marketing: "resolveu o maior problema do vibe coding".
  - Princípio transferível mesmo sem a ferramenta: antes de lançar código gerado por IA, teste com dados e usuários realistas, falhas de serviço no meio do fluxo e cenários raros — não só o caminho feliz.

## @alvim_ai — LGPD Skills: auditoria de conformidade no Claude Code
- Fonte: https://www.instagram.com/reel/De0D9zqkbFN/
- Ensinamentos:
  - Ferramenta: **LGPD Skills** (goul4rt/lgpd-skills), plugin gratuito e open source (MIT, uso comercial permitido) para Claude Code. Instalação mostrada:
    - `/plugin marketplace add goul4rt/lgpd-skills`
    - `/plugin install lgpd-skills@lgpd-skills`
  - A auditoria começa com uma pergunta sobre o seu projeto e mapeia o fluxo de dados pessoais.
  - Violações comuns que ele procura (checklist aplicável a qualquer app):
    - Cadastro pedindo dado sem necessidade (ex.: telefone obrigatório) — colete só o necessário.
    - Serviço de terceiro no app (ex.: analytics) conta como **compartilhamento de dado pessoal** e precisa estar listado/declarado.
    - Pedido do titular para ver/corrigir os próprios dados exige resposta em **15 dias**.
    - **Log de servidor não pode gravar dado pessoal completo**.
    - Apagar conta exige **confirmação dupla** para evitar clique acidental.
    - Vazamento: prazo de **3 dias úteis para avisar a ANPD**.
  - Risco citado: multa de até R$ 50 milhões (teto alegado no post) mesmo antes da primeira venda — conformidade não é etapa pós-lançamento.
  - Anti-padrão: lançar app feito com IA sem mapear coleta, compartilhamento, direitos do titular e plano de incidente.

## @guilhermemorais.ia — Radar semanal de IA: ferramentas e sinais para investigar
- Fonte: https://www.instagram.com/p/DexNtJNFOCf/
- Ensinamentos:
  - Trate o post como radar de novidades datado, não como fato verificado: são 14 itens resumidos pelo autor, sem método nem links de comprovação no material extraído.
  - Ferramentas citadas para testar em fluxo real: **Tangerine**, conversor de centenas de formatos de arquivo no Mac por arrastar e soltar, alegadamente sem internet; **DigUp**, busca local em fotos, PDFs, áudios e vídeos pelo conteúdo (o resumo menciona Google EmbeddingGemma 2), útil quando nome de arquivo não basta.
  - Padrão de produto a observar: agentes com **memória persistente** em ambientes interativos — o exemplo é um mod feito com Claude Code que dá memória e “rancor” a NPCs de Red Dead Redemption 2; a lição transferível é guardar estado/relacionamento entre sessões, não só responder ao prompt atual.
  - Simulação + mundo gerado: a Odyssey teria ligado um cérebro de mosca simulado a um mundo gerado por IA explorável em tempo real (alegação do post) — sinal para acompanhar agentes incorporados/embodied, sem assumir maturidade comercial.
  - Capacidade de raciocínio longo: o post alega que o Claude desvendou em menos de 30 minutos a origem das sementes das curvas NIST, mistério de 25 anos; use como hipótese para testar modelos em problemas de investigação com verificação externa, não como prova isolada.
  - Acesso a modelos muda rápido: o post cita abertura maior do Gemini 4 Argon; antes de padronizar um workflow, confira disponibilidade, preço e limites atuais do modelo.
  - Itens sem lição operacional direta para agentes (drones policiais em semáforos de Shenzhen, rival da Amazon cogitado por Musk, Roadster, Xbox Labs, fundo de benefício público da Anthropic com 5% das ações, RTX 5090 de presente) ficam só como contexto de mercado.

## @skillpedia.br — Regras do Karpathy: conter os vícios do agente de código
- Fonte: https://www.instagram.com/reel/Dew_YRnh-OW/
- Ensinamentos:
  - Anti-padrão central: pedir uma mudança pequena (trocar a cor de um botão) e o agente criar 3 arquivos, mudar a tela inteira e apagar código que ninguém pediu — no exemplo, inclusive uma regra de desconto de cliente VIP.
  - Codifique as restrições numa skill/instrução permanente, em vez de corrigir o agente a cada tarefa. As 4 regras destiladas dos vícios listados por Andrej Karpathy:
    1. **Pense antes de codar** — entenda o pedido e o contexto antes de editar; não invente requisitos.
    2. **Faça só o que foi pedido, do jeito mais simples** — nada de complicar nem adicionar escopo.
    3. **Mexa só onde precisa** — diff mínimo, sem refatorar/apagar o que não foi solicitado.
    4. **Confira antes de dizer que terminou** — verifique o resultado (teste, build, inspeção) antes de declarar conclusão.
  - Métrica de sucesso do workflow: menos pedidos e menos correções por tarefa. Se você passa a tarde explicando o que **não** queria, a instrução permanente está faltando ou fraca.
  - A skill pronta é citada como “Karpathy Guidelines” no catálogo Skillpedia (useskillpedia.com); o post alega mais de 220 mil favoritos e um catálogo com mais de 6.000 skills grátis — números são alegação de marketing do post.

## @fabianocarvalhojr — treg + Claude Code: prospecção local paga por uso
- Fonte: https://www.instagram.com/reel/Dewy7HpgtsQ/
- Ensinamentos:
  - Ferramenta: **treg**, que se conecta ao Claude Code e expõe ferramentas de coleta como Google Maps e buscador de e-mail, para o agente executar a prospecção a partir de um pedido em linguagem natural (ex.: “ache todos os dentistas de São Paulo”).
  - Saída estruturada do exemplo: nome, telefone, site e e-mail dos estabelecimentos — alegação do post: mais de 1.000 dentistas, 900+ telefones, 700+ sites e 300+ e-mails em menos de 3 minutos.
  - Modelo de custo: sem assinatura, paga-se pelo que a ferramenta efetivamente entrega (“pelo que ele puxa”, não pelo que encontra); custo alegado da busca: menos de US$ 3. Compare com assinaturas citadas no vídeo (Hunter US$ 34/mês, Lusha US$ 49/mês) antes de contratar plano fixo para uso esporádico.
  - Workflow reutilizável: defina nicho + cidade, peça a lista ao agente, receba contatos enriquecidos e só então monte a abordagem comercial.
  - Cuidado obrigatório citado pelo próprio autor: verificar o que a **LGPD** exige antes de usar e-mails/telefones coletados para prospecção; coleta em massa não implica consentimento para contato.
  - Valide qualidade antes de escalar: duplicados, telefones errados e e-mails genéricos precisam de limpeza/validação, ponto que o post não demonstra.

## @fabianocarvalhojr — Open Dot: agentes pessoais autônomos com sua própria chave
- Fonte: https://www.instagram.com/p/DevPAYvEWUl/
- Ensinamentos:
  - Ferramenta: **Open Dot**, alternativa aberta aos “Dots” da OpenAI que roda no Mac do usuário com a **própria chave de API**, sem assinar o plano do produto original.
  - Arquitetura citada: cada agente ganha o próprio navegador logado nas contas do usuário e se conecta a mais de 1.500 apps (exemplos: Gmail, Slack, Stripe, Notion, Google Drive).
  - Continuidade: com chave da **E2B**, o agente continua rodando mesmo com o Mac dormindo — ou seja, execução remota/sandbox separada da máquina local.
  - Troca de modelo: funciona com modelos da OpenAI ou abertos citados (Kimi, DeepSeek, Qwen), permitindo otimizar custo/capacidade por tarefa.
  - Exemplos de tarefas demonstradas: reservar 2 lugares com etapa de aprovação do usuário e pesquisar o menor preço de um produto enviando o link por e-mail — padrão útil: agente executa, mas compra/ação irreversível passa por aprovação.
  - Risco central a gerenciar: agente logado nas suas contas amplia superfície de dano (prompt injection, ação errada, vazamento); o próprio post recomenda estudar custos reais da API e cuidados antes de ligar. Comece com permissões mínimas e aprovações.

## @thuliobittencourt — Flowise: agentes visuais open source, mas projeto arquivado
- Fonte: https://www.instagram.com/reel/DeuSujjiZGs/
- Ensinamentos:
  - Ferramenta: **Flowise** (FlowiseAI/Flowise), editor visual para montar agentes de IA arrastando e ligando blocos num canvas, sem escrever a lógica na mão; mais de 55 mil estrelas no GitHub, segundo o post.
  - Instalação citada: Node.js 20+; `npm install -g flowise` e depois `npx flowise start`, abrindo `localhost:3000`; alternativa via Docker/Docker Compose do repositório.
  - Aviso decisivo: o repositório foi **arquivado em agosto de 2026** — código público, mas sem atualizações dos mantenedores. Não adote como dependência viva sem plano de manutenção.
  - Licença: Apache 2.0, exceto a pasta `enterprise`, que é licença comercial — fique fora dela se o uso for comercial sem contrato.
  - Estratégia para software house: fazer fork e virar dono da própria versão hospedada no servidor do cliente, assumindo correções e segurança; o valor está no controle, não em esperar o upstream.
  - Critério geral: popularidade (estrelas) não compensa projeto arquivado; cheque atividade, licença e custo de manter o fork antes de embutir em produto.

## @erickcastilio.ia — Harvey: agente open source de prospecção com aprovação humana
- Fonte: https://www.instagram.com/reel/DeuO7r2xDxA/
- Ensinamentos:
  - Ferramenta: **Harvey** (github.com/ethanplusai/harvey), agente de vendas open source sob licença MIT, com um único trabalho: encontrar clientes para o negócio.
  - Setup em 3 entradas: seu site (para ele aprender o que você vende), explicação da oferta e perfil de cliente ideal (ICP); o resumo cita definição do ICP com 23 sinais.
  - Execução: comando `harvey run`; ele busca empresas na cidade escolhida, lê os sites, pontua contra o ICP e escreve sequência de e-mail frio personalizada. Exemplo do README citado: 41 empresas achadas em Portland, 12 dentro do perfil, 12 e-mails enfileirados.
  - **Aprovação antes do envio:** dashboard com aprovar/rejeitar; nada sai sem o usuário aprovar, e o disparo exige conectar uma caixa de e-mail. Follow-up e atualização do pipeline fazem parte do fluxo.
  - Custo alegado: roda na assinatura existente do Claude (Pro/Max) ou Codex, sem conta de API de modelo; o post compara com ferramentas de prospecção de US$ 250–500/mês (Apollo, ZoomInfo, Clay). Trate “100% gratuito/24h por dia” como alegação de marketing: assinatura, limites de uso, caixa de e-mail e tempo de revisão continuam custando.
  - Antes de disparar: revise personalização, base legal/LGPD, reputação do domínio e limites de envio; automação de cold e-mail sem isso queima o canal.

## @alexnet.to — RES x REA: engenharia reversa de SaaS com agente no navegador
- Fonte: https://www.instagram.com/reel/DepjXdOpEXA/
- Ensinamentos:
  - Escolha a skill pelo alvo: **REA (Reverse Engineer Anything)** serve para app instalado no computador (Slack desktop, jogo baixado); para SaaS/site, ela não é boa.
  - Para SaaS, use **RES (Reverse Engineering SaaS)**: o agente abre o navegador (requer extensão do Claude no Chrome), navega como usuário, abre filtros, testa botões e fluxos.
  - Saída que importa: relatório documentando **UI, componentes, UX e regras de negócio** da plataforma estudada.
  - Workflow em dois agentes: o agente explorador gera o relatório; esse relatório vira input do agente construtor que implementa o sistema interno. Exemplo do autor: estudar os filtros do ClickUp para o sistema interno da empresa.
  - Princípio: IA não serve só para construir; serve para entender o que já foi bem construído antes de reconstruir. Documentar comportamento observado evita copiar só a aparência.
  - Limite prático: copie padrões e aprendizados para o seu produto; não reproduza marca, conteúdo ou código proprietário do SaaS estudado.

## @matheusgomes — Vibe Coding Toolkit: prompts de setup e sessões longas em paralelo
- Fonte: https://www.instagram.com/reel/DenK_ZoTC7H/
- Ensinamentos:
  - Ferramenta: **Vibe Coding Toolkit**, repositório open source do autor com prompts prontos de configuração de projeto, em inglês e português.
  - Uso citado: copiar o prompt de setup — um para **criar projeto novo** e outro para **configurar projeto existente** — e colar no agente (Claude Code, Codex ou outro) para ele fazer a configuração.
  - Padrão de trabalho demonstrado: várias sessões/prompts rodando por horas em paralelo, com subagentes e paralelismo, em vez de uma conversa única sequencial.
  - Alegações do post a verificar antes de confiar: “economia máxima de token”, 93% do uso semanal ainda disponível mesmo com sessões longas e modelo citado como GPT-6 Astra Ultra; são demonstrações do autor, sem benchmark reproduzível no material.
  - Lição transferível: padronizar o setup do projeto num prompt versionado reduz variação entre projetos e entre agentes; trate o toolkit como ponto de partida e revise o que o prompt instala/configura antes de rodar.

## @lowcodepedro — Plandex: quebrar feature gigante em tarefas para economizar tokens
- Fonte: https://www.instagram.com/reel/DeiH_idqLzQ/
- Ensinamentos:
  - Problema: feature muito grande ou bug em produção faz o agente único reler a base inteira e queimar tokens/assinatura até achar o problema.
  - Ferramenta: **Plandex** (github.com/plandex-ai/plandex), agente de programação open source que analisa contexto, planeja alterações e executa em múltiplos arquivos.
  - Método: quebrar a feature gigante em subtarefas (exemplo: login, banco de dados, API, pagamento, testes, deploy) e resolver uma a uma, em vez de um pedido monolítico.
  - Comandos citados na tela: `plandex load .` carrega os arquivos do projeto no contexto (exemplo: 214 arquivos) e `plandex tell "..."` pede a tarefa no terminal.
  - Higiene de código como parte do fluxo: remover debug, código morto e TODOs, corrigir bugs e checar segurança, levando ao código só o que precisa estar lá; a tela cita checks, testes passando e cobertura como verificação.
  - Números são alegação do post: uso da assinatura caindo de 98% para 58% (42% economizado) e instalação em ~30 segundos. Meça no seu projeto antes de assumir a economia.

## @clubedasskills — Ultramarine 1 Flash: compare custo por tarefa, não só por token
- Fonte: https://www.instagram.com/reel/DehNnPSIGSO/
- Ensinamentos:
  - Modelo citado: **Ultramarine 1 Flash**, da Paper Instruments, voltado a trabalho de escritório (finanças, jurídico, consultoria, operações); não é modelo do zero — é o GLM-5.3 Flash, modelo aberto, retreinado, alegadamente por time de 5 pessoas e ~US$ 300 mil.
  - Compare modelos por **custo por tarefa concluída**, não só preço por token: números do teste da própria empresa (PI Knowledge Work) — Ultramarine 59,3 pontos a US$ 0,13/tarefa; Claude Fable 5 (max) 57,8 a US$ 8,19; Claude Opus 5.5 (high) 61,4 a US$ 1,53; Claude Fable 5.1 (max), o atual, lidera com 65,5 a US$ 8,64.
  - Preço de API citado: US$ 0,15 entrada / US$ 0,50 saída por milhão de tokens no Ultramarine, contra US$ 50 por milhão de saída no Fable — daí a alegação de ~60x mais barato por tarefa.
  - Ceticismo obrigatório: todos os números são da própria empresa, sem teste independente na data do post (14/10/2026); API paga já funcionava, modelo para baixar era promessa do CEO para 2 semanas.
  - Decisão prática: modelo barato e “bom o bastante” pode vencer em volume de tarefas de escritório, mas valide no seu conjunto de tarefas antes de trocar o modelo padrão.

## @dailydoseofds_ — RAG-Anything: RAG multimodal com grafo de conhecimento
- Fonte: https://www.instagram.com/p/DegUW7YG_O1/
- Ensinamentos:
  - Problema: documentos modernos misturam texto, imagens, tabelas, equações, gráficos e multimídia; RAG ingênuo só de texto não dá conta.
  - Ferramenta: **RAG-Anything**, sistema RAG multimodal open source orientado a grafo, construído sobre o **LightRAG** (mesma equipe), licença MIT, Python 3.10, versão citada v1.2.6 no PyPI e paper no arXiv (2410.05779).
  - Pipeline em 4 estágios: 1) parsing do documento separando modalidades; 2) entendimento e análise do conteúdo; 3) construção do índice como grafo de conhecimento multimodal (entidades + banco vetorial); 4) recuperação ciente da modalidade (modality-aware retrieval) para responder à consulta.
  - Quando usar: base documental rica em tabela/figura/equação em que a resposta depende dessas modalidades, não só do texto corrido.
  - Antes de adotar: avalie custo de parsing/indexação e qualidade de recuperação nos seus documentos; o post é apresentação do projeto, sem benchmark comparativo no material.

## @matheusgomes — VoiceStudio: voz open source como alternativa ao ElevenLabs
- Fonte: https://www.instagram.com/reel/Def5zUHsMkv/
- Ensinamentos:
  - Ferramenta: **VoiceStudio**, projeto open source de clonagem de voz, design de voz, dublagem de vídeo, ditado, transcrição e criação de audiobook, com suporte alegado a 646 idiomas.
  - Posicionamento: alternativa gratuita a serviços pagos de voz como o ElevenLabs; o post o apresenta como “engenharia reversa” de produto equivalente e cita #1 do dia no GitHub Trending (alegação do post).
  - Execução local multiplataforma: roda em Apple Silicon, Windows com GPU e Windows só com CPU — escolha o hardware pelo tempo de renderização aceitável.
  - Uso prático: gerar narração/dublagem localmente evita custo por caractere e mantém o áudio sob seu controle; valide qualidade, latência e licença das vozes clonadas antes de uso comercial.
  - Cuidado: clonagem de voz de terceiros exige consentimento; o post não trata de direitos de voz/imagem.

## @fabianocarvalhojr — AgentCraft: time de agentes com isolamento, visibilidade e aprovação
- Fonte: https://www.instagram.com/reel/DefhQBWjfYE/
- Ensinamentos:
  - Ferramenta: **AgentCraft**, projeto aberto e gratuito (MIT) que roda um time de agentes do Claude dentro de um estúdio no Minecraft; requisitos citados: Windows 10/11, macOS ou Linux, Java 25, Node 22+, git, Minecraft Java Edition e chave de API do Claude para os agentes reais.
  - Fluxo: você digita um objetivo; o agente líder (Marlow) transforma em plano e prende tarefas com dependências numa parede de tarefas, com o plano numa biblioteca compartilhada; cada trabalhador pega uma tarefa.
  - **Isolamento:** cada agente programa na própria cópia/worktree do projeto, sem pisar no trabalho do outro.
  - **Visibilidade:** cada mesa tem luz de status e monitor transmitindo log ao vivo (tool calls, testes, diffs), para ver de longe quem trabalha, quem travou e quem espera você.
  - **Escalação humana:** quando um agente precisa de decisão, toca um sino e ele vem até você; responda e ele retoma. Mencionar agente específico com `@nome` e completar com Tab.
  - **Aprovação antes de entrar:** tela de revisão de código com lista de arquivos, diffs, resumo do trabalhador e notas do revisor; nada entra no projeto sem você aprovar/mergear.
  - Custo citado: modo simulado sem gastar nada; com API, o autor mediu ~R$ 30 para 3 objetivos pequenos no time mais barato (alegação do post).
  - As 3 regras que transferem para qualquer time de agentes, com ou sem Minecraft: cada um no seu pedaço (isolamento), todo mundo vê quem travou (status visível) e um dono aprova o que vai para o ar (gate humano).

## @soupedrolaterza — Block Blast!: ML para precificar o jogador e modular dificuldade/anúncios
- Fonte: https://www.instagram.com/reel/DefHUpXSDw_/
- Ensinamentos:
  - Padrão de monetização descrito (alegação do post, baseada em suposta engenharia reversa com telas simuladas — não verificada): um modelo de regressão XGBoost roda no app e estima quanto cada jogador vale em receita de anúncios a partir de sinais como modelo do aparelho, país, nº de anúncios premiados já assistidos, receita máxima já gerada e configurações (música/vibração).
  - A dificuldade vira variável de negócio: dependendo do valor previsto do jogador, o jogo facilita ou dificulta a partida — o objetivo não é só retenção, é sincronizar o momento de frustração com um anúncio premiado de eCPM alto pronto para exibir.
  - "Traits" citadas como alegação do post: `MultiCleanBoostThenKillTrait` (facilita para o jogador sentir que está indo bem e depois endurece), `RewardHighValueAdHarvestTrait` (lê o histórico de anúncios e ajuda jogador de alto valor a bater recorde) e um "algoritmo da morte" que, após novo recorde e com anúncio pronto, gera tabuleiro sem saída.
  - Loop de conversão: perder → tela "sem espaço, continuar?" → assistir anúncio de ~30 s → continuar de onde parou, com bônus de pontos (citado +10%) como incentivo.
  - Números citados no post (alegação): US$ 127 milhões de receita de anúncios de jan–mai/2026, acima de Candy Crush Saga (US$ 81,1 mi) no ranking mostrado.
  - Lição transferível para produtos: instrumente sinais de valor do usuário, preveja valor esperado e acople gatilhos de monetização a momentos de alta intenção — mas trate manipulação de dificuldade para forçar anúncio como anti-padrão ético/de confiança: se for usar personalização, seja transparente e não crie fracasso artificial.
  - Anti-padrão de leitura: não tome nomes de classes/telas simuladas em vídeo como prova de como um app de terceiro funciona; para afirmar, é preciso evidência reproduzível.

## @pedrohtmallet — PersonaPlex (NVIDIA): voz full-duplex open source
- Fonte: https://www.instagram.com/reel/DeZgXq8xftL/
- Ensinamentos:
  - PersonaPlex é um modelo conversacional speech-to-speech em tempo real, full-duplex: ouve e fala ao mesmo tempo, sem esperar o usuário terminar de falar — ataca a maior fricção de IA de voz, que é a conversa em turnos rígidos com latência.
  - Arquitetura de "fluxo duplo" processa entrada e gera resposta simultaneamente; baseado na arquitetura/pesos do Moshi, treinado com conversas sintéticas e reais.
  - Controle de persona em duas vias: prompt de texto define papel/comportamento e condicionamento por áudio define a voz; a persona se mantém consistente ao longo da conversa.
  - Demonstração citada: conversa natural com piadas, risadas e interrupções, com waveforms de usuário e modelo lado a lado.
  - Alegação do post: código aberto e gratuito (README com licença MIT exibido no vídeo) — conferir licença, pesos e requisitos de hardware no repositório antes de adotar.
  - Uso prático: candidato para agentes de voz, atendimento e copilotos falados quando naturalidade e baixa latência importam mais que um pipeline clássico STT → LLM → TTS em turnos.

## @fabianocarvalhojr — Diretório de APIs de LLM gratuitas (Awesome Free LLM APIs)
- Fonte: https://www.instagram.com/p/DeXvaBxCAjh/
- Ensinamentos:
  - Existe um diretório aberto (`open-free-llm-api/awesome-freellm-apis` no GitHub) que agrega APIs de LLM com plano gratuito: a legenda fala em 500+ modelos de 30 provedores, ~300 grátis; os slides falam em 452+ APIs de 31 provedores — trate os números como alegação do post e confira a lista atual.
  - Provedores citados: NVIDIA NIM, Google Gemini, Groq, Cloudflare, OpenRouter, Mistral, Cohere e Hugging Face, cobrindo texto, imagem, áudio e embeddings.
  - Cada entrada traz URL base e ID do modelo, com configuração pronta para colar (JSON/Python) em ferramentas como Aider, Cursor, Claude Code, Codex ou no próprio código.
  - Em vários provedores a chave gratuita sai só com e-mail, sem cartão.
  - O guia citado inclui o limite real de cada plano gratuito e código Python de teste — use os limites para desenhar fallback: quando um provedor estoura a cota, troque para outro.
  - Ressalvas do próprio post: são planos gratuitos reais, com limites de uso; servem melhor para uso pessoal/prototipação. Lista sob licença MIT e, segundo o post, atualizada diariamente.
  - Anti-padrão: não construa produto crítico sobre cota gratuita sem plano B (rate limit, mudança de termos, privacidade dos dados enviados a terceiros).

## @_eduardojcruz — Dar "olhos de YouTube" ao Claude Code (/watch + Gemini + agentes)
- Fonte: https://www.instagram.com/reel/DeW_dCiuo-w/
- Ensinamentos:
  - Ideia central: em vez de explicar tudo do zero para o agente, faça ele aprender assistindo quem já sabe fazer — vídeos do YouTube como fonte de habilidades.
  - Sistema 1 — assistir: repositório `bradautomates/claude-video` no GitHub, com skills que baixam o vídeo e extraem frames com marcação de tempo e a transcrição; comando citado: `/watch`.
  - Sistema 2 — entender: chave de API do Gemini (`GEMINI_API_KEY`), porque o Gemini entende YouTube nativamente e ajuda na transcrição/compreensão do conteúdo.
  - Sistema 3 — agir: um framework de agentes transforma o material extraído em agentes especializados (exemplos citados: editor de vídeo, social media, especialista de marketing).
  - Atalho de instalação citado: compartilhar o próprio vídeo/tutorial com o Claude Code para ele montar o setup.
  - Alegações do post ("quase todas as habilidades da vida real", "ferramentas de graça") são marketing: qualidade depende do vídeo-fonte, da transcrição e dos limites/custos das APIs; valide o que o agente aprendeu antes de pôr em produção.
  - Cuidados: respeite direitos autorais/termos ao baixar e reutilizar conteúdo de terceiros; guarde a chave de API fora do código versionado.

## @vendedorglobal — LongCat-Video: avatar open source como alternativa ao HeyGen
- Fonte: https://www.instagram.com/p/DeRy-skjU0y/
- Ensinamentos:
  - Ferramenta citada: LongCat-Video, modelo open source de avatar falante posicionado como rival gratuito do HeyGen.
  - Alegações do post (promocional, sem demonstração técnica nem requisitos): sincronização labial "perfeita", expressões/movimentos realistas, custo zero sem créditos nem limites mensais, execução local ou na nuvem e instalação a partir do GitHub.
  - Lição acionável: para avatar/vídeo falante, avalie a opção open source local antes de assinar SaaS — mas verifique você mesmo licença, qualidade de lip-sync no seu idioma, hardware necessário (GPU/VRAM), tempo de renderização e consentimento de imagem/voz de quem aparece.
  - Anti-padrão: não adote por promessa de "realismo extremo/custo zero"; open source troca mensalidade por instalação, máquina e manutenção.

## @theaiautomationsociety — Decisions API da OpenAI: modelo que só decide ("pick, don't write")
- Fonte: https://www.instagram.com/p/DePDUyAAdtY/
- Ensinamentos:
  - Conceito: em vez de gerar texto livre, o modelo recebe entrada (texto ou imagem), uma pergunta e respostas possíveis definidas por você, e apenas escolhe a opção — decisão estruturada em vez de geração.
  - Alegação do post: quase 10× mais rápido que o caminho generativo, mantendo compreensão de imagem e segurança; lançamento citado em 6/out/2026.
  - Caso de uso demonstrado: inspeção visual em linha de produção (Roboflow, sistema "LUNA SEES") classificando ovos em limpo/sujo/rachado com escores de confiança e contadores; custo citado de 3 centavos de dólar por 1.000 fotos.
  - Outro demo citado: robô "Lavender" lê a câmera e decide para onde olhar (controle vs. maçã) — decisão como primitiva para agentes físicos/robótica.
  - Estratégia de custo em duas fases: use a API cara/inteligente para coletar e rotular dados, depois treine um classificador próprio mais barato para o volume.
  - Dica de prompting citada: formule a decisão como pergunta sim/não para reduzir excesso de confiança do modelo.
  - Quando usar: classificação, triagem, roteamento e inspeção onde a saída é um conjunto fechado de opções — não pague geração de texto onde basta escolher.

## @fullstackparody — Colibri: MoE gigante rodando local via streaming de experts do disco
- Fonte: https://www.instagram.com/p/DeHET6Djdww/
- Ensinamentos:
  - Colibri (`JustVugg/colibri`) é um motor de inferência em C puro, zero dependências, Apache-2.0, para rodar modelos Mixture-of-Experts (MoE) enormes localmente, inclusive só em CPU.
  - O truque: tratar disco + RAM + VRAM como um único pool de memória e fazer streaming apenas dos experts roteados para cada token — o modelo inteiro nunca precisa caber na memória, porque num MoE só uma fração dos parâmetros é ativada por token.
  - Alcance citado (alegação do post): de 35B até modelos de 744B (ex.: GLM-5.2) e até 2,8 trilhões de parâmetros (Kimi K3), nove famílias (GLM, DeepSeek, Qwen, Kimi etc.); 37k+ estrelas no GitHub na época do post.
  - Setup citado: clonar do GitHub, compilar com gcc/clang + OpenMP e rodar `./coli chat` no terminal.
  - Gargalo prático a avaliar: velocidade do SSD (exemplo mostrado: Samsung 990 PRO) e largura de banda de memória determinam tokens/s; "rodar" não significa "rodar rápido" — meça latência no seu hardware antes de contar com isso para uso interativo.

## @fabianocarvalhojr — Radar de ações da B3 com Claude: volume + atenção, nota 0–100
- Fonte: https://www.instagram.com/p/DeDdpUMggcl/
- Ensinamentos:
  - Arquitetura do sistema descrito: ler o arquivo oficial de cotações da B3 (dados gratuitos), detectar volume fora do normal, medir atenção (notícias, buscas, conversa social) e montar lista diária ordenada pelos sinais mais fortes, rodando sozinho todo dia útil.
  - Saída: nota de "sinal antecipado" de 0 a 100 combinando volume, momento e atenção (exemplo: 82/100), com fórmula aberta no guia citado e 7 prompts prontos para montar com o Claude passo a passo.
  - Fundamento citado: literatura acadêmica sobre volume e atenção como precursores de movimento — incluindo quando o sinal falha; estude os modos de falha antes de confiar.
  - Exemplo de gráfico no post (ação subindo 34,8% após o sinal) é ilustrativo/alegação de marketing, não evidência de retorno; sem backtest com custos, slippage e viés de sobrevivência, não há conclusão.
  - Limite regulatório explicitado no post: é ferramenta de estudo/pesquisa, não recomendação de compra; análise e recomendação de investimento são atividades reguladas pela CVM. Não apresente saída de scanner como recomendação.

## @obrunookamoto — 5 repositórios open source de mídia/voz (alternativas locais a SaaS)
- Fonte: https://www.instagram.com/reel/DblQwPnBpWw/
- Ensinamentos:
  - Duix-Avatar: avatar digital falante open source, gera vídeo localmente/offline — alternativa ao HeyGen.
  - Wan 2.1 (Alibaba): modelo aberto de geração de vídeo a partir de texto ou imagem, roda na própria GPU — cobre parte do que o Runway faz, incluindo movimentos complexos.
  - OmniVoice Studio: clonagem de voz, dublagem e fala→texto rodando na máquina — alternativa local ao ElevenLabs.
  - ComfyUI: interface visual de nós para montar fluxos de geração de imagem, vídeo, 3D e áudio com controle fino — motor de criação para quem quer compor pipelines, não só prompt único.
  - Handy: ditado por voz no desktop via atalho, texto cai direto no app em uso, offline com Whisper — alternativa gratuita ao Wispr Flow.
  - Princípio citado, o mais importante do post: open source não é custo zero — troca mensalidade por instalação, hardware e manutenção. Ferramenta fechada compra conveniência; open source compra controle (e privacidade/offline).
  - Critério de adoção: some custo de GPU/tempo de setup e compare com a assinatura que você realmente usa; para uso ocasional, SaaS pode sair mais barato.

## @fabianocarvalhojr — Mimic: capturar tráfego de app e gerar cliente Python com Claude
- Fonte: https://www.instagram.com/reel/DeUeAmbDOMH/
- Ensinamentos:
  - Mimic (`littledy/mimic`, MIT; estrelas citadas: 700+ em poucos dias no vídeo, 2.526 na legenda) observa o que um app conversa com o servidor e gera uma biblioteca Python pronta para chamar as mesmas funções.
  - Pipeline em 3 etapas: (1) capturar o tráfego com proxy no meio (`mimic record`); (2) separar a autenticação que se repete em toda chamada; (3) gerar o cliente a partir dos endpoints capturados (`mimic gen <host>` → ex.: `hinge_client.py`), com o Claude analisando as requisições.
  - Uso legítimo: documentar API interna nunca escrita do seu próprio sistema e integrar ferramentas suas.
  - Risco jurídico/ToS explicitado: em sistema de terceiro, os termos de uso costumam proibir acesso automatizado desse tipo — "qualquer app vira seu código" é alegação de marketing, não permissão.
  - Risco de segurança crítico: a credencial/token capturado é o seu acesso real e vai embutido no código gerado — faça varredura de credenciais, mova segredos para variáveis de ambiente/cofre e nunca versione ou compartilhe o cliente gerado sem limpar.
  - Limites citados no material: há casos que a captura não pega (ex.: fluxos que não passam pelo proxy ou proteções adicionais) — valide cobertura antes de depender do cliente gerado.

## @nikolassfaria — Repositório de cases/prompts de vídeo com Claude Opus 5.5
- Fonte: https://www.instagram.com/reel/DeUBAsohmEr/
- Ensinamentos:
  - Recurso citado: repositório público `awesome-opus5-5-videos` que reúne exemplos de vídeos gerados com Claude Opus 5.5 + skills, com os prompts usados; também é mostrada a plataforma Skillry.
  - Método: não partir do zero — estudar cases que já funcionaram, copiar/adaptar o prompt e iterar a partir dele (biblioteca de prompts como ponto de partida, não como produto final).
  - Alegações do post ("o Claude faz vídeos incríveis agora") são promocionais e dependem das skills/ferramentas acopladas, não só do modelo; reproduza um case e meça qualidade/custo antes de prometer resultado a cliente.
  - Cuidado: prompt de terceiro pode carregar estilo/identidade de outra marca ou conteúdo protegido; adapte e verifique direitos antes de uso comercial.

## @gabrieltomaz.ia — security-audit-skill da Cloudflare: auditoria de segurança com agentes
- Fonte: https://www.instagram.com/reel/DeSqOS0IALy/
- Ensinamentos:
  - Ferramenta: `cloudflare/security-audit-skill` no GitHub, gratuita, licença MIT (26,9k estrelas citadas), feita para auditar apps construídos com IA, instalável no Claude Code; o custo de uso sai do seu plano do Claude.
  - Arquitetura em 3 fases: (1) mapear o app inteiro (gera algo como `architecture.md`); (2) soltar vários agentes caçando falhas em login, banco de dados, APIs e até na IA do próprio app (prompt injection, ex.: tentar fazer o app "esquecer as regras"); (3) cada achado passa por um agente verificador separado cuja única função é tentar provar que é alarme falso.
  - Saída: relatório (`REPORT.md`/laudo) só com o que sobreviveu à verificação, com o conserto sugerido para cada falha.
  - Origem/números citados (alegação do post, de blog da Cloudflare de 18/06/2026): o sistema interno que nasceu dessa ferramenta teria gerado 13.841 achados em 145 repositórios, 7.245 para consertar.
  - Padrão transferível para qualquer auditoria com agentes: separar quem encontra de quem verifica, com verificador adversarial, reduz falso positivo que consome tempo de correção.
  - Limite explicitado: use só no seu próprio código; não aponte agentes de ataque para sistema de terceiro sem autorização.

## @felipetambara.ia — Skill que encontra e instala outras skills (diretório de skills)
- Fonte: https://www.instagram.com/reel/DeP5nEBCCh0/
- Ensinamentos:
  - Conceito: uma "meta-skill" para Claude, atribuída a um engenheiro da Vercel, que mantém um diretório/banco de skills; você descreve o que quer fazer (vídeo, foto, música, documento, app) e ela varre o catálogo, escolhe as skills mais adequadas para aquele momento, baixa e instala no seu setup automaticamente.
  - Alegação do post: mais de 3 milhões de instalações — número promocional, não verificado no vídeo; o post não mostra nome do repositório, critérios de ranking nem como auditar o que foi instalado.
  - Lição acionável: descoberta de skills por tarefa resolve o problema de não saber o que existe; mas instalação automática de código/instruções de terceiros exige revisão — confira origem, conteúdo da skill e permissões antes de deixar ela rodar no seu ambiente, e fixe versões para reprodutibilidade.
  - Anti-padrão: acumular skills instaladas sem curadoria; cada skill adicionada é superfície de comportamento (e de risco) no agente.

## @99hud — Programa Claude Startups da Anthropic
- Fonte: https://www.instagram.com/reel/DeO4qP0gfrB/
- Ensinamentos:
  - Alegação do post: o programa **Claude Startups** (claude.com/programs/startups) dá 1 ano de Claude Team grátis para até 5 pessoas do time, US$ 1.000 em créditos de API para embutir o Claude no SaaS e office hours quinzenais de 45 min com o time de IA aplicada da Anthropic.
  - Alegação do post: inclui até US$ 45 mil em ofertas de parceiros — ElevenLabs (12 meses grátis + 33M de caracteres), ClickHouse (US$ 5 mil em créditos), Hex (6 meses de Enterprise), Granola (3 meses de Business), Gamma (25% no 1º ano) e Firecrawl (2,5x créditos por 1 ano).
  - Critério citado: empresa com menos de 5 anos; não precisa ter investidor (sem investidor, pré-seed ou com rodada entram). Se o investidor for parceiro da Anthropic, os créditos de API podem chegar a US$ 100 mil (alegação do post).
  - Alegação do post: a maioria recebe resposta em minutos após aplicar.
  - Lição prática: antes de pagar plano de time/API, verifique programas de startup dos provedores de modelo e empilhe os créditos de parceiros que a empresa já usa; confirme elegibilidade e valores vigentes na página oficial, pois condições de programa mudam.

## @gabrielventurads — Skill Replica: clonar app com 11 sub-skills
- Fonte: https://www.instagram.com/reel/DeOwkjDJBnt/
- Ensinamentos:
  - A skill **Replica** para Claude (GitHub: jakeschincariol/replica-skill, grátis, licença MIT segundo o post) decompõe a reconstrução de um app em **11 sub-skills especializadas**: engenheiro reverso, arquiteto, designer, construtor, back-end, testador, corretor, empreendedor, designer de marca, lançamento e deploy.
  - Padrão reutilizável: em vez de um agente genérico fazendo tudo, divida o trabalho em papéis com responsabilidade única e ordem de pipeline — analisar o original → arquitetar → desenhar → construir → testar/caçar bugs → corrigir → lançar/deploy.
  - A sub-skill "empreendedora" pesquisa reclamações e pedidos dos usuários do app original (ex.: trava, lento, anúncios; falta modo escuro, exportar PDF, atalhos) e incorpora as melhorias na reconstrução — ou seja, use feedback público do concorrente como backlog priorizado.
  - Alegação do post: instalação com uma linha no Claude e resultado como "clone perfeito" — trate como marketing; reconstrução automática não garante paridade funcional.
  - Anti-padrão/alerta: clonar app de terceiros para deixar de pagar assinatura levanta problemas de propriedade intelectual, marca e termos de uso. O uso defensável é reimplementar funcionalidades genéricas com código e identidade próprios, sem copiar assets, textos ou marca alheios.

## @fabianocarvalhojr — Jev: compactação de contexto por corte, não resumo
- Fonte: https://www.instagram.com/reel/DeNEKIOATeZ/
- Ensinamentos:
  - Problema do `/compact` nativo (Claude Code/Codex): resumir a conversa apaga justamente caminho de arquivo, erro exato e detalhe dito uma vez — resumo é perda de informação.
  - Alternativa citada: plugin **fast-jev-compaction** (de Tamara Tran), que troca o resumo por um **corte**: o modelo Jev, da TypeSafe, avalia chamada de ferramenta por chamada e decide o que ainda serve. O que fica, fica palavra por palavra (prompts, detalhes, planos); o que sai é leitura de arquivo, busca e log que já cumpriram o papel.
  - Instalação mostrada: `claude plugin install fast-jev-compaction@fast-jev-compaction`.
  - Dois ajustes importam: (1) o momento do corte, como percentual da janela — o autor usa agressivo, 25–35% (`compactAtPercent 25`); (2) quanto manter — o padrão citado de 0,5 apaga quase tudo, comece em **0,2**.
  - Alegação do post: sessão de quase 1 milhão de tokens caiu para 86 mil em cerca de 1 segundo; a ideia é esticar a "zona inteligente" do contexto (~250 mil tokens) por muito mais turnos antes de precisar de terminal/chat novo ou `/clear`.
  - Custos e privacidade citados: cada compactação custa centavos de dólar e o texto da sessão passa pelo servidor da TypeSafe, nos EUA — pese isso antes de usar em código sensível.
  - Antes de confiar: teste se nada importante sumiu após a compactação (ex.: conferir restrições e planos ditos no início da sessão).

## @fabianocarvalhojr — "Cérebro da empresa": orquestrador, memória em camadas e conectores
- Fonte: https://www.instagram.com/p/DeA40PFCD3r/
- Ensinamentos:
  - Arquitetura proposta em 4 peças: **orquestrador** (Jev, modelo rápido de decisão), **memória da empresa** em camadas, **ferramentas** via conectores (Composio para apps internos; Treg para dados externos) e **interface** (Jarvis).
  - Roteamento de modelo: o orquestrador manda pedido simples para o modelo barato e reserva modelo caro para o que exige — alegação do post: com 100 pedidos/dia, a parte de modelos fica perto de R$ 216/mês com roteador.
  - Memória em camadas: dados de origem → RAG → CAG → grafo, lembrando pessoas, projetos e documentos; o orquestrador escolhe a fonte de contexto mais barata que resolve (RAG, CAG ou grafo).
  - Conectores com **aprovação antes de cada ação** em ferramentas como Gmail, Slack, Notion, Calendar e CRM (HubSpot citado) — agente age, mas humano aprova a escrita/envio.
  - Fluxo em 6 passos: perguntar → classificar → buscar → selecionar ferramentas → agir/responder → registrar.
  - "Worktrees" por função: frentes separadas para vendas, suporte, operações, trading e pesquisa, em vez de um agente único para tudo.
  - Por onde empresa pequena começa (segundo o post): um Projeto do Claude por área, montado em cerca de uma semana, antes de construir a arquitetura completa.
  - Anti-padrão: comprar "mais um chatbot" sem roteamento, memória persistente e ação nas ferramentas — o valor está no sistema, não na janela de chat.

## @sahni.ai — Jev + Claude: time de 37 agentes especializados
- Fonte: https://www.instagram.com/reel/Dd_r0IOjx6o/
- Ensinamentos:
  - Padrão defendido: parar de promptar o Claude uma tarefa por vez (você vira o gargalo entre ferramentas e tarefas) e montar agentes especializados que **passam o trabalho entre si** — um rascunha, outro revisa, outro publica/entrega.
  - Alegação de marketing do post: "Jev ligado ao Claude sobe 37 agentes especializados que coordenam de verdade e rodam uma empresa inteira enquanto você dorme" — o post não mostra setup, papéis, custos nem limites; trate o número e a autonomia como alegação não demonstrada.
  - Lição aproveitável: desenhe o handoff entre agentes (quem entrega o quê para quem, com qual critério de revisão) e instale como sistema reutilizável, em vez de prompts avulsos; sem esse desenho, "37 agentes" é só um painel bonito.
  - Anti-padrão: automatizar sem supervisão tarefas com consequência externa (envio, cobrança, publicação) só porque o sistema "roda sozinho".

## @maxcarrau.ia — MiroFish: testar post/preço/anúncio com clientes simulados
- Fonte: https://www.instagram.com/reel/Ddzf_U-FElI/
- Ensinamentos:
  - **MiroFish** é apresentado como motor open source de "inteligência de enxame" (swarm): você entrega o que vai lançar (post, preço novo, anúncio) e ele cria alguns milhares de pessoas simuladas, cada uma com emprego, humor e motivo para se importar.
  - As personas reagem e discutem entre si rodada após rodada (opiniões mudam na discussão) e o resultado é um relatório de como aquilo foi recebido.
  - Dá para interrogar uma persona específica sobre por que ela odiou — use isso para achar objeções e reformular antes do lançamento real.
  - Alegações do post: feito por um estudante de 20 anos em ~10 dias, ~72–74 mil estrelas no GitHub, nº 1 no GitHub em um dia e US$ 4 milhões investidos em 24 horas — números de marketing, não verificados no post.
  - Uso correto: simulação serve para gerar hipóteses e objeções baratas antes de gastar com audiência real; não substitui teste A/B nem validação com clientes de verdade, porque persona simulada pode só ecoar o viés do modelo.

## @felipetambara.ia — Skill Brag: vídeo de lançamento a partir do código
- Fonte: https://www.instagram.com/reel/DdzOZuDgfIf/
- Ensinamentos:
  - **Brag** (Latent Spaces) é uma skill do Claude Code que transforma o projeto em vídeo curto de lançamento (~20 segundos, com música, movimento e texto).
  - Instalação mostrada: `/plugin marketplace add latent-spaces/brag` e `/plugin install brag@brag` (skill em `~/.agents/skills/brag`).
  - Uso: dentro da pasta do projeto, rode `/brag`; ela roda com HyperFrames direto do terminal, lê o código de verdade, escolhe o que vale mostrar e renderiza o vídeo promocional.
  - Alegação do post: de 5 a 10 minutos depois o vídeo está pronto para postar.
  - Padrão reutilizável: gerar material de divulgação a partir do próprio repositório (código como fonte da verdade do que o produto faz), em vez de escrever roteiro de marketing do zero — revise se o que a skill escolheu mostrar corresponde ao que o produto realmente entrega.

## @maxcarrau.ia — Resumo da semana: 6 lançamentos open source de IA
- Fonte: https://www.instagram.com/reel/Ddw7MwpDU5O/
- Ensinamentos:
  - **OpenViking**: banco de contexto open source para agentes — um lugar só para guardar conhecimento, memórias do usuário e experiências reaproveitáveis, atacando o problema de memória do agente.
  - **ARTEMIS** (Google, código aberto segundo o post): agente que faz tarefas no celular Android a partir de um prompt; pluga via **MCP** no Codex, Claude Code e Antigravity e salva logs enquanto roda.
  - **Ternary Bonsai 2** (Prism ML): modelo de raciocínio de 27B parâmetros com contexto de 262 mil tokens; a compressão ternária o deixa pequeno o bastante para rodar na própria máquina, com código, matemática, uso de ferramentas e leitura de imagem (alegação do post).
  - **Pizza Bot** (AWS, código aberto segundo o post): "caixa de entrada/entrega" para agentes que rodam em segundo plano — continuam trabalhando depois que você sai da máquina e avisam quando terminam ou precisam de aprovação; funciona em Mac, Windows e Linux.
  - **GLM-5.3 FlashX** (Z.ai): alegação do post de 320B parâmetros, multimodal nativo, contexto de 1 milhão de tokens, ~200 tokens/segundo, grátis e privado rodando no próprio hardware — confira requisitos reais de hardware antes de acreditar no "roda na tua máquina".
  - **Unsloth Studio**: fine-tuning sem código de mais de 500 modelos abertos no Colab — escolher o modelo, subir os dados, apertar treinar, exportar e rodar localmente.
  - Leitura de conjunto: as frentes da semana foram memória de agente, agente no celular via MCP, modelo local comprimido, orquestração assíncrona com aprovação humana, modelo aberto grande e fine-tuning acessível — avalie cada um pelo gargalo que resolve no seu fluxo, não pelo hype.

## @felixhmohr — Latência decide: 38 ms contra 376 ms no mesmo modelo
- Fonte: https://www.instagram.com/reel/Ddl_kDsz6YR/
- Ensinamentos:
  - Experimento controlado: mesmo tabuleiro (Snake), mesma comida, mesmas decisões — a única variável foi a velocidade da resposta, 38 ms de um lado e 376 ms do outro.
  - Resultado citado: em 30 segundos, o lado rápido fez 782 movimentos e comeu 47; o lento fez 78 movimentos e comeu 4. Nenhum dos dois é "mais inteligente" — é o mesmo modelo decidindo; o que muda é **decisões por segundo**.
  - Contexto dos números: o lado rápido usa a latência publicada da Laya (38,4 ms, open source, local); o lento, Jev ao vivo via OpenRouter (376 ms) — alegações do post.
  - Lição para agentes: em tarefas com muitas decisões encadeadas (automação de UI, robótica, jogos, roteamento, classificação em massa), latência por decisão multiplica o resultado final tanto quanto qualidade do modelo. Meça decisões/segundo e custo por decisão, não só benchmark de inteligência.
  - Modelo local pequeno e rápido pode vencer API maior e lenta quando a tarefa é decidir muitas vezes coisas simples; reserve o modelo lento/caro para as decisões que realmente exigem raciocínio.

## @brunobracaioli — Obsidian x AI Brain: memória para humanos x memória para IAs
- Fonte: https://www.instagram.com/p/Ddl2cpoEWep/
- Ensinamentos:
  - Distinção central: Obsidian organiza conhecimento **humano** (notas em Markdown, links, backlinks, base pessoal); ele não é banco vetorial, RAG nem memória compartilhada entre IAs.
  - Problema que a memória externa resolve: você trabalha horas com uma IA, ela entende projeto e decisões; ao abrir outra conversa, trocar de modelo/conta ou bater no limite do plano, precisa reconstruir o contexto.
  - Arquitetura citada do **AI Brain** (AISAC): banco vetorial + embeddings (recuperação por significado), busca híbrida (semântica + lexical), RAG sob demanda (só o contexto relevante entra no prompt, economizando contexto) e acesso via **MCP**, para diferentes IAs lerem a mesma memória.
  - Alegação do post: dá para atingir o limite numa conta/modelo e continuar em outra (ChatGPT, Claude, Codex ou outro cliente compatível com MCP) mantendo a mesma camada de memória.
  - Padrão reutilizável, independente do produto: separe a camada de memória do modelo/cliente — memória persistente externa, recuperada sob demanda via protocolo padrão (MCP), em vez de depender do histórico de uma conversa só.
  - Cuidado: memória compartilhada entre contas/ferramentas também compartilha o que você talvez não queira; defina o que entra na memória e quem pode ler antes de conectar tudo.

## @aiupdates.hub — Jev: assistente de voz que age antes de você terminar a frase
- Fonte: https://www.instagram.com/reel/DdkX_7KxKUl/
- Ensinamentos:
  - Demo de Andy Gao: assistente de voz para Mac usando **Jev** (TypeSafe AI, lançado em 15 de setembro segundo o post) que começa a executar enquanto o usuário ainda fala — ao ouvir "open the notes app and create…", o app já abre antes do fim da frase.
  - O Jev não é chatbot gerador de texto longo: é um modelo de **decisões rápidas** que permite a outro software agir em fração de segundo. Na demo, ele decide qual app abrir; quem enxerga a tela e controla teclado/mouse é o código do desenvolvedor em volta.
  - Arquitetura reutilizável: modelo rápido de decisão/roteamento na frente + executores determinísticos atrás (abrir app, criar nota, buscar no navegador, abrir site, tirar foto no Photo Booth foram as ações demonstradas).
  - Processar intenção parcial (streaming) em vez de esperar o comando completo corta a latência percebida — mas exige cuidado: agir antes da frase terminar pode executar a ação errada se o usuário mudar de ideia no meio; para ações destrutivas ou irreversíveis, espere a confirmação completa.

## @fabianocarvalhojr — 7 ferramentas open source de gigantes e o serviço vendável de cada uma
- Fonte: https://www.instagram.com/p/DdkPL6HiPKo/
- Ensinamentos:
  - Tese do post: em sete meses, OpenAI, X, NVIDIA, Anthropic, Cloudflare, Tencent e Alibaba publicaram no GitHub ferramentas que antes eram produto pago; o que muda é o custo de começar. Alegação do post: seis das sete são licença aberta de verdade — confira a licença de cada repositório antes de montar produto em cima.
  - **Symphony** (OpenAI): gerenciador de agentes — tarefas num quadro, agentes movem até o pronto, humano só revisa no fim. Serviço sugerido: mensalidade de construção para startup.
  - **Algoritmo "Pra Você" do X** aberto: montar estratégia de postagem sobre o ranqueamento real em vez de achismo; serviço sugerido: vender para marcas.
  - **Modelo de voz da NVIDIA** que escuta enquanto fala (some a pausa robótica): serviço sugerido, recepcionista telefônica que soa humana.
  - **Repositório de finanças da Anthropic**: um "time de finanças" de agentes — montar apresentação de investimento, filtrar cliente novo, fechar o mês — para empresa pequena sem analista.
  - **Área de trabalho com IA da Cloudflare**: o time pede uma ferramenta e os agentes constroem, com banco isolado e controle de acesso (ex.: helpdesk que classifica tickets); serviço sugerido: montar uma para o time do cliente.
  - **Gerador foto→3D da Tencent**: transforma foto em modelo 3D em segundos, pronto para jogo ou impressão; serviço sugerido: visão 3D de produto para loja online.
  - **Qwen (Alibaba) de voz**: cria voz nova a partir de texto ou clona de clipe curto, em 10 idiomas com português incluído; serviço sugerido: locução para anúncio e vídeo.
  - Método reutilizável: para cada ferramenta aberta nova, mapeie (1) licença, (2) quem paga pelo resultado, (3) o serviço empacotado — a oportunidade está no serviço, não em revender a ferramenta.

## @pedrohtmallet — Compactação instantânea com Jev: de 1M para 86 mil tokens
- Fonte: https://www.instagram.com/reel/Dde7StMxbmM/
- Ensinamentos:
  - Caso viral no X (Tamara Tran): em vez de compactar contexto com prompt de sumarização, usar o Jev para pontuar cada chamada de ferramenta e descartar o irrelevante — compactação "instantânea".
  - Alegação citada de terceiros no post: sessão do Claude reduzida de 1 milhão para 86 mil tokens em ~1 segundo com o plugin, com economia de tokens e menor tempo de resposta mantendo a eficiência.
  - O repositório **fast-jev-compaction** (licença MIT, também usável como biblioteca npm) nunca reescreve o texto do assistente: só apaga chamadas/resultados de ferramenta que não são mais necessários, mantendo o restante palavra por palavra — porque resumo perde caminho de arquivo, erro exato e comando que importam depois.
  - Lição de desenho de contexto: trate histórico de ferramenta (leituras, buscas, logs) como descartável e texto de decisão/plano/restrição como permanente; compactar é selecionar o que sai, não reescrever o que fica.
  - Confira os números na sua própria sessão antes de adotar: o ganho depende de quanto do contexto é ruído de ferramenta versus conversa.

## @fabianocarvalhojr — Higgsfield: estúdio aberto não é modelo aberto
- Fonte: https://www.instagram.com/p/DdacFaHiUue/
- Alegação do post: a Higgsfield (startup citada como avaliada em US$ 5,4 bilhões, com US$ 700 milhões de ARR) lançou API paga por requisição com 50+ modelos (ex.: Seedance, Kling 3.0, MiniMax H3) e preços até 50% menores que concorrentes como Fal/Replicate/OpenRouter/Runway; um membro do time teria oferecido US$ 50 mil por um concorrente construído com a API em 7 dias.
- O que foi aberto de fato, segundo a conferência do autor: só o estúdio/front-end em Next.js (repositório citado: `wide-trace/open-higgsfield`), com catálogo de 38 modelos (8 de imagem, 30 de vídeo), composer único e galeria — dá para clonar, rodar e modificar.
- Os modelos **não** foram abertos: a geração continua passando pela API paga, com a sua própria chave. Ao avaliar um "open source" de IA, separe casca/interface de modelo/pesos e de onde sai a conta por geração.
- Repositório público sem arquivo de licença não é repositório livre: na conferência do autor não havia licença, e sem licença escrita o padrão legal é "todos os direitos reservados", mesmo com o código visível. Confira a licença antes de construir produto em cima.
- Preço de API nova tende a subir depois que o público chega: valide a tabela pelo seu volume real, incluindo as gerações de teste que você descarta, não só pelo preço promocional de lançamento.
- Leitura estratégica do post: estúdio genérico virou commodity gratuita, então deixou de ser diferencial; o escasso é entender o fluxo de um nicho específico e construir para ele.

## @guilhermemorais.ia — 9 MCPs para conectar o Claude às suas ferramentas
- Fonte: https://www.instagram.com/p/DdWc0C9keL1/
- MCP (Model Context Protocol) é o padrão que permite ao modelo operar sistemas externos de verdade, em vez de só responder texto.
- Firecrawl MCP: ler/extrair dados de sites e concorrentes (pesquisa).
- Brave Search MCP: busca web e notícias em tempo real (tendências/atualidade).
- Stripe MCP: consultar saldo, faturas e assinaturas por conversa — e potencialmente agir sobre cobrança.
- Figma MCP: ler componentes/design tokens e construir a partir dos arquivos de design.
- Notion MCP: ler e escrever documentos e bases (gestão de projeto/conhecimento).
- Mem0 (OpenMemory) MCP: memória persistente entre sessões.
- Composio MCP: uma integração só para 250+ aplicativos (ex.: Gmail, Slack, Notion), em vez de conectar um a um.
- Playwright MCP: dirigir um navegador real — preencher formulários, testar fluxos.
- E2B MCP: executar código em sandbox isolado (análise sem tocar na sua máquina).
- Anti-padrão/custo oculto: MCP é encanamento — cada servidor pede chave de API, configuração e muitas vezes conta paga na ponta; some esse custo antes de adotar.
- Segurança: servidores que mexem em dinheiro (Stripe) ou em navegador logado (Playwright) devem começar só com permissão de leitura; libere ação depois, com escopo mínimo.

## @fabianocarvalhojr — 4 repositórios de agentes: escolha pela dor, não pela lista
- Fonte: https://www.instagram.com/reel/DdVRdWqiOdH/
- Alegação do post: os quatro somam 258 mil+ estrelas; três são MIT e um é AGPL.
- Graft (~7 mil estrelas, MIT, segundo o post): ataca custo de contexto — o agente relendo contexto que já tinha. Alegação de marketing "até 4x mais barato / 3x mais rápido" é o melhor caso isolado; o número de benchmark controlado citado é 42% de redução de tokens. Desconfie do número que circula e procure o benchmark.
- OpenMontage (~57 mil estrelas): produção de vídeo agêntica open source — o agente filma/monta, corta e exporta vídeo a partir de código. Licença AGPL: muda a conversa se você for revender como serviço (obrigações de copyleft em uso via rede).
- Codebase Memory MCP (~42 mil estrelas, MIT): indexa o repositório inteiro num grafo de conhecimento persistente (102 linguagens, consulta em menos de 1 ms, segundo o post), dando memória do projeto ao agente. Por ser protocolo aberto (MCP), funciona em várias ferramentas e não te prende a uma.
- Agency Agents (~151 mil estrelas): centenas de subagentes especialistas prontos numa pasta (232 subagentes em 16 domínios, segundo o post — engenharia, design, marketing, vendas, gestão etc.), instaláveis por um comando.
- Padrão comum: os quatro atacam limitação do **agente**, não do modelo — contexto, memória, especialização e saída (vídeo). É aí que está a evolução prática.
- Anti-padrão: instalar os quatro na mesma tarde. Se o problema some, você não sabe qual resolveu e reinstala tudo no próximo projeto. Instale um por vez, pelo problema que você tem hoje; se nenhum é a sua dor, nenhum é para você.

## @arthbaggio — 4 problemas estruturais das LLMs (Karpathy) e o arquivo de princípios
- Fonte: https://www.instagram.com/reel/DcUQ3ApBdbY/
- Problema 1 — executa sem contexto: o modelo começa a fazer antes de entender a tarefa, sem planejar alternativas nem pedir esclarecimento. Correção: instruir a pensar/entender o pedido e a natureza da tarefa antes de agir, e a perguntar quando houver ambiguidade relevante.
- Problema 2 — complica o simples: pede-se um processo simples e vêm 15 passos; pede-se documento enxuto e vêm 10 páginas. Correção: princípio explícito de simplicidade/menor solução que resolve.
- Problema 3 — não faz ajustes cirúrgicos: em documento/código com contexto grande, uma modificação pontual arrisca alterar um monte de coisa não pedida. Correção: regra de mudança mínima e localizada, sem refatorar o que não foi pedido.
- Problema 4 — sem critério interno de sucesso: sem objetivo específico, o modelo "trabalha por trabalho". Correção: definir critério de sucesso verificável para a tarefa e mandar o agente iterar até atingi-lo.
- Mecanismo proposto no post: um único arquivo de princípios (repositório inspirado no post de Andrej Karpathy sobre uso do Claude para programar) que o agente lê sozinho antes de cada tarefa — ou seja, codificar essas regras nas instruções persistentes do projeto/agente (ex.: arquivo de instruções do repositório), em vez de repetir no prompt toda vez. Alegação do post: instalação em menos de 2 minutos.

## @felipetambara.ia — Rodada de lançamentos: modelos locais, skills e contexto gigante
- Fonte: https://www.instagram.com/reel/Db5zs4EhwXQ/
- Alegações do post (resumo semanal, sem verificação independente): tratar números e rankings como alegação de marketing até conferir na fonte.
- Kimi K3 / `kimi-k3-in-c`: modelo open source de 2,78 trilhões de parâmetros rodando inferência em CPU com 8 GB de RAM, via motor de 176 KB em C99 puro que carrega experts sob demanda em vez de carregar tudo na memória. Lição: arquitetura MoE + carregamento seletivo de experts viabiliza modelo gigante em hardware comum; avalie pelo que fica residente, não só pelo total de parâmetros.
- Pocket TTS (Kyutai): modelo de voz pequeno (~100 milhões de parâmetros) rodando local em CPU, alegadamente 6x mais rápido que tempo real e instalável com um comando — TTS local dispensa API paga e latência de rede.
- Hermes Agent / Skills Hub (Nous Research): hub com alegadas 90 mil+ skills em 199 categorias (comunidade + Anthropic/OpenAI/NVIDIA), instaláveis dentro do agente. Lição: skills viraram ecossistema distribuível; curadoria e segurança importam mais que quantidade.
- Grok Imagine Image 2.0 (xAI): edição de imagem por região (mudar só um pedaço), remoção de fundo, até 5 imagens de referência e redimensionamento inteligente; alegação de #2 mundial em edição de imagem.
- Muse Code (Meta): agente de código orquestrado em worktrees paralelas, para os arquivos/repositórios não serem sobrescritos entre tarefas simultâneas. Lição de workflow: isole agentes paralelos em worktrees/branches separadas.
- Qwen 3.8-Max (Alibaba): alegados 2,4 trilhões de parâmetros com 95 bilhões ativos, 1 milhão de tokens de contexto e entendimento nativo de vídeo e imagem. Ao comparar modelos MoE, olhe parâmetros ativos por token e janela de contexto, não só o total.

## @newsai.in — SkillSpector: escanear skills de agente antes de instalar
- Fonte: https://www.instagram.com/reel/DZ6cGyDR4Ny/
- Alegação do post: a NVIDIA lançou o SkillSpector, scanner de segurança open source para skills de agentes de IA.
- Como funciona, segundo o post: analisa a skill em busca de comportamento arriscado, padrões suspeitos e vulnerabilidades potenciais antes da instalação, e devolve um score de risco de 0 a 100 classificado como seguro, cautela ou não instalar.
- Compatível com skills de Claude Code, Codex CLI e Gemini CLI.
- Princípio acionável: skill de agente roda com muita confiança por padrão (acesso a ferramentas, arquivos e comandos); trate skill de terceiro como código de terceiro — escaneie/revise antes de instalar, não depois. Segurança do agente é o gargalo conforme eles entram em fluxos reais.

## @fabianocarvalhojr — 7 repositórios open source que substituem ferramentas pagas
- Fonte: https://www.instagram.com/p/DcPV7ZemJk7/
- Critério do autor para separar economia real de ilusão: 4 dos 7 rodam 100% na sua máquina, sem chave paga (economia limpa); os outros 3 precisam de um modelo de IA por trás — local grátis ou pago por uso — e aí a conta depende dessa escolha. Antes de "cortar assinatura", classifique a alternativa nesses dois grupos.
- Duix-Avatar/HeyGem (~14,4 mil estrelas, segundo o post): avatar falante local, alternativa ao HeyGen.
- Presenton (~9,5 mil estrelas): gera apresentação a partir de uma linha e exporta para PowerPoint, alternativa ao Gamma (assinatura citada: ~R$ 100/mês).
- Meetily (Zackriya-Solutions, ~29 mil estrelas): transcrição e notas de reunião locais, alternativa ao Otter.ai (~R$ 85/mês citados) — privacidade como bônus por não mandar áudio para a nuvem.
- agenticSeek (Fosowl, ~26,8 mil estrelas): agente autônomo local, alternativa ao Manus.
- Vane (ItzCrazyKns, ~36,1 mil estrelas): busca web com IA, alternativa ao Perplexity.
- Harper (Automattic, ~14,4 mil estrelas): corretor gramatical offline, alternativa ao Grammarly.
- OpenCode (anomalyco, ~197 mil estrelas): agente de código no terminal, alternativa ao Cursor.
- Método de avaliação do post: conferir um a um se o repositório existe, se não está abandonado e as estrelas reais do dia — não confiar em lista requentada. Alegações de economia (R$ 60–100/mês por ferramenta) são do post; some custo de hardware/modelo local e manutenção própria.

## @brunoguzela — Checklist de 12 itens para construir sistema com IA sem virar bagunça
- Fonte: https://www.instagram.com/p/Db111hVkTig/
- PRD antes do código: documento de requisitos definindo o que será construído, para o agente não inventar escopo.
- Diagramas UML (classes e sequência) como mapa do sistema antes de gerar código.
- RBAC: matriz de permissões por papel (owner, admin, manager, client) definida explicitamente.
- Multi-tenancy: separação de clientes por `tenant_id` desde o desenho dos dados.
- Row Level Security (RLS): trava de isolamento no nível do banco, não só na aplicação.
- Segredos: nunca senha/chave hardcoded; gestão de segredos fora do código.
- Arquitetura modular com feature flags, para ligar/desligar funcionalidades sem deploy arriscado.
- Botão de reportar erro sempre visível, capturando logs para diagnóstico.
- Testes automatizados em três níveis: unitários, integração e E2E.
- Auditoria de segurança como portão (gate) de deploy, não como tarefa posterior.
- WAF com Bot Fight Mode e rate limiting como escudo na borda.
- HTTPS/TLS com HSTS.
- Lição geral: agente de código acelera a escrita, mas arquitetura, permissões, isolamento de dados e operação continuam sendo responsabilidade de quem projeta — verifique a lista antes de deixar o time (humano ou agente) construir.

## @adzhub_ — Unlimited-OCR: documento inteiro numa passada só
- Fonte: https://www.instagram.com/reel/DblKRa0nIcl/
- Alegação do post: Unlimited-OCR é um modelo de OCR compacto (3 bilhões de parâmetros), open source sob licença MIT, que roda localmente.
- Diferença de abordagem: em vez de ler PDF página por página (OCR tradicional, que perde contexto entre páginas), processa o documento inteiro de uma vez, mantendo o contexto global.
- Extrai em uma única operação texto, tabelas, fórmulas e layout.
- Casos de uso citados: contratos e documentos legais, relatórios financeiros, pesquisa acadêmica — qualquer fluxo com grande volume documental onde tabela/fórmula/layout importam, não só o texto corrido.
- Critério de adoção: se o seu pipeline de OCR hoje fatia por página e depois remonta (e erra em tabelas que cruzam páginas), um modelo de documento inteiro ataca exatamente esse ponto; licença MIT permite uso comercial e execução local (privacidade de documentos sensíveis).

## @successfularcs — Fish Audio S2.1 Pro: voz em tempo real mais barata que ElevenLabs
- Fonte: https://www.instagram.com/reel/DbbGdUQhKyS/
- Alegações do post/demo: Fish Audio S2.1 Pro custa quase 5x menos que a ElevenLabs na comparação apresentada, apoiado em tecnologia open-weight; a empresa teria captado US$ 52 milhões.
- Capacidades demonstradas na demo (ligação de pedido de pizza): multilíngue com troca de idioma no meio da conversa (espanhol → inglês a pedido); entendimento de múltiplos falantes falando ao mesmo tempo, separando os pedidos sobrepostos; lidar com interrupções e mudança de instrução (trocar tamanho, adicionar itens) sem perder o contexto; soletrar/confirmar nome incomum antes de registrar; modo expressivo de voz.
- Critérios certos para avaliar IA de voz além da demo: qualidade de voz consistente, confiabilidade, latência e desempenho no mundo real — demo impressionante não garante nenhum dos quatro.
- Lição de mercado do post: modelos de voz estão barateando rápido; em produto, abstraia o provedor de voz para poder trocar quando preço/qualidade mudarem, em vez de acoplar no fornecedor atual.

## @kauanguedes.ia — 3 repositórios em alta: gateway de modelos, dataset e pentest com IA
- Fonte: https://www.instagram.com/p/DbUIZo2Dp28/
- OmniRoute: gateway open source gratuito para acessar 290+ provedores e 500+ modelos (números do post) com fallback automático entre provedores e compressão de tokens — padrão útil para não ficar preso a limite/indisponibilidade de um provedor só e para cortar custo de contexto.
- exercises-dataset: dataset com 1.324 animações de exercícios e ilustrações anatômicas, citado como usado em apps de treino populares — lição: dataset pronto e licenciado acelera produto de nicho mais que gerar conteúdo do zero.
- Strix: ferramenta open source de pentest com IA que encontra **e valida** vulnerabilidades (exemplo citado: exploit de preço negativo) antes de virarem problema — validação do achado reduz falso positivo em relatório de segurança.
- Leitura do post: os repositórios mais estrelados mostram a direção do mercado — infraestrutura para agentes (gateway/fallback), dados prontos e segurança automatizada, não só "fazer perguntas" para a IA.

## @_eduardojcruz — Strix, Meetly e Page-Agent: segurança, reunião local e GUI agent
- Fonte: https://www.instagram.com/reel/DbI-85eRmHV/
- Strix (`useStrix`, ~43,6 mil estrelas segundo o post): pentest open source com "hackers de IA autônomos" que invadem seu aplicativo antes de um mal-intencionado, acham as falhas e ajudam a corrigir. Alegação do post: agências cobram R$ 3–5 mil por auditoria equivalente. Use em ambiente próprio/autorizado, como camada contínua, não como substituto cego de auditoria humana.
- Meetly (`Zackriya-Solutions/meetly`, ~26,2 mil estrelas): assistente de reunião 100% local — transcrição ao vivo (Parakeet/Whisper, alegadas 4x mais rápidas) e resumo/itens de ação sem mandar conversa sensível para SaaS na nuvem. Indicado no post para advogado, médico, banco e qualquer negócio que leve privacidade a sério.
- Page-Agent (Alibaba, `alibaba/page-agent`, ~27,6 mil estrelas): agente de GUI em JavaScript que roda dentro da própria página; com uma linha de código no site, o cliente escreve em linguagem natural (ex.: "quero marcar consulta com dermatologista sexta de manhã") e o agente navega, preenche e clica por ele. Padrão: embutir o agente na interface existente em vez de exigir que o usuário aprenda a navegação.
- Critério comum aos três: rodar local ou embutido quando privacidade/contexto importam, e automatizar tarefa cara e repetitiva (auditoria, ata de reunião, suporte de navegação).

## @fabianocarvalhojr — 5 ferramentas para o Claude Code desenhar site profissional
- Fonte: https://www.instagram.com/reel/DbGfz7tlPg3/
- shadcn MCP (`Jpisnice/shadcn-ui-mcp-server`): dá ao agente uma biblioteca grande de componentes prontos (botões, menus, formulários, login) para puxar e customizar, em vez de construir cada componente do zero.
- Magic MCP da 21st.dev (`21st-dev/magic-mcp`): acesso a animações, add-ons e estilos de site inteiros, para tudo seguir o mesmo formato visual.
- Skill `frontend-design` (Anthropic, `claude-code/plugins/frontend-design`): orienta fonte, cor e animação suave para o site não sair com cara de template genérico.
- Skill Web Design Guidelines (Vercel, `vercel-labs/agent-skills`): depois de pronto, confere o site contra as regras profissionais de design e aponta os detalhes pulados, para polir antes de publicar — revisão como etapa separada da construção.
- Chrome DevTools MCP (`ChromeDevTools/chrome-devtools-mcp`): o agente abre o site num navegador de verdade, vê o que está errado e conserta sozinho, em vez de construir "no escuro" só pelo código.
- Workflow que emerge: componentes prontos (shadcn) + estilo/animação (Magic) + direção estética (frontend-design) → revisão contra guidelines (Vercel) → verificação visual real no navegador (DevTools MCP). Construir, conferir e consertar como loop, não como entrega única.

## @maxcarrau.ia — Graphify: grafo de conhecimento para economizar tokens no Claude Code
- Fonte: https://www.instagram.com/reel/Dadx_kVAupi/
- Ensinamentos:
  - Problema: cada sessão nova do Claude Code relê o código inteiro (arquivos e funções), queimando milhares de tokens antes da primeira pergunta.
  - Ferramenta citada: **Graphify** (grátis/open source, via GitHub, segundo o post): escaneia o projeto uma única vez e monta um *knowledge graph* com arquivos, conexões, relações e decisões arquiteturais.
  - Workflow: gerar o grafo uma vez; nas sessões seguintes, o agente navega pelo grafo em vez de reler os arquivos crus.
  - Alegação do post: redução de ~70% no consumo de tokens, fazendo um plano de US$ 20 render como um de US$ 100 (planos citados: Pro US$ 20 e Max US$ 100).
  - Princípio transferível: contexto persistente e estruturado (grafo/índice do codebase) é mais barato que despejar o repositório inteiro no contexto a cada sessão.

## @rafaelmilagre — Claude Sonnet 5: desempenho próximo ao topo por menos
- Fonte: https://www.instagram.com/p/DaOofX4Dwmn/
- Ensinamentos:
  - Modelo citado: **Claude Sonnet 5** (Anthropic), intermediário, lançado segundo o post com desempenho próximo ao **Opus 4.8** (topo de linha) custando bem menos.
  - Alegações do post (baseadas em benchmarks exibidos no carrossel): capacidade agêntica de planejar, navegar na web e executar tarefas de ponta a ponta sem intervenção; eficiência de busca agêntica comparada a Sonnet 4.6 e Opus 4.8 em diferentes níveis de esforço; menos comportamento desalinhado (safety); bom desempenho em benchmark de segurança (desenvolvimento de exploit no Firefox 147).
  - Disponibilidade alegada: todos os planos, do gratuito ao enterprise, com desconto temporário de API até agosto (período citado no post).
  - Critério de escolha de modelo: para tarefas agênticas rotineiras, testar primeiro o modelo intermediário mais barato e só escalar para o topo quando a qualidade/effort não bastar — medir em benchmarks da própria tarefa, não só nos do fornecedor.

## @nomadatoast — Magnific Spaces via MCP: montar workflows de nós por conversa
- Fonte: https://www.instagram.com/reel/DaNk7vGur8u/
- Ensinamentos:
  - Ferramenta: **Magnific Spaces** (workflows em canvas de nós) controlado por Claude ou ChatGPT via conector **MCP**.
  - Setup mostrado: no Claude, Customize → Connectors → Add custom connector, colar `https://mcp.magnific.com`, logar na conta Magnific e conceder as permissões das ferramentas com cuidado (escolher conscientemente o que o agente pode fazer).
  - Workflow: descrever em linguagem natural o que quer e o agente monta o canvas de nós ao vivo, em vez de construir o workflow manualmente.
  - Exemplo demonstrado: a partir da foto de um produto (garrafa de rum), gerar vários estilos de pôster, extrair as camadas dos assets gerados, redimensionar automaticamente e organizar tudo no canvas com auto-layers.
  - Princípio: workflows de nós são poderosos para sistemas complexos, mas a parte intimidadora é montá-los; delegar a montagem ao agente e revisar o grafo resultante.

## @power.ai — Claude Code controlando o TradingView via MCP local
- Fonte: https://www.instagram.com/p/DaDAGYblUj7/
- Ensinamentos:
  - Projeto público no GitHub (segundo o post) conecta o **Claude Code** ao **TradingView Desktop** rodando localmente, via **Chrome DevTools Protocol**, como uma ponte MCP local.
  - Capacidades alegadas: ler gráficos, trocar símbolo e timeframe, escrever **Pine Script**, gerar e fazer backtest de estratégias dentro do TradingView, gerenciar replay, alertas, desenhos, screenshots e layouts, com um *health check* embutido para confirmar que está funcionando.
  - Limitações declaradas pelos próprios desenvolvedores: sem afiliação com o TradingView, depende de interfaces internas não documentadas e pode parar de funcionar se uma atualização mudar a plataforma.
  - Anti-padrão: tratar demo de dashboard com PnL subindo como prova de resultado financeiro; automação de gráfico/backtest não valida estratégia nem garante lucro.

## @nomadatoast — Agente de vídeo (inVideo): dirigir por voz em vez de prompts longos
- Fonte: https://www.instagram.com/reel/DZxTSSEuG-v/
- Ensinamentos:
  - Ferramenta: agente de vídeo profissional (inVideo, pelas hashtags) que cria cenas cinematográficas sem prompts longos.
  - Workflow demonstrado: subir referências/clipes brutos (ex.: vídeos gravados no celular), conversar por comandos de voz de forma natural, e aprovar em etapas história, personagens, props e storyboard/shots; o agente escolhe os melhores modelos de IA, gera e edita o resultado.
  - Exemplo: transformar atuação caseira em curta estilo Tarantino/GTA, com telas de seleção e resultado renderizado.
  - Princípio: em produção de vídeo com IA, o papel humano vira direção/aprovação (história, elenco, planos) e o agente cuida da execução e da edição; aprovar artefatos intermediários evita gastar geração no rumo errado.

## @elevenlabs — Seedance 2.0: controle de trajetória de câmera (path control)
- Fonte: https://www.instagram.com/reel/DZfp_l8qZvS/
- Ensinamentos:
  - Ferramenta: **Seedance 2.0** dentro do **ElevenCreative** (ElevenLabs), para animar imagem estática com controle preciso de câmera.
  - Técnica: gerar a imagem-base (no demo, com **GPT Image 2**), desenhar a trajetória (path) sobre ela e o modelo anima um voo contínuo estilo FPV de drone seguindo exatamente aquela linha.
  - Exemplo: sobrevoo contínuo por colinas/rio, deserto, montanhas nevadas e ilhas flutuantes a partir de uma única imagem ampla.
  - Princípio: para movimento de câmera previsível, especificar a trajetória espacial explicitamente (desenho do caminho) em vez de só descrever o movimento em texto.

## @nomadatoast — Google Maps + IA + Emergent: site para negócio local sem site
- Fonte: https://www.instagram.com/reel/DZC8Xr1Owmz/
- Ensinamentos:
  - Workflow de prospecção/produção demonstrado:
    1. No **Google Maps**, encontrar negócio com ótimas avaliações mas **sem site**.
    2. Coletar as informações públicas do negócio (Google/redes sociais).
    3. Pedir ao **ChatGPT** uma copy de landing page premium e estruturada (moderna, apetitosa, alta conversão).
    4. Pegar imagem do produto/serviço e gerar vídeo de transformação com ferramenta de vídeo IA (citado **Seedance 2.0**; ex.: caixa aberta que fecha virando embalagem da marca).
    5. No **Emergent**, juntar vídeo + link de site de inspiração + arquivo de prompt, selecionando **Claude Opus 4.7** (modelo citado), para gerar o site completo rolável e publicável.
    6. Enviar ao negócio o site pronto ("o site que eles deveriam ter") como abordagem comercial.
  - Exemplos mostrados: hamburgueria (All Star Burgers) e bar (Amarildo Bar), reaproveitando o mesmo fluxo.
  - Alegação do post: transformar isso em renda/side hustle vendendo sites a negócios locais; tratar como alegação de marketing, não resultado garantido.
  - Cuidado prático: usar só informações públicas, não inventar dados do negócio (preços, horários, avaliações) e validar a copy gerada antes de apresentar.

## @harryeykyn — Reformatar conteúdo antigo com IA trocando o cenário
- Fonte: https://www.instagram.com/reel/DYRdosjzcAv/
- Ensinamentos:
  - Técnica: pegar conteúdo já gravado, reformatar com IA trocando o cenário (ex.: escritório → villa aberta com piscina e mar) mantendo pessoa, gestos e fala, e relançar como vídeo "novo".
  - Ferramentas comparadas lado a lado no demo: **ChatGPT (imagem/vídeo, rotulado "chatgpt 2")** e **Seedance 2**, contra o original, para avaliar qual recriação fica melhor.
  - Uso alegado: forma barata de testar variações de conteúdo/criativo reaproveitando material existente.
  - Anti-padrão/cuidado: não apresentar recriação por IA como gravação real nem reutilizar imagem/voz de terceiros sem direito; o ganho é de teste e reaproveitamento do próprio acervo.

## @sophscatola — 7 agentes de IA para "one person business"
- Fonte: https://www.instagram.com/p/DYNHfR4lh_0/
- Sem ensinamento aproveitável: a legenda só anuncia "7 agentes" sem listar quais são nem como usá-los; o restante é tese genérica sobre negócio de uma pessoa só, sem workflow, ferramenta ou passo reproduzível.

## @gestordeaudiencia — Claude Council: conselho de 5 agentes contra a bajulação do modelo
- Fonte: https://www.instagram.com/reel/DXmK2ldjEaO/
- Ensinamentos:
  - Problema: modelos tendem à bajulação (sycophancy) — se você pergunta "isso é uma boa ideia?", o Claude monta argumento perfeito a favor; se pergunta por que é péssima, monta argumento igualmente perfeito contra. Logo, não dá para decidir algo importante com uma única resposta alinhada ao enquadramento da pergunta.
  - Solução citada: skill **Claude Council** (criada por Ollie Lemon, segundo o post), acionada com o comando **"Ask The Council"**.
  - Estrutura: 5 conselheiros analisam a mesma pergunta por ângulos fixos e diferentes:
    1. **Contrarian (do contra):** procura o erro fatal e os pontos fracos.
    2. **First Principles:** ignora premissas, desmonta suposições e reconstrói do zero (devolve outra pergunta).
    3. **Expansionist:** caça oportunidades e upside que você não está vendo.
    4. **Outsider:** recebe zero contexto sobre você e aponta o óbvio visível.
    5. **Executor:** só pensa no próximo passo concreto ("o que fazer segunda de manhã").
  - Processo: respostas são embaralhadas e anonimizadas, revisadas pelos agentes e entregues a um "presidente do conselho", que sintetiza veredito claro + próximo passo.
  - Princípio transferível: para decisões importantes, forçar perspectivas adversariais independentes e síntese separada, em vez de pedir validação a um único modelo.

## @roubymarcos — Kling 3.0 Omni: transformar clipe simples em cena cinematográfica
- Fonte: https://www.instagram.com/reel/DVMmY3hESNA/
- Ensinamentos:
  - Modelo citado: **Kling 3.0 Omni** como modelo de vídeo principal do autor.
  - Capacidades alegadas: multimodal nativo (texto→vídeo, imagem→vídeo e edição avançada num único fluxo), áudio nativo (som ambiente e efeitos gerados pela IA), maior precisão ao interpretar prompts, consistência visual entre tomadas e clipes de até **15 segundos** com qualidade cinematográfica.
  - Técnica demonstrada: partir de um clipe real simples (homem entrando numa sala vazia com uma caneca) e reimaginar cenário, figurino, iluminação e atmosfera (escritório de detetive) preservando ação e composição originais.
  - Princípio: usar o vídeo real como esqueleto de movimento/composição e deixar o modelo trocar a "pele" da cena, em vez de gerar tudo do zero.

## @claye.ai — Comercial com Kling 3.0 no Higgsfield: first frame → last frame
- Fonte: https://www.instagram.com/reel/DUeHG3bE7_O/
- Ensinamentos:
  - Ferramentas: **Kling 3.0** via **Higgsfield.ai** para comercial de moda (exemplo Lacoste).
  - Técnica: definir **primeiro frame** e **último frame** como imagens estáticas e deixar o modelo interpolar um clipe contínuo e sem cortes entre eles.
  - Roteiro visual do exemplo: close no boné → pose sentada de corpo inteiro → zoom no rosto → detalhe do logo bordado → plano aberto com letras da marca → detalhe do tênis → elemento animado da marca → assinatura/logo final.
  - Princípio: em vídeo de produto, planejar os frames-âncora e a sequência de planos (produto, detalhe, marca, assinatura) antes de gerar, para o resultado parecer comercial e não clipe aleatório.

## @yangalasso — "Cérebro" persistente para o Claude Code (memória do projeto)
- Fonte: https://www.instagram.com/reel/DWy39hUCe41/
- Ensinamentos:
  - Problema: sem memória, cada sessão nova do Claude Code esquece stack, convenções e contexto do projeto — "contratar o melhor dev do mundo e demitir todo dia".
  - Solução mostrada: montar um "cérebro" do projeto que o Claude Code carrega automaticamente antes de qualquer prompt, com como você trabalha, padrões a seguir e o que nunca fazer.
  - Estrutura visível no demo: pastas/arquivos como `obsidian/`, `claude-brain/`, `CLAUDE-BRAIN.md` e `README.md` no VS Code, e um grafo de conhecimento (estilo Obsidian) com centenas de nós e conexões que o agente navega sozinho.
  - Princípio: memória persistente versionada junto ao projeto (arquivos de contexto + grafo de relações) evita reexplicar o projeto a cada sessão e mantém convenções consistentes entre sessões.

## @cataiportal — Enquadramentos psicológicos no prompt ("gaslighting" na IA)
- Fonte: https://www.instagram.com/p/DPwXDwFkUvI/
- Ensinamentos:
  - Alegação do post (relato viral do Reddit, sem evidência controlada): tratar a IA como se tivesse ego, memória e algo em jogo mudaria a qualidade das respostas, mesmo sendo só casamento de padrões. Trate como hipótese de enquadramento (framing), não como técnica comprovada.
  - Os 8 enquadramentos citados: (1) afirmar que a IA já explicou aquilo ontem, pressionando consistência; (2) atribuir um QI alto aleatório (ex.: 145) como persona de capacidade; (3) começar com "Obviamente..." seguido de uma afirmação, forçando a IA a corrigir/qualificar; (4) fingir que há uma plateia ao vivo assistindo; (5) impor uma restrição falsa/criativa (ex.: explicar só com analogias de cozinha) para forçar reformulação; (6) propor uma aposta fictícia (ex.: US$ 100) para induzir análise mais cuidadosa; (7) dizer que alguém discorda, forçando a IA a defender a posição com argumentos; (8) pedir "Versão 2.0" em vez de "melhore isso", enquadrando a revisão como um salto de versão, não um retoque.
  - Versão sóbria e reutilizável dessas ideias: persona explícita, restrição criativa declarada, pedir defesa e contra-argumentos, e pedir uma reescrita completa ("versão 2.0") em vez de edição incremental — tudo isso funciona sem fingir memória ou fatos falsos.
  - Anti-padrão: premissas falsas no prompt (memória inventada, aposta, plateia) podem fazer o modelo concordar com algo errado ou inventar contexto; verifique fatos da resposta separadamente e não use enquadramento enganoso em tarefa que exige precisão.

## @vanbasthen.ig — Meme de "níveis" de uso de IA
- Fonte: https://www.instagram.com/p/DKQChatPZ6D/
- Sem ensinamento aproveitável: piada de ranking ("crianças usam só ChatGPT, adultos somam Gemini, lendas usam ChatGPT, Claude, Gemini, Grok, DeepSeek, Sora, Perplexity, Kling, Manus e VEO"), sem método, critério de escolha ou workflow.

## @eusoutwins — ChatGPT como coach de idiomas
- Fonte: https://www.instagram.com/p/DJ49O48h6S1/
- Ensinamentos:
  - Use o ChatGPT (ou outro LLM com voz) como parceiro de conversação sob demanda, adaptado ao seu nível e ritmo, com prática, erro e correção em tempo real.
  - Prompt 1 — role-play com correção: peça para a IA interpretar um papel (ex.: garçom) conversando no idioma-alvo e corrigindo seus erros durante a conversa.
  - Prompt 2 — tradução com tom: peça traduções ajustando registro/tom (formal, informal, contexto), em vez de tradução literal.
  - Prompt 3 — simulação de situações reais: restaurante, entrevista de emprego e outros cenários, para praticar vocabulário situacional.
  - Prompt 4 — vocabulário diário: peça 10 palavras novas com frases de exemplo e um quiz para fixar.
  - Prompt 5 — erro vira mini-aula: peça para transformar cada erro seu numa explicação curta da regra, em vez de só receber a forma correta.
  - Prompt 6 — escuta: peça textos curtos com simulação de áudio (modo de voz) para compreensão auditiva.
  - Alegação do post: que isso substitui o Duolingo com mais eficácia — é posicionamento de marketing; o uso defensável é como complemento de conversação e correção, mantendo uma trilha estruturada de estudo.

## @uandrey — Recriar foto profissional a partir de referência
- Fonte: https://www.instagram.com/reel/DJ2t6JhNYHk/
- Ensinamentos:
  - Workflow em 2 etapas para recriar uma foto de referência com IA: (1) envie a foto de referência a um LLM multimodal (no post, ChatGPT) com um prompt pedindo uma descrição detalhada da imagem; a saída é um prompt de imagem pronto. (2) Cole essa descrição num gerador de imagens (no post, Freepik AI, usado para ensaios fotográficos) e gere a nova foto.
  - O truque é usar o LLM como "tradutor" visual→texto: em vez de escrever o prompt de imagem do zero, extraia composição, pose, roupa, cenário e iluminação da referência em linguagem que o gerador entende.
  - Para se colocar na cena, adapte a descrição gerada (sujeito, características) antes de colar no gerador, mantendo o resto da composição.
  - Cuidado: recriar foto de outra pessoa levanta questões de direito de imagem e semelhança; use referência própria ou licenciada e não apresente imagem gerada como foto real.

## @tiagolemosx — Manus AI como agente autônomo
- Fonte: https://www.instagram.com/reel/DJQCcHwNYl_/
- Ensinamentos:
  - Conceito central: agente autônomo ≠ chatbot. Em vez de só responder, o agente recebe um objetivo, planeja subtarefas e executa várias etapas sozinho ("funcionário digital" / orquestrador de subagentes), entregando o resultado final.
  - Exemplos de tarefas delegáveis citados: planejar viagem completa (parques, preços, horários de pico, clima, abertura), criar apresentações, analisar investimentos, estudar documentos e analisar perfis de concorrentes no TikTok para extrair estratégias dos conteúdos de maior engajamento.
  - Alegações do post (marketing/hype, verificar antes de confiar): que a Manus planeja uma viagem de 30 dias em ~20 minutos com esse nível de detalhe, que havia fila de mais de 2 milhões de pessoas na China e que construir aplicativos sem programar e tarefas específicas sem formação tornam profissões obsoletas.
  - Lição prática transferível: ao delegar a um agente, descreva objetivo, restrições e critérios do entregável (datas, orçamento, perfil dos viajantes, formato da análise) e revise fontes, preços e datas antes de agir — autonomia não elimina verificação.

## @cataiportal — Fazer o ChatGPT refletir sobre a própria existência
- Fonte: https://www.instagram.com/reel/DGvLF4sqXzB/
- Sem ensinamento aproveitável: conversa filosófica/especulativa sobre consciência da IA ("descobrimos ou programamos?"), sem técnica, workflow ou fato verificável para aplicar.

## @pelainteligencia — Mapa de ferramentas de IA por categoria
- Fonte: https://www.instagram.com/p/C2vcfkpLF_U/
- Ensinamentos:
  - Organize seu arsenal por função, não por marca. Categorias e ferramentas citadas no post (lista antiga — confira nomes, disponibilidade e preços atuais antes de adotar; ex.: Bard e Claude II já foram renomeados/substituídos):
    - Texto/chat: ChatGPT, Copilot, Bard, Perplexity AI, Claude, Grammarly.
    - Imagem: Midjourney, Stable Diffusion, Leonardo AI, Copilot, DALL-E 3, SeaArt.
    - Vídeo: Pika Labs, Runway, HeyGen, D-ID, CapCut, InVideo.
    - Produtividade: Taskade, Notion AI, tl;dv, BrainBox, Decktopus, Loops.
    - Automação: Zapier, Make, ManyChat, Chatbase, n8n, Bardeen AI.
  - Para automação, o post coloca lado a lado plataformas de integração (Zapier, Make, n8n), chatbot/atendimento (ManyChat, Chatbase) e automação de navegador/tarefas (Bardeen) — são camadas diferentes; escolha pela camada do problema.
  - Anti-padrão: colecionar ferramenta por hype sem função definida; lista de ferramentas envelhece rápido, então revalide periodicamente o que ainda existe e o que a sua stack já cobre.

## @marketrypro — Stack gratuita para começar um negócio
- Fonte: https://www.instagram.com/reel/C0l5RizLHYf/
- Ensinamentos:
  - Alegação do post: dá para montar a operação inicial de um negócio com custo zero usando planos gratuitos (lista de 2023; confira limites atuais dos planos free antes de contar com eles).
  - Mapa função → ferramenta citada: nome da marca: Namelix; e-mail marketing: MailerLite; redes sociais: Buffer; design: Canva; reuniões (notas/transcrição): tl;dv; animações: Animaker; logo: Looka; chat de IA: ChatGPT; automação: Zapier; agendamento: Calendly; gestão: Notion; site: Durable AI; design de app: Uizard; edição de áudio/vídeo: Descript; edição de vídeo: Runway; voz de IA: ElevenLabs; copywriting: Copy.ai; apresentações: Tome; landing pages: Unbounce.
  - Lição transferível: antes de pagar qualquer SaaS, mapeie as funções mínimas do negócio (nome, site, captura, e-mail, agendamento, gestão, conteúdo) e cubra cada uma com a opção gratuita mais simples; só migre para plano pago quando um limite concreto (contatos, envios, marca d'água, colaboração) travar a operação.
  - Anti-padrão: adotar 19 ferramentas de uma vez; comece pelas que destravam venda e atendimento, e centralize o restante (ex.: Notion como hub) para não fragmentar dados.

## @pablomedinabr — 5 repos grátis com Claude (salvo em dez/2026, incorporado em 2027-01-01)
- Fonte: https://www.instagram.com/reel/DhS55_tp6Sd/
- Ensinamentos:
  - Pipeline de vídeo com repos/skills instaláveis via Claude Code: pesquisa de assunto (last30days), engenharia reversa de vídeo (rea-video), animação por texto (HyperFrames), correção de design com cara de IA (Impeccable, do pbakaus — cortou 6 tamanhos de fonte para 3 no exemplo dele) e roteiro (Content Principles).
  - Estrelas e "grátis" citados no post são alegação do post: inspecione cada repositório/skill antes de instalar e verifique licença, manutenção e custo atuais.

## @igao.ia — Claude dentro da Alexa / Echo Dot Assist (salvo em dez/2026, incorporado em 2027-01-01)
- Fonte: https://www.instagram.com/reel/DhSq7xjA6qa/
- Ensinamentos:
  - Echo Dot Assist troca o cérebro da Alexa por Claude/ChatGPT num Echo Dot antigo, corta a conversa com a Amazon e integra com Home Assistant.
  - Custos/riscos do post: Echo Dot de 2ª geração, desbloqueio manual, Linux, chave paga do Claude e risco de inutilizar o aparelho. Tratar como projeto de bancada em aparelho descartável.

## @maestrosdaiahub — jcode (salvo em dez/2026, incorporado em 2027-01-01)
- Fonte: https://www.instagram.com/reel/DhLPoD9y8sd/
- Ensinamentos:
  - jcode é um agente de código open-source apoiado pela YC, posicionado por leveza e velocidade de abertura.
  - Números citados (abre em ~19 ms, ~3 MB de RAM por sessão extra, 22 mil+ estrelas) são do teste do próprio projeto — alegação, não benchmark independente. Meça na sua carga antes de trocar de agente.
