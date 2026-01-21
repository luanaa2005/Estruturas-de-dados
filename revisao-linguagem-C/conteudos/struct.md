
# Revisão sobre `struct` em C

##  O que é uma `struct`?

Uma `struct` (estrutura) é um **tipo de dado definido pelo usuário** que permite **agrupar variáveis de diferentes tipos** sob um mesmo nome.

É muito usada para representar entidades do mundo real, como:
- alunos
- produtos
- pontos no plano
- sensores
- registros em geral

---

##  Sintaxe básica

```c
struct NomeDaStruct {
    tipo campo1;
    tipo campo2;
    tipo campo3;
};
````

### Exemplo

```c
struct Aluno {
    int matricula;
    float nota;
    char nome[50];
};
```

---

##  Por que usar `struct`?

* Organização de dados
* Código mais legível
* Facilita manutenção
* Base da programação estruturada
* Muito usada em sistemas embarcados, jogos e sistemas de controle

---

## Declarando variáveis do tipo `struct`

### Forma 1 — Após a definição

```c
struct Aluno a1;
```

### Forma 2 — Durante a definição

```c
struct Aluno {
    int matricula;
    float nota;
} a1, a2;
```

---

## Acessando campos (`.`)

Usa-se o operador **ponto (`.`)** para acessar os campos da struct.

```c
a1.matricula = 2023123;
a1.nota = 8.5;
```

---

## Leitura de dados

```c
scanf("%d", &a1.matricula);
scanf("%f", &a1.nota);
```

Para strings:

```c
scanf("%s", a1.nome);
// ou
fgets(a1.nome, 50, stdin);
```

---

## Struct dentro de struct

```c
struct Data {
    int dia;
    int mes;
    int ano;
};

struct Pessoa {
    char nome[50];
    struct Data nascimento;
};
```

Acesso:

```c
p.nascimento.ano = 2004;
```

---

##  Vetor de `struct`

```c
struct Aluno turma[30];
```

Exemplo de acesso:

```c
turma[0].nota = 7.5;
```

---

##  `typedef` com `struct`

Evita repetir a palavra `struct`.

```c
typedef struct {
    int x;
    int y;
} Ponto;
```

Uso:

```c
Ponto p1;
p1.x = 10;
```

---

##  Ponteiros para `struct`

### Declaração

```c
struct Aluno *p;
p = &a1;
```

### Acesso com `->`

```c
p->nota = 9.0;
```

Equivale a:

```c
(*p).nota = 9.0;
```

---

## `struct` e funções

### Passagem por valor

```c
void imprimeAluno(struct Aluno a) {
    printf("%.2f\n", a.nota);
}
```

### Passagem por referência (mais eficiente)

```c
void alteraNota(struct Aluno *a) {
    a->nota = 10.0;
}
```

---

##  Erros comuns

❌ Esquecer o `struct` (sem `typedef`)

```c
Aluno a; // errado
```

❌ Usar `.` com ponteiro

```c
p.nota = 8; // errado
```

✔ Correto:

```c
p->nota = 8;
```

---

## Quando usar `struct`?

* Cadastro de dados
* Jogos
* Sistemas embarcados
* Simulações
* Organização de dados complexos

---

##  Resumo rápido

* `struct` agrupa diferentes tipos de dados
* Acesso com `.`
* Ponteiros usam `->`
* Pode conter outras `struct`
* Pode ser usada em vetores e funções



