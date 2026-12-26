# Tube Amps — Inventário de migração 2027

**Base analisada:** arquivo `tubeamps-main.zip` enviado nesta conversa.  
**Pastas comparadas:** `oldsite/` e `articles/`, além das páginas principais do site.  
**Critério:** “Migrado” significa que há uma página HTML atual correspondente ou que a função antiga foi substituída claramente. “Parcial” significa que há arquivos de mídia/documentação ou links atuais, mas não uma página de conteúdo equivalente.

## 1. Resumo executivo

- `oldsite/`: **32 arquivos `.txt`**. Nem todos são artigos; há índices, páginas institucionais e navegação.
- `articles/`: **4 páginas HTML de conteúdo**, além do índice, templates e galerias.
- Artigos atuais com correspondência clara no acervo antigo: **2**.
- Artigos atuais sem correspondente identificado em `oldsite/`: **2**.
- Há galerias e documentação técnica migradas sem que o texto original tenha sido convertido em artigo.

### Artigos de conteúdo atualmente publicados

| Arquivo atual | Título/conteúdo | Relação com `oldsite/` |
|---|---|---|
| `articles/1_champ_5w_5f1_pcb.html` | 1° Tube Amp 5F1 Clone on PCB | Migração de `fender_champ_clone_pcb.txt` |
| `articles/rossi_tube_amp_multi_tube.html` | Rossi Tube Amp – Multi Tube | Evolução de `rossi_studio_mult_tone.txt`; o artigo atual é mais desenvolvido |
| `articles/porque-tube-amps-tem-som-melhor.html` | Por que Tube Amps têm som melhor? | Novo; não foi encontrado correspondente em `oldsite/` |
| `articles/super_tube_tx_am.html` | Super Transmissor Valvulado AM | Novo; não foi encontrado correspondente em `oldsite/` |

`articles/template.html` é um modelo, não um artigo. `articles/index.html` é o índice. As páginas `giannini/index.html` e `tube/index.html` são galerias/esquemários, não artigos narrativos.

## 2. Inventário dos 32 arquivos de `oldsite/`

### 2.1 Migrados ou substituídos na estrutura atual

| Arquivo antigo | Situação atual | Observação |
|---|---|---|
| `fender_champ_clone_pcb.txt` | **Migrado** | Correspondente em `articles/1_champ_5w_5f1_pcb.html`. O artigo atual apresenta o projeto Fender Champ 5F1 Clone em PCB. |
| `rossi_studio_mult_tone.txt` | **Migrado / ampliado** | Correspondente em `articles/rossi_tube_amp_multi_tube.html`; o PDF do projeto também está em `articles/tube/pdf/`. |
| `contato.txt` | **Migrado** | Substituído por `contato.html`, com WhatsApp, YouTube e informações de contato atuais. |
| `start.txt` | **Substituído** | A página inicial atual `index.html` assume a função de entrada do portal, com apresentação e navegação novas. |
| `tubeamps.txt` | **Substituído** | Antiga apresentação do Wiki; a função de página inicial foi absorvida pela estrutura atual. |
| `sidebar.txt` | **Substituído** | A navegação antiga foi substituída pelo cabeçalho/menu global do site atual. |

### 2.2 Parcialmente migrados — texto ou organização ainda pendentes

