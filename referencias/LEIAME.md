# Referências do processo

O que cada referência resolve e o que serve ao processo. Mais nova em cima. Marcar **conferido** só o que o Claude leu na fonte.

## Pendentes (a levantar)
- **Livros de design de jogos**: *Game Design Workshop* (Tracy Fullerton; criar testando, com protótipos desde cedo) e *The Art of Game Design* (Jesse Schell). Pagos: o autor decide se compra.
- ***Game Programming Patterns*** (Robert Nystrom): livro grátis na internet sobre organização de código de jogo. Site bloqueado pela rede da sessão (24/11).
- **"The Method"** (Mark Cerny, palestra de 2002): pré-produção antes da produção. A conferir onde ver (GDC Vault bloqueado pela rede da sessão, 24/11).
- **Palestras da GDC** sobre pré-produção e protótipos.
- **Controles de toque no celular** (para a Direção de arte do Expedição Galáctica): manuais da Apple (abre na rede da sessão) e do Android (tamanho mínimo de toque); estudos de controles na tela (pista do Claude, de memória, a conferir: Baldauf e colegas, 2015).
- Sites bloqueados em 24/11: `gameprogrammingpatterns.com`, `gdcvault.com`, `dl.acm.org`, `en.wikipedia.org`. Opções: pedir a liberação na sessão (cartão de aprovação para o autor) ou o autor baixa pelos links.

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
