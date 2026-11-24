# Processo de criação de jogos · versão 1 (APROVADO pelo autor em 24/11/2026)

**Estado**: **aprovado por inteiro pelo autor em 24/11/2026**, item por item (as marcas "Aprovado" em cada parte). Mudanças futuras: corrigir no lugar, com uma linha "antes: ...".
**Fontes**: todas em `referencias/LEIAME.md`. Entre colchetes, de onde veio cada escolha.
**Regra da versão 1**: enxuta. Poucas peças, aplicadas logo, ajustadas com o uso [decisão do autor, 24/11; medição do Game Studios].

---

## 1. Cinco princípios
1. **Jogável antes de documento.** Uma ideia só conta quando dá para jogar [Yu, dica 2; Cerny; Game Studios]. **Aprovado pelo autor em 24/11**, com este texto. Como se aplica: antes do protótipo, só a pergunta e o palpite; o registro completo vem depois, com o que foi confirmado jogando. Vale para a sensação de jogar (controle, câmera, ritmo, diversão); lore, nomes e números de tabela podem ficar no papel. Decisões de sensação tomadas só no papel são palpites até serem testadas (ex.: relógio, prisão, contêiner e fuga, de 11/11).
2. **Decidir cedo o que é caro de mudar; deixar para jogar o que é barato.** Câmera, controle, personagem, visual próprio e tecnologia-chave são caros; números de tabela são baratos [Cerny, "3 C"; regra "Como decidir" do autor, 11/11]. **Aprovado pelo autor em 24/11**, com este texto. "Caro" = quanto trabalho dá mudar depois (sessões, tokens, risco de quebrar o que funciona e de refazer telas aprovadas), não esforço do computador; quanto mais coisas dependem de uma decisão, mais cara ela fica com o tempo.
3. **Escopo pequeno e fechado.** Cortar até a borda do que é comprovadamente divertido [Yu, dicas 13 e 14; Washburn: design ambicioso demais em 22% dos relatos; Politowski: subestimar o trabalho]. **Aprovado pelo autor em 24/11.** Como se aplica: o tamanho do jogo (planetas, **sistemas**, missões, inimigos, telas) é decidido no Conceito e não cresce no meio; ideia nova vai para a **caixa de entrada**. "Pequeno" = do tamanho que cabe no tempo do autor, medido de verdade (o autor abriu mão de economizar tempo, 24/11). **Sistema** = conjunto de regras que funcionam juntas (combate, mochila, loja, reputação, relógio...); cada um conversa com os outros, por isso cada novo custa mais. **Caixa de entrada** = lista de ideias novas anotadas sem mexer no trabalho atual, revista no fim de cada fase.
4. **Observar quem joga, não perguntar o que quer.** O que a pessoa faz vale mais que o que ela diz [Cerny; Washburn; Politowski]. **Aprovado pelo autor em 24/11, com ajuste**: observar de três jeitos: (a) **ao vivo**, quando der, sem ajudar; (b) **gravação de tela feita pela própria pessoa** (gravador embutido do celular) e enviada ao autor; (c) **telemetria no protótipo**: o jogo anota, sem nome nem dado pessoal, onde a pessoa morreu, travou ou desistiu, o tempo por trecho, **onde o dedo tocou** (mapa de calor dos toques), o aparelho e o FPS; no fim, um botão "Enviar relatório" abre o WhatsApp da pessoa com o relatório pronto e ela decide se envia (sem servidor; cuidado com a LGPD) [Cerny, mapa de mortes do Crash 2; sugestão do Claude]. Depois, uma conversa curta ("o que você achou que tinha que fazer aqui?") compensa em parte a falta da reação ao vivo. Testadores candidatos: o amigo do autor, família e conhecidos (melhor ainda se jogarem pouco).
5. **Tudo registrado, com origem, e cada fase fecha com um relato** do que deu certo e do que deu errado [Politowski e Washburn usam esses relatos como fonte; Decisões e Histórico do Expedição]. **Aprovado pelo autor em 24/11.** O relato de fase tem uma página e três listas: o que deu certo, o que deu errado e o que mudar no processo; alimenta a versão seguinte do processo.

**Os cinco princípios estão aprovados (24/11).**

## 2. As fases, com porta de entrada e de saída
**Estrutura aprovada pelo autor em 24/11** (5 fases, cada uma com a sua porta de saída: a lista do que precisa estar pronto para a fase acabar). O conteúdo de cada fase ainda passa item por item.
Cada fase só começa quando a anterior passou pela porta. Dentro das fases, o trabalho anda em **ciclos curtos** [Politowski 2016: 55% dos projetos iterativos; Aleem: modelo incremental].