| Arquivo antigo | Evidência encontrada na versão atual | O que falta |
|---|---|---|
| `banana_booster.txt` | Os 7 arquivos de mídia/documentação referenciados foram encontrados em `articles/tube/` (imagens, esquema, layout e PDFs). | Criar artigo HTML explicando o projeto e organizar os downloads. |
| `esquemas.txt` | O índice atual apresenta Esquemas Giannini, Fender e Marshall; há imagens relacionadas nas galerias. | Recuperar a organização e os links individuais do antigo esquemário; distinguir acervo local de links externos. |
| `fender.txt` | Foi encontrado `bandmaster_5e7_schem.pdf` em `articles/tube/pdf/`; o índice atual aponta também para Schematic Heaven. | O arquivo antigo referencia **204 PDFs**; apenas 1 nome de PDF teve correspondência exata na pasta atual. Decidir quais esquemas serão hospedados e quais permanecerão como links externos. |
| `giannini_amplificadores_valvulados.txt` | Os **33 arquivos de mídia/documentação referenciados** foram encontrados na estrutura atual; existe a galeria `articles/giannini/`. | Transformar a galeria em página editorial com contexto, modelos, legendas e organização dos esquemas. |
| `giannini_duovox_100g.txt` | As duas referências de mídia foram encontradas em `articles/tube/`. | Criar ou incorporar uma página específica para o Duovox 100 G, se o conteúdo ainda for relevante. |
| `start2.txt` | A ideia de comunidade aberta aparece na apresentação atual e em `about.html`. | Rever o texto antigo e decidir se há informações históricas ou instruções de colaboração que devam ser preservadas. |
| `marshall_tube_amps.txt` | O índice atual contém link externo para esquemas Marshall. | O antigo arquivo referencia **23 PDFs**; nenhum dos 23 teve correspondência exata na pasta atual. Decidir entre recuperar o acervo ou manter um diretório de referências externas. |
| `matador_de_ruidos.txt` | O diagrama `esquema_matador_ruidos.png` está em `articles/tube/img/`. | Criar artigo HTML com descrição, funcionamento, esquema, lista de componentes e orientações de montagem. |
| `myamp.txt` | A imagem `myamp.jpg` está em `articles/tube/img/`. | O texto extenso do projeto MyAmp ainda não foi convertido em artigo HTML; verificar também anexos, livro e documentação. |
| `plexibass.txt` | Os 3 arquivos de mídia/documentação referenciados foram encontrados em `articles/tube/`, incluindo o PDF do pré-amplificador. | Criar artigo HTML e organizar a documentação do projeto. |
| `projeto_transformador_saida.txt` | Os 13 arquivos de mídia referenciados foram encontrados em `articles/tube/`. | Converter o conteúdo técnico em artigo HTML, preservando figuras, tabelas e referências. |
| `projetos.txt` | `articles/index.html` apresenta alguns projetos atuais, como Champ 5F1, Rossi Multi Tube e Super TX. | O índice atual ainda não representa todos os projetos antigos; reconstruir o catálogo e os vínculos. |
| `sabbra_cadabra.txt` | `sabbra_cadabra_handmades.pdf` está em `articles/tube/pdf/`. | Criar página do pedal com descrição, contexto, esquema/documentação e imagens. |
| `tabela_valvulas.txt` | A imagem `soviet-tubes-pic.png` está na galeria atual. | A tabela técnica propriamente dita não foi localizada como página HTML; reconstruir e revisar os dados antes de publicar. |
| `the_mover.txt` | Os 3 arquivos de mídia/documentação referenciados foram encontrados em `articles/tube/`, incluindo `the_mover.pdf` e `kossof_drive.pdf`. | Criar artigo HTML e organizar a documentação do pedal. |
| `timbre_britanico_british_tone_el34_single_ended.txt` | A imagem `seplex_v2.jpg` está em `articles/tube/img/`. | Recuperar o texto e verificar a segunda referência de imagem/esquema; criar artigo se o projeto for mantido. |
| `transformador_saida.txt` | Os 17 arquivos de mídia referenciados foram encontrados em `articles/tube/`. | Converter o conteúdo teórico em artigo HTML, preservando figuras e referências bibliográficas. |
| `valvulados_br.txt` | Os 2 arquivos referenciados foram encontrados: PDF `alex_mod._1004.pdf` e imagem `amp_alex_1.jpg`. | Integrar o conteúdo à galeria Giannini ou criar uma página de esquemas brasileiros com contexto. |
| `valvulas_em_12v_ou_menos.txt` | As 3 imagens de figuras foram encontradas em `articles/tube/img/`. | Converter o texto técnico em artigo HTML e preservar autoria, tradução/adaptação e referências. |

### 2.3 Não migrados — sem página ou conjunto de arquivos correspondente identificado

| Arquivo antigo | Conteúdo indicado pelo título | Ação sugerida |
|---|---|---|
| `alto_falante_diy.txt` | Construção de alto-falante e caixa acústica, com vídeos. | Recuperar os vídeos e decidir se será artigo próprio ou parte do curso/projetos. |
| `como_consertar_seu_amplificador_valvulado_tube_amp.txt` | Guia de revisão e conserto de amplificadores valvulados. | Priorizar revisão técnica e publicação como artigo de referência. |
| `curso_montagem_amplificador_valvulado.txt` | Curso de montagem em vídeo aulas e trilhas por nível. | Reorganizar como página de curso/roteiro, verificando a disponibilidade dos vídeos. |
| `historia_valvulados.txt` | História das válvulas e dos amplificadores para instrumentos. | Recuperar, revisar e publicar como artigo histórico. |
| `lojas_e_servicos.txt` | Lojas físicas/virtuais e serviços de componentes valvulados. | Não copiar sem revisão: contatos e disponibilidade podem estar desatualizados. Atualizar antes de publicar. |
| `valvodrive.txt` | Projeto de overdrive valvulado. | Verificar se o projeto continua válido e recuperar esquema, fotos e documentação. |

