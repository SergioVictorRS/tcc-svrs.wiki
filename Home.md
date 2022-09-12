Welcome to the tcc-svrs wiki!

Frequência de reuniões: semanal
05/09
Objetivos: 
1. Escrever um script para rodar as execuções dos códigos criados de forma parametrizada
2. Criar tabela comparando space vs time para RRR e Roaring para a operação de rank
3. Testar diferentes densidades (0.1% até 50%) , tamanhos de bitvector (10Mbit..100Mbit) e número de operações (até bsize operações). 

*****************************
15/08
Objetivos: 
1. Realizar avaliação endógina das estruturas que permitem as operações de rank e select
2. Comparar Roaring bitmaps com otimização Run vs sem Run
3. Clonar repositório da sdsl-lite e rodar RRR-vector https://github.com/simongog/sdsl-lite
4. Criar bitvectors em Roaring e RRR e comparar rank e select. Comparar os tempos de processamento e uso de memória da estrutura final.
*****************************
08/08
Objetivo: compreender os dois artigos mais recentes sobre Roaring bitmaps ([1] e [2]) e estudar a implementação em C da biblioteca. 
\n Ações: 
1. Fazer um resumo explicativo sobre os artigos citados no objetivo. 
2. Estudar o código disponível em https://github.com/RoaringBitmap/CRoaring.

01/08
Ações:
1. Buscar referências mais antigas sobre rank e select em bitvectors
2. Procurar implementações de rank e select usando Roaring bitmaps

18/07

Objetivo: encontrar documentos na literatura sobre rank e select (preferencialmente sobre bit vectors)
Ação: fazer uma busca na internet por artigos relacionados às operações de rank e select em bit vectors

*****

11/07

Objetivo: fazer um estudo da literatura de Piotr Woźniak sobre princípios do SuperMemo e assuntos relacionados

Ação: estudar artigos do site do SuperMemo (e.g. "General Principles of SuperMemo")[1]

******
04/07
Apresentação da proposta de projeto:
Combinar o conhecimento de duas áreas de conhecimento da área de aprendizado:
1. Flow Theory por Mihály Csíkszentmihályi
2. Curva de esquecimento de Hermann Ebbinghaus --> técnica da repetição espaçada

Objetivo: desenvolver uma solução que auxilie indivíduos no aprendizado por memorização utilizando a curva de esquecimento citada e considerando
o engajamento do usuário durante o processo de aprendizado.

Existem soluções que utilizam a técnica da repetição espaçada:
1. Anki
2. Memrise
3. Método Pimsleur para aprendizado de idiomas

Problema: todas essas abordagens falham em engajar os usuários de forma que atinjam o estado de fluxo, estado ideal para que a atividade de aprendizado seja realizada de forma subjetivamente satisfatória. O que geralmente acontece é que o usuário destas ferramentas fica entediado muito rapidamente, principalmente considerando que os seres humanos estão cada vez com o chamado "attention span" bastante reduzido devido à necessidade de filtrar informações rapidamente.

Ação: fazer estudo da literatura acerca das abordagens citadas e entender em que princípios se baseia a ferramenta Anki para que possa haver um embasamento melhor sobre a viabilidade da solução proposta.
******

Referências
[1] Consistently faster and smaller compressed bitmaps with Roaring (2018) - D. Lemire , G. Ssi-Yan-Kai , O. Kaser - https://arxiv.org/pdf/1603.06549.pdf 
[2] Better bitmap performance with Roaring bitmaps (2016) - S. Chambi , D. Lemire , O. Kaser , R. Godin - https://arxiv.org/pdf/1402.6407.pdf
