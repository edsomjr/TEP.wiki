Árvores de sufixos são estruturas de dados que representam o conjunto 
`S(text)` de todas as
substrings de uma string `text` dada. A relação de pertinência (`s` 
pertence a `S(text)`?) é o mais básico problema associado a esta estrutura, e
uma "boa" árvore de sufixos tem três características fundamentais:

1. pode ser construída com tamanho linear;
1. pode ser construída em tempo linear;
1. pode responder questão de pertinência em complexidade linear em relação ao
tamanho de `s`.

Definições 
----------

Seja `G` um grafo acíclico direcionado, com raiz, cujas arestas `e` recebem,
como rótulos, caracateres ou palavras de um alfabeto `A` de tamanho constante.
Seja `label(e)` o rótulo de `e`. O rótulo de um caminho `p` é a concatenação
dos rótulos de todas as arestas do caminho.

Tal grafo representa um conjunto de strings definidas pelos rótulos 
de todos os caminhos possíveis em `G`. Defina

        Labels(G) = {label(p): p é caminho em G com início na raiz}

Diremos que `G` representa todas as substrings de `text` se `Labels(G) = S(text)`.

Um nó `n` cujo caminho da raiz até `n` tem como rótulo um sufixo de `text` é 
denominado **nó essencial**.

Tries
-----

**Trie de substrings**, ou simplesmente **trie**, é um grafo `G`, como acima 
definido, cujos rótulos consistem apenas de um único caractere.

### Referências

HALIM, Steve; HALIM, Felix. [Competitive Programming 3](http://cpbook.net/), Lulu, 2013.

CROCHEMORE, Maxime; RYTTER, Wojciech. [Jewels of Stringology: Text Algorithms](http://site.ebrary.com/lib/univbrasilia/reader.action?docID=10201155), WSPC, 2002.
