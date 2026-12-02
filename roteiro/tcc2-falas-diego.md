# Minhas falas · defesa do TCC 2

Diego · 19 slides · cerca de 16:30 na fala completa e 10:15 na versão direta.

Este roteiro é uma base. Use as próprias palavras e garanta os números e a ideia de cada slide. As frases em _itálico_ são as passagens entre mim e o João.

## Slides 1 a 3 · Abertura · 1:50 completo, 1:15 direto

### 1 · Capa (30 s → 20 s)

Bom dia a todos. Eu sou o Diego Sousa Leite e, junto com o João Artur, vamos apresentar o nosso Trabalho de Conclusão de Curso, "Triagem de Falsos Positivos de SAST com LLMs em Ecossistemas Cloud-Native, um estudo em Go", orientado pela professora Elaine Venson. Agradecemos à banca, professores André Barros e Glauco Pedrosa, pela presença. _Vamos revezar a apresentação, e eu começo pelo contexto._

**Versão direta (20 s).** Bom dia. Eu sou o Diego Sousa Leite e, com o João Artur, vamos apresentar o nosso TCC, “Triagem de Falsos Positivos de SAST com LLMs em Ecossistemas Cloud-Native, um estudo em Go”, orientado pela professora Elaine Venson. Obrigado à banca, professores André Barros e Glauco Pedrosa. Vamos revezar, e eu começo.

### 2 · Agenda (20 s → 10 s)

A apresentação segue cinco partes. Começamos pelo problema e pelas questões de pesquisa, passamos pelos fundamentos, depois pela metodologia, chegamos aos resultados, que são a maior parte, e fechamos com as considerações finais.

**Versão direta (10 s).** Passamos pelo problema, pelos fundamentos e pela metodologia, chegamos aos resultados, que são a maior parte, e fechamos com as considerações finais.

### 3 · Contexto e problema (1 min → 45 s)

A defesa padrão da indústria contra vulnerabilidades no código é a análise estática, o SAST, que examina o código sem executá-lo. Neste trabalho usamos o Semgrep. O problema é que essas ferramentas alarmam demais. O excesso de falsos positivos gera fadiga de alertas, e a equipe acaba abandonando a ferramenta, como mostrou Johnson e colegas.

Esse problema tende a crescer, porque a IA generativa aumenta o volume de código a revisar e ainda reproduz trechos vulneráveis. E escolhemos Go porque é a linguagem predominante do ecossistema cloud-native, com ferramental de análise menos maduro e um modelo de concorrência difícil de analisar.

A proposta é colocar um modelo de linguagem depois do analisador, para separar os alertas verdadeiros dos falsos. É uma arquitetura híbrida, simbólica e neural.

**Versão direta (45 s).** A análise estática, o SAST, é a defesa padrão contra vulnerabilidades no código. Ela examina o código sem executá-lo, e aqui usamos o Semgrep. O problema é que essas ferramentas alarmam demais. O excesso de falsos positivos gera fadiga de alertas, e a equipe acaba abandonando a ferramenta, como mostraram Johnson e colegas. Escolhemos Go porque é a linguagem predominante do cloud-native, com ferramental de análise menos maduro e uma concorrência difícil de analisar. A proposta é pôr um modelo de linguagem depois do analisador, para separar os alertas verdadeiros dos falsos.

_Para mostrar as perguntas que guiaram o trabalho, passo a palavra para o João._ (passa para o João)

> João fala os slides 4 a 6 (Questões e fundamentos, cerca de 2:50). Minha deixa: “Agora o Diego mostra a esteira que executa esse experimento.”

## Slides 7 a 14 · Esteira, prompts, base e modos · 6:30 completo, 4:05 direto

### 7 · A esteira em quatro fases (50 s → 35 s)

_Obrigado, João._ A esteira parte de um commit histórico de um projeto Go. Na fase 1, o Semgrep analisa o código e gera os alertas. Na fase 2, um middleware recorta a função Go que contém o alerta. Na fase 3, montamos o prompt, baseline ou especialista. Na fase 4, o modelo responde em JSON com a justificativa e o veredito, verdadeiro ou falso positivo, e daí sai a decisão de bloquear ou aprovar.

