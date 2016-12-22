Representação de Strings
========================

Embora uma string seja definida como uma sequência de caracteres de um dado
alfabeto, cada linguagem de programação implementa strings de uma forma
particular, com determinadas vantagens e desvantagens. Em geral, as bibliotecas
padrão das linguagens oferecem várias funções para manipulação de strings.

### C

Em C, uma string é implementada como um array de caracteres terminado em zero
(`\0`). Esta implementação é a mais sintética o possível em termos de memória:
é reservado espaço apenas para armazenar os caracteres da string mais o
terminador `\0`. Em contrapartida, a ausência deste marcador pode levar a
execução errônea de várias das funções de strings, além de que rotinas simples,
como determinar o tamanho da string, tem complexidade `O(n)`,
contrastando com as implementações que utilizam memória adicional e que podem
retornar o tamanho em `O(1)`.

Abaixo segue um exemplo de declaração e inicialização de um string em C.

```C
char s1[101];
char s2[] = "Test";
```

A strings `s1`, não inicializada, comporta até 100 caracteres (mais o terminador); já a string `s2`, inicializada com o valor `"Test"`, não exige que seja
informado o número de caracteres (o compilador completa esta informação
automaticamente).

A biblioteca padrão do C oferece o cabeçalho `string.h`, onde são declaradas
várias funções para a manipulação de strings, e o cabeçalho `stdlib.h`, que
traz funções para conversão de strings para valores numéricos. Algumas destas
funções são ilustradas no código abaixo.
```C
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main()
{
    char a[50] = "Test";
    char b[] = "TEP";
    char *p;

    double d;
    int i;
    long long ll;

    // Tamanho da string
    int s = strlen(a);      // s = 4, zero terminador não é computado
    s = strlen(b);          // s = 3

    // Comparação
    s = strcmp(a, b);       // s > 0, "Test" sucede "TEP" na ordem lexicográfica
    s = strcmp(b, a);       // s < 0, "TEP" precede "Test" na ordem lexicográfica

    s = strncmp(a, b, 1);   // s = 0, as strings são iguais no primeiro caractere
    s = strncmp(a, b, 2);   // s > 0, "Te" sucede "TE" na ordem lexicográfica

    // Cópia
    strcpy(a, b);           // a = "TEP"
    strncpy(a, "SA", 2);    // a = "SAP"

    // Acesso aos elementos individuais
    a[2] = 'T';             // a = "SAT"
    a[0] = b[2];            // a = "PAT"

    // Conversão de string para valores numéricos
    strcpy(a, "123.45");
    d = atof(a);            // d = 123.45
    i = atoi(a);            // i = 123

    strcpy(a, "10000000000000000000000000000000000000000");
    ll = strtoll(a, NULL, 2);   // ll = 1099511627776, conversão de base binária

    // Concatenação
    strcpy(b, "xyz");       // b = "xyz"
    strcpy(a, "abcba");     // a = "abcba"

    strcat(a, b);           // a = "abcbaxyz"
    strncat(a, a, 3);       // a = "abcbaxyzabc"

    // Busca de caracteres
    p = strchr(a, 'b');     // p - a = 1, índice da primeira ocorrência de 'b'
    p = strrchr(a, 'b');    // p - a = 9, índice da última ocorrência de 'b'
    p = strstr(a, "cba");   // p - a = 2, índice da primeira coorrência de "cba"
    p = strstr(a, "dd");    // p = NULL, "dd" não é substring de a

    i = strspn(a, "abc");   // i = 5, a[0..4] contém apenas caracteres em "abc"
    i = strcspn(a, "z");    // i = 7, a[0..6] contém caracteres diferentes de "z"

    return 0;
}
```

Interessante notar que, neste mesmo cabeçalho, são definidas três funções que
permitem manipular a memória (`memcmp(), memset(), memcpy()`), através de
comparações, atribuições e cópia, respectivamente.

Outro cabeçalho útil para a manipulação de strings em C é o `ctype.h`, onde
são definidas funções para a manipulação de caracteres. Algumas destas funções
são ilustradas abaixo.

```C
#include <stdio.h>
#include <ctype.h>

int main()
{
    char a[] = "Test with numbers: 0x1234";
    int r;

    a[0] = tolower(a[0]);       // a = "test with numbers: 0x1234"
    a[10] = toupper(a[10]);     // a = "test with Numbers: 0x1234"

    r = isalpha(a[0]);          // r > 0, 't' é alfabético
    r = isalpha(a[19]);         // r = 0, '0' não é alfabético
    r = isalnum(a[19]);         // r > 0, '0' não é alfanumérico
    r = isblank(a[18]);         // r = 0, ' ' é um espaço em branco
    r = isdigit(a[1]);          // r = 0, 'e' não é um dígito decimal
    r = isxdigit(a[1]);         // r > 0, 'e' é um dígito hexadecimal

    return 0;
}
```

C++
---

Classe

        #include <string>


Python
------

"Lista" de caracteres

        import string


### Referências

HALIM, Steve; HALIM, Felix. [Competitive Programming 3](http://cpbook.net/), Lulu, 2013.

CROCHEMORE, Maxime; RYTTER, Wojciech. [Jewels of Stringology: Text Algorithms](http://site.ebrary.com/lib/univbrasilia/reader.action?docID=10201155), WSPC, 2002.

REFERÊNCIA C
REFERÊNCIA CPP
REFERÊNCIA Python
