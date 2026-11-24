# Referências do processo

O que cada referência resolve e o que serve ao processo. Mais nova em cima. Marcar **conferido** só o que o Claude leu na fonte.

## Pendentes (a levantar)
- **Livros de design de jogos**: *Game Design Workshop* (Tracy Fullerton; criar testando, com protótipos desde cedo) e *The Art of Game Design* (Jesse Schell). Pagos: o autor decide se compra.
- ***Game Programming Patterns***: o resto do livro (a amostra está lida, abaixo). Grátis no site do autor.
- **Palestras da GDC** sobre pré-produção e protótipos.
- **Controles de toque**: manuais da Apple e do Android (tamanho mínimo de toque); Parhi e colegas 2006 (tamanho de alvo para o polegar, citado por Zaman 2010; a conferir na fonte); estudos do grupo da Universidade de York (`yorku.ca/mack/mhci2013a.html`). **Descartado**: Baldauf e colegas 2015 (é sobre o celular como controle **de outra tela**, não sobre jogar na própria tela).
- Sites bloqueados na rede da sessão (24/11): `gameprogrammingpatterns.com`, `gdcvault.com`, `dl.acm.org`, `en.wikipedia.org`. O cartão de liberação não apareceu para o autor no celular; ele baixa e manda na conversa, ou libera nas configurações do ambiente.

## "Finishing a Game", de Derek Yu (17/09/2010) (lido em 24/11; `Yu_2010_Finishing_a_Game.pdf`, baixado pelo autor do blog dele, completo: 15 dicas e o fecho)
Relato de prática do criador do Spelunky (não é pesquisa). Tese: **terminar é uma habilidade**, não só uma etapa.
1. **Escolher uma ideia com potencial**: a que você quer fazer (o processo é gostoso), quer ver pronta e sabe fazer, **e** cabe no tempo e nos recursos que você tem.
2. **Começar o jogo de fato**: escrever a ideia, o documento ou montar o motor **não é começar**; "um jogo dá para jogar".
3. **Não fazer a própria tecnologia se não precisar**; o Spelunky original foi feito no Game Maker.
4. **Protótipo primeiro**, com o que tiver à mão.
5. **O centro do jogo (as ações básicas) tem que ser divertido**; ele guia o resto e é o que sobra quando for preciso cortar.
6. Parceiros bons, ou trabalhar sozinho enquanto der; usar arte e som provisórios.
7. **A parte chata é normal**: menus, transições, salvar e carregar; dimensionar o projeto para não afogar nela.
8. Usar prazos de verdade (concursos, eventos).
9. **Seguir em frente**: travou numa parte, faça a próxima; tenha o esboço do jogo inteiro.
10. Cuidar da saúde física e mental.
11. **Parar de dar desculpa para recomeçar do zero**: o código sempre vai estar bagunçado; recomeçando, você chega no mesmo ponto de novo. Se a bagunça atrapalha de verdade, faça uma "cirurgia" localizada.
12. **Ideia nova que obrigaria a refazer o jogo: guarde para o próximo.**
13. **Cortar**: atrasou, corte até a borda do que é comprovadamente divertido.
14. **Se desistir, diminua o próximo projeto**, não aumente.
15. **Os últimos 10% levam muito tempo** (detalhes, polimento).
- **Alerta para o Expedição Galáctica**: as dicas 11, 12 e 14 vão contra "recomeçar do zero" e "jogo cada vez maior". Por isso a decisão de 24/11 é **do zero nas decisões, não no material**, e a pré-produção precisa terminar com um escopo **menor e fechado**.
- Links citados no texto (fóruns, IGF, Ludum Dare): não são necessários.

## Hunicke, LeBlanc e Zubek (2004) · "MDA: A Formal Approach to Game Design and Game Research" (lido em 24/11; `Hunicke_LeBlanc_Zubek_2004_MDA.pdf`; oficina da AAAI 2004; ensinado na GDC de 2001 a 2004)
- **Três camadas**: **Mecânica** (as regras e os dados: ações, armas, dados, números), **Dinâmica** (o que acontece quando as regras rodam com o jogador: blefe, acampar, a diferença entre ricos e pobres no Banco Imobiliário que só cresce) e **Estética** (as emoções que se quer provocar no jogador).
- **Dois pontos de vista**: o designer constrói de baixo para cima (mecânica → dinâmica → estética); o jogador sente de cima para baixo. Pensar a partir do jogador leva a um design **guiado pela experiência, não por lista de funções**.
- **Oito tipos de diversão** (em vez de "divertido"): **Sensação** (prazer dos sentidos), **Fantasia** (faz de conta), **Narrativa** (drama), **Desafio** (corrida de obstáculos), **Companheirismo** (social), **Descoberta** (território desconhecido), **Expressão** (deixar sua marca, se descobrir) e **Passatempo** ("submission"). Cada jogo mistura vários, em doses diferentes.
- **Uso no processo**: definir as estéticas desejadas → pensar as dinâmicas que as produzem → só então escolher as mecânicas; depois **testar e ajustar** os números em ciclos. O exemplo do "pega-pega com bebê" mostra que mudar a estética-alvo muda a mecânica inteira.
- **Para o Expedição Galáctica** (sugestão do Claude): escrever no resumo do jogo as 2 ou 3 estéticas principais (candidatas: Descoberta, Fantasia, Desafio, Narrativa) serve de bússola para cortar o que não serve a elas.

