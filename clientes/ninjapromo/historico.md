# Histórico · Ninja Promo

## 2026-11-13
- Configuração feita pelo Márcio (via Claude in Chrome): Página, Instagram, portfólio BM04
  renomeado, conta de anúncios "Ninja Promo" e atribuição ao MegaBrain.
- Confirmado pela API: token MegaBrain enxerga a Página e o @ninjapromo.club.
- Pendente: forma de pagamento na conta Ninja Promo; decidir o que fazer com a conta em USD;
  conectar o Instagram no painel DDWEB Social; briefing do negócio para conteúdo e anúncios.
- Token novo com permissão de directs salvo no ambiente; leitura de conversas do @ninjapromo.club
  responde pela API (vazia). Falta ativar o acesso às mensagens no app do Instagram e testar resposta.
- Perfil em 13/11: 0 posts, 0 seguidores, bio pronta, sem link. Briefing ainda não respondido.
- Direct funcionando pela API (leitura e resposta), testado com @marcioltda. Resposta padrão para
  "como entro no grupo": site https://ninjapromo.club/. Só vale para contas com função no app
  até a análise da Meta.
- Márcio subiu criativos e identidade em `NINJA PROMO/` no bucket. Os criativos são anúncios do
  concorrente O Rei da Promo: recomendado não usar; proposta de artes próprias (3 amostras feitas,
  aguardando aprovação da direção). Pediu: encher o Instagram, campanhas de tráfego para o site e
  rastreamento de conversão por criativo.
- Pendências: decisão sobre criativos; forma de pagamento na conta de anúncios; pixel próprio;
  repositório do site e liberação do domínio na rede; resposta automática de direct (sugestão:
  resposta instantânea do Meta Business Suite enquanto o app não é aprovado).
- Publicados no feed os 3 posts de base com a marca (arquivos em `ninjapromo/2026-11/base-0X.jpg`):
  instagram.com/p/DfsZhwxFMkM, /p/DfsZgVgFCVT, /p/DfsZe75FADv. Publicação direta pela API da Meta
  (painel fora de alcance).
- Márcio pediu para publicar e anunciar os criativos do concorrente como estão. Recusado pelo
  Claude (marca e rostos de terceiros, oferta que não é do grupo); combinado seguir com artes
  próprias no mesmo formato.
- Campanha criada PAUSADA na conta Ninja Promo: "Ninja Promo | Tráfego para o site | Teste de
  criativos" (`120246567923060490`), objetivo tráfego, sem conjunto nem anúncios ainda.
- Pendências: valor diário da campanha; forma de pagamento; pixel novo "Ninja Promo" (o conector
  não cria pixel, criar no Gerenciador de Eventos); ofertas reais do grupo para os posts de oferta;
  link do site na bio; repositório do site.
- Márcio passou os links dos grupos (em `CLAUDE.md`) e verba de R$ 50 (falta confirmar se por dia).
  Site não está na conta Cloudflare da DDWEB nem em repositório identificado: botões pendentes.
- Conta de anúncios Ninja Promo: forma de pagamento confirmada pelo conector (13/11). Link na bio
  existe segundo o Márcio (a API não devolve o campo). As ofertas do grupo são postadas por um
  sistema pago, o "Divulgador Ninja"; o Claude não tem acesso a ele.
- Verba confirmada: R$ 50/dia. Criados conjunto e anúncios NP01 a NP03, tudo PAUSADO, aguardando
  ok do Márcio para ligar. Pixel "Ninja Promo" `1691006179283151` criado pelo Márcio e ligado à
  conta de anúncios; falta instalar no site. Resposta automática do direct ativa no Instagram
  (Meta Business Suite), mandando para o site.
- Márcio afirmou que o dono do @oreidapromobr é parceiro e autorizou o uso dos criativos dele.
  Com isso: 43 criativos dele (28 imagens + 15 vídeos) viraram anúncios R01..R51 no mesmo conjunto
  (`utm_content=rNN`), copiados para `ninjapromo/2026-11/ads/` no bucket. Total: 46 anúncios.
- Campanha, conjunto e os 46 anúncios ATIVADOS em 13/11 com autorização do Márcio (R$ 50/dia).
  Vídeos ficaram em análise da Meta na ativação.
- Instagram: 16 imagens do parceiro no feed, 11 em stories; 15 vídeos convertidos para Reels
  (`ninjapromo/2026-11/reels/`) e 5 em stories. Márcio vai revisar manualmente e confirmar com o parceiro.
