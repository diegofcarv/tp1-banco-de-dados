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

Para cada empréstimo realizado, o banco precisa registrar qual usuário retirou qual exemplar, qual funcionário registrou a operação, a data de retirada, o prazo combinado para devolução e a data em que a devolução efetivamente ocorreu. Quando um empréstimo é devolvido com atraso, o banco também precisa registrar a multa correspondente.

Quando um item desejado não está disponível, o banco precisa armazenar a reserva feita pelo usuário, de modo que seja possível saber quem está aguardando aquele item.

Por fim, o banco precisa suportar consultas sobre a disponibilidade atual de um item, o histórico de empréstimos de um usuário e os itens com maior incidência de atrasos na devolução.

### Entidades previstas (visão preliminar)

A lista abaixo mantém as nove entidades levantadas inicialmente, com a descrição de cada uma ajustada para refletir seu papel no modelo.

- Usuário: pessoa que solicita empréstimos e reservas de itens.
- Funcionário: pessoa responsável por registrar as operações de empréstimo.
- Categoria: agrupamento de itens por tipo, como livros, equipamentos eletrônicos ou instrumentos. Cada item pertence a exatamente uma categoria, conforme a decisão registrada na seção 2.3.
- Item: recurso que pode ser emprestado, descrito de forma genérica, como um título de livro ou um modelo de equipamento.
- Exemplar: unidade física individual de um item. É uma entidade fraca, pois não tem existência nem significado independente de um Item: sua identificação depende da combinação da chave do Item ao qual pertence com um número de exemplar, que funciona como chave parcial dentro daquele item.
- Local: espaço físico onde os exemplares ficam armazenados, como uma sala de uma biblioteca ou um laboratório.
- Empréstimo: registro de que um usuário retirou um exemplar específico, com a data de retirada, o prazo de devolução e a data de devolução efetiva.
- Reserva: registro de que um usuário deseja um item que está indisponível no momento.
- Multa: penalidade associada a um empréstimo devolvido com atraso.

Os relacionamentos Usuário-Exemplar, por meio de Empréstimo, e Usuário-Item, por meio de Reserva, atendem ao requisito de pelo menos dois relacionamentos N:M. Essa cardinalidade decorre do histórico de uso: ao longo do tempo, um mesmo usuário pode realizar vários empréstimos de exemplares diferentes, e um mesmo exemplar pode ser emprestado a usuários diferentes em momentos diferentes. O mesmo raciocínio vale para as reservas, já que um usuário pode reservar itens diferentes ao longo do tempo, e um mesmo item pode receber reservas de usuários diferentes. As cardinalidades exatas e as restrições de participação de cada entidade nesses relacionamentos ainda serão detalhadas na etapa do MER.

## 2. MER (Modelo Entidade-Relacionamento)

### 2.1 Entidades e Atributos

| Entidade | Atributos | Chave Primária |
|---|---|---|
| Usuário | id_usuario, nome, email, telefone, data_cadastro | id_usuario |
| Funcionário | id_funcionario, nome, cargo | id_funcionario |
| Categoria | id_categoria, nome_categoria | id_categoria |
| Item | id_item, nome_item, descricao | id_item |
| Exemplar | numero_exemplar, estado_conservacao, disponivel | id_item + numero_exemplar |
| Local | id_local, nome_local, tipo_local | id_local |
| Empréstimo | id_emprestimo, data_retirada, data_prevista_devolucao, data_devolucao_efetiva | id_emprestimo |
| Reserva | id_reserva, data_reserva | id_reserva |
| Multa | id_multa, valor, status_pagamento, data_pagamento | id_multa |

Exemplar é uma entidade fraca. Ela não tem um atributo próprio capaz de identificá-la sozinha, já que o número de exemplar só é único dentro de um mesmo item, e não no conjunto de todos os exemplares do acervo. Por isso, sua chave primária é composta pela chave do Item ao qual pertence (entidade forte, identificadora) mais o número de exemplar (chave parcial).

Empréstimo e Reserva recebem uma chave primária própria, do tipo substituto, em vez de uma chave composta pelos atributos das entidades que participam de cada operação. Essa escolha evita chaves longas e instáveis e permite que cada empréstimo ou reserva seja referenciado individualmente por outras partes do modelo. As combinações de usuário, exemplar e data de retirada, para Empréstimo, e de usuário, item e data de reserva, para Reserva, podem ser consideradas referências naturais das operações, mas não são definidas como chaves candidatas, pois as regras de negócio atuais não garantem sua unicidade.

### 2.2 Relacionamentos

