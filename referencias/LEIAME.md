# Referências do processo

O que cada referência resolve e o que serve ao processo. Mais nova em cima. Marcar **conferido** só o que o Claude leu na fonte.

## Pendentes (a levantar)
- **Livros de design de jogos**: *Game Design Workshop* (Tracy Fullerton; criar testando, com protótipos desde cedo) e *The Art of Game Design* (Jesse Schell). Pagos: o autor decide se compra.
- ***Game Programming Patterns***: o resto do livro (a amostra está lida, abaixo). Grátis no site do autor.
- **Palestras da GDC** sobre pré-produção e protótipos.
- **Controles de toque**: manuais da Apple e do Android (tamanho mínimo de toque); Parhi e colegas 2006 (tamanho de alvo para o polegar, citado por Zaman 2010; a conferir na fonte); estudos do grupo da Universidade de York (`yorku.ca/mack/mhci2013a.html`). **Descartado**: Baldauf e colegas 2015 (é sobre o celular como controle **de outra tela**, não sobre jogar na própria tela).
- Sites bloqueados na rede da sessão (24/11): `gameprogrammingpatterns.com`, `gdcvault.com`, `dl.acm.org`, `en.wikipedia.org`. O cartão de liberação não apareceu para o autor no celular; ele baixa e manda na conversa, ou libera nas configurações do ambiente.

## Game Programming Patterns, de Robert Nystrom (2014) · amostra oficial (lida em 24/11; `Nystrom_2014_Game_Programming_Patterns_amostra.pdf`: sumário, introdução, cap. 1 e cap. 2)
Livro sobre **organizar** o código de um jogo (não sobre gráficos ou física). O texto inteiro é grátis em `gameprogrammingpatterns.com`.
- **Boa arquitetura é a que facilita mudar** (cap. 1). O mais caro numa mudança é entender o código antes de mexer; separar as partes (desacoplar) diminui o que é preciso entender.
- **O outro lado**: abstração demais também atrapalha. Só deixar flexível o que com certeza vai mudar ("você não vai precisar disso").
- **Protótipo**: código jogado fora é legítimo para responder uma pergunta de design, mas **tem que ser jogado fora de verdade**; o risco clássico é "só limpa e vira o definitivo". Dica dele: escrever o protótipo de um jeito que obrigue a reescrever.
- "É mais fácil deixar divertido um jogo rápido de mudar do que deixar rápido um jogo divertido": manter o código flexível enquanto o design não assenta; otimizar o fundo só no fim.
- **Testes automáticos**: recomenda; boa parte do código de jogo dá para testar.
- **Cap. 2, Command**: cada botão aponta para uma **ação guardada como objeto**, e não direto para o código da ação. Assim dá para **trocar qual botão faz o quê** (o jogador reorganiza os controles), a IA dos inimigos usa as mesmas ações, e dá para desfazer e repetir. Serve ao modelo de controle próprio e à reforma do Expedição Galáctica.

## Zaman, Natapov e Teather (2010) · "Touchscreens vs. Traditional Controllers in Handheld Gaming" (lido em 24/11; `Zaman_Natapov_Teather_2010_Touchscreens_vs_controles.pdf`; Universidade de York, conferência Futureplay)
- **O teste**: 12 pessoas jogaram a mesma fase de *Assassin's Creed: Altair's Chronicles* 4 vezes no iPhone 3G (botões desenhados na tela) e 4 vezes no Nintendo DS (botões físicos).
- **Resultado**: no iPhone, **150% mais mortes** (6,0 contra 2,4) e **42% mais tempo**. Com treino a diferença cai, mas depois de 1 hora ainda eram 94% mais mortes. Todos os 12 preferiram o DS.
- **Causa apontada**: falta de retorno ao tato (o dedo não sente o botão) e o dedo cobrindo a tela.
- **Conclusão dos autores**: em vez de **imitar um controle físico na tela**, criar controles que aproveitem o que o toque faz bem. É a mesma intuição do autor ao querer tirar a cara de controle de videogame.
- **Pistas citadas no artigo** (a conferir nas fontes): alvo para o polegar de pelo menos **9,2 mm** (um alvo) e **9,6 mm** (vários alvos) (Parhi e colegas 2006); vibração e som no toque melhoram o desempenho (Brewster e outros).
- **Limites**: um jogo só, 12 pessoas, aparelho de 2009.