## Washburn, Sathiyanarayanan, Nagappan, Zimmermann e Bird (2016) · "What went right and what went wrong: an analysis of 155 postmortems from game development" (lido em 24/11; `Washburn_et_al_2016_155_postmortems.pdf`; conferência ICSE 2016, com revisão por pares; Instituto de Tecnologia de Rochester e Microsoft Research)
- **O estudo**: 155 relatos do site Gamasutra (16 anos), classificados em 22 categorias. 74% das equipes tinham até 20 pessoas.
- **O que mais deu certo**: **design do jogo (50%)**: um "gancho" que prende o jogador e **visão clara**; **processo (43%)**: tempo de planejamento antes de produzir, **protótipos** e ciclos curtos ("um mês a mais de pré-produção faz toda a diferença", de um dos relatos); equipe (40%); arte (39%).
- **O que mais deu errado**: imprevistos (37%; pior em equipes novas); **cronograma (25%)**: estimativa otimista, tarefas esquecidas, mudanças de design no fim; **processo (24%)**: pouco planejamento antes de começar ("cada um tinha uma imagem diferente do jogo na cabeça"); **design (22%)**: **ambicioso demais** ("cada função parecia possível, mas somadas eram uma quantidade enorme de trabalho") e conceitos que confundiam o jogador.
- **Conselhos**: conceito bem definido antes de produzir; pensar na execução ao desenhar e ter plano B; testar com jogadores os conceitos-chave antes de lançar; listar todas as tarefas para estimar cada uma.
- **Diferenças**: equipes pequenas (até 20) relataram design bom mais vezes (61% contra 50%), mas **imprevistos bem mais vezes (50% contra 26%)**. Quem publicou sozinho testou melhor, mas teve ferramentas piores.
- **Divergência com Cerny e Nystrom**: muitas equipes **aproveitaram o protótipo como base** do jogo, e relatam isso como acerto.
- **Limites**: relatos escritos por quem quis publicar; classificação feita pelos autores.

## Aleem, Capretz e Ahmed (2016) · "Game development software engineering process life cycle: a systematic review" (lido em 24/11; `Aleem_Capretz_Ahmed_2016_ciclo_de_producao_revisao.pdf`; *Journal of Software Engineering Research and Development* 4:6, com revisão por pares, acesso aberto)
- **O estudo**: revisão de **148 artigos acadêmicos** de 2000 a 2015 sobre o processo de fazer jogos. É mais um **mapa da pesquisa** do que um guia prático.
- **Fases**: divide em **pré-produção, produção e pós-produção** e mostra que outros autores usam de 4 a 6 fases. A mais completa citada (Ramadan e Widyani 2013): **início** (conceito bruto), **pré-produção** (design e protótipo), **produção**, **teste**, **beta** (testadores de fora) e **lançamento**.
- **Na pré-produção**, os temas são: gestão, requisitos (difíceis porque "diversão" não se mede como função), documento de design, **protótipo** (esclarece as mecânicas e permite avaliar a experiência cedo), ferramentas e **gestão de riscos**.
- **Processos**: cascata é difícil de voltar atrás; os métodos ágeis (ciclos curtos) são os mais usados em jogos; vários autores defendem o modelo **incremental** (cascata por fora, ciclos por dentro).
- **Divergência com Cerny**: a revisão diz que um documento de design **completo** leva a um jogo melhor; Cerny é contra o documento grande antes de jogar. Os dois concordam que o documento ruim causa retrabalho.
- **Conclusão dos autores**: ainda não há um conjunto firme de boas práticas para jogos; a pós-produção (testes, qualidade, marketing) é a menos estudada.

## Politowski, Petrillo, Ullmann e Guéhéneuc (2021) · "Game industry problems: An extensive analysis of the gray literature" (lido em 24/11; `Politowski_et_al_2021_Game_industry_problems_preprint.pdf`, pré-print do arXiv 2009.02440v3; publicado na revista *Information and Software Technology* 134, 2021, com revisão por pares)
- **O estudo**: **200 relatos de fim de projeto** ("postmortems": o que deu certo e o que deu errado), de 1997 a 2019, com **927 problemas** em 20 tipos. Um dos autores é da Unijuí (RS).
- **Resultado geral**: 46% dos problemas são de produção, 45% de gestão e 9% de negócio. Os mais comuns: **técnicos e de design do jogo (11% cada)**, depois equipe (8%). **A maior parte das causas é de pessoas, não de tecnologia.** Problemas técnicos e de design diminuíram com o tempo; de marketing foram os que mais cresceram.
- **As 10 causas mais comuns**: falta de gente; ambiente de trabalho; marketing errado; **subestimar o trabalho** (um relato: estimativa errada em mais de 700%); **visão de design pouco clara**; **jogo sem graça** ("lack of fun"); limites da plataforma e da tecnologia; **design complexo demais**; ferramentas inadequadas; equipe desalinhada.
- **Sugestões dos autores** (seção 6), as que servem a um autor sozinho:
  - **Visão clara do design**: menos documento parado, que fica velho logo; **mais tempo de pré-produção, protótipos e testes com jogadores** até o centro do jogo e a diversão estarem claros.
  - **Achar a diversão**: reservar tempo para polir mecânica, arte e história; testar muito com jogadores.
  - **Design simples**: simplificar estilo visual, cenário e conquistas; planejar as fases antes de produzir; atenção ao uso da câmera.
  - **Plataforma**: entender os limites do aparelho-alvo **antes** de se comprometer; o jogo deve **degradar com elegância** em aparelhos fracos e melhorar nos fortes (é o que as qualidades BAIXA a MÁXIMA do Expedição já fazem).
  - **Ferramentas**: escolher motor e ferramentas **na pré-produção**, porque trocar na produção custa caro.
  - **Estimativa**: não confiar só na intuição; guardar dados dos projetos passados para estimar os próximos.