| Relacionamento | Entidades Envolvidas | Cardinalidade | Participação | Atributos |
|---|---|---|---|---|
| Pertence | Item, Categoria | N:1 (Item:Categoria) | Item total, Categoria parcial | - |
| Possui | Item, Exemplar | 1:N (Item:Exemplar) | Exemplar total, Item parcial | - |
| Fica em | Exemplar, Local | N:1 (Exemplar:Local) | Exemplar total, Local parcial | - |
| Realiza | Usuário, Empréstimo | 1:N (Usuário:Empréstimo) | Empréstimo total, Usuário parcial | - |
| Refere-se a | Exemplar, Empréstimo | 1:N (Exemplar:Empréstimo) | Empréstimo total, Exemplar parcial | - |
| Registra | Funcionário, Empréstimo | 1:N (Funcionário:Empréstimo) | Empréstimo total, Funcionário parcial | - |
| Faz | Usuário, Reserva | 1:N (Usuário:Reserva) | Reserva total, Usuário parcial | - |
| É objeto de | Item, Reserva | 1:N (Item:Reserva) | Reserva total, Item parcial | - |
| Gera | Empréstimo, Multa | 1:1 | Multa total, Empréstimo parcial | - |

Os relacionamentos Realiza e Refere-se a, juntos, implementam a associação N:M entre Usuário e Exemplar: ao longo do tempo, um mesmo usuário pode participar de vários empréstimos, e um mesmo exemplar pode aparecer em vários empréstimos distintos. Cada empréstimo representa uma ocorrência individual, de modo que o mesmo usuário e o mesmo exemplar podem se repetir em empréstimos diferentes, desde que em momentos distintos e sem que haja dois empréstimos em aberto do mesmo exemplar ao mesmo tempo, conforme a regra descrita na seção 2.3. O mesmo vale para Faz e É objeto de, que juntos implementam a associação N:M entre Usuário e Item por meio de Reserva. Essa forma de representar um relacionamento N:M através de uma entidade própria, em vez de um único losango ligando as duas entidades, segue a mesma técnica usada na Etapa 5 do mapeamento de ER para relacional, só que aplicada já na etapa conceitual. A vantagem, neste caso, é permitir que Empréstimo seja referenciado individualmente pelo Funcionário responsável e pela Multa, o que não seria possível se o relacionamento fosse representado apenas como um losango entre Usuário e Exemplar.

### 2.3 Regras de Negócio

As regras abaixo reúnem o que orienta as decisões de modelagem apresentadas nesta seção, incluindo a identificação das entidades, as cardinalidades e as restrições de participação definidas para cada relacionamento. Em alguns pontos, uma definição exata ainda depende de uma escolha do grupo, sinalizada como tal.

Um Item representa um recurso de forma genérica, como um título de livro ou um modelo de equipamento, enquanto um Exemplar representa uma unidade física específica daquele item. Essa separação existe porque um mesmo item costuma ter mais de um exemplar, e a disponibilidade e o estado de conservação são controlados por exemplar, não por item: um item pode ter, ao mesmo tempo, um exemplar emprestado e outro disponível. Um exemplar sempre pertence a exatamente um item, mas um item pode ainda não ter exemplares cadastrados, por isso a participação de Item no relacionamento Possui é parcial, enquanto a de Exemplar é total. O grupo ainda precisa decidir se o atributo disponivel de Exemplar continua armazenado diretamente, com uma regra clara de quando e como ele é atualizado, ou se passa a ser obtido a partir da existência de um empréstimo em aberto e do estado de conservação do exemplar.

Um item pertence a exatamente uma categoria. O grupo optou por essa cardinalidade mais simples, 1:N entre Categoria e Item, em vez de permitir várias categorias por item, por não haver, no contexto descrito, uma necessidade clara de classificação múltipla. Essa decisão pode ser revista caso o grupo identifique um caso de uso que exija categorias múltiplas.

Um exemplar está sempre armazenado em um único local, o que permite saber onde fisicamente cada unidade se encontra, mas um local pode estar vazio em determinado momento, o que torna a participação de Exemplar total e a de Local parcial nesse relacionamento.

O histórico de empréstimos é preservado mesmo após a devolução, de forma que seja possível reconstruir, mais tarde, quando um exemplar foi emprestado e para qual usuário. Todo empréstimo está ligado a exatamente um usuário, a exatamente um exemplar e a exatamente um funcionário responsável pelo registro da retirada, por isso a participação de Empréstimo é total nos relacionamentos Realiza, Refere-se a e Registra, enquanto a participação de Usuário, Exemplar e Funcionário é parcial, já que nem todo usuário, exemplar ou funcionário está necessariamente envolvido em algum empréstimo. O grupo decidiu, por ora, que apenas a retirada exige o registro de um funcionário responsável, e que a devolução não exige esse registro separadamente, para manter o modelo mais simples. Um exemplar não pode estar associado a mais de um empréstimo em aberto ao mesmo tempo: um novo empréstimo só pode ser registrado quando não existir outro empréstimo ativo para aquele exemplar. Todo empréstimo possui ainda um prazo de devolução definido no momento da retirada; o grupo ainda precisa decidir se esse prazo é fixo para todos os itens ou se varia conforme a categoria do item. O grupo também ainda precisa decidir se a combinação de usuário, exemplar e data de retirada garante, de fato, a identificação única de cada empréstimo, já que isso depende de a data registrar apenas o dia ou também o horário da retirada; enquanto essa definição não for feita, essa combinação deve ser tratada como referência auxiliar, e não como uma chave candidata confirmada.

