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
| Reserva | id_reserva, data_reserva, situacao | id_reserva |
| Multa | id_multa, valor, status_pagamento, data_pagamento | id_multa |

Exemplar é uma entidade fraca. Ela não tem um atributo próprio capaz de identificá-la sozinha, já que o número de exemplar só é único dentro de um mesmo item, e não no conjunto de todos os exemplares do acervo. Por isso, sua chave primária é composta pela chave do Item ao qual pertence (entidade forte, identificadora) mais o número de exemplar (chave parcial).

Empréstimo e Reserva recebem uma chave primária própria, do tipo substituto, em vez de uma chave composta pelos atributos das entidades que participam de cada operação. Essa escolha evita chaves longas e instáveis e permite que cada empréstimo ou reserva seja referenciado individualmente por outras partes do modelo. As combinações de usuário, exemplar e data de retirada, para Empréstimo, e de usuário, item e data de reserva, para Reserva, foram avaliadas como possíveis chaves candidatas, mas, conforme decidido na seção 2.3, nenhuma das duas garante unicidade por si só, já que a data registra apenas o dia, não o horário da operação. Por isso, ambas continuam tratadas como referência auxiliar, e não como chave candidata confirmada.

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

As regras abaixo reúnem o que orienta as decisões de modelagem apresentadas nesta seção, incluindo a identificação das entidades, as cardinalidades e as restrições de participação definidas para cada relacionamento. Como a equipe deste trabalho é composta por um único integrante, as decisões que antes estavam em aberto foram fechadas diretamente pelo próprio autor, sem rodada de discussão em grupo.

Um Item representa um recurso de forma genérica, como um título de livro ou um modelo de equipamento, enquanto um Exemplar representa uma unidade física específica daquele item. Essa separação existe porque um mesmo item costuma ter mais de um exemplar, e a disponibilidade e o estado de conservação são controlados por exemplar, não por item: um item pode ter, ao mesmo tempo, um exemplar emprestado e outro disponível. Um exemplar sempre pertence a exatamente um item, mas um item pode ainda não ter exemplares cadastrados, por isso a participação de Item no relacionamento Possui é parcial, enquanto a de Exemplar é total. Ficou decidido que o atributo disponivel de Exemplar continua armazenado diretamente, em vez de derivado, por ser a opção mais simples de implementar: ele passa a falso no momento em que um novo empréstimo é registrado para aquele exemplar, e volta a verdadeiro quando a data_devolucao_efetiva desse empréstimo é preenchida.

Um item pertence a exatamente uma categoria. O grupo optou por essa cardinalidade mais simples, 1:N entre Categoria e Item, em vez de permitir várias categorias por item, por não haver, no contexto descrito, uma necessidade clara de classificação múltipla. Essa decisão pode ser revista caso se identifique um caso de uso que exija categorias múltiplas.

Um exemplar está sempre armazenado em um único local, o que permite saber onde fisicamente cada unidade se encontra, mas um local pode estar vazio em determinado momento, o que torna a participação de Exemplar total e a de Local parcial nesse relacionamento.

O histórico de empréstimos é preservado mesmo após a devolução, de forma que seja possível reconstruir, mais tarde, quando um exemplar foi emprestado e para qual usuário. Todo empréstimo está ligado a exatamente um usuário, a exatamente um exemplar e a exatamente um funcionário responsável pelo registro da retirada, por isso a participação de Empréstimo é total nos relacionamentos Realiza, Refere-se a e Registra, enquanto a participação de Usuário, Exemplar e Funcionário é parcial, já que nem todo usuário, exemplar ou funcionário está necessariamente envolvido em algum empréstimo. Ficou decidido que apenas a retirada exige o registro de um funcionário responsável, e que a devolução não exige esse registro separadamente, para manter o modelo mais simples. Um exemplar não pode estar associado a mais de um empréstimo em aberto ao mesmo tempo: um novo empréstimo só pode ser registrado quando não existir outro empréstimo ativo para aquele exemplar. Todo empréstimo possui ainda um prazo de devolução definido no momento da retirada; ficou decidido que esse prazo é fixo para todos os itens, de 7 dias a partir da data de retirada, em vez de variar conforme a categoria do item. Ficou decidido também que a combinação de usuário, exemplar e data de retirada não garante, por si só, a identificação única de cada empréstimo, já que a data registra apenas o dia, não o horário da retirada; por isso, essa combinação continua sendo tratada apenas como referência auxiliar para consultas, e id_emprestimo permanece como a única chave da tabela.