O Semgrep aponta uma linha, mas o modelo precisa de contexto para julgar. O ideal seria mostrar o caminho do dado até essa linha, que é o que o ZeroFalse faz. Aqui o alerta não traz esse caminho, nem quando pedimos à ferramenta que o registrasse. Então a fase 2 recorta a função que contém a linha. Mais adiante vamos ver que testamos ferramentas que seguem esse caminho entre arquivos, e elas quase não detectaram nada a mais.

A fase 5, de auditoria, existe só no experimento. Ela cruza cada veredito com o gabarito e gera as métricas.

**Versão direta (35 s).** Obrigado, João. A esteira tem quatro fases. O Semgrep analisa o código e gera os alertas. Depois recortamos a função Go que contém o alerta, montamos o prompt, e o modelo responde em JSON com o veredito e a justificativa. O ideal seria entregar o caminho do dado até a linha, como faz o ZeroFalse, mas o Semgrep não traz esse caminho. Por isso entregamos a função inteira. Uma quinta fase, só do experimento, compara cada veredito com o gabarito.

### 8 · Os dois prompts (50 s → 30 s)

Comparamos dois prompts. O baseline é o controle. O modelo recebe uma instrução genérica de segurança, o código da função e o alerta, sem CWE, sem definição e sem exemplos.

O especialista recebe o mesmo material e mais a ficha da CWE, com três camadas. A primeira é a definição da fraqueza e as condições para ela ser explorada. A segunda é a heurística, isto é, a regra prática de como reconhecer essa fraqueza em Go. A terceira é um par de exemplos da mesma construção, um vulnerável e um seguro. São 15 fichas, mais uma genérica, escritas por CWE antes da primeira execução e sem olhar as amostras.

**Versão direta (30 s).** Comparamos dois prompts. O baseline é o controle, com uma instrução genérica de segurança, o alerta e o código. O especialista recebe o mesmo e mais a ficha da CWE, em três camadas. A definição da fraqueza, uma regra prática para reconhecê-la em Go e um par de exemplos, um vulnerável e um seguro. São 15 fichas mais uma genérica, escritas antes da primeira execução e sem olhar as amostras.

### 9 · Um prompt baseline completo (30 s → 20 s)

Este é um prompt real, exatamente como foi enviado. É um alerta de SHA-1 num arquivo chamado etag.go, do projeto siyuan, e o gabarito diz que o caso é seguro. O baseline tem só três partes, a instrução, o alerta com o código e o formato da resposta em JSON.

**Versão direta (20 s).** Este é um prompt real, como foi enviado. Um alerta de SHA-1 no arquivo etag.go, do projeto siyuan, que o gabarito diz ser seguro. O baseline tem só a instrução, o alerta com o código e o formato da resposta.

### 10 · Um prompt especialista completo (40 s → 20 s)

O mesmo caso no especialista. Muda a primeira linha, e entra a ficha da CWE-328 entre a instrução e o alerta. A camada 2 diz que hash rápido é problema quando protege senha, e não quando serve para integridade ou identificação de conteúdo. A camada 3 mostra o mesmo sha256 em dois contextos opostos, um guardando senha, que é vulnerável, e outro identificando conteúdo, que é seguro. A ideia é o modelo decidir pelo uso da função, e não pelo nome do algoritmo.

**Versão direta (20 s).** No especialista, entra a ficha da CWE-328. Ela diz que hash rápido é problema quando protege senha, e não quando identifica conteúdo, e mostra o mesmo sha256 nos dois usos. A ideia é o modelo decidir pelo uso da função, e não pelo nome do algoritmo.

### 11 · O mesmo alerta nos dois prompts (50 s → 25 s)

E aqui o que cada prompt respondeu. Nessa função, o SHA-1 só gera a impressão digital do conteúdo de um arquivo, o ETag, que o navegador usa para saber se o arquivo mudou. Não há segredo nenhum.

O baseline errou. Disse que é vulnerável e praticamente repetiu a mensagem do alerta. O especialista acertou. Usou o critério da ficha, viu que a função não protege senha e descartou o alerta. Esse contraste, repetir o alerta ou aplicar o critério, volta na Q4.

**Versão direta (25 s).** E o resultado. Aqui o SHA-1 só gera a impressão digital de um arquivo, para o navegador saber se ele mudou. Não há segredo. O baseline errou e praticamente repetiu a mensagem do alerta. O especialista aplicou o critério da ficha e descartou o alerta. Esse contraste, repetir o alerta ou aplicar o critério, volta na Q4.

### 12 · Base de validação (1 min → 35 s)

