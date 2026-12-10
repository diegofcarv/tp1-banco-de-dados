# Modelagem do Banco de Dados - TP1

## 1. Especificação dos Requisitos e Modelo Conceitual

### Tema escolhido

Organização - Empréstimo de Recursos.

### Contexto

Bibliotecas, laboratórios e centros comunitários disponibilizam equipamentos e materiais para empréstimo. Apesar disso, o controle desses recursos costuma ser feito por planilhas ou registros manuais, o que dificulta acompanhar a disponibilidade dos itens, os prazos de devolução e o estado de conservação de cada exemplar.

### Questão de pesquisa

Como um sistema poderia melhorar o gerenciamento do empréstimo de recursos compartilhados?

### Requisitos de informação

O banco de dados precisa armazenar os dados cadastrais dos usuários que solicitam empréstimos e dos funcionários responsáveis por registrar as operações. Também precisa armazenar os itens disponíveis para empréstimo, organizados por categoria, e os exemplares físicos de cada item, com seu estado de conservação, sua disponibilidade e o local onde estão guardados.

Para cada empréstimo realizado, o banco precisa registrar qual usuário retirou qual exemplar, qual funcionário autorizou a operação, a data de retirada, o prazo combinado para devolução e a data em que a devolução efetivamente ocorreu. Quando um empréstimo é devolvido com atraso, o banco também precisa registrar a multa correspondente.

Quando um item desejado não está disponível, o banco precisa armazenar a reserva feita pelo usuário, de modo que seja possível saber quem está aguardando aquele item.

Por fim, o banco precisa suportar consultas sobre a disponibilidade atual de um item, o histórico de empréstimos de um usuário e os itens com maior incidência de atrasos na devolução.

### Entidades previstas (visão preliminar)

A lista abaixo mantém as nove entidades levantadas inicialmente, com a descrição de cada uma ajustada para refletir seu papel no modelo.

- Usuário: pessoa que solicita empréstimos e reservas de itens.
- Funcionário: pessoa responsável por registrar as operações de empréstimo.
- Categoria: agrupamento de itens por tipo, como livros, equipamentos eletrônicos ou instrumentos. O grupo ainda precisa decidir se um item pode pertencer a mais de uma categoria.
- Item: recurso que pode ser emprestado, descrito de forma genérica, como um título de livro ou um modelo de equipamento.
- Exemplar: unidade física individual de um item. É uma entidade fraca, pois não tem existência nem significado independente de um Item: sua identificação depende da combinação da chave do Item ao qual pertence com um número de exemplar, que funciona como chave parcial dentro daquele item.
- Local: espaço físico onde os exemplares ficam armazenados, como uma sala de uma biblioteca ou um laboratório.
- Empréstimo: registro de que um usuário retirou um exemplar específico, com a data de retirada, o prazo de devolução e a data de devolução efetiva.
- Reserva: registro de que um usuário deseja um item que está indisponível no momento.
- Multa: penalidade associada a um empréstimo devolvido com atraso.

Os relacionamentos Usuário-Exemplar, por meio de Empréstimo, e Usuário-Item, por meio de Reserva, atendem ao requisito de pelo menos dois relacionamentos N:M. Essa cardinalidade decorre do histórico de uso: ao longo do tempo, um mesmo usuário pode realizar vários empréstimos de exemplares diferentes, e um mesmo exemplar pode ser emprestado a usuários diferentes em momentos diferentes. O mesmo raciocínio vale para as reservas, já que um usuário pode reservar itens diferentes ao longo do tempo, e um mesmo item pode receber reservas de usuários diferentes. As cardinalidades exatas e as restrições de participação de cada entidade nesses relacionamentos ainda serão detalhadas na etapa do MER.

## 2. MER (Modelo Entidade-Relacionamento)

### 2.1 Entidades e Atributos

<!-- Para cada entidade, liste nome, atributos e indique a chave primária. Sugestão de formato: -->

| Entidade | Atributos | Chave Primária |
|---|---|---|
| | | |

### 2.2 Relacionamentos

<!-- Para cada relacionamento, indique as entidades envolvidas, a cardinalidade (1:1, 1:N ou N:M), a restrição de participação (total ou parcial) e eventuais atributos do relacionamento. -->

| Relacionamento | Entidades Envolvidas | Cardinalidade | Participação | Atributos |
|---|---|---|---|---|

### 2.3 Regras de Negócio

<!-- Liste as regras do minimundo que justificam as cardinalidades, restrições e a entidade fraca ou hierarquia escolhida. -->

## 3. DER (Diagrama Entidade-Relacionamento)

<!-- Insira aqui a imagem do diagrama (notação Chen ou Crow's Foot) e o link ou caminho do arquivo de origem, se houver. Exemplo: -->

![DER do Projeto](./der.png)

## 4. Esquema Relacional

<!-- Liste cada tabela resultante do mapeamento ER para relacional, com colunas, PK e FK. Sugestão de formato: -->

### NOME_DA_TABELA

| Coluna | Tipo | Restrição |
|---|---|---|

<!-- Repita a estrutura acima para cada tabela. Adicione observações sobre decisões de mapeamento, como a entidade fraca ou a hierarquia de especialização. -->

## 5. Normalização

### 5.1 Dependências Funcionais

<!-- Liste as DFs identificadas em cada tabela, com justificativa. -->

### 5.2 Demonstração 1FN → 2FN → 3FN

<!-- Escolha pelo menos uma tabela problemática e demonstre passo a passo a normalização, incluindo os problemas (redundância, anomalias) antes e depois de cada etapa. -->

#### Antes da normalização

#### Aplicando a 1FN

#### Aplicando a 2FN

#### Aplicando a 3FN

## 6. Amostra de Dados

<!-- Inclua de 5 a 10 tuplas relevantes para cada tabela principal, demonstrando a coerência do modelo. -->

## 7. Consultas em Linguagem Natural

<!-- Liste de 3 a 5 perguntas que o banco de dados deve conseguir responder, escritas em linguagem natural. -->

1.
2.
3.