- **Processo**: a maioria dos estúdios divide em pré-produção (equipe pequena, protótipo, achar a diversão), produção e pós-produção. Os relatos quase nunca falam de **testes automáticos**, só de testes com jogadores; os autores suspeitam que o teste é fraco na indústria.
- **O que ele diz de outros estudos** (seção 5; Washburn já conferido na fonte, acima; os outros a conferir): Callele 2005 (50 relatos: a maioria dos fracassos vem da **passagem mal feita da pré-produção para a produção**); Petrillo 2009 (20 relatos: escopo, funções inchando e cortes de funções); Kanode e Haddad 2009 (manter o escopo realista e reservar tempo para explorar); Edholm 2017 (45% dos relatos citam "crunch", trabalho em excesso no fim).
- **Limites**: relatos escritos por quem quis publicar (mais estúdios que deram certo); classificação feita pelos autores.

## Politowski, Fontoura, Petrillo e Guéhéneuc (2016) · "Are the old days gone? A survey on actual software engineering processes in video game industry" (lido em 24/11; `Politowski_et_al_2016_Old_days_gone_preprint.pdf`; oficina GAS, junto da conferência ICSE 2016)
- **O estudo**: 20 relatos de projetos de 2010 em diante; o processo de cada um foi desenhado e classificado.
- **Resultado**: **55% iterativos** (ciclos curtos, cada um entregando algo que funciona), **30% em cascata** (uma fase só começa quando a anterior termina), **10% híbridos** (cascata na pré e pós-produção, ciclos na produção) e **5% improvisados**. 45% usaram práticas ágeis declaradas (como Scrum).
- **Conclusão**: o modelo em cascata ("planejar tudo para três anos") diminuiu, mas não sumiu; ciclos curtos são o mais comum. Para o Expedição: confirma a regra "protótipo com pergunta" e as entregas por versão.
- **Limite**: só 20 relatos.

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
- **Comparando com as pesquisas de relatos de projetos** (Politowski 2021, que também resume Callele, Petrillo, Kanode e Washburn): os problemas mais comuns são exatamente os que o Cerny ataca: **escopo grande demais, estimativa otimista, visão de design pouco clara, jogo sem graça e pré-produção pulada ou mal fechada**. As soluções que os desenvolvedores propõem também batem: mais protótipo e teste com jogadores na pré-produção, documento curto e vivo, design simples, escolher ferramentas e conhecer o aparelho-alvo antes de produzir. **Divergência**: as pesquisas falam pouco de testes automáticos; Nystrom, o Game Studios e o GTA do Guanabara recomendam.
- **Pontos de acordo entre quase todas** (Cerny, Washburn, Politowski, Aleem, Yu, Game Studios): separar pré-produção de produção; protótipo cedo; centro do jogo divertido e visão clara antes de produzir; escopo realista e disposição para cortar; testar com jogadores observando o que fazem.
- **Divergências a decidir na proposta**: (1) **protótipo jogado fora** (Cerny, Nystrom) ou **aproveitado** (muitos relatos do Washburn); (2) **documento curto** (Cerny, Game Studios, Politowski) ou **completo** (revisão do Aleem); (3) **fazer a própria tecnologia** (Cerny: a tecnologia-chave é feita na pré-produção) ou **usar o que existe** (Yu). Para o Expedição, a dobra, a lente e o disco já são tecnologia própria; o resto pode vir de biblioteca (ver a escolha de motor na reforma).
- **Medir o próprio processo**: os relatos de fim de projeto ("postmortem": o que deu certo e o que deu errado) são a fonte de todas essas pesquisas. Sugestão do Claude: o processo do autor termina cada fase com um relato curto desses, que vira matéria para melhorar o processo.
- **Ciclos curtos** são o processo mais comum hoje (Politowski 2016: 55% iterativos), mas a pré-produção continua separada da produção na maioria dos estúdios (Politowski 2021). Os dois convivem: ciclos curtos **dentro** de cada fase.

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
