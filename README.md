# Modelagem Banco de Dados: Organização - Empréstimo de Recursos.
 
## 1. Identificação do Grupo
 
- Instituição: Universidade Federal do Cariri
- Curso: Bacharelado em Engenharia de Software
- Disciplina: Banco de Dados (ES0009)
- Professor: Dr. Rafael Will M. de Araújo
- Aluno: Diego Ferreira de Carvalho
 
## 2. Descrição do Trabalho

### 2.1 Resumo do Tema

O trabalho trata do tema "Organização - Empréstimo de Recursos", voltado ao controle de itens emprestados por bibliotecas, laboratórios e centros comunitários. O detalhamento completo do contexto está na seção 1 do arquivo de modelagem.

### 2.2 Objetivo

Modelar um banco de dados capaz de melhorar o gerenciamento do empréstimo de recursos compartilhados, substituindo o controle manual por planilhas por um esquema relacional que permita acompanhar a disponibilidade dos itens, os prazos de devolução e o estado de conservação de cada exemplar.

## 3. Modelagem do Banco de Dados

A modelagem completa do banco de dados (requisitos, MER, DER, esquema relacional, normalização, amostra de dados e consultas) está disponível em [`tp1/modelagem.md`](tp1/modelagem.md).

## 4. Estrutura do Repositório

```
tp1-banco-de-dados/
├── README.md
└── tp1/
    └── modelagem.md
```

- `README.md`: este arquivo, com a identificação do grupo e a visão geral do trabalho.
- `tp1/modelagem.md`: documento completo da modelagem do banco de dados, contendo requisitos, MER, DER, esquema relacional, normalização, amostra de dados e consultas em linguagem natural.

## 5. Requisitos Mínimos Obrigatórios Atendidos

| Requisito da especificação | Como foi atendido |
|---|---|
| Complexidade mínima de 8 entidades | 9 entidades: Usuário, Funcionário, Categoria, Item, Exemplar, Local, Empréstimo, Reserva e Multa (seção 2.1 de `tp1/modelagem.md`) |
| Pelo menos 2 relacionamentos N:M | Usuário-Exemplar, implementado via Empréstimo, e Usuário-Item, implementado via Reserva, ambos modelados como entidades associativas (seção 2.2) |
| Entidade fraca ou hierarquia com estratégia de mapeamento justificada | Exemplar é entidade fraca, com chave parcial `numero_exemplar` e entidade identificadora Item (seções 2.1 e 4) |
| Normalização com DFs e passagem 1FN → 2FN → 3FN | Demonstrada na seção 5.2, a partir de uma tabela hipotética não normalizada (REGISTRO_EMPRESTIMO_BRUTO) |