## "Method", de Mark Cerny (palestra no D.I.C.E. Summit 2002) (lido em 24/11 pela transcrição automática do vídeo oficial: `Cerny_2002_Method_transcricao.md`)
Cerny produziu Crash Bandicoot, Spyro e Jak and Daxter. A palestra é sobre jogos de ação com personagem, mas ele diz que vale, com adaptações, para outros gêneros.
- **Quatro pilares**: 1) **pré-produção separada da produção**; 2) o **primeiro jogável "publicável"**; 3) design dividido em **macro e micro**; 4) **testes de jogabilidade** (ver pessoas jogando).
- **Pré-produção**: é caótica e **não dá para agendar**; segundo ele, ~80% dos erros de um jogo nascem nela (opinião dele). Equipe pequena e a melhor possível. Faz-se uma série de **protótipos de "fase de verdade"** (arte, mecânica e tecnologia juntas); ele prevê que **o 5º** define o jogo, e os anteriores são **jogados fora**. Nada da pré-produção é feito para o público.
- **O que se decide na pré-produção**: os **"3 C": personagem, câmera e controle** (sem eles, protótipo de jogabilidade não diz nada); o **visual próprio, dentro do jogo** (não em desenho solto); a **tecnologia-chave** que define a sensação do jogo; e, em jogo **"holístico"** (partes ligadas por inventário, habilidades ou história, como Zelda), também a maior parte dos elementos e a história.
- **Tecnologia em duas trilhas**: a tecnologia definitiva é feita em paralelo com uma provisória e simples, só para testar a jogabilidade. O que se aprende nos protótipos ajusta a definitiva.
- **Sem marcos tradicionais na pré-produção**, mas com **prazo-limite** combinado e **entregas finais** claras.
- **Primeiro jogável publicável** (lista dele): duas fases com qualidade final; tudo o que o personagem faz, definido e animado; inimigos e obstáculos definidos; as funções locais e as globais necessárias; tecnologia básica pronta; direção de arte no lugar; um pouco de variedade; e o **tamanho do jogo** definido (quantas fases, de que tamanho). Com isso, o cronograma da produção sai quase sozinho (quanto tempo levou cada fase). **Tese central: o jogo não melhora sozinho na produção**; se o primeiro jogável não for bom, muda-se ou para-se.
- **Macro design**: ~5 páginas no fim da pré-produção: personagem e movimentos, mecânicas especiais, estrutura e tamanho das fases, o que se faz nelas, como se ligam, e uma **tabela de uma página** com o que acontece em cada fase (mostra se a variedade está bem distribuída). Mais a história e arte conceitual. **Contra o documento de 100 páginas** feito antes de jogar. O **micro design** (cada fase em detalhe) é feito durante a produção.
- **Testes de jogabilidade**: 2 a 5 vezes no projeto, com pessoas do público; **observar o que fazem, não o que dizem**; números (onde morrem, quanto tempo levam) junto com a linguagem do corpo.
- **Cuidados**: é contexto de estúdio, com equipe e milhões de dólares; para um autor sozinho, adaptar (ele mesmo diz que equipe pequena pode levar mais tempo). Transcrição automática: conferir no vídeo antes de citar frase exata.

## O que as referências de 24/11 dizem juntas (síntese do Claude, para a proposta do processo)
- **Pré-produção é para descobrir o jogo, e termina num jogável** (Cerny; Game Studios: "jogável primeiro"). O Expedição Galáctica nunca teve esse ponto de chegada definido.
- **Decidir cedo o que é caro de mudar**: personagem, câmera e controle juntos, o visual próprio dentro do jogo e a tecnologia-chave (Cerny). Bate com a fase Direção de arte decidida em 24/11; diferença: Cerny põe o **personagem** junto da câmera e do controle.
- **O Expedição Galáctica é um jogo "holístico"** (inventário, reputação, história e locais ligados): pelo Cerny, isso exige decidir na pré-produção a maior parte dos elementos e a história. A lore e o fio condutor entram aqui.
- **Protótipo é para jogar fora** (Cerny e Nystrom). O protótipo do espaço (v9 a v23d) é tecnologia-chave; a reforma deve decidir o que se reaproveita e o que se reescreve.
- **Documento curto e testado**, não grande e antecipado (Cerny; medição do Game Studios).
- **Controle feito para o toque, não imitando botões físicos** (Zaman 2010); botões ligados a ações trocáveis (Nystrom, Command).
- **Organização e testes automáticos desde o começo** (GTA do Guanabara; Nystrom).