### Fase 0 · Conceito (uma página)
- **O que se faz**: uma página com: o jogo em duas frases; para quem; as **2 ou 3 estéticas** principais (o que o jogador deve sentir) [MDA]; os **verbos centrais** (o que o jogador faz a cada minuto) [Yu, dica 5]; a **plataforma e seus limites** [Politowski, sugestão 7]; o **tamanho-alvo** do jogo e a lista do que ele **não** é [Yu, dica 1; Washburn].
- **Porta de saída**: o autor aprova a página.
- **Aprovada pelo autor em 24/11** (os seis itens e a porta).

### Fase 1 · Pré-produção (descobrir o jogo)
- **Protótipos com pergunta**: cada protótipo diz a pergunta, se é **descartável** ou **base** (ver 3.1), e termina quando ela tiver resposta [Cerny; Nystrom; regra da pré-produção do autor, 24/11].
- **Ordem das perguntas**: 1) **personagem, câmera e controle juntos** [Cerny, "3 C"]; 2) **visual próprio, dentro do jogo**, não em desenho solto [Cerny]; 3) **tecnologia-chave** (o que define a sensação do jogo) e os limites do aparelho [Cerny; Politowski]; 4) num jogo com partes ligadas por inventário, reputação e história, **os elementos principais e a história** [Cerny, jogo "holístico"].
  - **Ordem aprovada pelo autor em 24/11**, com estes esclarecimentos:
    - **1, os "3 C"**: decididos juntos, num mesmo protótipo, porque mudar um obriga a ajustar os outros (não viram um sistema só). Personagem = o que o jogador controla (aparência, tamanho na tela, movimento, ações); câmera = de onde vê (distância, ângulo, como segue); controle = como os dedos viram ações. Valem para cada "personagem" que o jogador controla (no Expedição: a nave e o herói a pé).
    - **2, visual próprio**: decide as **regras de desenho** e o **guia de identidade**, provados no jogo, no aparelho, em movimento, com **um exemplo de cada tipo, de preferência os difíceis** (ex.: um personagem fora do padrão humano, um chefão grande, um animal que se move diferente). Não se desenham todos os personagens; o resto é produção, seguindo o guia.
    - **3 e 4 conversam pelo Conceito**: o Conceito dá a ideia geral; o 3 mede os limites reais no aparelho; o 4 faz a lista de personagens, lugares e itens dentro desses limites. Se o 4 pedir além do limite: melhorar a tecnologia ou cortar (decisão do autor, caso a caso). Comportamento dos personagens entra por exemplos representativos.
    - A ordem é a de **fechar** as decisões, não uma fila rígida; a lore pode andar em paralelo.
- **Tecnologia em duas trilhas**: a definitiva anda em paralelo com uma provisória e simples, só para testar a jogabilidade [Cerny].
- **Ferramentas escolhidas aqui** (motor, bibliotecas), porque trocar na produção custa caro [Politowski, sugestão 9].
- **Regras de tecnologia aprovadas pelo autor em 24/11** (as três): (1) **própria só no que define o jogo**, o resto pronto [Yu, dica 3; Cerny]; (2) **duas trilhas** [Cerny]; (3) **ferramentas escolhidas na pré-produção**, **incluindo continuar em HTML, virar aplicativo Android ou usar um motor** (ex.: Godot). Como se escolhe: referências (regra de 15/11) → resumo de prós e contras para o caso do jogo → **um protótipo descartável igual para cada candidata**, medido no aparelho (FPS, tamanho, memória, trabalho) → o autor decide. Bibliotecas se misturam (cuidado com peso e conflitos, testar a mistura no aparelho); motor é quase tudo ou nada. Decide-se depois do Conceito (item plataforma) e junto da pergunta 3.
- **Prazo-limite** combinado no começo da fase, para a pré-produção não virar eterna [Cerny]. **Regra aprovada pelo autor em 24/11; o número é decidido depois do Conceito**, quando o tamanho do jogo estiver definido. No prazo, o autor decide: seguir, dar mais um prazo curto ou diminuir o jogo. Referência: Cerny fala em 6 a 9 meses para equipe grande e "um ano" para equipe pequena, em tempo integral; o ritmo do autor é de ~1h30 por dia (04/11).
- **Porta de saída** (as três juntas) [Cerny]:
  1. **Primeiro jogável**: um trecho pequeno com **qualidade final**, mostrando tudo o que o jogador faz, os inimigos ou obstáculos, a tecnologia-chave pronta, a direção de arte e um pouco de variedade.
  2. **Resumo macro** de ~5 páginas e uma **tabela de uma página** do jogo inteiro (o que acontece em cada parte); a história firme.
  3. **Teste com pessoas** jogando o primeiro jogável, observadas.