A reserva é feita sobre o item de forma genérica, e não sobre um exemplar específico, já que no momento da reserva ainda não se sabe qual exemplar ficará disponível primeiro. Toda reserva está ligada a exatamente um usuário e a exatamente um item, o que torna total a participação de Reserva nos relacionamentos Faz e É objeto de. Um mesmo item pode ter mais de uma reserva simultânea, feita por usuários diferentes; nesse caso, o grupo decidiu que a ordem de atendimento seguirá a data da reserva, da mais antiga para a mais recente. Ainda ficam em aberto outras regras sobre reservas, como a forma de atendimento quando um exemplar do item reservado fica disponível (automática ou dependente de ação de um funcionário), a possibilidade de cancelamento, o que ocorre se o usuário não retirar o item dentro de um prazo, e se um mesmo usuário pode manter mais de uma reserva ativa para o mesmo item; dependendo dessas definições, pode ser necessário acrescentar um atributo de situação à entidade Reserva. Da mesma forma que em Empréstimo, o grupo ainda precisa decidir se a combinação de usuário, item e data de reserva garante unicidade, ou se deve ser tratada apenas como referência auxiliar.

Um empréstimo devolvido após o prazo combinado gera uma multa associada a ele. Nem todo empréstimo gera multa, por isso a participação de Empréstimo no relacionamento Gera é parcial, enquanto a de Multa é total, já que toda multa está necessariamente ligada a um empréstimo específico. O grupo ainda precisa decidir se o valor da multa é fixo ou calculado em função do número de dias de atraso.

## 3. DER (Diagrama Entidade-Relacionamento)

```mermaid
erDiagram
    USUARIO {
        int id_usuario PK
        string nome
        string email
        string telefone
        date data_cadastro
    }

    FUNCIONARIO {
        int id_funcionario PK
        string nome
        string cargo
    }

    CATEGORIA {
        int id_categoria PK
        string nome_categoria
    }

    ITEM {
        int id_item PK
        string nome_item
        string descricao
    }

    EXEMPLAR {
        int id_item PK, FK
        int numero_exemplar PK
        string estado_conservacao
        boolean disponivel
    }

    LOCAL {
        int id_local PK
        string nome_local
        string tipo_local
    }

    EMPRESTIMO {
        int id_emprestimo PK
        date data_retirada
        date data_prevista_devolucao
        date data_devolucao_efetiva
    }

    RESERVA {
        int id_reserva PK
        date data_reserva
    }

    MULTA {
        int id_multa PK
        decimal valor
        string status_pagamento
        date data_pagamento
    }

    CATEGORIA ||--o{ ITEM : pertence
    ITEM ||--o{ EXEMPLAR : possui
    LOCAL ||--o{ EXEMPLAR : "fica em"
    USUARIO ||--o{ EMPRESTIMO : realiza
    EXEMPLAR ||--o{ EMPRESTIMO : "refere-se a"
    FUNCIONARIO ||--o{ EMPRESTIMO : registra
    USUARIO ||--o{ RESERVA : faz
    ITEM ||--o{ RESERVA : "é objeto de"
    EMPRESTIMO ||--o| MULTA : gera
```

Observação sobre a entidade fraca: a notação Mermaid não possui um símbolo próprio para entidade fraca ou relacionamento identificador, diferente da notação Chen clássica, que usa retângulo e losango de linha dupla. No diagrama acima, essa condição está representada pela chave primária composta de Exemplar (id_item, herdado de Item, mais numero_exemplar) e pela cardinalidade do relacionamento Possui, em que Exemplar tem participação total.

## 4. Esquema Relacional

### USUARIO

| Coluna | Tipo | Restrição |
|---|---|---|
| id_usuario | INTEGER | PK |
| nome | VARCHAR | NOT NULL |
| email | VARCHAR | NOT NULL |
| telefone | VARCHAR | |
| data_cadastro | DATE | NOT NULL |

### FUNCIONARIO

| Coluna | Tipo | Restrição |
|---|---|---|
| id_funcionario | INTEGER | PK |
| nome | VARCHAR | NOT NULL |
| cargo | VARCHAR | |

