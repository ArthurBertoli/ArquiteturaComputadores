# Quicksort em Assembly MIPS

> Projeto da disciplina **Arquitetura de Computadores** — Ciência da Computação, UDESC.

## Sobre

Implementação do algoritmo **Quicksort** em Assembly MIPS. O programa ordena em **ordem decrescente** um vetor fixo de 10 inteiros (`34, 7, 23, 32, 5, 62, 78, 1, 55, 19`) e mostra o vetor antes e depois da ordenação.

## Funcionalidades

- `print_array`: imprime o vetor usando syscalls (`1` para inteiro, `4` para string).
- `quicksort`: função recursiva (não-folha) que salva `$ra` e os registradores `$s` na pilha, particiona o vetor e ordena as duas metades.
- `partition`: particionamento com o último elemento como pivô; a comparação usa `bge` para deixar os maiores valores à esquerda (ordem decrescente).
- `swap`: troca dois elementos do vetor com `lw`/`sw`, calculando os endereços com `sll`.

## Tecnologias

- Assembly MIPS
- Simulador MARS (ou outro simulador compatível, como o SPIM)

## Estrutura

```
├── quicksort.asm      # código-fonte em Assembly MIPS
└── QuicksortPDF.rtf   # respostas sobre o algoritmo e os conceitos da disciplina usados no código
```

## Como executar

1. Abra `quicksort.asm` no MARS.
2. Monte o programa (*Assemble*, F3).
3. Execute (*Run*, F5) e veja a saída no console.

## Autor

- Arthur Bertoli Silva