A reserva é feita sobre o item de forma genérica, e não sobre um exemplar específico, já que no momento da reserva ainda não se sabe qual exemplar ficará disponível primeiro. Toda reserva está ligada a exatamente um usuário e a exatamente um item, o que torna total a participação de Reserva nos relacionamentos Faz e É objeto de. Um mesmo item pode ter mais de uma reserva simultânea, feita por usuários diferentes; nesse caso, ficou decidido que a ordem de atendimento segue a data da reserva, da mais antiga para a mais recente. As regras sobre reservas que ainda estavam em aberto foram decididas da seguinte forma: o atendimento, quando um exemplar do item reservado fica disponível, é manual, feito por um funcionário, que aciona a reserva mais antiga da fila; o usuário pode cancelar sua própria reserva a qualquer momento; depois que uma reserva é atendida, o usuário tem um prazo de 2 dias para retirar o item e, se esse prazo não for cumprido, a reserva expira e a vez passa para a próxima da fila; por fim, um mesmo usuário não pode manter mais de uma reserva ativa para o mesmo item, para evitar que a fila seja inflada artificialmente pela mesma pessoa. Para suportar essas regras, a entidade Reserva recebeu um novo atributo, situacao, com os valores possíveis ativa, atendida, cancelada e expirada. Da mesma forma que em Empréstimo, ficou decidido que a combinação de usuário, item e data de reserva não garante unicidade por si só, e por isso continua sendo tratada apenas como referência auxiliar, com id_reserva permanecendo como a única chave da tabela.

Um empréstimo devolvido após o prazo combinado gera uma multa associada a ele. Nem todo empréstimo gera multa, por isso a participação de Empréstimo no relacionamento Gera é parcial, enquanto a de Multa é total, já que toda multa está necessariamente ligada a um empréstimo específico. Ficou decidido que o valor da multa é calculado em função do número de dias de atraso, à razão de R$ 2,00 por dia, multiplicado pela diferença entre data_devolucao_efetiva e data_prevista_devolucao.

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
        string situacao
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
| disponivel | BOOLEAN | NOT NULL |
| id_local | INTEGER | FK → LOCAL(id_local), NOT NULL |

Observação: entidade fraca, mapeada pela Etapa 2 do algoritmo (Aula 06). A PK composta (id_item, numero_exemplar) segue o mesmo padrão do exemplo Dependente da aula: id_item é, ao mesmo tempo, parte da PK e FK para a entidade forte proprietária, enquanto numero_exemplar é a chave parcial. A FK para LOCAL é NOT NULL porque Exemplar tem participação total em "Fica em". A coluna `disponivel` continua armazenada diretamente, conforme decidido na seção 2.3: ela é atualizada para falso ao registrar um novo empréstimo do exemplar, e para verdadeiro ao registrar a devolução efetiva desse empréstimo.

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

Observação: as três FKs são NOT NULL porque a participação de Empréstimo em Realiza, Refere-se a e Registra é total nos três relacionamentos, conforme já definido na seção 2.3. Não foi incluída nenhuma restrição UNIQUE além da PK, porque, conforme decidido na seção 2.3, a combinação usuário + exemplar + data_retirada não garante unicidade por si só e segue tratada apenas como referência auxiliar. A regra de que um exemplar não pode ter mais de um empréstimo em aberto ao mesmo tempo é uma restrição semântica (Aula 05) e precisa ser implementada por trigger ou pela aplicação, já que não é expressa diretamente por PK, FK ou UNIQUE. O prazo fixo de 7 dias e o cálculo do valor da multa por dia de atraso, decididos na seção 2.3, também são regras de aplicação, aplicadas no momento em que cada registro é gravado, e não restrições expressas diretamente no esquema.

### RESERVA

| Coluna | Tipo | Restrição |
|---|---|---|
| id_reserva | INTEGER | PK |
| data_reserva | DATE | NOT NULL |
| situacao | VARCHAR | NOT NULL, valores possíveis: ativa, atendida, cancelada, expirada |
| id_usuario | INTEGER | FK → USUARIO(id_usuario), NOT NULL |
| id_item | INTEGER | FK → ITEM(id_item), NOT NULL |