- **Decisão na porta**: seguir, mudar ou **diminuir**. Se o primeiro jogável não for bom, a produção não vai consertar [Cerny; Yu, dica 14].
- **Porta de saída aprovada pelo autor em 24/11.** Se o primeiro jogável não for bom, o jogo **não sai** da pré-produção; três caminhos, à escolha do autor: (1) **ajustar** (nova versão do trecho, guiada pelos testes; o Cerny conta umas cinco tentativas até o jogo se definir); (2) **diminuir** (volta ao Conceito); (3) **parar ou guardar** e levar o aprendizado a outro jogo. Dentro do prazo-limite, ajusta-se à vontade; no prazo, escolhe-se. Nada se perde: fica nas Decisões e no relato de fase. O "primeiro jogável" é o que a indústria chama de **"vertical slice"** (de memória do Claude, a conferir).
- **Fase 1 (pré-produção) aprovada por inteiro em 24/11.**

### Fase 2 · Produção (construir o jogo)
- **Uma funcionalidade por ciclo**, testada e salva antes da próxima [Game Studios; GTA do Guanabara].
- **Detalhe de cada parte feito na hora** (o "micro design"), sem quebrar o resumo macro [Cerny].
- **Caixa de entrada**: ideia nova não entra no meio; a que obrigaria a refazer o jogo vai para o **próximo jogo** [regra do autor, 24/11; Yu, dica 12].
- **Estimativa pelos tempos reais** do primeiro jogável, não por intuição [Cerny; Politowski, sugestão 4].
- **Testes automáticos** e **abrir o jogo e olhar** antes de dar algo por pronto [Nystrom; Game Studios; GTA; protocolo de testes do Expedição].
- **Testes com pessoas** de 2 a 5 vezes ao longo da produção [Cerny].
- **Fase 2 (produção) aprovada pelo autor em 24/11**, com estes esclarecimentos:
  - **Funcionalidade** = um pedaço do jogo que o jogador usa ou vê funcionando e que dá para testar sozinho; cabe numa frase do ponto de vista do jogador (ex.: "o jogador compra granadas na loja da estação"). Um sistema grande vira várias funcionalidades (ex.: reputação → ganhar com missão; desconto na loja; recusa de entrada). Mudar cor ou número é **ajuste**, e vários ajustes podem ir juntos.
  - **Convivência com o combinado "o máximo possível por versão"**: numa mesma sessão podem sair várias funcionalidades, mas cada uma é terminada, testada e salva antes de começar a próxima; não deixar várias pela metade.
  - **Macro e micro**: o macro (resumo de ~5 páginas e tabela) dá uma linha por parte do jogo; o micro (mapa, posições, falas, números) é feito na hora de construir aquela parte. O micro pode melhorar a parte, mas não quebrar o macro (sistema novo ou mudança de papel vai para a caixa de entrada). As maquetes de tela antes do código já são um micro.

### Fase 3 · Acabamento (os últimos 10%)
- Polimento, cortes finais e o **acabamento da "parte chata"**, que já entra no plano desde o começo [Yu, dicas 7, 13 e 15]. **Aqui não se decide, se completa**: todas as telas de menu prontas (não só as do primeiro jogável), transições, casos de erro (o celular fecha no meio do salvamento, falta espaço), telas de opções e de carregamento.
- **O que é decidido antes, na pré-produção**: a aparência dos menus (guia visual, pergunta 2); quais telas existem (resumo macro); as **regras de salvar** (pergunta 4, elementos principais; testadas no primeiro jogável, pelo princípio 1). No Expedição, os pontos de salvamento na enfermaria e a "foto" ao sair já estão nas Decisões (tema 2), como palpite a testar.
- **Porta de saída**: o autor joga do começo ao fim sem travar.
- **Fase 3 aprovada pelo autor em 24/11**, com esta correção (separar decidir de completar).

### Fase 4 · Lançamento e relato
- Publicar e escrever o **relato final**; ele alimenta a versão 2 do processo [Politowski; Washburn].
- **Fase 4 aprovada pelo autor em 24/11.** Publicar só quando o autor pedir.
- **As cinco fases estão aprovadas (24/11).**