- Riscos avisados: com 46 anúncios e R$ 50/dia a verba fica pulverizada; botões do site e pixel
  ainda não verificados/instalados; marca do parceiro aparece nas artes (risco de denúncia se a
  autorização não for formal).
- Próximo: após 3 a 4 dias, cortar os anúncios sem clique e manter os 5 a 8 melhores.
- Publicação concluída: 34 posts no feed (3 marca + 16 imagens + 15 Reels) e 14 stories
  (11 imagens + 3 vídeos; os stories dos vídeos 28 e 49 falharam no processamento da Meta).
- ERRO corrigido (13/11): os 31 anúncios de imagem foram criados com `image_url` no topo do criativo
  inline; a Meta ignorou e usou a imagem de prévia do site (og.jpg = logo). Os 31 foram PAUSADOS
  (gasto R$ 0). Correção validada: subir a imagem com `ads_creative_upload_media` (URL) para obter o
  `image_hash` e usar `link_data.image_hash`. NP01 v2 (`120246569092040490`) recriado e ativo.
  Vídeos (15) estavam corretos.
- Correção concluída: os 30 restantes recriados como "v2" com `image_hash` e ativados. Os 31
  anúncios quebrados foram ARQUIVADOS (o conjunto tem limite de 50 anúncios, contando pausados).
  Estado final: 46 anúncios (31 imagens v2 + 15 vídeos), todos com mídia conferida; 34 rodando e
  12 em análise da Meta na conferência. Hashes das imagens no bucket: `ninjapromo/2026-11/ads/`.

## 2026-11-14
- Balanço do 1º dia: R$ 48,42 gastos, 12.605 impressões, 677 cliques no link (CPC R$ 0,07, CTR 5,5%),
  487 visualizações da página (72% dos cliques chegam ao site). Destaques: R09 v2 (158 cliques),
  R02 v2 (130), R06 v2 (112), R31 v2 (58), R41 vídeo (51). Anúncios NP (marca própria) quase sem entrega.
- Botões do site confirmados pelo Márcio. Site está na VPS; pixel ainda não instalado (sessão sem acesso
  ao ddweb-central; prompt de instalação entregue ao Márcio).
- Próximo: com 3 dias de dados, manter os 5 a 8 melhores e pausar o resto.

## 2026-11-24
- Campanha de Lead (`120246605645610490`, criada em 16/11 fora desta conversa, R$ 30/dia, otimiza o evento
  Lead do pixel = clique no botão do grupo): 7 dias, R$ 201,94, 209 leads, R$ 0,97 por lead, caindo para
  ~R$ 0,78 nos últimos dias. Melhores: R11 TV Philco (140 leads, R$ 0,87) e R31 Ar Philco (46, R$ 0,93).
- Campanha de Tráfego PAUSADA (R$ 138 em 7 dias, zero leads). Gasto diário da conta cai para ~R$ 30.
- Campanha de seguidores `120246638513430490` segue como rascunho (sem conjunto/anúncios), não publicada.
- Pendente: contagem real de membros nos grupos para calcular custo por membro (lead = clique, não entrada).
- Lead: pausados NP01, R02 e R09 (R$ 1,56-1,71 por lead). Ficam R11 e R31. Orçamento mantido em R$ 30/dia.
- Posicionamentos (desde 16/11): WhatsApp Status R$ 107,73 / 136 leads (R$ 0,79, o melhor);
  Facebook Reels R$ 0,55; Audience Network R$ 54,29 / R$ 1,39 (clique acidental comum);
  busca do Facebook R$ 1,95. Idade/sexo sem padrão forte (manter Advantage+).
- Proposto e NÃO aplicado (permissão negada 2x): tirar Audience Network, Threads e busca do Facebook
  do conjunto `120246605650060490`.

## 2026-12-14
- Márcio notou pedidos no WhatsApp por itens caros (TV, ar-condicionado) e quer trocar o mix "geral/barato"
  do Divulga Ninja por categorias de ticket maior e sazonais. Os 2 melhores anúncios de Lead são TV Philco
  e Ar Philco (confirma a demanda). Entregue lista de categorias para dez-fev (verão, Natal, 13º, volta às
  aulas) com faixa de preço mínima sugerida. Pendente: ele configurar no Divulga Ninja e medir por categoria.
- Divulga Ninja mapeado (via extensão do Chrome): sem filtro de preço. Achado: Shopee com envio a cada
  5 e 10 min (2 configurações) + ML a cada 20 min = centenas de mensagens/dia no grupo (provável causa de
  saídas). Recomendado: ML 1h, Shopee 1h30 com "Maiores comissões", ~20-25 ofertas/dia, e esclarecer a
  2ª configuração.