A base tem 2.328 casos reais, todos com a resposta certa conhecida, que é o que chamamos de gabarito. São 1.531 casos seguros, que são os falsos positivos do SastBench, filtrado só para Go, mais a versão corrigida de cada CVE. E 797 casos vulneráveis, de CVEs de projetos Go. Varremos todas as 9.113 entradas de Go da base OSV.

Os vulneráveis vêm de duas trilhas. A ouro parte de casos já curados pelo SastBench, e a prata vem direto da OSV.dev, com mais cobertura e menos curadoria. O procedimento é o mesmo do CVEfixes e do BigVul. A CVE leva ao commit de correção, o arquivo antes da correção é marcado como vulnerável e o arquivo depois, como seguro.

Um ponto que vai pesar nos resultados é que a marcação vale para o arquivo inteiro que a correção alterou, enquanto o modelo recebe só a função.

**Versão direta (35 s).** A base tem 2.328 casos reais com gabarito. São 1.531 seguros, que vêm do SastBench filtrado para Go e das versões corrigidas, e 797 vulneráveis, de CVEs de projetos Go. Varremos todas as 9.113 entradas de Go da base OSV. A CVE leva ao commit de correção. O arquivo antes da correção é marcado como vulnerável, e o de depois, como seguro. Guardem isto. A marcação vale para o arquivo inteiro, mas o modelo recebe só a função.

### 13 · Dois modos de execução (1 min → 45 s)

A esteira roda de dois modos. Os 2.328 casos passam pelo Semgrep. Em 827 ele emite alerta na CWE do caso, e esses seguem pelas fases até o modelo. Esse é o modo de filtro, que é como o sistema funcionaria de verdade. O modelo só vê o que o Semgrep alertou.

Nos outros 1.501 casos o Semgrep não alerta. Os 723 seguros ficam de fora nos dois modos. Os 778 vulneráveis, no filtro, param aqui, e o modelo nunca os vê. No modo de triagem, eles entram na esteira, e por isso os chamamos de injetados. A triagem não existiria em produção, porque sem gabarito não há como saber onde olhar. Ela é um instrumento de medida, que permite saber quanto o modelo reconhece dos vulneráveis que o analisador perdeu.

**Versão direta (45 s).** A esteira roda de dois modos. Os 2.328 casos passam pelo Semgrep, e ele alerta em 827. No modo de filtro, só esses 827 chegam ao modelo. É como o sistema funcionaria de verdade. Nos outros 1.501 não há alerta. Os 723 seguros ficam de fora nos dois modos. Os 778 vulneráveis o modelo nunca vê no filtro. No modo de triagem, eles entram também, e os chamamos de injetados. A triagem simula um Semgrep que tivesse apontado todos os vulneráveis. Ela não existe em produção. É um instrumento de medida, que mostra quanto o modelo reconhece do que o analisador perdeu.

### 14 · O que o modelo recebe em cada modo (50 s → 35 s)

No filtro, o modelo recebe a regra, a mensagem e a linha do alerta, junto com o código da função. Na triagem, esses três campos saem de todos os casos, inclusive dos que vieram de alerta. Um caso injetado não tem alerta, e se só ele chegasse sem esses campos, o modelo poderia decidir pela origem do caso, e não pelo código.

Há mais dois cuidados. Os 19 vulneráveis que o Semgrep detectou entram também na triagem, no mesmo formato dos injetados, e funcionam como grupo de controle. E a pergunta passa a ser direta, "decida se o código contém a fraqueza", já que um caso sem alerta não tem alerta a validar.

**Versão direta (35 s).** No filtro, o modelo recebe a regra, a mensagem e a linha do alerta, mais a função. Na triagem, esses três campos saem de todos os casos. Se só os injetados viessem sem alerta, o modelo poderia decidir pela origem do caso, e não pelo código. Os 19 vulneráveis detectados entram nos dois modos, como grupo de controle. E a pergunta vira direta, se o código contém a fraqueza, porque um caso sem alerta não tem alerta a validar.

_Com os modos definidos, o João apresenta como medimos cada resultado._ (passa para o João)

> João fala os slides 15 a 17 (Métricas e ponto de partida, cerca de 2:20). Minha deixa: “Com esse ponto de partida, o Diego apresenta as respostas da questão geral, da Q1 e da Q2.”

## Slides 18 a 22 · Questão geral, Q1 e Q2 · 4:30 completo, 3:00 direto