## Claude Code Game Studios (lido em 24/11; conferido no ramo `teste-game-studios` do `imersaogit`)
Modelo de projeto para o Claude Code (Donchitos, licença MIT) com 49 agentes, 75 comandos e 62 modelos de documento. No ramo há só a instalação (13/11), sem uso.
- **Dois caminhos**: o **leve** (padrão): algumas perguntas → resumo de uma página (`game-brief`) → protótipo jogável → depois uma funcionalidade por sessão, testada e salva. O **estúdio**: 7 fases (conceito, desenho dos sistemas, preparação técnica, pré-produção, produção, polimento, lançamento), com checagem entre fases (`gate-check`), um documento por sistema, registros de decisões técnicas (ADR) e planejamento em etapas.
- **Medição do próprio autor do modelo** (não é estudo revisado): o mesmo jogo feito com 1 documento antes do código e com 30; os dois funcionaram, e o de 30 ficou **em último** na avaliação às cegas e no teste com pessoas. Os documentos a mais deram rastreabilidade, não um jogo melhor.
- **O que serve ao processo**: jogável primeiro; resumo de uma página; **guia de identidade visual** ("art bible", 9 seções) logo depois do conceito e antes do desenho dos sistemas; checagem entre fases (o que precisa estar pronto para entrar e para sair); registro de decisões; "o jogo é aberto e olhado" antes de dar algo por pronto (print guardado como prova); valores de ajuste num arquivo de dados.
- **Teorias citadas** (a conferir nas fontes): MDA (mecânica, dinâmica, estética), Teoria da Autodeterminação (autonomia, competência, vínculo), estado de fluxo (desafio × habilidade), tipos de jogador de Bartle.
- **Cuidado**: é muita peça. Pegar as ideias, não o pacote inteiro.

## GTA, de Gustavo Guanabara (lido em 24/11; `github.com/gustavoguanabara/gta`, público)
Jogo de mundo aberto visto de cima, feito "de forma agêntica" (com agentes de IA) pelo criador do Curso em Vídeo, de 13 a 22/11/2026, em cerca de 270 commits e ~14 mil linhas de JavaScript, sem bibliotecas.
- **Código separado por assunto** (`src/render`, `physics`, `world`, `input`, `ui`, `story`, `core`), não num arquivo só.
- **Conteúdo fora do motor**: a história (missões, personagens, itens, falas) mora em arquivos de texto em `story/`; dá para criar outra história sem mexer no código. Tem um **editor próprio** (`setup/`, em Python) que valida as referências entre missões, personagens e itens.
- **Testes automáticos** desde o primeiro dia (10 arquivos: mapa, física, caminhos, save, inventário, controles do celular, leitura da história).
- **Uma funcionalidade por vez**, numerada (`001-engine-city-base`, `005-dialogue-web-modal`), juntada ao principal quando pronta; versões com histórico no README.
- **Controle no celular**: analógico virtual a pé; ao dirigir, volante horizontal ancorado onde o dedo tocou primeiro; interface que se adapta a retrato e paisagem.
- **O que serve ao processo**: escopo pequeno e claro desde o começo; organização e testes desde o primeiro dia; conteúdo separado do motor (é o "regras num bloco de dados" da reforma do Expedição Galáctica).

## O que as duas mostram em comum
Escopo pequeno e claro no começo, algo jogável cedo, organização e testes desde o primeiro dia. Foi o que faltou no começo do Expedição Galáctica, que nasceu como teste das capacidades do Claude e virou projeto no caminho.