Observação: pela mesma razão do caso de Empréstimo, não foi incluída UNIQUE para usuário + item + data_reserva, já que, conforme decidido na seção 2.3, essa combinação é tratada apenas como referência auxiliar. A coluna situacao foi acrescentada para suportar as regras de atendimento manual, cancelamento pelo usuário, expiração por prazo de retirada não cumprido e limite de uma reserva ativa por usuário e item, todas decididas na seção 2.3. O valor inicial de uma nova reserva é sempre ativa.

### MULTA

| Coluna | Tipo | Restrição |
|---|---|---|
| id_multa | INTEGER | PK |
| valor | DECIMAL | NOT NULL |
| status_pagamento | VARCHAR | NOT NULL |
| data_pagamento | DATE | |
| id_emprestimo | INTEGER | FK → EMPRESTIMO(id_emprestimo), NOT NULL, UNIQUE |

Observação: relacionamento 1:1 mapeado pela Etapa 3 do algoritmo. A FK vai para o lado com participação total, que é Multa, seguindo o mesmo raciocínio do exemplo Gerência da Aula 06. O UNIQUE garante a cardinalidade 1:1, impedindo que um mesmo empréstimo gere mais de uma multa. O valor desta coluna é calculado pela aplicação, à razão de R$ 2,00 por dia de atraso, conforme decidido na seção 2.3, mas continua sendo armazenado normalmente como um dado comum da tabela, sem alteração estrutural.

## 5. Normalização

### 5.1 Dependências Funcionais

As tabelas definidas na seção 4 já foram construídas a partir do mapeamento ER para relacional, então cada uma delas já nasce com suas dependências funcionais respeitando a chave primária. A lista abaixo torna essas dependências explícitas, como exigido pela normalização.

| Tabela | Dependência funcional | Justificativa |
|---|---|---|
| USUARIO | id_usuario → nome, email, telefone, data_cadastro | Chave simples, determina todos os demais atributos |
| FUNCIONARIO | id_funcionario → nome, cargo | Chave simples |
| CATEGORIA | id_categoria → nome_categoria | Chave simples |
| ITEM | id_item → nome_item, descricao, id_categoria | Chave simples |
| LOCAL | id_local → nome_local, tipo_local | Chave simples |
| EXEMPLAR | {id_item, numero_exemplar} → estado_conservacao, disponivel, id_local | Chave composta. numero_exemplar sozinho não identifica nada, pois só é único dentro de um mesmo item; por isso estado_conservacao e disponivel dependem da combinação inteira, nunca de uma parte dela isoladamente |
| EMPRESTIMO | id_emprestimo → data_retirada, data_prevista_devolucao, data_devolucao_efetiva, id_usuario, id_funcionario, id_item, numero_exemplar | Chave simples (substituta) |
| RESERVA | id_reserva → data_reserva, situacao, id_usuario, id_item | Chave simples (substituta) |
| MULTA | id_multa → valor, status_pagamento, data_pagamento, id_emprestimo | Chave simples |

Como nenhuma dessas tabelas tem chave composta com dependência parcial, e nenhum atributo não-chave depende de outro atributo não-chave, todas já atendem à 3FN. A seção 5.2 demonstra, a partir de uma tabela hipotética não normalizada, por que o esquema acabou chegando a este resultado.

### 5.2 Demonstração 1FN → 2FN → 3FN

#### Antes da normalização

Antes de separar os dados em tabelas, um controle de empréstimos feito em planilha tende a registrar tudo numa única linha por retirada, incluindo dados do usuário, do funcionário e de cada item retirado. Como mais de um item pode ser retirado na mesma visita, o campo de itens frequentemente vira uma lista dentro da mesma célula:

**REGISTRO_EMPRESTIMO_BRUTO**

| id_usuario | nome_usuario | email_usuario | data_retirada | itens_retirados | id_funcionario | nome_funcionario | data_prevista_devolucao |
|---|---|---|---|---|---|---|---|
| U1 | Ana Souza | ana@mail.com | 2026-11-02 | (I1, E1, Furadeira Bosch, Ferramentas); (I2, E1, Banco de Dados - Elmasri, Livros) | F1 | Marcos Dias | 2026-11-09 |
| U2 | Pedro Lima | pedro@mail.com | 2026-11-03 | (I1, E2, Furadeira Bosch, Ferramentas) | F1 | Marcos Dias | 2026-11-10 |