### 18 · Questão geral (50 s → 30 s)

_Obrigado, João._ A resposta à questão geral é usar o modelo como filtro depois do analisador. Com o qwen e o especialista, a pilha cai de 827 para 15 alertas, e a redução ficou entre 98,2% e 98,7% em quatro rodadas, com três populações e dois contextos diferentes.

Mas esse número sozinho engana. Um modelo que descartasse tudo teria 100%. O preço está no vermelho, 16 dos 19 alertas verdadeiros também foram descartados, e a Q2 trata disso. E o resultado é específico desse modelo. Nas mesmas condições, o gemma descarta 78,5% e o luna de 66% a 70%.

**Versão direta (30 s).** Obrigado, João. Como filtro, o modelo reduz muito a pilha. Com o qwen e o especialista, ela cai de 827 para 15 alertas, uma redução entre 98,2% e 98,7% em quatro rodadas. Mas esse número sozinho engana, porque descartar tudo daria 100%. O preço está em vermelho. 16 dos 19 alertas verdadeiros foram descartados junto. E isso é do qwen. O gemma descarta 78,5%, e o luna, de 66% a 70%.

### 19 · Q1 · O efeito da ficha (1 min → 40 s)

A Q1 pergunta se o enriquecimento semântico, que é a ficha, melhora a precisão. A resposta é que depende do modelo. No qwen, a ficha derrubou os alarmes falsos de 116 para 12. No gemma, aumentou de 127 para 173. No luna, não houve diferença estável entre as duas execuções.

Para comparar os prompts usamos o teste de McNemar. Como os dois avaliam os mesmos casos, o teste olha só onde eles discordam. No qwen, foram 104 casos em que só o especialista acertou contra 5 em que só o baseline acertou. O p é a chance de uma divisão tão desigual surgir por acaso, e abaixo de 0,05 a diferença é significativa.

A piora do gemma e do luna se concentra na CWE-327. A ficha dessa CWE fala de hash fraco em senha, mas os alertas são de TLS sem versão mínima, e o modelo mistura os dois perigos. No luna, os alarmes nessa CWE quase triplicam. Então não é a ficha em si que atrapalha, é uma ficha que descreve outra fraqueza.

**Versão direta (40 s).** A Q1 pergunta se a ficha melhora a precisão. Depende do modelo. No qwen, os alarmes falsos caíram de 116 para 12, com diferença significativa pelo McNemar, 104 casos em que só o especialista acertou contra 5 do baseline. No gemma, subiram de 127 para 173. No luna, não houve diferença estável. A piora do gemma e do luna vem da CWE-327. A ficha fala de hash fraco em senha, mas os alertas são de TLS sem versão mínima. O problema não é a ficha, é uma ficha que descreve outra fraqueza.

### 20 · Q2 · No filtro (50 s → 30 s)

A Q2 pergunta se a arquitetura reduz falsos positivos sem introduzir falsos negativos. No filtro, os vulneráveis vão junto com o ruído. Os modelos locais descartam de 11 a 16 dos 19 vulneráveis. O luna descarta menos, de 7 a 10, mas mantém de 240 a 269 alarmes falsos, contra 12 do especialista do qwen.

Com só 19 vulneráveis, recall e MCC oscilam muito. O especialista do luna, rodado duas vezes, foi de 52,6% para 63,2% de recall com 2 casos de diferença. O que se sustenta são os alarmes falsos, medidos sobre 808 alertas.

**Versão direta (30 s).** Na Q2, no filtro, os vulneráveis vão junto com o ruído. Os locais descartam de 11 a 16 dos 19. O luna descarta menos, de 7 a 10, mas mantém de 240 a 269 alarmes falsos, contra 12 do qwen. Com só 19 vulneráveis, o recall oscila muito, e dois casos mudam 10 pontos. O que se sustenta são os alarmes falsos, medidos sobre 808 alertas.

### 21 · A pilha encolhe porque o modelo descarta quase tudo (1 min → 45 s)

Este gráfico mostra o qwen no plano entre a redução da pilha e os vulneráveis perdidos. O canto de cima à direita é um classificador que descarta tudo. O especialista fica perto desse canto, com 98,2% de redução e 84,2% de vulneráveis perdidos.

