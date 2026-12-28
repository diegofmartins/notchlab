# NotchLab

Web app pessoal para experimentar terapia sonora com filtro notch para o meu tinnitus.
A frequência padrão, **3150 Hz**, é a frequência do meu zumbido, identificada por mim —
o app foi feito para o meu uso, então ela vem pré-configurada.

## O que faz

- **Tom de teste** para localizar/conferir a frequência do zumbido, com slider em escala
  logarítmica, ajustes em porcentagem, tom pulsado (0,7 s ligado / 0,7 s desligado),
  conferência de oitava guiada (ouve f/2 → f → 2f e responde qual era) e histórico de
  matches com mediana dos últimos 3.
- **Ruído branco/rosa ou músicas locais** (arquivos do aparelho, nada é enviado para a
  internet) com a faixa em torno da frequência central removida em tempo real:
  - faixa de **1 oitava** (protocolo do tailor-made notched music training),
  - faixa de **½ oitava** (mais natural para música),
  - **5 cortes estreitos** em série — modo experimental, fora do protocolo estudado.
- **Timer de sono** com fade-out nos últimos 15 segundos.
- **Diário**: minutos de escuta por dia registrados automaticamente, sequência de dias,
  registro semanal de intensidade/incômodo (0–10) e exportação em CSV.
- **Visualizador de espectro** com eixo de frequência logarítmico e a faixa removida destacada.
- Pensado para **iOS Safari**: keep-alive de áudio, Wake Lock opcional, Media Session
  (controles na tela bloqueada) e PWA instalável com uso offline.

## Como usar

Sirva a pasta por HTTPS (por exemplo, GitHub Pages) e abra no Safari do iPhone.
Para instalar: Compartilhar → Adicionar à Tela de Início.

Uso típico: conferir a frequência no tom de teste, tocar em
"Usar frequência atual como minha frequência", escolher ruído rosa ou uma playlist local
e ouvir em volume confortável, acompanhando a evolução no diário.

## Estrutura

- `index.html` — o app inteiro (HTML, CSS e JS, sem dependências)
- `manifest.webmanifest`, `sw.js`, `icon.svg`, `apple-touch-icon.png` — PWA/offline
- `og.png` — imagem de prévia do link ao compartilhar (WhatsApp, redes sociais)

Estado, diário e histórico ficam no `localStorage` do navegador.

## Versão

v4.0.2 — prévia do link ao compartilhar (Open Graph + og.png), descrição nos buscadores e ícone PNG para a tela de início do iPhone. Sem mudança no áudio.
v4.0.1 — ícone novo na identidade da v4.0.
v4.0 — repaginada visual e de ordem dos módulos para compartilhar: Ouvir → Sua
frequência → Ajustes finos → Diário, identidade própria (papel quente, verde-eucalipto,
serifada nos títulos), claro/escuro conforme o aparelho.
v3.3 — faixa de oitava com Butterworth de 24ª ordem (144 dB/oitava, −66 dB no centro).
v3.2 — slider logarítmico, frequência-base, matching guiado com histórico, diário com
exportação, limiter no master, espectro em eixo log, Media Session e PWA.
(O crossfade no loop de ruído da v3.2 foi revertido: causava micro interrupção.)