## 3. As três divergências entre as fontes, com a recomendação do Claude
1. **Protótipo jogado fora ou aproveitado?** [Cerny e Nystrom: fora; Washburn: muitos aproveitam e dão certo]. **Recomendação**: declarar no começo de cada protótipo. O **descartável** responde uma pergunta e é apagado de verdade. O **base** já nasce organizado (partes separadas, regras em dados, testes) e pode virar o jogo. **Aprovado pelo autor em 24/11.** Caso do Expedição: o protótipo do espaço nasceu descartável e cresceu (o risco descrito pelo Nystrom); a reforma decide o que dele se reaproveita.
2. **Documento curto ou completo?** [Cerny, Game Studios, Politowski: curto e vivo; Aleem: completo]. **Recomendação**: curto antes de jogar (conceito de 1 página, resumo macro de ~5), completo **por acúmulo**: o registro de decisões, que cresce a cada decisão, faz o papel do documento completo. **Aprovado pelo autor em 24/11** (junto da porta de saída da pré-produção).
3. **Tecnologia própria ou pronta?** [Cerny: a tecnologia-chave é feita na pré-produção; Yu: não reinventar]. **Recomendação**: própria **só** no que define o jogo; o resto, pronto. **Aprovado pelo autor em 24/11** (regras de tecnologia, Fase 1).

## 4. Os documentos do processo (sete)
1. **Conceito** (1 página). 2. **Plano** (as fases, com as portas). 3. **Decisões** (registro com origem). 4. **Passagem** (onde paramos). 5. **Caixa de entrada** (ideias novas). 6. **Relato de fase** (o que deu certo e o que deu errado). 7. **Diário** (ideia do autor, 24/11): uma linha por ação, com a data; escrito pelo Claude no mesmo salvamento da ação; mede o tempo real (regra 4 da produção; Politowski) e alimenta o relato de fase.
O Expedição já tem 3, 4 e parte do 2; faltam o 1, o 5, o 6 e o 7. Os documentos próprios do jogo (Histórico, Documento de Design, Lore, Guia Visual, Índice) continuam; os sete são o mínimo de qualquer jogo feito com o processo.
**Aprovados pelo autor em 24/11.** O processo também tem o seu Diário (`DIARIO.md`).

## 5. Como aplicar no Expedição Galáctica ("do zero nas decisões")
1. **Escrever o Conceito** do zero, com o autor, usando a lore e o jogo atual como matéria-prima. Inclui as estéticas principais e o **tamanho-alvo**.
2. **Passar o material pelas fases**: o que já responde uma pergunta da pré-produção (exemplo: o protótipo do espaço é tecnologia-chave) e o que falta (personagem, câmera e controle; visual próprio; história e fio condutor).
3. **Definir o primeiro jogável** do Expedição: qual trecho pequeno, com qualidade final, prova o jogo.
4. **Combinar o prazo-limite** da pré-produção.
5. **Escrever o relato** da fase que acabou (de 25/10 a 24/11: o jogo P5o e o protótipo do espaço), como primeiro teste do item 6 da seção 4.
**Os cinco passos foram aprovados pelo autor em 24/11** e registrados nas Decisões do Expedição (tema 1), com as três mudanças da seção 6.

## 6. Autoavaliação: contradições com o que já foi decidido (resolvidas em 24/11 nas Decisões do Expedição, tema 1: Conceito primeiro; espaço dividido em decisões caras e conteúdo; personagem junto da câmera e do controle; o tamanho do jogo e os testes com pessoas entram no Conceito e na porta da pré-produção)
1. **"Terminar o desenho do espaço" (decisão de 24/11, passo 1 da pré-produção)** mistura duas coisas: decisões caras (escala, territórios, mapa 2D) e **conteúdo** (planetas 5 a 7, luas, gigante gasoso). Pelo processo, conteúdo é produção. Sugestão: na pré-produção, só as decisões caras e o que entrar no primeiro jogável.
2. **Direção de arte (24/11)**: a ordem decidida é câmera → controle → estilo e identidade. Pelo Cerny, o **personagem** entra junto da câmera e do controle, não só no estilo.
3. **Ordem das fases de 24/11**: o processo põe o **Conceito** antes de tudo; o plano de 24/11 começa pelo espaço.
4. **Escopo**: o plano atual tem 120 sessões ou mais (estimativa de 04/11). Pelas fontes [Yu; Washburn], o Conceito deve definir um tamanho-alvo e, provavelmente, **menor**.
5. **Testes com pessoas**: o Expedição só foi testado pelo autor. O processo pede observar outras pessoas jogando (o amigo do autor é um candidato).