### 2.4 Página a revisar — possível alias ou duplicata

| Arquivo antigo | Situação | Decisão pendente |
|---|---|---|
| `matador_de_ruidos_para_pedais_de_guitarra.txt` | Contém essencialmente um título alternativo (“Daisy Chain Noise Killer” / “Matador de ruídos em pedais guitarra”), sem corpo técnico relevante. | Verificar se é alias do `matador_de_ruidos.txt`; consolidar em uma única página ou preservar como redirecionamento/referência. |

## 3. Galerias e documentação já presentes em `articles/`

| Caminho | Conteúdo encontrado | Avaliação |
|---|---|---|
| `articles/giannini/` | Galeria com 71 arquivos JPG, 3 PDFs, miniaturas, `build.py`, `index.html` e template. | Galeria implementada; precisa de contextualização editorial e revisão dos nomes/legendas. |
| `articles/tube/` | Galeria com imagens JPG/PNG/GIF/JFIF/WEBP, 9 PDFs, miniaturas, `build.py`, `index.html` e template. | Acervo técnico já reunido; precisa de categorização e de um índice acessível. |
| `articles/galeriapy/` | Script Python e templates de galeria. | Estrutura de geração; não deve ser contabilizada como artigo. Verificar dependências e se ainda é utilizada. |

Os scripts `build.py` em `giannini/` e `tube/` indicam que já existe uma rotina local para gerar galerias e miniaturas. A documentação PDF está organizada em `articles/giannini/pdf/` e `articles/tube/pdf/`.

## 4. Artigos novos a manter

Estes dois arquivos atuais não possuem correspondente identificado entre os 32 textos de `oldsite/`:

1. `articles/porque-tube-amps-tem-som-melhor.html` — artigo explicativo sobre o comportamento e as características sonoras dos amplificadores valvulados.
2. `articles/super_tube_tx_am.html` — projeto/história do transmissor valvulado AM.

Devem permanecer no novo portal e ser classificados como conteúdo novo da fase HTML.

## 5. O que já foi feito na migração

- Estrutura do site em HTML estático criada.
- Página inicial, página Sobre e página Contato presentes.
- Menu global e identidade visual próprios.
- Índice de artigos em `articles/index.html`.
- Template HTML para artigos.
- Dois artigos com correspondência no acervo antigo: Champ 5F1 e Rossi Multi Tube.
- Dois artigos novos: “Por que Tube Amps têm som melhor?” e “Super Transmissor Valvulado AM”.
- Galeria Giannini criada com miniaturas e documentação.
- Galeria geral de imagens/esquemas criada.
- PDFs e imagens de vários projetos antigos já copiados para a nova estrutura.
- Scripts Python locais para geração de galerias/miniaturas.
- Site configurado para publicação estática via GitHub Pages.

## 6. Próximas etapas recomendadas

1. **Fechar a arquitetura de conteúdo:** definir categorias permanentes: Artigos, Projetos DIY, Esquemário/Galerias, História e Acervo técnico.
2. **Publicar páginas para os projetos que já têm arquivos:** Banana Booster, PlexiBass, Sabbra Cadabra, The Mover, Matador de Ruídos, MyAmp e transformadores.
3. **Recuperar os artigos técnicos ainda ausentes:** História dos Valvulados, Guia de Manutenção, Válvulas em Baixa Tensão, Tabela de Válvulas e Valvodrive.
4. **Resolver o esquemário Fender/Marshall:** decidir o que será hospedado localmente e o que será apenas referenciado externamente.
5. **Criar índice da galeria geral:** a galeria `articles/tube/` existe, mas não aparece como item próprio na listagem principal de artigos.
6. **Revisar conteúdo sujeito a envelhecimento:** lojas, serviços, links externos, vídeos e referências.
7. **Preservar autoria e direitos:** conferir atribuição, licenças e permissão de republicação de esquemas, PDFs, imagens e textos de terceiros.
8. **Fazer revisão final de navegação e SEO:** links internos, títulos, descrições, caminhos absolutos e correspondência entre URLs antigas e novas.

## 7. Critérios para fechar a migração

- **Migrado:** existe artigo/página atual equivalente e o conteúdo principal foi preservado.
- **Parcial:** existem imagens, PDFs, links ou trechos, mas falta a página/conteúdo principal ou a organização.
- **Não migrado:** não foi encontrada página ou documentação correspondente na nova estrutura.
- **Novo:** conteúdo criado na versão HTML sem correspondente identificado no acervo antigo.
- **Alias/duplicata:** página antiga que pode ser consolidada com outra, após conferência editorial.