A ficha não fez o modelo entender melhor o código. Se fizesse, ele acertaria mais nos dois lados. O que ela fez foi mudar o quanto o modelo exige para dizer "vulnerável". No qwen, ela o deixou cético. E isso não é limitação de modelo pequeno. No ZeroFalse, o gemini-2.5-pro, um modelo de topo de linha, teve precisão perfeita em dados reais, mas reconheceu só 23% dos vulneráveis.

O comercial erra para o lado oposto. Fica desconfiado e mantém cerca de um terço dos alarmes falsos, pelo mesmo mecanismo. Para dar uma referência, o Rican, que garante nunca descartar um alarme verdadeiro, remove 45% dos alarmes. O nosso filtro remove 98%, mas perde 16 de 19. São duas escolhas opostas entre remover alertas e não perder vulnerabilidades.

**Versão direta (45 s).** Este gráfico explica o porquê. O canto de cima à direita é um classificador que descarta tudo, e o especialista do qwen fica perto dele, com 98,2% de redução e 84,2% dos vulneráveis perdidos. A ficha não fez o modelo entender melhor o código. Se fizesse, ele acertaria mais nos dois lados. Ela mudou o quanto ele exige para dizer “vulnerável”, e o deixou cético. O comercial erra para o lado oposto e mantém um terço dos alarmes falsos. E não é limite de modelo pequeno. No ZeroFalse, o gemini-2.5-pro reconheceu só 23% dos vulneráveis em dados reais.

### 22 · Q2 · Na triagem (50 s → 35 s)

Na triagem, a pergunta é quanto dos 778 vulneráveis que o Semgrep perdeu o modelo reconhece quando recebe o código direto. Os locais reconhecem de 4,3% a 7,4%. O luna sem raciocínio, cerca de 17%. Com raciocínio, de 33% a 39%.

O maior valor, 51,4%, é do baseline do luna com raciocínio alto, mas ele alarma em 44% dos casos seguros. E esses números são otimistas. Sem alerta, a CWE e o trecho vêm do gabarito, e em produção esses casos nem chegariam ao modelo. Mesmo na configuração que mais recupera, metade do que o Semgrep perdeu continua perdida.

**Versão direta (35 s).** Na triagem, a pergunta é quanto dos 778 vulneráveis perdidos o modelo reconhece. Os locais, de 4% a 7%. O luna sem raciocínio, cerca de 17%, e com raciocínio, de 33% a 39%. O maior valor, 51%, vem junto com alarme em 44% dos seguros. E esses números são otimistas, porque a CWE e a função vêm do gabarito. Mesmo no melhor caso, metade do que o Semgrep perdeu continua perdida.

_O João segue com a Q3 e a Q4._ (passa para o João)

> João fala os slides 23 a 25 (Q3, Q4 e troca de modelo, cerca de 3:00). Minha deixa: “Até aqui vimos o que acontece com o modelo. Falta entender por que o Semgrep detecta tão pouco, e isso o Diego explica.”

## Slides 26 a 28 · Por que o Semgrep detecta pouco · 3:40 completo, 1:55 direto

### 26 · Por que o Semgrep detecta tão pouco (1 min 10 s → 30 s)

_Obrigado, João._ O Semgrep detectou 18 de 690 vulneráveis nas CWEs que têm regra para Go, 2,6%, ou 19 de 797 contando todas. E coletar mais não ajudou. A primeira coleta deu 11 de 257, 4,28%, e ampliá-la para a OSV inteira baixou a taxa. Por isso testamos quatro hipóteses.

A H1 era o conjunto de regras errado, mas o conjunto específico para Go tem menos regras que o p/default e deixava de gerar 97 alertas. A H2 era faltar análise entre arquivos. O Semgrep Pro não detectou nada novo numa amostra de 5 casos, e o CodeQL recuperou 3 de 47 arquivos. A H3 era faltar regra em outro conjunto público, e os três que inspecionamos não trazem regra nova para as duas categorias. A H4 era faltar regra própria. Escrevemos regras e as medimos em casos separados antes de escrevê-las, e elas detectaram 6,7% e 1,8%. As quatro foram rejeitadas. O que mais limita está no gabarito, que vem no próximo slide.

**Versão direta (30 s).** Obrigado, João. Nas CWEs com regra para Go, o Semgrep detectou 18 de 690 vulneráveis, 2,6%. Testamos quatro hipóteses. Conjunto de regras errado, falta de análise entre arquivos, falta de regra em outro conjunto público e falta de regra própria. Trocar o conjunto, usar o Semgrep Pro ou o CodeQL e escrever regras nossas rendeu quase nada. As quatro foram rejeitadas. O que mais limita está no gabarito.

