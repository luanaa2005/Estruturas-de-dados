Na linguagem de programação C, declara-se
uma string como um vetor de caracteres

- char str[10];

Além disso, a string é composta pelas letras e
sempre é terminada pelo caracter ‘\0’
- str[0] = ‘O’;
- str[1] = ‘i’;
- str[2] = ‘\0’;

Para incluir a leitura de espaços em strings,
podemos utilizar um modificador na leitura

- scanf(“%[^\n]”,str);