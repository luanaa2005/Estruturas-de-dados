# Revisão sobre Funções em C

## 📌 O que é uma função?

Uma **função** é um bloco de código que executa uma tarefa específica e pode:
- receber dados (parâmetros)
- retornar um valor
- ser reutilizada várias vezes no programa

Funções ajudam a:
- organizar o código
- evitar repetição
- facilitar manutenção
- deixar o programa mais legível



## 📦 Sintaxe básica

```c
tipo_retorno nome_da_funcao(tipo parametro1, tipo parametro2) {
    // código
    return valor;
}
```

## Exemplo
```
int soma(int a, int b) {
    return a + b;
}
```

## Tipos de funções

1️⃣ Função com retorno
``` 
float media(float a, float b) {
    return (a + b) / 2;
}
```

2️⃣ Função sem retorno (void)
```
void imprimeMensagem() {
    printf("Ola!\n");
}
```
3️⃣ Função sem parâmetros
```
void imprime() {
    printf("Hello World\n");
}
```
4️⃣ Função com parâmetros
```
void imprimeNumero(int n) {
    printf("%d\n", n);
}
```

## Chamada de função
```
int resultado = soma(3, 4);
printf("%d", resultado);
```

## Protótipo de função

Usado quando a função é definida depois da main.
```
int soma(int a, int b);

int main() {
    printf("%d", soma(2, 3));
    return 0;
}

int soma(int a, int b) {
    return a + b;
}
```

## Passagem de parâmetros

- Passagem por valor: O valor é copiado. A variável original não é alterada.
```
void altera(int x) {
    x = 10;
}
```

- Passagem por referência (ponteiro): Permite alterar o valor original.
```
void altera(int *x) {
    *x = 10;
}
```

Uso:
```
int a = 5;
altera(&a);
```

## Funções e struct

Passagem por valor
```
void imprimeAluno(struct Aluno a) {
    printf("%.2f\n", a.nota);
}
```
Passagem por referência (recomendado)
```
void alteraNota(struct Aluno *a) {
    a->nota = 10.0;
}
```

## Funções recursivas

Uma função que chama a si mesma.

- Exemplo: fatorial
```
int fatorial(int n) {
    if (n == 0)
        return 1;
    return n * fatorial(n - 1);
}
```
## Escopo de variáveis

Local: declarada dentro da função

Global: declarada fora de todas as funções

```
int x = 10; // global

void funcao() {
    int y = 5; // local
}
```