O campo itens_retirados guarda mais de um valor por tupla, o que já viola o princípio de atomicidade visto na Aula 05: "atributos compostos ou multivalorados não são permitidos" em uma relação.

#### Aplicando a 1FN

Para eliminar o atributo multivalorado, cada item retirado vira uma linha própria, repetindo os dados da retirada. Como a data de retirada registra apenas o dia, foi acrescentado `instante_retirada` à tabela hipotética, contendo a data e o horário exatos da operação. Assim, a chave candidata passa a ser composta por `{id_usuario, id_item, numero_exemplar, instante_retirada}`, considerando a garantia de unicidade dessa combinação na tabela de origem.

Essa chave é utilizada apenas para demonstrar a normalização da tabela hipotética. No modelo final, permanece a escolha por `id_emprestimo` como chave substituta, conforme a decisão registrada na seção 2.3.

**REGISTRO_EMPRESTIMO**

| id_usuario | id_item | numero_exemplar | instante_retirada | nome_usuario | email_usuario | nome_item | id_categoria | nome_categoria | estado_conservacao | id_local | nome_local | id_funcionario | nome_funcionario | data_prevista_devolucao |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| U1 | I1 | E1 | 2026-11-02 09:00 | Ana Souza | ana@mail.com | Furadeira Bosch | C1 | Ferramentas | Bom | L1 | Sala de Oficina | F1 | Marcos Dias | 2026-11-09 |
| U1 | I2 | E1 | 2026-11-02 09:00 | Ana Souza | ana@mail.com | Banco de Dados - Elmasri | C2 | Livros | Bom | L2 | Sala de Biblioteca | F1 | Marcos Dias | 2026-11-09 |
| U2 | I1 | E2 | 2026-11-03 10:00 | Pedro Lima | pedro@mail.com | Furadeira Bosch | C1 | Ferramentas | Regular | L1 | Sala de Oficina | F1 | Marcos Dias | 2026-11-10 |

Agora todo atributo é atômico, então a tabela está na 1FN. Entretanto, os problemas de redundância aparecem claramente: o nome e o email de Ana Souza se repetem nas duas linhas em que ela aparece, enquanto o nome e a categoria da Furadeira Bosch se repetem nas linhas em que esse item é emprestado.

Dependências funcionais identificadas:

- `{id_usuario, id_item, numero_exemplar, instante_retirada} → id_funcionario, nome_funcionario, data_prevista_devolucao` (dependência total, precisa da combinação inteira).
- `id_usuario → nome_usuario, email_usuario` (dependência parcial: depende só de uma parte da chave).
- `{id_item, numero_exemplar} → estado_conservacao, id_local, nome_local` (dependência parcial: depende só de parte da chave).
- `id_item → nome_item, id_categoria, nome_categoria` (dependência parcial: depende de uma parte ainda menor da chave).

#### Aplicando a 2FN

As dependências parciais identificadas violam a 2FN, já que alguns atributos não dependem da chave completa, mas apenas de uma parte dela. Isso gera redundâncias e anomalias de atualização, inserção e exclusão.

Para resolver, cada dependência parcial é separada em uma tabela própria:

- USUARIO(id_usuario, nome_usuario, email_usuario)
- ITEM_PARCIAL(id_item, nome_item, id_categoria, nome_categoria)
- EXEMPLAR_PARCIAL(id_item, numero_exemplar, estado_conservacao, id_local, nome_local)
- EMPRESTIMO_2FN(id_usuario, id_item, numero_exemplar, instante_retirada, id_funcionario, nome_funcionario, data_prevista_devolucao)

Nesse ponto, os atributos que dependem apenas de parte da chave composta já foram separados. Entretanto, ainda existem dependências transitivas em algumas das tabelas resultantes, que serão tratadas na etapa seguinte.

#### Aplicando a 3FN

Mesmo depois da 2FN, ainda existem dependências transitivas, ou seja, situações em que um atributo não-chave depende de outro atributo não-chave, em vez de depender diretamente da chave primária.

Na tabela ITEM_PARCIAL, existe a seguinte dependência:

- id_item → id_categoria → nome_categoria

Isso acontece porque o identificador do item determina sua categoria, enquanto o identificador da categoria determina seu nome. Portanto, nome_categoria depende transitivamente de id_item através de id_categoria.

O mesmo problema aparece em EXEMPLAR_PARCIAL:

- (id_item, numero_exemplar) → id_local → nome_local

Nesse caso, a identificação do exemplar determina o local onde ele está armazenado, enquanto id_local determina o nome desse local.

Por fim, em EMPRESTIMO_2FN, existe outra dependência transitiva:

- (id_usuario, id_item, numero_exemplar, instante_retirada) → id_funcionario → nome_funcionario

O empréstimo identifica o funcionário responsável pelo registro, mas é o identificador do funcionário que determina seu nome.

Para remover essas dependências transitivas, os atributos que dependem de outros atributos não-chave são transferidos para suas respectivas tabelas de origem:

- CATEGORIA(id_categoria, nome_categoria), com ITEM_PARCIAL mantendo apenas id_categoria como chave estrangeira.
- LOCAL(id_local, nome_local), com EXEMPLAR_PARCIAL mantendo apenas id_local como chave estrangeira.
- FUNCIONARIO(id_funcionario, nome_funcionario), com EMPRESTIMO_2FN mantendo apenas id_funcionario como chave estrangeira.

Após essa decomposição, as relações resultantes ficam organizadas da seguinte forma:

- USUARIO(id_usuario, nome_usuario, email_usuario)
- CATEGORIA(id_categoria, nome_categoria)
- ITEM(id_item, nome_item, id_categoria)
- LOCAL(id_local, nome_local)
- EXEMPLAR(id_item, numero_exemplar, estado_conservacao, id_local)
- FUNCIONARIO(id_funcionario, nome_funcionario)
- EMPRESTIMO(id_emprestimo, data_retirada, data_prevista_devolucao, id_usuario, id_funcionario, id_item, numero_exemplar)

O esquema final utiliza id_emprestimo como chave primária substituta, conforme a decisão apresentada nas seções anteriores. O atributo instante_retirada foi utilizado apenas como parte da chave candidata da relação hipotética durante a demonstração da normalização, não sendo necessário mantê-lo no esquema definitivo.

Assim, as relações resultantes atendem à 3FN, pois seus atributos não-chave dependem da chave primária, da chave inteira e de nenhum outro atributo não-chave.

## 6. Amostra de Dados

### CATEGORIA

| id_categoria | nome_categoria |
|---|---|
| 1 | Ferramentas |
| 2 | Livros |
| 3 | Eletrônicos |

### ITEM

| id_item | nome_item | descricao | id_categoria |
|---|---|---|---|
| I1 | Furadeira Bosch | Furadeira de impacto 650W | 1 |
| I2 | Banco de Dados - Elmasri | Livro didático, 7ª edição | 2 |
| I3 | Projetor Epson | Projetor multimídia portátil | 3 |
| I4 | Serra Tico-Tico | Serra elétrica manual | 1 |
| I5 | Clean Code - Robert Martin | Livro sobre boas práticas de código | 2 |
| I6 | Chave de Fenda Phillips | Chave de fenda com cabo emborrachado | 1 |

### LOCAL

| id_local | nome_local | tipo_local |
|---|---|---|
| L1 | Sala de Oficina | Armário de ferramentas |
| L2 | Sala de Biblioteca | Estante |
| L3 | Sala de Multimídia | Armário de equipamentos |

### USUARIO

| id_usuario | nome | email | telefone | data_cadastro |
|---|---|---|---|---|
| U1 | Ana Souza | ana@mail.com | (88) 99111-2233 | 2026-03-10 |
| U2 | Pedro Lima | pedro@mail.com | (88) 99222-3344 | 2026-04-02 |
| U3 | Carla Mendes | carla@mail.com | (88) 99333-4455 | 2026-05-15 |
| U4 | João Pereira | joao@mail.com | (88) 99444-5566 | 2026-06-20 |
| U5 | Fernanda Alves | fernanda@mail.com | (88) 99555-6677 | 2026-07-08 |

### FUNCIONARIO

| id_funcionario | nome | cargo |
|---|---|---|
| F1 | Marcos Dias | Atendente |
| F2 | Juliana Rocha | Bibliotecária |

### EXEMPLAR

| id_item | numero_exemplar | estado_conservacao | disponivel | id_local |
|---|---|---|---|---|
| I1 | 1 | Bom | false | L1 |
| I1 | 2 | Regular | true | L1 |
| I2 | 1 | Bom | false | L2 |
| I2 | 2 | Bom | true | L2 |
| I3 | 1 | Novo | true | L3 |
| I4 | 1 | Regular | true | L1 |
| I5 | 1 | Bom | true | L2 |
| I6 | 1 | Bom | false | L1 |