### 27 · A falha nem sempre está no arquivo marcado (1 min → 35 s)

No slide anterior, vimos que trocar a ferramenta ou escrever regras novas rendeu quase nada. Aqui está o motivo. No exemplo, uma falha de caminho de arquivo, a correção acrescentou a verificação no handler.go, então é ele que o gabarito marca como vulnerável. Mas a abertura do arquivo, a operação perigosa, está no armazenamento.go.

Lemos os 226 casos de CWE-22 e CWE-918 um a um. Em 25% dos de CWE-22 e 48% dos de CWE-918, a operação perigosa não está no arquivo marcado. Nenhuma regra encontra num arquivo algo que não está nele. Então parte da baixa detecção não é fraqueza do Semgrep, é limite da própria medição. É uma propriedade conhecida das bases montadas a partir de correções, e aqui medimos quanto ela pesa em Go.

**Versão direta (35 s).** Neste exemplo, a correção acrescentou a verificação no handler.go, e é ele que o gabarito marca como vulnerável. Mas a abertura do arquivo, que é a operação perigosa, está no armazenamento.go. Lemos 226 casos um a um. Em 25% dos de caminho de arquivo e 48% dos de SSRF, a operação perigosa não está no arquivo marcado. Nenhuma regra acha num arquivo o que não está nele. Parte da baixa detecção é limite da medição, e não do Semgrep.

### 28 · O ZeroFalse só mede o que o analisador já encontrou (1 min 30 s → 50 s)

O trabalho mais próximo do nosso é o ZeroFalse, que também usa modelos de linguagem para triar alertas de analisador estático. Ele reporta F1 de 0,912 no OWASP Benchmark e de 0,955 no OpenVuln, os dois em Java. A diferença principal para os nossos números está em como a vulnerabilidade entra na base.

O OpenVuln foi montado pelos próprios autores do ZeroFalse. Eles rodam o CodeQL no código antes da correção e marcam cada alerta como verdadeiro ou falso, comparando com o que a correção mudou. A vulnerabilidade que não gera alerta fica de fora. No keycloak, o CodeQL não achou a falha e gerou 19 alertas falsos. Só esses alertas entraram na base, e a falha não foi contada.

Aqui, o arquivo vulnerável vem da correção e entra com ou sem alerta. Foi isso que permitiu medir que o Semgrep detecta só 2,4%. Numa base feita de alertas, as falhas que o analisador perde nem aparecem. Há também outras diferenças. Go tem menos regras que Java, o 0,912 é sobre código sintético, o ZeroFalse entrega ao modelo o caminho do dado e usa modelos de topo de linha.

O gráfico compara a nossa detecção com estudos que mediram a mesma coisa em vulnerabilidades reais de Java. O ZeroFalse não aparece porque, na base dele, essa taxa não pode ser calculada. No IRIS, de Li e colegas, o CodeQL detecta 22,5%. No estudo de Bennett e colegas, quatro ferramentas detectam de 11% a 26% cada uma, e 38,8% juntas, contando a vulnerabilidade quando qualquer uma a encontra. O Semgrep e os locais ficam abaixo de todos esses valores. O comercial com raciocínio, na triagem, chega perto das quatro juntas, mas ainda deixa passar mais da metade. As bases são diferentes, então o gráfico mostra a ordem de grandeza, e não quem é melhor.

**Versão direta (50 s).** Por que o ZeroFalse reporta F1 acima de 0,9? Pela forma de montar a base. Os autores rodam o CodeQL, e só os alertas entram. A vulnerabilidade que não gera alerta fica de fora. No keycloak, o CodeQL não achou a falha e gerou 19 alertas falsos, e só esses entraram. Aqui, o vulnerável entra com ou sem alerta, e por isso conseguimos medir os 2,4%. O gráfico compara com estudos em Java que mediram a detecção. O CodeQL detecta 22,5% no IRIS, e quatro ferramentas juntas chegam a 38,8%. O Semgrep fica abaixo de todos. As bases são diferentes, então o gráfico mostra a ordem de grandeza.

_Para fechar, o João retoma as questões de pesquisa._ (passa para o João)

> João fala os slides 29 a 34 (Considerações finais, cerca de 6:10). Ele fecha a apresentação.