### CATEGORIA

| Coluna | Tipo | Restrição |
|---|---|---|
| id_categoria | INTEGER | PK |
| nome_categoria | VARCHAR | NOT NULL |

### ITEM

| Coluna | Tipo | Restrição |
|---|---|---|
| id_item | INTEGER | PK |
| nome_item | VARCHAR | NOT NULL |
| descricao | VARCHAR | |
| id_categoria | INTEGER | FK → CATEGORIA(id_categoria), NOT NULL |

Observação: a FK fica em ITEM porque o relacionamento Pertence é N:1 (Item:Categoria), e a chave estrangeira de um relacionamento 1:N sempre fica do lado N (Etapa 4 do algoritmo de mapeamento). Ela é NOT NULL porque a participação de Item nesse relacionamento é total.

### LOCAL

| Coluna | Tipo | Restrição |
|---|---|---|
| id_local | INTEGER | PK |
| nome_local | VARCHAR | NOT NULL |
| tipo_local | VARCHAR | |

### EXEMPLAR

| Coluna | Tipo | Restrição |
|---|---|---|
| id_item | INTEGER | PK, FK → ITEM(id_item), NOT NULL |
| numero_exemplar | INTEGER | PK |
| estado_conservacao | VARCHAR | |
| disponivel | BOOLEAN | Pendente de confirmação (ver observação) |
| id_local | INTEGER | FK → LOCAL(id_local), NOT NULL |

Observação: entidade fraca, mapeada pela Etapa 2 do algoritmo (Aula 06). A PK composta (id_item, numero_exemplar) segue o mesmo padrão do exemplo Dependente da aula: id_item é, ao mesmo tempo, parte da PK e FK para a entidade forte proprietária, enquanto numero_exemplar é a chave parcial. A FK para LOCAL é NOT NULL porque Exemplar tem participação total em "Fica em". A coluna `disponivel` ainda depende de decisão do grupo sobre se continua armazenada ou passa a ser derivada da existência de empréstimo em aberto, conforme discutido na seção 2.3.

### EMPRESTIMO

| Coluna | Tipo | Restrição |
|---|---|---|
| id_emprestimo | INTEGER | PK |
| data_retirada | DATE | NOT NULL |
| data_prevista_devolucao | DATE | NOT NULL |
| data_devolucao_efetiva | DATE | |
| id_usuario | INTEGER | FK → USUARIO(id_usuario), NOT NULL |
| id_funcionario | INTEGER | FK → FUNCIONARIO(id_funcionario), NOT NULL |
| id_item | INTEGER | FK composta → EXEMPLAR(id_item, numero_exemplar), NOT NULL |
| numero_exemplar | INTEGER | FK composta → EXEMPLAR(id_item, numero_exemplar), NOT NULL |

Observação: as três FKs são NOT NULL porque a participação de Empréstimo em Realiza, Refere-se a e Registra é total nos três relacionamentos, conforme já definido na seção 2.3. Não foi incluída nenhuma restrição UNIQUE além da PK, porque a combinação usuário + exemplar + data_retirada ainda está descrita no documento como referência auxiliar, não como chave candidata confirmada. A regra de que um exemplar não pode ter mais de um empréstimo em aberto ao mesmo tempo é uma restrição semântica (Aula 05) e precisa ser implementada por trigger ou pela aplicação, já que não é expressa diretamente por PK, FK ou UNIQUE.

### RESERVA

| Coluna | Tipo | Restrição |
|---|---|---|
| id_reserva | INTEGER | PK |
| data_reserva | DATE | NOT NULL |
| id_usuario | INTEGER | FK → USUARIO(id_usuario), NOT NULL |
| id_item | INTEGER | FK → ITEM(id_item), NOT NULL |

Observação: pela mesma razão do caso de Empréstimo, não foi incluída UNIQUE para usuário + item + data_reserva, já que essa combinação também está descrita como referência auxiliar. O atributo situação cogitado para Reserva na seção 2.3 ainda não foi decidido e, por isso, não entrou nesta tabela.

### MULTA

| Coluna | Tipo | Restrição |
|---|---|---|
| id_multa | INTEGER | PK |
| valor | DECIMAL | NOT NULL |
| status_pagamento | VARCHAR | NOT NULL |
| data_pagamento | DATE | |
| id_emprestimo | INTEGER | FK → EMPRESTIMO(id_emprestimo), NOT NULL, UNIQUE |

Observação: relacionamento 1:1 mapeado pela Etapa 3 do algoritmo. A FK vai para o lado com participação total, que é Multa, seguindo o mesmo raciocínio do exemplo Gerência da Aula 06. O UNIQUE garante a cardinalidade 1:1, impedindo que um mesmo empréstimo gere mais de uma multa.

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