A coluna disponivel reflete o estado atual de cada exemplar depois das operações registradas nas tabelas seguintes. Os exemplares I1-1, I2-1 e I6-1 estão marcados como indisponíveis porque correspondem a empréstimos ainda em aberto, enquanto I5-1 voltou a ficar disponível assim que sua devolução, mesmo em atraso, foi registrada.

### EMPRESTIMO

| id_emprestimo | data_retirada | data_prevista_devolucao | data_devolucao_efetiva | id_usuario | id_funcionario | id_item | numero_exemplar |
|---|---|---|---|---|---|---|---|
| E1 | 2026-10-10 | 2026-10-17 | 2026-10-16 | U2 | F1 | I1 | 2 |
| E2 | 2026-10-20 | 2026-10-27 | 2026-11-05 | U3 | F2 | I5 | 1 |
| E3 | 2026-11-28 | 2026-12-05 | NULL | U1 | F1 | I1 | 1 |
| E4 | 2026-11-15 | 2026-11-22 | 2026-11-21 | U4 | F1 | I4 | 1 |
| E5 | 2026-12-10 | 2026-12-17 | NULL | U4 | F2 | I2 | 1 |
| E6 | 2026-12-05 | 2026-12-12 | NULL | U2 | F1 | I6 | 1 |
| E7 | 2026-11-22 | 2026-11-29 | 2026-11-25 | U5 | F1 | I4 | 1 |

O empréstimo E2 ilustra a regra de atraso definida na seção 2.3: a devolução efetiva ocorreu nove dias depois do prazo combinado, o que originou a multa registrada a seguir. Os empréstimos E3, E5 e E6 permanecem em aberto, com data_devolucao_efetiva em NULL, e correspondem exatamente aos exemplares marcados como indisponíveis na tabela anterior.

### MULTA

| id_multa | valor | status_pagamento | data_pagamento | id_emprestimo |
|---|---|---|---|---|
| M1 | 18.00 | pago | 2026-11-06 | E2 |

O valor de R$ 18,00 corresponde aos nove dias de atraso do empréstimo E2, multiplicados pela taxa de R$ 2,00 por dia definida na seção 2.3.

### RESERVA

| id_reserva | data_reserva | situacao | id_usuario | id_item |
|---|---|---|---|---|
| R1 | 2026-12-08 | ativa | U3 | I6 |
| R2 | 2026-12-09 | ativa | U5 | I6 |
| R3 | 2026-11-20 | cancelada | U1 | I3 |
| R4 | 2026-10-30 | expirada | U2 | I5 |
| R5 | 2026-11-16 | atendida | U5 | I4 |

As reservas R1 e R2 formam a fila do item I6, cujo único exemplar está emprestado desde o empréstimo E6, respeitando a ordem de atendimento por data definida na seção 2.3: U3 reservou primeiro e seria chamado antes de U5 quando o exemplar voltar.

A reserva R5 demonstra o atendimento de uma reserva após a liberação de um exemplar. Ela foi registrada em 2026-11-16, enquanto o exemplar I4-1 estava emprestado a U4, conforme o empréstimo E4. Após a devolução em 2026-11-21, a reserva de U5 foi atendida, permitindo a retirada do exemplar em 2026-11-22, registrada pelo empréstimo E7. A retirada ocorreu dentro do prazo de dois dias estabelecido para reservas atendidas.

Já a reserva R4 mostra o caso oposto: U2 foi chamado quando o exemplar I5-1 ficou disponível, mas não retirou o item dentro do prazo, e a reserva expirou.

## 7. Consultas em Linguagem Natural

1. Quais exemplares de um determinado item estão disponíveis para empréstimo neste momento?
2. Qual é o histórico completo de empréstimos de um usuário específico, incluindo itens retirados, datas e eventuais multas?
3. Quais itens apresentam a maior incidência de devoluções em atraso, considerando todo o histórico de empréstimos?
4. Quem são os usuários na fila de reserva de um item, listados na ordem em que devem ser atendidos?
5. Quais empréstimos estão atualmente em aberto, com o respectivo usuário, exemplar e funcionário responsável pelo registro?