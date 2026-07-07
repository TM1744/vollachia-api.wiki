# Documentação da API Vollachia

> Documentação funcional e técnica do sistema Vollachia — contextos de domínio, atributos, funcionalidades e infraestrutura.

---

## Sumário

1. [Modelo Genérico](#modelo-genérico)
2. [Produtos](#produtos)
3. [Pessoas](#pessoas)
4. [Clientes](#clientes)
5. [Usuários](#usuários)
6. [Fornecedores](#fornecedores)
7. [Descontos](#descontos)
   - [Desconto de Produto](#desconto-de-produto)
   - [Desconto de Serviço](#desconto-de-serviço)
   - [Desconto Extra](#desconto-extra)
   - [Desconto de Cancelamento](#desconto-de-cancelamento)
8. [Itens de Produto](#itens-de-produto)
9. [Serviços](#serviços)
10. [Vendas](#vendas)
11. [Ordens de Serviço (OS)](#ordens-de-serviço-os)
12. [Pedidos de Compra](#pedidos)
13. [Pagamentos](#pagamentos)
14. [Empresa](#empresa)
15. [Auditoria](#auditoria)
16. [Relatórios](#relatórios)
17. [Rotinas Agendadas](#rotinas)
18. [Infraestrutura](#infraestrutura)

---

## Modelo genérico

**Atributos de `GenericModel`** (comuns a todas as entidades do sistema):

- [Obrigatório, único, chave primária, auditado] 
  **id** — identificador único (UUID) gerado automaticamente na persistência.
    
- [Obrigatório, controle de concorrência, não auditado] 
  **version** — versionador para lock otimista, evitando sobrescrita concorrente.
    
- [Obrigatório, único, não atualizável após geração, auditado] 
  **code** — código sequencial e legível da entidade, gerado automaticamente (maior código existente + 1).
    
- [Obrigatório, não atualizável, não auditado] 
  **creationDate** — data e hora de criação do registro.
    
- [Obrigatório, não auditado] 
  **updateDate** — data e hora da última atualização.
    
- [Auditado] 
  **creatorId** — UUID do operador que criou o registro.
    
- [Auditado] 
  **updaterId** — UUID do operador que realizou a última alteração.
    
- [Obrigatório, auditado] 
  **isActive** — indicador de ativo/inativo, base da exclusão lógica (soft delete).

---

## Produtos

### Atributos

O registro principal do contexto é o **Produto** (`Product`), que estende o modelo genérico do sistema (`GenericModel`). Abaixo estão listados seus atributos com as principais características.

**Atributos próprios do Produto:**

- [Obrigatório, único entre produtos, tamanho máximo: 70 caracteres, auditado]
   **name** — nome do produto.
    
- [Obrigatório, tamanho máximo: 100 caracteres, auditado] 
  **description** — descrição detalhada do item.
    
- [Obrigatório, tamanho máximo: 50 caracteres, auditado] 
  **brand** — marca/fabricante.
    
- [Obrigatório, decimal (precisão 19, escala 4), valor padrão zero, auditado] 
  **stockQuantity** — quantidade atual em estoque. Formatado e validado como quantidade.
    
- [Obrigatório, enumeração textual, auditado] 
  **measureUnit** — unidade de medida. Valores possíveis: CX (caixa, 1), UN (unidade, 2), M (metro, 3), CM (4), MM (5), L (litro, 6), ML (7), KG (8), G (9), MG (10).
    
- [Obrigatório, decimal (precisão 19, escala 4), valor padrão zero, auditado]
  **minimumStock** — limite mínimo de estoque para alerta de reposição.
    
- [Obrigatório, decimal (precisão 19, escala 4), valor padrão zero, auditado]
  **defaultStock** — estoque padrão de referência.
    
- [Obrigatório, tamanho máximo: 8 caracteres numéricos, auditado] 
  **ncm** — Nomenclatura Comum do Mercosul. Formatado (apenas dígitos) e validado.
    
- [Obrigatório, único entre produtos ativos, tamanho: 8, 9 ou 13 dígitos, auditado] 
  **barcode** — código de barras (EAN-8, EAN-13 ou CODE-39). Formatado e validado com dígito verificador para EAN.
    
- [Obrigatório, enumeração textual, derivado automaticamente, auditado] 
  **situation** — situação do produto: IN_STOCK (em estoque) ou OUT_STOCK (sem estoque). Definida automaticamente conforme a quantidade em estoque.
    
- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, auditado] 
  **salePrice** — preço de venda. Formatado e validado como valor monetário.
    
- [Opcional, relacionamento muitos-para-muitos, carregamento preguiçoso, auditado]
  **suppliers** — conjunto de fornecedores associados ao produto, gerenciado via tabela de junção `product_suppliers`.


### Visão Geral

O **Produto** é o registro central do catálogo do sistema e representa cada item comercializável da empresa. Sua responsabilidade dentro do próprio contexto é manter íntegros os dados cadastrais (identificação, classificação fiscal, marca, unidade de medida), o estado de estoque e o preço de venda, garantindo unicidade de nome e de código de barras e a coerência entre a unidade de medida e os valores de estoque.

No sistema como um todo, o Produto é uma entidade compartilhada e referenciada por diversos outros contextos: ordens de compra (que registram custo unitário e movimentam entrada de estoque), vendas e ordens de serviço (que consomem estoque e geram receita), descontos por produto e relatórios de lucratividade. É a partir do produto que o sistema controla o nível de estoque, calcula a **margem de lucro** (comparando o preço de venda com o último custo unitário entregue em ordens de compra), apura o **valor total de estoque** e produz estatísticas e relatórios gerenciais.

Por meio do contexto de produtos é possível: cadastrar e manter o catálogo; controlar estoque de forma individual ou em lote; inativar e reativar itens sem perda histórica (exclusão lógica + auditoria via Envers); consultar produtos ativos e inativos; pesquisar por termo livre; obter listas simplificadas para seleção em telas; e acompanhar indicadores consolidados do catálogo.

### Funcionalidades

Todas as operações são expostas pelo `ProductController` sob o prefixo `/vollachia/products`, processadas de forma assíncrona (`CompletableFuture`) e protegidas por autorização baseada em autoridades (`@PreAuthorize`). As operações de escrita passam por um mecanismo de **retry** (`RetryHandler`) e por validação de DTO antes da execução do domínio.

#### 1. Cadastrar produto (`POST /`)

- **Autorização:** `PRODUCT_C` ou `ALL`.
- **Input:** DTO `Register` (herda todos os campos de `Update`): nome, descrição, marca, código da unidade de medida (1–10), estoque mínimo, estoque padrão, NCM, código de barras, preço de venda, lista opcional de IDs de fornecedores e quantidade em estoque inicial.
- **Validações:** validação de bean (obrigatoriedade, tamanhos, faixas numéricas e dígitos); unicidade do nome; unicidade do código de barras entre produtos ativos; resolução dos fornecedores informados (todos devem existir e estar ativos, senão lança "não encontrados ou inativos"); formatação/validação de código de barras e NCM; compatibilidade entre unidade de medida e estoque (unidades CX e UN não admitem casas decimais em estoque, estoque mínimo ou padrão).
- **Criação em memória:** gera código sequencial novo, monta a entidade via mapper, define a situação automaticamente (IN_STOCK/OUT_STOCK conforme estoque), marca como ativa e persiste.
- **Retorno:** DTO `Find` com os dados completos do produto, incluindo a margem de lucro calculada. HTTP 201.

#### 2. Listar produtos ativos (`GET /`)

- **Autorização:** `PRODUCT_R` ou `ALL`.
- **Input:** paginação (padrão: página 0, tamanho 20, ordenado por `code` desc).
- **Retorno:** página de DTOs `FindAll` (resumo: id, código, nome, marca, quantidade em estoque, situação, preço de venda), obtidos via projeção. HTTP 200.

#### 3. Buscar produto ativo por ID (`GET /{id}`)

- **Autorização:** `PRODUCT_R` ou `ALL`.
- **Input:** id do produto.
- **Validações:** id obrigatório; produto deve existir e estar ativo (senão lança `EntityNotFoundException`).
- **Retorno:** DTO `Find` completo, com margem de lucro. HTTP 200 (404 se não encontrado).

#### 4. Atualizar dados do produto (`PUT /{id}`)

- **Autorização:** `PRODUCT_Ua` ou `ALL`.
- **Input:** id + DTO `Update` (mesmos campos do cadastro).
- **Validações:** id obrigatório; validação de bean; produto deve existir e estar ativo; unicidade de nome (excluindo o próprio); unicidade de código de barras entre ativos (excluindo o próprio); resolução de fornecedores ativos.
- **Atualização em memória:** sobrescreve os atributos cadastrais, recompõe o conjunto de fornecedores, recalcula a situação e atualiza data/operador de alteração.
- **Retorno:** DTO `Find` atualizado com margem de lucro. HTTP 200 (404/409 em conflitos).

#### 5. Atualizar estoque individual (`PATCH /{id}/stock`)

- **Autorização:** `PRODUCT_Us` ou `ALL`.
- **Input:** id + DTO `UpdateStock`: quantidade e tipo de operação (`ADD`, `REMOVE` ou `SET`).
- **Validações:** id obrigatório; validação de bean (quantidade e padrão de operação); produto ativo; operação reconhecida (senão "Operação inválida").
- **Atualização em memória:** ADD soma ao estoque, REMOVE subtrai, SET define o valor exato; em qualquer caso a situação é recalculada.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 6. Atualizar estoque em lote (`PATCH /stock`)

- **Autorização:** `PRODUCT_Us` ou `ALL`.
- **Input:** DTO `BulkUpdateStock` com lista de itens (cada um com `productId` e `stockQuantity`).
- **Validações:** validação de bean; todos os produtos devem existir e estar ativos (senão "Um ou mais produtos não foram encontrados ou estão inativos").
- **Atualização em memória:** para cada item, define a quantidade exata (operação SET) e persiste todos em lote.
- **Retorno:** sem corpo. HTTP 200.

#### 7. Inativar produto (`DELETE /{id}`)

- **Autorização:** `PRODUCT_D` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; a inativação só afeta produtos ativos — se nenhuma linha for afetada, lança "Produto não encontrado".
- **Efeito:** exclusão lógica (`isActive = false`), sem remoção física.
- **Retorno:** sem corpo. HTTP 200.

#### 8. Inativar vários produtos (`DELETE /`)

- **Autorização:** `PRODUCT_D` ou `ALL`.
- **Input:** DTO `SeveralInactivate` com lista de IDs (não vazia).
- **Validações:** lista de IDs obrigatória.
- **Efeito:** inativação lógica em massa dos produtos ativos informados.
- **Retorno:** sem corpo. HTTP 200.

#### 9. Listar produtos inativos (`GET /inactive`)

- **Autorização:** `ADMIN` ou `ALL` (restrito a administradores).
- **Input:** paginação (padrão por `code` desc).
- **Retorno:** página de DTOs `FindAll` de produtos inativos. HTTP 200.

#### 10. Buscar produto inativo por ID (`GET /inactive/{id}`)

- **Autorização:** `ADMIN` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; produto deve existir e estar inativo (senão "Produto inativo não encontrado").
- **Retorno:** DTO `Find` completo. HTTP 200 (404 se não encontrado).

#### 11. Reativar produto (`PATCH /activate/{id}`)

- **Autorização:** `ADMIN` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; produto deve existir e estar inativo.
- **Efeito:** retorna o produto ao estado ativo (`isActive = true`) e atualiza a data de atualização.
- **Retorno:** sem corpo. HTTP 200.

#### 12. Pesquisar produtos por termo livre (`GET /search`)

- **Autorização:** `PRODUCT_R` ou `ALL`.
- **Input:** parâmetro opcional `query` (máx. 70 caracteres) + paginação (padrão por `name` asc).
- **Validações:** validação de bean do termo.
- **Comportamento:** filtra apenas produtos ativos, buscando o termo (case-insensitive) em código de barras, nome, descrição, marca e código.
- **Retorno:** página de DTOs `FindAll`. HTTP 200.

#### 13. Listar nomes de produtos ativos (`GET /names`)

- **Autorização:** `PRODUCT_R` ou `ALL`.
- **Retorno:** lista de DTOs `FindNames` (apenas id e nome) de produtos ativos, ordenada por nome — destinada a seleções em telas. HTTP 200.

#### 14. Estatísticas de produtos (`GET /statistics`)

- **Autorização:** `PRODUCT_R` ou `ALL`.
- **Retorno:** DTO `Statistics` com: total de produtos ativos, valor total do estoque (somatório de quantidade × preço de venda) e margem de lucro global (percentual considerando todos os produtos ativos com custo disponível, baseado no último custo unitário entregue). HTTP 200.

### Dependências Inter-Contextos: Cálculo da Margem de Lucro

O contexto de produtos não armazena o **custo** dos itens — armazena apenas o **preço de venda** (`salePrice`). O custo de aquisição vive no contexto de **Ordens de Compra** (`Order` / `OrderItem`), registrado por item através do `unitCost` (custo unitário). Por isso, todo cálculo de margem de lucro no contexto de produtos depende, em tempo de leitura, do repositório de ordens (`OrderRepositoryInterface`). Existem **dois** cálculos distintos, com finalidades e fontes diferentes.

#### 1. Margem de lucro individual (campo `profitMargin` do DTO `Find`)

Aparece nas operações que retornam um produto completo: **cadastrar**, **atualizar**, **buscar por ID** e **buscar inativo por ID**. É montada no método interno `toFindDto` do `ProductDomainService`.

- **Fonte do custo:** o método `findLastDeliveredUnitCostByProductId` do repositório de ordens busca o **último custo unitário** (`unit_cost`) lançado para aquele produto, considerando somente:
    - ordens **ativas** (`is_active = true`);
    - ordens na situação **`DELIVERED`** (entregues);
    - ordenadas pela **data de criação da ordem em ordem decrescente**, retornando apenas o registro mais recente (`LIMIT 1`).
- **Fórmula:** `((salePrice − unitCost) / salePrice) × 100`, arredondada para 2 casas decimais (HALF_UP).
- **Tratamento de ausência de dados:** o resultado é **nulo** quando não há custo entregue para o produto, quando o custo é zero/nulo, ou quando o preço de venda é zero/nulo. Ou seja, um produto recém-cadastrado que ainda não teve nenhuma ordem de compra entregue retornará `profitMargin = null`.
- **Natureza:** é um valor **calculado em tempo de consulta** (não persistido). Reflete sempre o custo mais recente conhecido no momento da requisição.

#### 2. Margem de lucro global (campo `profitMargin` do DTO `Statistics`)

Aparece na operação de **estatísticas** (`GET /statistics`). É calculada diretamente no banco pela query nativa `computeActiveProductsProfitMargin` do **repositório de produtos**, mas que cruza dados de ordens de compra.

- **Fonte do custo:** uma CTE (`last_costs`) seleciona, via `DISTINCT ON (product_id)`, o último custo unitário entregue de cada produto — mesma regra do cálculo individual (ordens ativas, situação `DELIVERED`, custo mais recente por data de criação).
- **Escopo:** considera apenas produtos **ativos** que possuam custo entregue associado (junção interna com a CTE) e nos quais tanto `unit_cost` quanto `sale_price` sejam maiores que zero.
- **Fórmula:** margem agregada da empresa — `(Σ preços de venda − Σ custos unitários) / Σ preços de venda × 100`, somando-se apenas os produtos que atendem aos critérios acima.
- **Tratamento de ausência de dados:** retorna **nulo** quando não há nenhum produto elegível (denominador zero).

#### Observações sobre o acoplamento

- O contexto de produtos depende do contexto de ordens apenas para **leitura** de custo; não há escrita cruzada. A injeção do `OrderRepositoryInterface` no `ProductDomainService` é o único ponto de acoplamento direto.
- O custo é sempre o **último entregue**, nunca um custo médio ou histórico ponderado — uma decisão que torna a margem sensível à ordem de compra mais recente em situação `DELIVERED`.
- Ambos os cálculos ignoram ordens **não entregues** (`OPEN`, `REALIZED`, `CANCELED`) e ordens **inativas**, garantindo que apenas custos efetivamente concretizados influenciem a margem.
- Existe ainda uma terceira query no repositório de produtos que cruza contextos — `findProductProfitByPeriod` —, mas ela pertence ao contexto de **Relatórios** (lucratividade por período, cruzando vendas e ordens de serviço) e não compõe nenhuma das funcionalidades expostas pelo `ProductController`; por isso fica fora do escopo deste contexto.



---

## Pessoas

### Atributos

O registro principal do contexto é a **Pessoa** (`Person`), uma entidade **abstrata e polimórfica** que estende o modelo genérico do sistema (`GenericModel`). A herança é mapeada na estratégia JOINED, com coluna discriminadora `type`, dando origem a dois subtipos concretos: **Pessoa Física** (`NaturalPerson`, discriminador `NATURAL`) e **Pessoa Jurídica** (`LegalEntity`, discriminador `LEGAL`). Boa parte dos dados está em objetos embarcados (`Address` e `ContactInfo`), que são gravados na própria tabela da pessoa.

**Atributos comuns a toda Pessoa:**

- [Obrigatório, tamanho máximo: 100 caracteres, auditado] 
  **name** — nome completo (pessoa física) ou razão social (pessoa jurídica).
    
- [Obrigatório, embarcado, auditado] 
  **contactInfo** — informações de contato, composta por:
    
    - [Obrigatório, tamanho máximo: 100 caracteres, formatado e validado, auditado] 
      **email**.
    - [Obrigatório, ao menos um item, coleção em tabela `people_phones`, auditado] 
      **phoneNumbers** — lista de telefones, cada um com **ddd** (enumeração, obrigatório) e **number** (até 9 dígitos, formatado e validado, obrigatório).
- [Obrigatório, embarcado, auditado] **address** — endereço, composto por:
    
    - [Obrigatório, tamanho: 8 dígitos, formatado e validado, auditado] 
      **cep**.
    - [Tamanho máximo: 100 caracteres, auditado] 
      **address** (logradouro).
    - [Tamanho máximo: 10 caracteres, auditado] 
      **addressNumber** (número).
    - [Tamanho máximo: 40 caracteres, auditado] 
      **addressComplement** (complemento).
    - [Tamanho máximo: 70 caracteres, auditado] 
      **neighborhood** (bairro).
    - [Tamanho máximo: 50 caracteres, auditado] 
      **city** (cidade).
    - [Obrigatório, enumeração textual, auditado] 
      **state** (estado/UF).
    
    _(Há uma validação de coerência entre logradouro, número e cidade: se um deles é preenchido, os demais correlatos também devem ser.)_
    

**Atributos exclusivos da Pessoa Física (`NaturalPerson`):**

- [Obrigatório, tamanho: 11 dígitos, único entre pessoas físicas, não atualizável, formatado e validado, auditado] 
  **cpf** — validado com dígito verificador; armazenado sem máscara.

**Atributos exclusivos da Pessoa Jurídica (`LegalEntity`):**

- [Obrigatório, tamanho: 14 dígitos, único entre pessoas jurídicas, não atualizável, formatado e validado, auditado] 
  **cnpj** — validado com dígito verificador; armazenado sem máscara.
    
- [Obrigatório, entre 5 e 12 dígitos, único entre pessoas jurídicas, formatado e validado, auditado] 
  **municipalRegistration** — inscrição municipal (pode ser vazia; a unicidade só se aplica a valores não vazios).
    
- [Obrigatório, entre 5 e 13 dígitos, único por estado, formatado e validado, auditado]
  **stateRegistration** — inscrição estadual; sua unicidade é avaliada **em conjunto com o estado** do endereço, entretanto, não exige que o estado esteja definido.

### Visão Geral

A **Pessoa** é a entidade **fundacional e compartilhada** do sistema: representa qualquer indivíduo (pessoa física) ou organização (pessoa jurídica) com quem o sistema se relaciona, concentrando os dados cadastrais essenciais — identificação, documentos fiscais, endereço e contatos. Sua responsabilidade no próprio contexto é ser a fonte única e canônica desses dados, garantindo a validação e a unicidade dos documentos (CPF, CNPJ, inscrições municipal e estadual) e a integridade dos dados embarcados de endereço e contato.

No sistema como um todo, a Pessoa funciona como **base reaproveitada pelos demais "papéis"**: um mesmo cadastro de pessoa pode dar origem a um **Cliente**, a um **Usuário** ou a um **Fornecedor** (este último restrito a pessoas jurídicas). Por isso, o contexto de pessoas não expõe operações próprias de criação, edição ou exclusão por API — essas ações ocorrem **através dos contextos consumidores** (clientes, usuários, fornecedores), que delegam ao contexto de pessoas a montagem da entidade, as validações e o ciclo de ativação/inativação. A pessoa centraliza a lógica de polimorfismo (física × jurídica), os formatadores/validadores de documentos e o controle de elegibilidade (quem ainda pode assumir cada papel).

Por meio deste contexto é possível: consultar os dados completos de uma pessoa; instanciar e atualizar pessoas (física ou jurídica) a partir de DTOs; validar de forma centralizada documentos, endereço e contato; impedir a troca de tipo de pessoa em atualizações; identificar pessoas elegíveis a cada papel; e propagar inativação/reativação de forma segura, respeitando vínculos ativos com outros papéis.

### Funcionalidades

O contexto possui um único endpoint exposto diretamente, sob o prefixo `/vollachia/people` no `PersonController` (assíncrono, `CompletableFuture`). As demais capacidades são **serviços de domínio reutilizáveis**, consumidos pelos contextos de clientes, usuários e fornecedores — descritos a seguir por serem parte essencial do funcionamento do contexto.

#### A) Funcionalidade exposta via API

##### 1. Buscar pessoa por ID (`GET /{id}`)

- **Autorização:** `CLIENT_R`, `USER_R`, `SUPPLIER_R` ou `ALL`.
- **Input:** id da pessoa.
- **Validações:** id obrigatório; a pessoa deve estar ativa; o registro do **Admin nunca é retornado** (a consulta exclui pessoas vinculadas a usuário com permissão ADMIN). Caso não atenda, lança "Pessoa não encontrada".
- **Comportamento:** a busca traz, via `JOIN FETCH`, os dados de contato e telefones.
- **Retorno:** DTO `Find` polimórfico — `NaturalPersonDTO.Find` (com CPF) ou `LegalEntityDTO.Find` (com CNPJ, inscrição municipal e estadual), sempre acompanhado de nome, código, endereço, contato, datas e operadores. HTTP 200.

#### B) Capacidades de domínio reutilizadas por outros contextos

##### 2. Instanciar pessoa a partir de DTO (`PersonMapper.dtoToEntity`)

- **Input:** DTO base `RegisterOrUpdate` (resolvido por desserialização polimórfica pela propriedade `type`: `NATURAL_POST`/`LEGAL_POST` na criação, `NATURAL_PUT`/`LEGAL_PUT` na atualização) e um código novo.
- **Validações de bean (no DTO):** nome, endereço e contato obrigatórios; na pessoa física, CPF não vazio (máx. 14 caracteres com máscara); na jurídica, CNPJ não vazio (máx. 18 com máscara), inscrições municipal e estadual obrigatórias.
- **Criação em memória:** monta `NaturalPerson` ou `LegalEntity` conforme o subtipo do DTO; formata documentos (remoção de máscara) e os campos embarcados de endereço e contato; marca a pessoa como ativa.
- **Retorno:** a entidade `Person` correspondente.

##### 3. Atualizar pessoa a partir de DTO (`PersonMapper.updatePersonByDto`)

- **Input:** a pessoa existente + DTO de atualização.
- **Comportamento:** atualiza nome, endereço e contato; para pessoa jurídica, atualiza também inscrições municipal e estadual. **CPF e CNPJ não são atualizáveis** (imutáveis após o cadastro).
- **Retorno:** a entidade atualizada.

##### 4. Validação completa da pessoa (`PeopleValidatorService.validatePersonAll`)

Agrega três validações executadas no fluxo de criação/atualização dos papéis:

- **Documento:** unicidade de CPF entre pessoas físicas; unicidade de CNPJ, de inscrição municipal e de inscrição estadual (esta por estado) entre pessoas jurídicas — sempre excluindo o próprio registro. Cada documento é formatado e validado (dígitos verificadores e tamanhos). A inscrição estadual exige estado definido.
- **Endereço:** validação delegada ao `AddressValidatorService`.
- **Contato:** validação delegada ao `ContactInfoValidatorService` (incluindo a regra de ao menos um telefone).

##### 5. Validação de imutabilidade de tipo (`validateSamePersonTypeOnUpdate` / `validateSamePersonTypeOnCreate`)

- **Comportamento:** impede vincular/atualizar uma pessoa física com payload de jurídica e vice-versa, lançando "Não é possível atualizar pessoas de tipos diferentes".

##### 6. Consulta de pessoas elegíveis a um papel

Três consultas paginadas que retornam projeções `Eligible` (id, nome, documento e tipo), usadas pelos contextos consumidores:

- **Elegíveis a Usuário** (`findEligibleForUser`): pessoas ativas que ainda não são usuários.
- **Elegíveis a Cliente** (`findEligibleForClient`): pessoas ativas que ainda não são clientes, excluindo o Admin.
- **Elegíveis a Fornecedor** (`findEligibleForSupplier`): apenas **pessoas jurídicas** ativas que ainda não são fornecedores, excluindo o Admin.

##### 7. Ciclo de ativação/inativação propagada

Operações de modificação acionadas pelos contextos de cliente, usuário e fornecedor ao inativar/reativar seus registros:

- **Inativação** (por id de usuário, cliente ou fornecedor, individual ou em lote): inativa a pessoa **somente se** ela não possuir nenhum outro papel ativo (cliente, usuário ou fornecedor). Assim, uma pessoa que é simultaneamente cliente e usuário não é inativada enquanto qualquer um dos papéis permanecer ativo.
- **Reativação** (por id de usuário, cliente ou fornecedor): restaura o status ativo da pessoa associada.



---

## Clientes

### Atributos

O registro principal do contexto é o **Cliente** (`Client`), uma entidade propositalmente enxuta que estende o modelo genérico do sistema (`GenericModel`) e que **delega a maior parte de seus dados cadastrais a uma `Person`** (Pessoa), com a qual mantém relação um-para-um. Por isso, os atributos relevantes do cliente se dividem em três grupos: os herdados do modelo genérico, os próprios do cliente e os que vêm da pessoa associada.

**Atributos próprios do Cliente:**

- [Obrigatório, relacionamento um-para-um, cascata de persistência, auditado] 
  **person** — referência aos dados de pessoa (física ou jurídica). É o coração do registro: o cliente existe sempre vinculado a exatamente uma pessoa, e uma mesma pessoa não pode ter mais de um cliente.
    
- [Opcional, data, auditado] 
  **birthday** — data de aniversário do cliente. Usada em estatísticas (aniversariantes do mês) e na rotina de felicitações por e-mail.

### Visão Geral

O **Cliente** representa, dentro do sistema, a pessoa (física ou jurídica) que consome os produtos e serviços da empresa. Sua responsabilidade no próprio contexto é **promover uma pessoa cadastrada à condição de cliente** e manter os poucos dados que são exclusivos dessa condição (essencialmente a data de aniversário), garantindo que cada pessoa tenha no máximo um cliente associado e preservando a integridade do vínculo um-para-um.

Por ser deliberadamente enxuto, o cliente funciona como uma "camada de papel" sobre a entidade `Person`: toda a riqueza de dados — nome/razão social, documentos (CPF/CNPJ, inscrições), endereço e contatos — vive no contexto de **Pessoas**, e o contexto de clientes orquestra esses dados oferecendo operações que tratam cliente e pessoa de forma conjunta ou isolada.

No sistema como um todo, o cliente é a entidade referenciada pelos contextos de **Vendas** e **Ordens de Serviço** (ambos apontam para `client_id`), o que torna o cliente o eixo de apuração de faturamento por cliente e de relatórios de lucratividade por período. Também alimenta a rotina de **felicitações de aniversário** (envio de e-mail aos aniversariantes do dia).

Por meio deste contexto é possível: cadastrar clientes a partir de pessoas já existentes ou criando pessoa e cliente de uma só vez; consultar, pesquisar e listar clientes (ativos e inativos); inativar e reativar de forma lógica (com propagação para a pessoa associada); identificar pessoas ainda elegíveis a se tornarem clientes; e obter estatísticas consolidadas da base de clientes.

### Funcionalidades

Todas as operações são expostas pelo `ClientController` sob o prefixo `/vollachia/people/clients`, executadas de forma assíncrona (`CompletableFuture`) e protegidas por autorização baseada em autoridades (`@PreAuthorize`). As operações de escrita passam por validação de DTO e por um mecanismo de **retry** (`RetryHandler`); as de leitura encapsulam exceções em `CompletableFuture` falho.

#### 1. Criar cliente para pessoa existente (`POST /{id}`)

- **Autorização:** `CLIENT_C` ou `ALL`.
- **Input:** id da pessoa (na URL) + DTO `Register` (apenas `birthday`, opcional).
- **Validações:** id obrigatório; validação de bean do DTO; a pessoa deve existir e estar ativa (senão "Pessoa não foi encontrada"); a pessoa **não pode já possuir um cliente** (senão "Esta pessoa já possui um cliente cadastrado no sistema").
- **Criação em memória:** gera novo código de cliente, monta a entidade vinculando-a à pessoa encontrada, marca como ativa e persiste.
- **Retorno:** DTO `Find` com os dados completos de cliente e pessoa. HTTP 201.

#### 2. Cadastrar Cliente e Pessoa simultaneamente (`POST /both`)

- **Autorização:** `CLIENT_C` ou `ALL`.
- **Input:** DTO `RegisterBoth` (objeto `person` — pessoa física ou jurídica — e objeto `client` com a data de aniversário). Ambos obrigatórios e validados.
- **Validações:** validação de bean; geração de novo código de pessoa; validação completa da pessoa (`validatePersonAll` — documentos, endereço e contatos do contexto de Pessoas); geração de novo código de cliente.
- **Criação em memória:** instancia a pessoa (física ou jurídica conforme o payload) e o cliente, vinculados; a cascata de persistência grava a pessoa junto com o cliente.
- **Retorno:** DTO `Find` completo. HTTP 201.

#### 3. Listar clientes ativos (`GET /`)

- **Autorização:** `CLIENT_R` ou `ALL`.
- **Input:** paginação (padrão: página 0, tamanho 20, ordenado por `code` desc).
- **Retorno:** página de DTOs `FindAll` (resumo: id do cliente, código, aniversário e dados resumidos da pessoa). HTTP 200.

#### 4. Listar pessoas elegíveis a cliente (`GET /eligible-people`)

- **Autorização:** `CLIENT_R` ou `ALL`.
- **Input:** paginação.
- **Comportamento:** retorna pessoas ativas que ainda **não** são clientes; o registro do Admin nunca é incluído.
- **Retorno:** página de DTOs `PersonDTO.Eligible`. HTTP 200.

#### 5. Buscar cliente por ID (`GET /{id}`)

- **Autorização:** `CLIENT_R` ou `ALL`.
- **Input:** id do cliente.
- **Validações:** id obrigatório; cliente deve existir e estar ativo (busca traz pessoa, dados de contato e telefones por `JOIN FETCH`).
- **Retorno:** DTO `Find` completo. HTTP 200 (erro se não encontrado).

#### 6. Atualizar dados do cliente (`PUT /{id}`)

- **Autorização:** `CLIENT_U` ou `ALL`.
- **Input:** id + DTO `Update` (apenas `birthday`).
- **Validações:** id obrigatório; validação de bean; cliente deve existir e estar ativo.
- **Atualização em memória:** altera somente a data de aniversário e persiste.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 7. Atualizar Cliente e Pessoa (`PUT /both/{personId}/{clientId}`)

- **Autorização:** `CLIENT_U` ou `ALL`.
- **Input:** personId + clientId (na URL) + DTO `UpdateBoth` (objetos `person` e `client`).
- **Validações:** ambos os ids obrigatórios; validação de bean; pessoa e cliente devem existir e estar ativos; o **tipo da pessoa não pode mudar** na atualização (`validateSamePersonTypeOnUpdate` — não se converte física em jurídica e vice-versa); validação completa da pessoa atualizada.
- **Atualização em memória:** atualiza os campos da pessoa, reassocia-a ao cliente, atualiza a data de aniversário e persiste em conjunto.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 8. Inativar um cliente (`DELETE /{id}`)

- **Autorização:** `CLIENT_D` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; se nenhuma linha de cliente for afetada, lança "Cliente não encontrado".
- **Efeito:** inativação lógica do cliente **e propagação** da inativação para a pessoa associada (`inactivateByClientId`).
- **Retorno:** sem corpo. HTTP 200.

#### 9. Inativar vários clientes (`DELETE /`)

- **Autorização:** `CLIENT_D` ou `ALL`.
- **Input:** DTO `SeveralInactivate` com lista de IDs (não vazia).
- **Validações:** lista de IDs obrigatória.
- **Efeito:** inativação lógica em massa dos clientes e propagação para as pessoas associadas.
- **Retorno:** sem corpo. HTTP 200.

#### 10. Listar clientes inativos (`GET /inactive`)

- **Autorização:** `ADMIN` ou `ALL`.
- **Input:** paginação.
- **Retorno:** página de DTOs `FindAll` de clientes inativos. HTTP 200.

#### 11. Buscar cliente inativo por ID (`GET /inactive/{id}`)

- **Autorização:** `ADMIN` ou `ALL`.
- **Input:** id.
- **Validações:** cliente deve existir e estar inativo (senão lança não encontrado).
- **Retorno:** DTO `Find` completo. HTTP 200.

#### 12. Reativar cliente (`PATCH /activate/{id}`)

- **Autorização:** `ADMIN` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; se nenhuma linha for afetada, lança "Cliente não encontrado".
- **Efeito:** restaura o status ativo do cliente **e** da pessoa associada (`activateByClientId`).
- **Retorno:** sem corpo. HTTP 200.

#### 13. Pesquisar clientes por atributos (`GET /search`)

- **Autorização:** `CLIENT_R` ou `ALL`.
- **Input:** parâmetro opcional `query` (máx. 100 caracteres) + paginação.
- **Validações:** validação de bean do termo.
- **Comportamento:** filtra apenas clientes ativos, buscando o termo (case-insensitive quando aplicável) em código, nome, aniversário, CPF (pessoa física), CNPJ (pessoa jurídica), logradouro, cidade, DDD e número de telefone.
- **Retorno:** página de DTOs `FindAll`. HTTP 200.

#### 14. Listar nomes de clientes ativos (`GET /names`)

- **Autorização:** `CLIENT_R` ou `ALL`.
- **Retorno:** lista de DTOs `FindNames` (id do cliente e nome), ordenada por nome — destinada a seletores em tela. HTTP 200.

#### 15. Estatísticas de clientes (`GET /statistics`)

- **Autorização:** `CLIENT_R` ou `ALL`.
- **Retorno:** DTO `Statistics` com: total de clientes ativos, total de pessoas físicas, total de pessoas jurídicas e total de clientes com aniversário no mês corrente. HTTP 200.



---

## Usuários

### Atributos

O registro principal do contexto é o **Usuário** (`User`), entidade que estende o modelo genérico (`GenericModel`) e implementa o contrato `UserDetails` do Spring Security — ou seja, o usuário **é** o principal de autenticação do sistema. Assim como Cliente, o usuário se vincula a uma `Person` (um-para-um) e acrescenta dados de credencial, autorização e contratuais.

**Atributos próprios do Usuário:**

- [Obrigatório, relacionamento um-para-um, único (uma pessoa só pode ter um usuário), cascata de persistência, auditado] 
  **person** — referência aos dados de pessoa (física ou jurídica). Carrega nome, documentos, endereço e contato.
    
- [Obrigatório, tamanho máximo: 64 caracteres, armazenado como hash (BCrypt), não auditado] 
  **password** — senha de acesso. Validada quanto à complexidade (mínimo de uma maiúscula, uma minúscula, um dígito e um caractere especial, sem espaços, 8 a 20 caracteres na entrada) e nunca persistida em texto puro.
    
- [Obrigatório, tamanho máximo: 100 caracteres, único, formato de e-mail, auditado]
  **login** — identificador de autenticação (validado e formatado como e-mail). Atua como _username_ do `UserDetails`.
    
- [Obrigatório, ao menos um item, coleção em tabela `users_permissions`, enumeração textual, auditado] 
  **permissions** — conjunto de permissões de acesso do usuário (ver enumeração abaixo). Determina as autoridades concedidas no Spring Security; na ausência de permissões, recebe a autoridade `common`.
    
- [Opcional, data, auditado] 
  **admissionDate** — data de admissão do funcionário.
    
- [Opcional, decimal (precisão 12, escala 2), maior que zero quando informado, auditado] 
  **salary** — salário bruto. Exibido de forma condicional (ver Visão Geral).
    
- [Opcional, hora, auditado] 
  **beginOfWorkload** — início da jornada de trabalho.
    
- [Opcional, hora, auditado] 
  **endOfWorkload** — fim da jornada de trabalho.
    
    _(Regra de coerência: início e fim de jornada devem ser informados juntos, e o início não pode ser posterior ao fim.)_
    

**Enumeração de permissões (`UserPermission`)** — cada permissão tem um código numérico usado na API. Há duas permissões de alto nível que definem o **papel hierárquico**:

- **`ALL` (22)** — concede todas as permissões; caracteriza o papel de **Gerente**.
- **`ADMIN` (23)** — operações administrativas sensíveis (ver inativos, reativar). Combinada com `ALL`, caracteriza o **Admin**.

As demais permissões são granulares por contexto: produtos (`PRODUCT_R/C/Ua/Us/D`), clientes (`CLIENT_R/C/U/D`), usuários (`USER_R`), vendas (`SALE_CCCIUR`), ordens de serviço (`SO_R/UCo/CUC/FUd`), descontos (`DISCOUNT_C/R/EXTRA`) e pedidos de compra (`ORDER_R/C/RDC`).

### Visão Geral

O **Usuário** representa o operador interno do sistema — o funcionário que se autentica e executa operações. Sua responsabilidade no próprio contexto é dupla: (1) ser a **identidade de autenticação** (login/senha, emissão e renovação de token JWT) e (2) ser o **sujeito de autorização** (conjunto de permissões que habilita ou bloqueia cada operação em todos os demais contextos). Como implementa `UserDetails`, é diretamente integrado ao Spring Security.

O contexto introduz uma **hierarquia de papéis** derivada das permissões, resolvida pelo `UserRoleResolver`:

- **Admin** — possui `ALL` + `ADMIN`; enxerga e gerencia todos os usuários, inclusive a si mesmo e gerentes.
- **Gerente (Manager)** — possui `ALL`; enxerga e gerencia gerentes e comuns, mas não o Admin.
- **Comum (Common)** — demais usuários; enxerga apenas usuários comuns.

Essa hierarquia permeia todas as operações de leitura, atualização e inativação: ela filtra a **visibilidade** das listagens, restringe **quem pode alterar/inativar quem**, controla **quais permissões podem ser concedidas** (ninguém cria um novo Admin; apenas o Admin concede o papel de Gerente) e até decide a **exibição condicional do salário** (visível apenas para Admin, Gerente ou o próprio dono do registro).

No sistema como um todo, o usuário é o eixo de segurança: toda operação protegida por `@PreAuthorize` depende das suas permissões; ele é a origem do `creatorId`/`updaterId` registrado nas demais entidades; e, por se apoiar em `Person`, reaproveita todo o cadastro e validação do contexto de pessoas.

Por meio deste contexto é possível: autenticar-se e renovar sessão; cadastrar usuários (a partir de pessoa existente ou criando pessoa e usuário juntos); gerir credenciais e permissões; alterar a própria senha; recuperar senha esquecida; listar, pesquisar e filtrar usuários respeitando a hierarquia; inativar/reativar; e obter estatísticas de cadastro.

### Funcionalidades

As operações são expostas pelo `UserController` sob o prefixo `/vollachia/people/users`, executadas de forma assíncrona (`CompletableFuture`). As de escrita passam por validação de DTO e pelo mecanismo de **retry** (`RetryHandler`); a maioria é protegida por `@PreAuthorize`, enquanto login, recuperação e renovação de sessão são públicas ou apenas autenticadas.

#### 1. Criar usuário para pessoa existente (`POST /{id}`)

- **Autorização:** `ALL` (apenas Gerente/Admin).
- **Input:** id da pessoa (URL) + DTO `Register` (login, senha, confirmação de senha, permissões e campos contratuais opcionais — admissão, salário, jornada).
- **Validações:** validação de bean; senha e confirmação devem conferir; permissões não podem conter `ADMIN`, e `ALL` só pode ser concedida pelo Admin; a pessoa deve existir e estar ativa; login único.
- **Criação em memória:** gera novo código de usuário, converte permissões numéricas em enum, aplica hash BCrypt na senha, valida complexidade e monta a entidade vinculada à pessoa, marcando-a como ativa.
- **Retorno:** DTO `Find` (perfil completo do usuário e da pessoa; permissões como códigos; salário filtrado). HTTP 201.

#### 2. Criar Usuário e Pessoa simultaneamente (`POST /both`)

- **Autorização:** `ALL`.
- **Input:** DTO `RegisterBoth` (objeto `person` físico/jurídico + objeto `user`).
- **Validações:** login único; validação completa da pessoa (documentos, endereço, contato); senha/confirmação; regras de permissões.
- **Criação em memória:** gera códigos de pessoa e de usuário, instancia ambos vinculados e persiste em conjunto (cascata).
- **Retorno:** DTO `Find`. HTTP 201.

#### 3. Buscar usuário por ID (`GET /{id}`)

- **Autorização:** `USER_R` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; usuário deve existir e estar ativo; **regra de visibilidade**: gerentes e o Admin só são visíveis pelo Admin (ou pelo próprio dono ao consultar a si mesmo).
- **Retorno:** DTO `Find` (salário exibido condicionalmente). HTTP 200.

#### 4. Listar usuários ativos (`GET /`)

- **Autorização:** `USER_R` ou `ALL`.
- **Input:** paginação (padrão por `code` desc).
- **Comportamento:** a listagem respeita o papel do operador — Admin vê todos; Gerente vê todos menos o Admin; Comum vê apenas comuns (exclui Admin e Gerentes).
- **Retorno:** página de DTOs `FindAll` (id, código e dados resumidos da pessoa). HTTP 200.

#### 5. Listar usuários por permissões (`GET /by-permissions`)

- **Autorização:** `USER_R` ou `ALL`.
- **Input:** lista de códigos de permissão + paginação.
- **Validações:** somente Admin pode filtrar por `ADMIN`; apenas Gerente/Admin podem filtrar por `ALL`.
- **Comportamento:** aplica o filtro de permissões combinado à visibilidade do papel do operador.
- **Retorno:** página de DTOs `FindAll`. HTTP 200.

#### 6. Listar pessoas elegíveis a usuário (`GET /eligible-people`)

- **Autorização:** `USER_R` ou `ALL`.
- **Input:** paginação.
- **Comportamento:** retorna pessoas ativas que ainda não são usuários (o Admin é naturalmente excluído por já possuir usuário).
- **Retorno:** página de DTOs `PersonDTO.Eligible`. HTTP 200.

#### 7. Atualizar usuário — Admin/Gerente (`PUT /{id}`)

- **Autorização:** `ALL`.
- **Input:** id + DTO `Update` (login, permissões, admissão, salário, jornada).
- **Validações:** id obrigatório; validação de bean; regras de permissões; **hierarquia**: gerentes não podem alterar o Admin nem outros gerentes; login único quando alterado.
- **Atualização em memória:** substitui campos contratuais, login e o conjunto de permissões.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 8. Atualizar Usuário e Pessoa (`PUT /both/{personId}/{userId}`)

- **Autorização:** `ALL`.
- **Input:** personId + userId + DTO `UpdateBoth`.
- **Validações:** ids obrigatórios; tipo de pessoa imutável; validação completa da pessoa; hierarquia de alteração; login único quando alterado; regras de permissões.
- **Atualização em memória:** atualiza pessoa e usuário, reassocia-os e persiste em conjunto.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 9. Atualizar a própria senha (`PUT /`)

- **Autorização:** qualquer usuário autenticado.
- **Input:** DTO `SelfUpdate` (senha atual, nova senha, confirmação).
- **Validações:** validação de bean; nova senha e confirmação devem conferir; **a senha atual deve estar correta** (verificada via BCrypt).
- **Efeito:** gera novo hash e atualiza apenas a senha do próprio usuário logado.
- **Retorno:** DTO `Find` do usuário. HTTP 200.

#### 10. Autenticação / Login (`POST /login`)

- **Autorização:** pública.
- **Input:** DTO `Login` (login e senha).
- **Comportamento:** autentica via `AuthenticationManager`; em sucesso, gera e retorna o **token JWT**.
- **Retorno:** token (string). HTTP 200 (401 em credenciais inválidas).

#### 11. Recuperação de senha (`POST /forgot-password`)

- **Autorização:** pública.
- **Input:** DTO `ForgotPassword` (login).
- **Comportamento:** se o login existir e estiver ativo, gera uma senha provisória aleatória (10 caracteres, com maiúscula, minúscula, dígito e especial), valida sua complexidade, grava o novo hash e (por design) destina o envio da senha em claro ao e-mail do Admin para repasse. **Não revela** se o login existe (retorna 200 silenciosamente em caso de login inexistente).
- **Retorno:** sem corpo. HTTP 200.

#### 12. Renovação de sessão (`POST /renew-session`)

- **Autorização:** via cabeçalho `Authorization` (token atual).
- **Comportamento:** emite um novo token estendendo a validade em 30 minutos sobre a expiração atual.
- **Retorno:** novo token. HTTP 200.

#### 13. Inativar usuário (`DELETE /{id}`)

- **Autorização:** `ALL`.
- **Input:** id.
- **Validações:** não é possível inativar o próprio registro; **hierarquia**: gerentes não inativam o Admin nem outros gerentes; usuário deve existir.
- **Efeito:** inativação lógica do usuário e propagação para a pessoa associada (somente se a pessoa não tiver outro papel ativo). Se nada for afetado, lança "não encontrado ou possui venda associada".
- **Retorno:** sem corpo. HTTP 200.

#### 14. Inativar múltiplos usuários (`DELETE /`)

- **Autorização:** `ALL`.
- **Input:** DTO `SeveralInactivate` com lista de IDs (não vazia).
- **Validações:** o operador não pode estar na lista; nenhum usuário com `ADMIN` pode ser inativado; usuários com `ALL` (Gerente) só por um Admin.
- **Efeito:** inativação lógica em massa e propagação para as pessoas associadas.
- **Retorno:** sem corpo. HTTP 200.

#### 15. Listar usuários inativos (`GET /inactive`)

- **Autorização:** `ALL`.
- **Input:** paginação.
- **Retorno:** página de DTOs `FindAll` de usuários inativos. HTTP 200.

#### 16. Buscar usuário inativo por ID (`GET /inactive/{id}`)

- **Autorização:** `ALL`.
- **Input:** id.
- **Validações:** usuário deve existir e estar inativo.
- **Retorno:** DTO `Find` completo. HTTP 200.

#### 17. Reativar usuário (`PATCH /activate/{id}`)

- **Autorização:** `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; se nada for afetado, lança "não encontrado".
- **Efeito:** restaura o status ativo do usuário e da pessoa associada.
- **Retorno:** sem corpo. HTTP 200.

#### 18. Pesquisar usuários (`GET /search`)

- **Autorização:** `USER_R` ou `ALL`.
- **Input:** parâmetro `query` (obrigatório, não vazio) + paginação.
- **Comportamento:** busca usuários ativos por nome, CPF, CNPJ, logradouro, cidade ou telefone (DDD + número).
- **Retorno:** página de DTOs `FindAll`. HTTP 200.

#### 19. Listagem enxuta de ativos (`GET /lookup`)

- **Autorização:** `USER_R` ou `ALL`.
- **Retorno:** lista de DTOs `Lookup` (id e nome) de usuários ativos, para uso em seletores. HTTP 200.

#### 20. Estatísticas gerais (`GET /stats`)

- **Autorização:** `ALL`.
- **Retorno:** DTO `Stats` com total de usuários, total de pessoas físicas e total de pessoas jurídicas. HTTP 200.



---

## Fornecedores

### Atributos

O registro principal do contexto é o **Fornecedor** (`Supplier`), entidade enxuta que estende o modelo genérico (`GenericModel`) e que, à semelhança de Cliente e Usuário, **delega seus dados cadastrais a uma pessoa**. A diferença essencial é que o fornecedor só pode se vincular a uma **Pessoa Jurídica** (`LegalEntity`) — nunca a uma pessoa física. Assim, os atributos relevantes se dividem entre os herdados do modelo genérico, o próprio do fornecedor e os provenientes da pessoa jurídica associada.

**Atributo próprio do Fornecedor:**

- [Obrigatório, relacionamento um-para-um, único (uma pessoa só pode ter um fornecedor), restrito a Pessoa Jurídica, cascata de persistência, auditado] 
  **person** — referência à **Pessoa Jurídica** que representa o fornecedor. É o único campo distintivo do fornecedor; toda a riqueza de dados vem dela.

### Visão Geral

O **Fornecedor** representa, dentro do sistema, a empresa que abastece o negócio com produtos — a contraparte das **Ordens de Compra**. Sua responsabilidade no próprio contexto é **promover uma Pessoa Jurídica à condição de fornecedor**, garantindo a regra fundamental de que apenas empresas (nunca pessoas físicas) podem desempenhar esse papel e que cada pessoa jurídica tenha no máximo um fornecedor associado.

Por ser deliberadamente enxuto (contém apenas o vínculo com a pessoa jurídica), o fornecedor funciona como uma camada fina sobre `LegalEntity`: razão social, CNPJ, inscrições, endereço e contatos vivem no contexto de **Pessoas**, e o contexto de fornecedores delega a esse a montagem, a validação e o ciclo de ativação/inativação dos dados.

No sistema como um todo, o fornecedor é referenciado pelo contexto de **Produtos** (relação muitos-para-muitos: um produto pode ter vários fornecedores) e é o eixo das **Ordens de Compra** (cada ordem é emitida a um fornecedor, alimentando estoque e o custo unitário que embasa o cálculo de margem de lucro dos produtos). É, portanto, a entidade que conecta o catálogo e a reposição de estoque às empresas que os fornecem.

Por meio deste contexto é possível: cadastrar fornecedores a partir de pessoas jurídicas existentes ou criando empresa e fornecedor de uma só vez; consultar, pesquisar e listar fornecedores (ativos e inativos); atualizar os dados da empresa associada; inativar e reativar de forma lógica (com propagação para a pessoa associada); identificar pessoas jurídicas ainda elegíveis a se tornarem fornecedores; e obter o total de fornecedores cadastrados.

### Funcionalidades

As operações são expostas pelo `SupplierController` sob o prefixo `/vollachia/suppliers`, executadas de forma assíncrona (`CompletableFuture`) e protegidas por autorização baseada em autoridades (`@PreAuthorize`). As de escrita passam por validação de DTO e pelo mecanismo de **retry** (`RetryHandler`); as de leitura encapsulam exceções em `CompletableFuture` falho.

#### 1. Criar fornecedor para pessoa existente (`POST /{personId}`)

- **Autorização:** `SUPPLIER_C` ou `ALL`.
- **Input:** id da pessoa jurídica (na URL).
- **Validações:** id obrigatório; a pessoa deve existir e estar ativa; a pessoa **deve ser Pessoa Jurídica** (senão "Fornecedores devem ser obrigatoriamente Pessoa Jurídica"); a pessoa **não pode já possuir um fornecedor** (senão "Esta pessoa já possui um fornecedor cadastrado no sistema").
- **Criação em memória:** gera novo código de fornecedor, monta a entidade vinculando-a à pessoa jurídica, marca como ativa e persiste.
- **Retorno:** DTO `Find` com os dados completos do fornecedor e da pessoa jurídica. HTTP 201.

#### 2. Cadastrar Fornecedor e Pessoa Jurídica simultaneamente (`POST /both`)

- **Autorização:** `SUPPLIER_C` ou `ALL`.
- **Input:** DTO `RegisterBoth` (objeto `person` do tipo Pessoa Jurídica — razão social, CNPJ, inscrições, endereço e contato). Obrigatório e validado.
- **Validações:** validação de bean; geração de novo código de pessoa; confirmação de que a pessoa é jurídica; validação completa da pessoa (`validatePersonAll` — unicidade de CNPJ, inscrições municipal e estadual, endereço e contato); geração de novo código de fornecedor.
- **Criação em memória:** instancia a pessoa jurídica e o fornecedor, vinculados; a cascata de persistência grava a pessoa junto com o fornecedor.
- **Retorno:** DTO `Find` completo. HTTP 201.

#### 3. Listar fornecedores ativos (`GET /`)

- **Autorização:** `SUPPLIER_R` ou `ALL`.
- **Input:** paginação (padrão: página 0, tamanho 20, ordenado por `code` desc).
- **Retorno:** página de DTOs `FindAll` (id do fornecedor, código e dados resumidos da pessoa — nome, endereço, telefones e CNPJ). HTTP 200.

#### 4. Listar pessoas elegíveis a fornecedor (`GET /eligible-people`)

- **Autorização:** `SUPPLIER_R` ou `ALL`.
- **Input:** paginação.
- **Comportamento:** retorna apenas **Pessoas Jurídicas** ativas que ainda **não** são fornecedores; o registro do Admin nunca é incluído.
- **Retorno:** página de DTOs `PersonDTO.Eligible`. HTTP 200.

#### 5. Buscar fornecedor ativo por ID (`GET /{id}`)

- **Autorização:** `SUPPLIER_R` ou `ALL`.
- **Input:** id do fornecedor.
- **Validações:** id obrigatório; fornecedor deve existir e estar ativo (senão "Fornecedor não encontrado").
- **Retorno:** DTO `Find` completo. HTTP 200.

#### 6. Atualizar dados do fornecedor (`PUT /{supplierId}`)

- **Autorização:** `SUPPLIER_U` ou `ALL`.
- **Input:** id do fornecedor + DTO `LegalEntityDTO.Update` (dados da pessoa jurídica: razão social, inscrições, endereço, contato).
- **Validações:** id obrigatório; validação de bean; fornecedor deve existir e estar ativo; validação completa da pessoa atualizada. **CNPJ não é atualizável** (imutável).
- **Atualização em memória:** atualiza os campos da pessoa jurídica associada, reassocia-a ao fornecedor e persiste.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 7. Inativar um fornecedor (`DELETE /{id}`)

- **Autorização:** `SUPPLIER_D` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; se nenhuma linha de fornecedor for afetada, lança "Fornecedor não encontrado".
- **Efeito:** inativação lógica do fornecedor **e propagação** para a pessoa associada — esta só é inativada se não possuir outro papel ativo (usuário ou cliente).
- **Retorno:** sem corpo. HTTP 200.

#### 8. Inativar vários fornecedores (`DELETE /`)

- **Autorização:** `SUPPLIER_D` ou `ALL`.
- **Input:** DTO `SeveralInactivate` com lista de IDs (não vazia).
- **Validações:** lista de IDs obrigatória.
- **Efeito:** inativação lógica em massa dos fornecedores e propagação para as pessoas associadas (respeitando vínculos ativos com outros papéis).
- **Retorno:** sem corpo. HTTP 200.

#### 9. Listar fornecedores inativos (`GET /inactive`)

- **Autorização:** `ALL` (exclusivo do Gerente/Admin).
- **Input:** paginação.
- **Retorno:** página de DTOs `FindAll` de fornecedores inativos. HTTP 200.

#### 10. Buscar fornecedor inativo por ID (`GET /inactive/{id}`)

- **Autorização:** `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; fornecedor deve existir e estar inativo.
- **Retorno:** DTO `Find` completo. HTTP 200.

#### 11. Reativar fornecedor (`PATCH /activate/{id}`)

- **Autorização:** `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; se nenhuma linha for afetada, lança "Fornecedor não encontrado".
- **Efeito:** restaura o status ativo do fornecedor **e** da pessoa jurídica associada.
- **Retorno:** sem corpo. HTTP 200.

#### 12. Pesquisar fornecedores por termo livre (`GET /search`)

- **Autorização:** `SUPPLIER_R` ou `ALL`.
- **Input:** parâmetro opcional `query` (máx. 100 caracteres) + paginação.
- **Comportamento:** filtra apenas fornecedores ativos, buscando o termo em nome, código, telefone, logradouro e cidade.
- **Retorno:** página de DTOs `FindAll`. HTTP 200.

#### 13. Listar nomes de fornecedores ativos (`GET /names`)

- **Autorização:** `SUPPLIER_R` ou `ALL`.
- **Retorno:** lista de DTOs `FindNames` (id e nome), ordenada por nome — destinada a seletores em tela. HTTP 200.

#### 14. Estatísticas de fornecedores (`GET /statistics`)

- **Autorização:** `SUPPLIER_R` ou `ALL`.
- **Retorno:** DTO `Statistics` com o total de fornecedores cadastrados. HTTP 200.



---

## Desconto de Produto

### Atributos

O registro principal do contexto é o **Desconto de Produto** (`ProductDiscount`), entidade que estende o modelo genérico (`GenericModel`) e representa um abatimento — percentual ou em valor fixo — vinculado a um produto específico, com prazo de validade. É um dos quatro tipos de desconto do sistema (ao lado de desconto de serviço, desconto extra e desconto de cancelamento), porém o único atrelado diretamente a um produto do catálogo.

**Atributos próprios do Desconto de Produto:**

- [Obrigatório, relacionamento muitos-para-um, auditado] 
  **product** — produto ao qual o desconto se aplica. Vários descontos podem referenciar produtos, mas só pode existir **um desconto ativo por produto** ao mesmo tempo.
    
- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, não negativo, formatado e validado, auditado] 
  **value** — valor do desconto. Sua interpretação depende do tipo: quando percentual, é limitado a no máximo 100; quando numérico, representa um valor monetário fixo (até R$ 9.999.999.999,99).
    
- [Obrigatório, data, deve estar no futuro/presente, auditado] 
  **availabilityEnd** — data de validade (fim de disponibilidade) do desconto. Não pode ser anterior à data atual.
    
- [Obrigatório, enumeração textual, tamanho máximo: 10 caracteres, auditado] 
  **discountType** — tipo do desconto, definido pela enumeração `DiscountType`: **PERCENTAGE** (código 1) ou **NUMERIC** (código 2). Determina se `value` é interpretado como percentual ou como valor monetário fixo.

### Visão Geral

O **Desconto de Produto** tem a responsabilidade de definir e manter, dentro do seu próprio contexto, uma política de abatimento de preço aplicável a um produto do catálogo, com tipo (percentual ou fixo) e prazo de validade controlados. Ele encapsula a **regra de cálculo do abatimento**: dado um valor-base, sabe calcular o montante a ser descontado — multiplicando pelo percentual (com arredondamento monetário) quando do tipo percentual, ou retornando o valor fixo quando numérico.

No sistema como um todo, o desconto de produto é um **insumo do processo de vendas**: é consultado e aplicado sobre os itens de uma venda, reduzindo o preço efetivamente cobrado do produto. Ele se relaciona diretamente com o contexto de **Produtos** (cada desconto pertence a um produto ativo) e é consumido pelo contexto de **Vendas** (que busca o desconto ativo de um item para calcular o valor final). Sua validade temporal é gerida de forma automática: descontos cujo prazo expirou são inativados por uma rotina agendada, garantindo que apenas descontos vigentes sejam aplicáveis.

Por meio deste contexto é possível: cadastrar um desconto (percentual ou fixo) para um produto; consultar descontos ativos individualmente ou em lista; atualizar o prazo de validade de um desconto vigente; e inativar manualmente um desconto, impedindo seu uso futuro.

### Funcionalidades

As operações são expostas pelo `ProductDiscountController` sob o prefixo `/vollachia/discounts/products`, executadas de forma assíncrona (`CompletableFuture`). As de escrita passam por validação de DTO e pelo mecanismo de **retry** (`RetryHandler`), e são protegidas por autorização baseada em autoridades (`@PreAuthorize`).

#### 1. Criar desconto de produto (`POST /`)

- **Autorização:** `DISCOUNT_C` ou `ALL`.
- **Input:** DTO `Register` — tipo de desconto (código 1 ou 2), valor (não negativo, até 10 dígitos e 2 casas decimais), id do produto e data de validade (obrigatória, no futuro/presente).
- **Validações:** validação de bean; id de produto obrigatório; o produto deve existir e estar ativo (senão "Produto não encontrado"); **não pode haver outro desconto ativo para o mesmo produto** (senão "Já existe um desconto ativo para o produto …"); se o tipo for percentual, o valor não pode exceder 100%; a data de validade não pode estar no passado.
- **Criação em memória:** gera novo código sequencial, formata e valida o valor monetário, converte o código numérico em `DiscountType`, monta a entidade vinculada ao produto e marca como ativa.
- **Retorno:** DTO `Find` completo (id, produto e nome, valor, tipo, validade, status e dados de auditoria). HTTP 201.

#### 2. Listar descontos de produto ativos (`GET /`)

- **Autorização:** `DISCOUNT_R` ou `ALL`.
- **Comportamento:** retorna todos os descontos de produto ativos. Conforme a documentação da operação, descontos expirados são inativados automaticamente (pela rotina agendada — ver observação ao final).
- **Retorno:** lista de DTOs `Find`. HTTP 200.

#### 3. Consultar desconto de produto por ID (`GET /{id}`)

- **Autorização:** `DISCOUNT_R`  ou `ALL`.
- **Input:** id do desconto.
- **Validações:** id obrigatório; o desconto deve existir e estar ativo (senão "Desconto de produto não encontrado").
- **Retorno:** DTO `Find`. HTTP 200.

#### 4. Atualizar desconto de produto (`PUT /{id}`)

- **Autorização:** `DISCOUNT_C` ou `ALL`.
- **Input:** id + DTO `Update` (apenas a nova data de validade, obrigatória e no futuro/presente).
- **Validações:** id obrigatório; validação de bean; o desconto deve existir e estar ativo; a nova data de validade não pode estar no passado. **Apenas a data de validade é atualizável** — valor, tipo e produto permanecem imutáveis.
- **Atualização em memória:** ajusta a data de validade e persiste.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 5. Inativar desconto de produto (`DELETE /{id}`)

- **Autorização:** `DISCOUNT_C` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; o desconto deve existir e estar ativo.
- **Efeito:** inativação lógica (`isActive = false`), impedindo uso futuro. Após inativado, o produto fica livre para receber um novo desconto ativo.
- **Retorno:** sem corpo. HTTP 204.

### Dependências inter-contextos

- **Expiração automática:** o repositório expõe a operação `inactiveExpired`, acionada por uma **rotina agendada** (contexto de agendamento), que inativa em lote todos os descontos cuja `availabilityEnd` já passou — garantindo que listagens e aplicações considerem apenas descontos vigentes.
- **Consumo em Vendas:** o contexto de **Vendas** busca o desconto de produto ativo (via os métodos de domínio `findActiveByIdForDiscount`/`fetch`) e usa a regra `calculateDiscountAmount` para abater o valor sobre os itens da venda.



---

## Desconto de Serviço

### Atributos

O registro principal do contexto é o **Desconto de Serviço** (`ServiceDiscount`), entidade que estende o modelo genérico (`GenericModel`) e representa um abatimento — percentual ou em valor fixo — aplicável a uma **categoria de serviço**, com prazo de validade. Difere do desconto de produto por não se vincular a um registro específico, mas a uma **categoria** de serviços (enumeração).

**Atributos próprios do Desconto de Serviço:**

- [Obrigatório, enumeração textual, tamanho máximo: 20 caracteres, não pode ser indefinida, auditado] 
  **category** — categoria de serviço à qual o desconto se aplica, definida pela enumeração `ServiceCategory`: MAINTENANCE (1, manutenção), INSTALLATION (2, instalação), FORMATTING (3, formatação), REVISION (4, revisão), INSPECTION (5, inspeção), WARRANTY (6, garantia), INTERNAL (7), EXTERNAL (8), REMOTE (9) e OTHER (10). O valor `UNDEFINED` (0) é explicitamente rejeitado. Só pode existir **um desconto ativo por categoria** ao mesmo tempo.
    
- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, não negativo, formatado e validado, auditado] 
  **value** — valor do desconto. Quando percentual, é limitado a no máximo 100; quando numérico, representa um valor monetário fixo (até R$ 9.999.999.999,99).
    
- [Obrigatório, data, deve estar no futuro/presente, auditado] 
  **availabilityEnd** — data de validade (fim de disponibilidade). Não pode ser anterior à data atual.
    
- [Obrigatório, enumeração textual, tamanho máximo: 10 caracteres, auditado] **discountType** — tipo do desconto, definido pela enumeração `DiscountType`: **PERCENTAGE** (código 1) ou **NUMERIC** (código 2). Determina se `value` é interpretado como percentual ou valor monetário fixo.
    
### Visão Geral

O **Desconto de Serviço** tem a responsabilidade de definir e manter, dentro do seu próprio contexto, uma política de abatimento de preço aplicável a uma **categoria de serviço**, com tipo (percentual ou fixo) e prazo de validade controlados. Assim como o desconto de produto, ele encapsula a **regra de cálculo do abatimento**: dado um valor-base, sabe calcular o montante a descontar — multiplicando pelo percentual quando do tipo percentual, ou retornando o valor fixo quando numérico.

A diferença conceitual fundamental em relação ao desconto de produto é a **granularidade**: enquanto o desconto de produto se atrela a um item específico do catálogo, o desconto de serviço se aplica a uma **categoria inteira** de serviços. Isso significa que o desconto vale para qualquer serviço enquadrado naquela categoria, e não para um serviço individual.

No sistema como um todo, o desconto de serviço é um **insumo do processo de ordens de serviço/faturamento de serviços**: é consultado e aplicado para reduzir o valor cobrado por serviços de determinada categoria. Sua validade temporal é gerida automaticamente — descontos expirados são inativados por uma rotina agendada, garantindo que apenas descontos vigentes sejam aplicáveis.

Por meio deste contexto é possível: cadastrar um desconto (percentual ou fixo) para uma categoria de serviço; consultar descontos ativos individualmente ou em lista; atualizar o prazo de validade de um desconto vigente; e inativar manualmente um desconto, impedindo seu uso futuro.

### Funcionalidades

As operações são expostas pelo `ServiceDiscountController` sob o prefixo `/vollachia/discounts/services`, executadas de forma assíncrona (`CompletableFuture`). As de escrita passam por validação de DTO e pelo mecanismo de **retry** (`RetryHandler`), e são protegidas por autorização baseada em autoridades (`@PreAuthorize`).

#### 1. Criar desconto de serviço (`POST /`)

- **Autorização:** `DISCOUNT_C` ou `ALL`.
- **Input:** DTO `Register` — tipo de desconto (código 1 ou 2), valor (não negativo, até 10 dígitos e 2 casas decimais), código da categoria de serviço (1 a 10) e data de validade (obrigatória, no futuro/presente).
- **Validações:** validação de bean; o código de categoria é convertido em `ServiceCategory` (código inválido lança erro); a categoria não pode ser indefinida; **não pode haver outro desconto ativo para a mesma categoria** (senão "Já existe um desconto ativo para a categoria de serviço …"); se o tipo for percentual, o valor não pode exceder 100%; a data de validade não pode estar no passado.
- **Criação em memória:** gera novo código sequencial, formata e valida o valor monetário, converte categoria e tipo a partir dos códigos, monta a entidade e marca como ativa.
- **Retorno:** DTO `Find` completo (id, categoria, valor, tipo, validade, status e dados de auditoria). HTTP 201.

#### 2. Listar descontos de serviço ativos (`GET /`)

- **Autorização:** `DISCOUNT_R` ou `ALL`.
- **Comportamento:** retorna todos os descontos de serviço ativos. Conforme a documentação da operação, descontos expirados são inativados automaticamente (pela rotina agendada — ver observação ao final).
- **Retorno:** lista de DTOs `Find`. HTTP 200.

#### 3. Consultar desconto de serviço por ID (`GET /{id}`)

- **Autorização:** `DISCOUNT_R` ou `ALL`.
- **Input:** id do desconto.
- **Validações:** id obrigatório; o desconto deve existir e estar ativo (senão "Desconto de serviço não encontrado").
- **Retorno:** DTO `Find`. HTTP 200.

#### 4. Atualizar desconto de serviço (`PUT /{id}`)

- **Autorização:** `DISCOUNT_C` ou `ALL`.
- **Input:** id + DTO `Update` (apenas a nova data de validade, obrigatória e no futuro/presente).
- **Validações:** id obrigatório; validação de bean; o desconto deve existir e estar ativo; a nova data de validade não pode estar no passado. **Apenas a data de validade é atualizável** — valor, tipo e categoria permanecem imutáveis.
- **Atualização em memória:** ajusta a data de validade e persiste.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 5. Inativar desconto de serviço (`DELETE /{id}`)

- **Autorização:** `DISCOUNT_C` ou `ALL`.
- **Input:** id.
- **Validações:** id obrigatório; o desconto deve existir e estar ativo.
- **Efeito:** inativação lógica (`isActive = false`), impedindo uso futuro. Após inativado, a categoria fica livre para receber um novo desconto ativo.
- **Retorno:** sem corpo. HTTP 204.

### Dependências inter-contextos

- **Expiração automática:** o repositório expõe `inactiveExpired`, acionada por uma **rotina agendada**, que inativa em lote os descontos com `availabilityEnd` vencida.
- **Consumo em Serviços/Ordens de Serviço:** o método de domínio `fetch` (e `findActive`) é usado por outros contextos para recuperar descontos de serviço ativos e aplicar o abatimento via `calculateDiscountAmount`.



---

## Desconto Extra

### Atributos

O registro principal do contexto é o **Desconto Extra** (`ExtraDiscount`), entidade que estende o modelo genérico (`GenericModel`) e representa um abatimento **avulso e de uso único**, concedido pontualmente em uma transação (venda ou ordem de serviço) mediante justificativa. Diferentemente dos descontos de produto e de serviço, ele **não se vincula a um produto nem a uma categoria**: é um desconto livre, criado sob demanda para uma negociação específica.

**Atributos próprios do Desconto Extra:**

- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, não negativo, formatado e validado, auditado] 
  **value** — valor do desconto. Quando percentual, é limitado a no máximo 100; quando numérico, representa um valor monetário fixo (até R$ 9.999.999.999,99).
    
- [Obrigatório, tamanho máximo: 255 caracteres, não vazio, auditado] 
  **justification** — justificativa textual para a concessão do desconto (ex.: negociação especial, cliente fidelidade). É o que confere rastreabilidade ao abatimento avulso.
    
- [Obrigatório, enumeração textual, tamanho máximo: 10 caracteres, auditado] 
  **discountType** — tipo do desconto, definido pela enumeração `DiscountType`: **PERCENTAGE** (código 1) ou **NUMERIC** (código 2). Determina se `value` é interpretado como percentual ou valor monetário fixo.
    
- [Obrigatório, booleano, auditado] 
  **used** — indica se o desconto já foi consumido. Nasce como `false` e passa a `true` quando aplicado a uma venda ou ordem de serviço. Garante o caráter de **uso único**.

### Visão Geral

O **Desconto Extra** tem a responsabilidade de representar, dentro do seu próprio contexto, um abatimento pontual e justificado, desvinculado de catálogo ou categoria, destinado a ser aplicado **uma única vez** em uma transação. Ele encapsula a regra de cálculo do montante (`calculateAmount`): percentual sobre o valor-base (com arredondamento `HALF_UP`) quando do tipo percentual, ou valor fixo quando numérico. Também encapsula o controle do seu ciclo de consumo, por meio dos comportamentos de marcar como usado (`markAsUsed`) e reverter para não usado (`markAsUnused`).

A característica distintiva em relação aos demais descontos é a **natureza descartável e controlada por uso**: enquanto descontos de produto e de serviço são políticas reutilizáveis com validade temporal e unicidade por produto/categoria, o desconto extra é um "voucher" individual — criado para uma negociação, consumido por uma transação e marcado como utilizado, não podendo ser reaproveitado.

No sistema como um todo, o desconto extra é um **insumo direto das transações de Venda e de Ordem de Serviço**: ambas podem referenciar um desconto extra (`extraDiscount`) para abater seu valor total. Quando a transação é faturada, o desconto é marcado como usado (participando da mesma transação do faturamento); caso a operação seja revertida, o desconto volta a ficar disponível. Descontos extras criados mas nunca utilizados nem associados a qualquer transação são removidos por uma rotina de limpeza.

Por meio deste contexto é possível: criar um desconto extra com justificativa; consultá-lo individualmente; e listar os descontos extras ativos. O ciclo de consumo (marcar/desmarcar como usado) ocorre internamente, acionado pelos contextos de Venda e de Ordem de Serviço.

### Funcionalidades

As operações expostas via API estão no `ExtraDiscountController`, sob o prefixo `/vollachia/discounts/extra`, executadas de forma assíncrona (`CompletableFuture`) e protegidas por autorização baseada em autoridades (`@PreAuthorize`). A operação de escrita passa por validação de DTO e pelo mecanismo de **retry** (`RetryHandler`).

#### 1. Criar desconto extra (`POST /`)

- **Autorização:** `DISCOUNT_EXTRA` ou `ALL`.
- **Input:** DTO `Register` — tipo de desconto (código 1 ou 2), justificativa (obrigatória, até 255 caracteres) e valor (não negativo, até 10 dígitos e 2 casas decimais).
- **Validações:** validação de bean; conversão do código em `DiscountType`; se o tipo for percentual, o valor não pode exceder 100% (validado tanto no validator quanto na persistência da entidade).
- **Criação em memória:** gera novo código sequencial, formata e valida o valor monetário, converte o tipo, define `used = false` e marca como ativo.
- **Retorno:** DTO `Find` completo (id, valor, tipo, justificativa, indicador de uso, status e dados de auditoria). HTTP 201.

#### 2. Listar descontos extra ativos (`GET /`)

- **Autorização:** `DISCOUNT_R` ou `ALL`.
- **Comportamento:** retorna todos os descontos extra ativos (independentemente de já terem sido usados ou não).
- **Retorno:** lista de DTOs `Find`. HTTP 200.

#### 3. Consultar desconto extra por ID (`GET /{id}`)

- **Autorização:** `DISCOUNT_R` ou `ALL`.
- **Input:** id do desconto.
- **Validações:** id obrigatório; o desconto deve existir e estar ativo (senão "Desconto extra não encontrado").
- **Retorno:** DTO `Find`. HTTP 200.

### Operações internas (sem endpoint próprio)

Estas capacidades de domínio não são expostas pela API do contexto; são acionadas pelos contextos consumidores (Venda e Ordem de Serviço) dentro da própria transação que fatura ou reverte:

- **Marcar como usado (`markAsUsed`)** — ao faturar uma venda/OS que utiliza o desconto, ele é marcado como consumido (`used = true`). Não abre transação própria: participa da transação da operação de faturamento.
- **Marcar como não usado (`markAsUnused`)** — ao reverter/atualizar uma transação, o desconto volta a `used = false`, tornando-se novamente disponível.
- **Recuperar desconto ativo (`findActive`)** — usado pelos contextos consumidores para localizar o desconto a aplicar.

### Dependências inter-contextos (menção breve)

- **Consumo em Venda e Ordem de Serviço:** ambas as entidades referenciam o desconto extra (`extraDiscount`) e acionam `markAsUsed`/`markAsUnused` conforme faturam ou revertem a transação.
- **Rotina de limpeza:** o repositório expõe `deleteByNotUsedAndNotAssociatedWithSaleOrServiceOrder`, que **remove fisicamente** (DELETE, não inativação lógica) os descontos extra que nunca foram usados e não estão associados a nenhuma venda ou ordem de serviço, que é acionada por rotina agendada.



---

## Desconto de Cancelamento

### Atributos

O registro principal do contexto é o **Desconto de Cancelamento** (`CancellationDiscount`), entidade que estende o modelo genérico (`GenericModel`) e representa um abatimento gerado automaticamente quando uma Ordem de Serviço é cancelada após já ter recebido pagamento de garantia/sinal. É o mais simples dos quatro tipos de desconto: carrega apenas um valor, sem tipo (percentual/fixo), sem validade e sem vínculo com produto ou categoria.

**Atributo próprio do Desconto de Cancelamento:**

- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, auditado] 
  **value** — valor monetário fixo do desconto. Corresponde ao montante a ser abatido da ordem de serviço no momento do cancelamento. Diferentemente dos demais descontos, é sempre um **valor absoluto** (não há tipo percentual associado).

### Visão Geral

O **Desconto de Cancelamento** tem a responsabilidade de registrar, dentro do seu próprio contexto, o valor abatido de uma Ordem de Serviço no ato do seu cancelamento, em um cenário específico: quando a ordem **já recebeu pagamento de garantia (sinal)** e ainda possui valor a receber. Nessa situação, o sistema gera um desconto de cancelamento cujo valor equivale ao montante restante após os demais descontos — efetivamente **zerando o valor a receber** da ordem cancelada, de modo que o cliente não seja cobrado pelo saldo de um serviço que não será concluído, preservando o que já foi pago como garantia.

A característica que o distingue radicalmente dos outros descontos é a **ausência total de gestão própria**: ele não possui serviço de aplicação, serviço de domínio, validador nem controller. Não é criado, editado ou consultado por nenhum endpoint de API. Trata-se de um registro **derivado e automático**, cujo ciclo de vida pertence inteiramente ao contexto de **Ordens de Serviço** — é lá que ele nasce (durante o cancelamento), é persistido, é associado à ordem e tem seu valor considerado no recálculo do total.

No sistema como um todo, sua finalidade é dupla: (1) **operacional**, ao neutralizar o saldo devedor de ordens canceladas com sinal pago, e (2) **de rastreabilidade/auditoria**, ao deixar um registro persistido e auditado do abatimento concedido no cancelamento — inclusive consumido pelo contexto de **Relatórios**. Por meio dele é possível, em consultas de uma ordem de serviço, saber exatamente quanto foi descontado em razão do cancelamento.

### Funcionalidades

Este contexto **não expõe nenhuma funcionalidade via API** — não há controller, serviço de aplicação nem endpoints. Toda a sua operação ocorre internamente, acionada pelo fluxo de cancelamento de Ordens de Serviço. Descrevo a seguir as capacidades efetivamente existentes.

#### 1. Geração automática no cancelamento de Ordem de Serviço (operação interna)

- **Acionamento:** ocorre dentro da operação de cancelamento de uma Ordem de Serviço, no `ServiceOrderDomainService`, como parte da mesma transação.
- **Pré-condições (validações de negócio):** a ordem **não pode estar na situação OPEN** (ordens abertas são canceladas ou removidas sem gerar desconto); a ordem deve possuir **valor de garantia** (`hasGuaranteeValue`) e **ao menos um pagamento** registrado; e o **valor após os demais descontos** deve ser maior que zero.
- **Criação em memória:** o sistema toma como base o valor restante após os demais descontos da ordem, gera um novo código sequencial, instancia o desconto de cancelamento com esse valor e o marca como ativo; persiste o registro e o associa à ordem de serviço (`setCancellationDiscount`). Em seguida, recalcula os valores da ordem para que o desconto reflita no total e no DTO retornado.
- **Efeito no cálculo:** no recálculo da ordem, o valor do desconto de cancelamento é subtraído do valor após descontos (limitado ao próprio saldo, para não gerar valor negativo), zerando o montante a receber.
- **Retorno:** não há retorno próprio; o desconto criado é refletido no DTO da ordem de serviço cancelada.

#### 2. Exposição em consultas de Ordem de Serviço (operação interna)

- **Comportamento:** ao consultar uma ordem de serviço, o mapper inclui os dados do desconto de cancelamento associado (quando existir), por meio do DTO `CancellationDiscountDTO.Find` — contendo id, valor, código e dados de auditoria. Quando a ordem não possui desconto de cancelamento, o campo é nulo.
- **Retorno:** integra o DTO de consulta da ordem de serviço.

#### 3. Suporte gerencial (consumo por Relatórios)

- O contexto de **Relatórios** referencia o desconto de cancelamento em sua apuração, permitindo contabilizar/visualizar os abatimentos concedidos em cancelamentos.

### Dependência inter-contextos

- **Ordens de Serviço** é o único contexto que cria, persiste e associa o desconto de cancelamento, e o único cujo recálculo considera seu valor.
- **Relatórios** consome o registro para fins gerenciais.


---

## Itens de Produto

### Atributos

O registro central do contexto é o **Item de Produto** (`ProductItem`), uma **classe abstrata** (`@MappedSuperclass`) que modela a presença de um produto dentro de uma transação — uma "linha" de produto. Não é uma tabela própria; serve de base para três entidades concretas (suas classes filhas): **Item de Venda** (`SaleItem`), **Item de Ordem de Serviço** (`ServiceOrderItem`) e **Item de Estorno de Venda** (`SaleRefundedItem`). Um detalhe é que o `ProductItem` **não estende `GenericModel`**: ele possui um modelo de atributos próprio e mais enxuto, sem versionamento, código sequencial, datas ou flag de ativação.

**Atributos comuns (definidos em `ProductItem`, herdados por todas as filhas):**

- [Obrigatório, chave primária, auditado] 
  **id** — identificador único (UUID), gerado na persistência.
    
- [Obrigatório, relacionamento muitos-para-um, auditado] 
  **product** — referência ao produto do catálogo ao qual o item diz respeito. Vários itens podem apontar para o mesmo produto.
    
- [Obrigatório, decimal (precisão 19, escala 4), valor padrão zero, diferente de zero, formatado e validado, auditado] 
  **quantity** — quantidade do produto no item. Não pode ser zero; e deve ser compatível com a unidade de medida do produto (produtos em unidade `UN` ou caixa `CX` não admitem quantidade fracionada).
    
- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, formatado e validado, auditado] 
  **productSalePrice** — preço de venda unitário do produto **no momento da transação** (snapshot do preço do produto).
    
- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, formatado e validado, auditado] 
  **subtotal** — subtotal do item, calculado como preço unitário × quantidade.
    
- [Obrigatório, tamanho máximo: 70 caracteres, auditado] 
  **productName** — nome do produto, copiado no momento da transação.
    
- [Obrigatório, tamanho máximo: 50 caracteres, auditado] 
  **productBrand** — marca do produto, copiada no momento da transação.
    
- [Obrigatório, auditado] 
  **productCode** — código do produto, copiado no momento da transação.

**Atributos adicionais por classe filha:**

- **`SaleItem`** (tabela `sale_items`) — item de uma venda. **Não acrescenta atributos**; é apenas a especialização concreta de `ProductItem` para o contexto de vendas.
    
- **`ServiceOrderItem`** (tabela `service_order_items`) — produto consumido em uma ordem de serviço. **Não acrescenta atributos**; é a especialização concreta para o contexto de ordens de serviço.
    
- **`SaleRefundedItem`** (tabela `sale_refunded_items`) — item estornado/devolvido de uma venda. Acrescenta:
    
    - [Obrigatório, tamanho máximo: 255 caracteres, auditado] 
      **justification** — justificativa do estorno daquele item.
    - [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, formatado e validado, auditado] 
      **unitPriceAfterDiscounts** — preço unitário efetivo após a aplicação dos descontos da venda, base para o cálculo do valor a estornar.

### Visão Geral

O contexto de **Itens de Produto** tem a responsabilidade de representar, de forma uniforme, a **linha de produto dentro de qualquer movimentação comercial** — seja uma venda, uma ordem de serviço ou um estorno. Sua finalidade central é **desacoplar e padronizar** a maneira como produtos entram nessas transações, evitando duplicação de lógica: a montagem dos itens a partir de uma lista de produtos+quantidades, a cópia dos dados do produto (preço, nome, marca, código) e o cálculo de subtotal são definidos uma única vez na superclasse e reaproveitados pelas três filhas.

O ponto conceitual mais importante é o **congelamento de dados (snapshot)**: ao ser criado, o item copia para si o preço de venda, o nome, a marca e o código do produto vigentes naquele instante. Isso garante **integridade histórica** — se o produto for renomeado, reprecificado ou até inativado depois, a venda/ordem de serviço já realizada preserva os valores e a descrição que valiam no momento da transação. O item, portanto, é a "fotografia" do produto dentro do documento comercial.

No sistema como um todo, este contexto é um **bloco de construção compartilhado** consumido por três outros contextos: **Vendas** (cujos itens compõem o valor faturado), **Ordens de Serviço** (cujos produtos utilizados são deduzidos do estoque) e o fluxo de **estorno de vendas** (que registra devoluções com justificativa e valor pós-desconto). Por meio dele é possível: transformar uma lista de produtos e quantidades em entidades de item prontas para persistir; sincronizar (adicionar, atualizar e remover) os itens de uma transação existente; movimentar estoque conforme as alterações; e expor cada item em consultas de forma detalhada.

### Funcionalidades

Este contexto **não possui controller nem endpoints próprios** — suas capacidades são serviços de domínio e funções de mapeamento, acionados pelos contextos de Vendas e de Ordens de Serviço dentro das transações deles. As validações de entrada (formato de UUID, quantidade mínima, dígitos) são garantidas pelos DTOs `Register` herdados de `ProductItemDTO.Register`.

#### 1. Montar itens de venda a partir de uma lista (`SaleItemDomainService.fetch`)

- **Input:** lista de DTOs `SaleItemDTO.Register` (cada um com id do produto e quantidade).
- **Comportamento/validações:** agrupa as quantidades por id de produto (somando quantidades repetidas do mesmo produto via `merge`); busca no catálogo apenas os produtos **ativos** correspondentes; valida que **todos** os produtos foram encontrados (senão "Um ou mais produtos dos itens de vendas não foi encontrado").
- **Criação em memória:** instancia os `SaleItem`, copiando preço, nome, marca e código de cada produto e calculando o subtotal (preço × quantidade).
- **Retorno:** lista de entidades `SaleItem` prontas para serem associadas à venda.

#### 2. Montar itens de ordem de serviço a partir de uma lista (`ServiceOrderItemDomainService.create`)

- **Input:** lista de DTOs `ServiceOrderItemDTO.Register`.
- **Comportamento/validações:** idêntico ao fluxo de venda — agrupa quantidades por produto, busca os produtos ativos e valida que todos existem (senão "Um ou mais produtos dos itens de ordem de serviço não foi encontrado").
- **Criação em memória:** instancia os `ServiceOrderItem`, com snapshot dos dados do produto e subtotal calculado.
- **Retorno:** lista de entidades `ServiceOrderItem`.

#### 3. Sincronizar itens de uma venda (`SaleItemMapper.updateSaleItems`)

- **Input:** a venda existente e a nova lista de itens.
- **Comportamento:** mapeia os itens atuais por id de produto; para cada novo item, **atualiza** a quantidade e o subtotal se o produto já existir na venda e houver diferença, ou **adiciona** o item caso seja novo; ao final, **remove** da venda os itens que não constam na nova lista. (Esta operação não movimenta estoque.)
- **Retorno:** sem retorno; modifica a coleção de itens da venda em memória.

#### 4. Sincronizar itens de uma ordem de serviço — sem estoque (`ServiceOrderItemMapper.updateServiceOrderItems`)

- **Input:** a ordem de serviço e a nova lista de itens.
- **Comportamento:** mesma lógica de adicionar/atualizar/remover por id de produto, ajustando quantidade e subtotal, **sem** afetar o estoque dos produtos.
- **Retorno:** sem retorno; modifica a coleção de produtos utilizados da ordem.

#### 5. Sincronizar itens de uma ordem de serviço — com movimentação de estoque (`ServiceOrderItemMapper.updateServiceOrderItemsAndStock`)

- **Input:** a ordem de serviço e a nova lista de itens.
- **Comportamento:** além de adicionar/atualizar/remover, **reflete a diferença no estoque** de cada produto: ao aumentar a quantidade de um item existente, remove a diferença do estoque; ao diminuir, devolve a diferença; itens novos descontam toda a sua quantidade do estoque; e itens removidos têm sua quantidade devolvida ao estoque.
- **Retorno:** sem retorno; modifica os itens da ordem e o estoque dos produtos em memória.

#### 6. Construir item de estorno de venda (`SaleRefundedItemMapper.build`)

- **Input:** o item de venda original, a quantidade a estornar, a justificativa e um objeto de valores já calculados (subtotal e preço unitário após descontos).
- **Criação em memória:** instancia um `SaleRefundedItem`, copiando os dados do produto a partir do item de venda original e registrando a justificativa e o preço unitário pós-descontos.
- **Retorno:** entidade `SaleRefundedItem`.

#### 7. Atualizar item de estorno existente (`SaleRefundedItemMapper.applyUpdate`)

- **Input:** o item de estorno existente, nova quantidade, nova justificativa e novos valores calculados.
- **Comportamento:** ajusta quantidade, justificativa, subtotal e preço unitário após descontos do item de estorno.
- **Retorno:** sem retorno; modifica o item em memória.

#### 8. Conversão para DTO de consulta (mappers `entityToDto`)

- **Comportamento:** cada filha expõe seu próprio mapeamento para DTO de consulta — `SaleItem` → `SaleItemDTO.Find`, `ServiceOrderItem` → `ServiceOrderItemDTO.Find` e `SaleRefundedItem` → `SaleDTO.FindRefundedItem` (este incluindo justificativa e preço unitário após descontos).
- **Retorno:** DTO `Find` com id, dados do produto (id, nome, marca, código), preço unitário, quantidade e subtotal — integrado às consultas das transações que contêm os itens.


---

## Serviços

### Atributos

O registro principal do contexto é o **Serviço** (`Service`), entidade que representa um trabalho/mão de obra executado dentro de uma Ordem de Serviço — por exemplo, uma manutenção, uma instalação ou uma formatação. É uma entidade **dependente**: assim como o `ProductItem`, **não estende `GenericModel`** (possui modelo de atributos próprio, sem versionamento, código sequencial, datas, operadores ou flag de ativação) e não tem existência autônoma, vivendo sempre como parte de uma Ordem de Serviço.

**Atributos do Serviço:**

- [Obrigatório, chave primária, auditado] 
  **id** — identificador único (UUID), gerado na persistência. É o único atributo marcado como não auditado.
    
- [Obrigatório, enumeração textual, tamanho máximo: 20 caracteres, não pode ser indefinida, auditado] 
  **category** — categoria do serviço, definida pela enumeração `ServiceCategory`: MAINTENANCE (1, manutenção), INSTALLATION (2, instalação), FORMATTING (3, formatação), REVISION (4, revisão), INSPECTION (5, inspeção), WARRANTY (6, garantia), INTERNAL (7), EXTERNAL (8), REMOTE (9) e OTHER (10). O valor `UNDEFINED` (0) é explicitamente rejeitado. É também a chave de relacionamento com os **descontos de serviço** (que se aplicam por categoria).
    
- [Opcional, tamanho máximo: 500 caracteres, auditado] 
  **description** — descrição textual livre do serviço executado. Pode ser vazia/nula.
    
- [Obrigatório, decimal (precisão 12, escala 2), valor padrão zero, não negativo, formatado e validado, auditado] 
  **value** — valor cobrado pela execução do serviço (mão de obra). Limitado a R$ 9.999.999.999,99.

### Visão Geral

O **Serviço** tem a responsabilidade de representar, dentro do seu próprio contexto, uma **unidade de mão de obra prestada** — a parte "trabalho" de uma Ordem de Serviço, em contraposição à parte "produto" (peças/insumos), que é modelada pelo contexto de Itens de Produto. Cada serviço carrega o que está sendo feito (categoria), um detalhamento opcional (descrição) e quanto custa (valor).

Sua finalidade central é compor o **custo de mão de obra** (`laborCost`) de uma Ordem de Serviço: a soma dos valores de todos os serviços de uma OS forma esse custo, que, somado ao custo dos produtos utilizados, resulta no total da ordem. Além disso, a **categoria** do serviço é o elo que viabiliza a aplicação de **descontos de serviço** — um desconto de serviço de determinada categoria só pode incidir se houver, na mesma OS, um serviço daquela categoria.

No sistema como um todo, o Serviço é um **bloco de construção exclusivo do contexto de Ordens de Serviço**. Não possui repositório, serviço de domínio, serviço de aplicação nem controller próprios: é criado, validado, calculado e persistido inteiramente dentro do ciclo de vida da Ordem de Serviço (relação um-para-muitos com cascata total e remoção órfã — `orphanRemoval`). Por meio dele é possível: discriminar e precificar cada trabalho prestado em uma OS; calcular o custo de mão de obra; e habilitar descontos por categoria de serviço.

### Funcionalidades

Este contexto **não expõe endpoints, serviço de aplicação, serviço de domínio nem repositório próprios**. Suas capacidades são um conjunto de funções de mapeamento e validação, acionadas pelo contexto de **Ordens de Serviço** dentro das transações dele. As validações de entrada (faixa da categoria 1–10, tamanho da descrição, faixa e dígitos do valor) são garantidas pelo DTO `ServiceDTO.Register`.

#### 1. Instanciar um serviço a partir de DTO (`ServiceMapper.dtoToEntity`)

- **Input:** DTO `Register` — código da categoria (1 a 10), descrição (opcional) e valor.
- **Validações:** validação de bean; conversão do código em `ServiceCategory` (código fora da faixa lança erro); o valor é formatado e validado como monetário.
- **Criação em memória:** monta a entidade `Service` com categoria, descrição e valor (o id é gerado na persistência).
- **Retorno:** entidade `Service`.

#### 2. Instanciar uma lista de serviços (`ServiceMapper.registerListToEntities`)

- **Input:** lista de DTOs `Register`.
- **Comportamento:** converte cada DTO em entidade; lista nula ou vazia resulta em lista vazia.
- **Retorno:** lista de entidades `Service`, pronta para ser associada à Ordem de Serviço.

#### 3. Validar a lista de serviços (`ServiceValidator.validateRegisterList`)

- **Input:** lista de DTOs `Register`.
- **Validações:** garante que nenhuma categoria seja a indefinida (`UNDEFINED`); listas nulas ou vazias são aceitas (não validadas).
- **Retorno:** sem retorno; lança exceção em caso de categoria indefinida.

#### 4. Converter serviço para DTO de consulta (`ServiceMapper.entityToFind`)

- **Comportamento:** mapeia a entidade para `ServiceDTO.Find` (id, categoria como texto, descrição e valor).
- **Retorno:** DTO `Find`, integrado às consultas da Ordem de Serviço que contém o serviço.

### Regras aplicadas pela Ordem de Serviço sobre os serviços (operações internas)

Embora pertençam ao ciclo da OS, estas regras determinam o comportamento dos serviços e são parte essencial do entendimento do contexto:

- **Cálculo do custo de mão de obra:** a soma dos valores de todos os serviços compõe o `laborCost` da OS, que entra no total.
- **Unicidade de categoria na OS:** uma Ordem de Serviço **não pode conter serviços repetidos de mesma categoria** (validação `validateServices`, que rejeita categorias duplicadas).
- **Elo com descontos de serviço:** um desconto de serviço só é aplicado/aceito se houver, na OS, um serviço da mesma categoria; descontos para categorias ausentes são rejeitados.


---

## Vendas

### Atributos

O registro principal do contexto é a **Venda** (`Sale`), entidade que estende o modelo genérico (`GenericModel`) e modela o ciclo de vida completo de uma transação comercial de produtos — da abertura ao faturamento, cancelamento ou estorno. É uma que agrega itens, pagamentos, descontos e diversos valores monetários calculados.

**Atributos próprios da Venda:**

- [Opcional, relacionamento muitos-para-um, auditado] 
  **client** — cliente que participa da venda. Pode ser nulo durante a abertura, mas é obrigatório para fechar a venda.
    
- [Opcional, tamanho máximo: 100 caracteres, snapshot, auditado] 
  **clientName** — nome do cliente, copiado no momento da gravação (preserva o histórico mesmo que o cliente mude depois).
    
- [Opcional, relacionamento muitos-para-um, auditado] 
  **user** — usuário/vendedor responsável. Pode ser nulo na abertura, mas é obrigatório para fechar.
    
- [Opcional, tamanho máximo: 100 caracteres, snapshot, auditado] 
  **userName** — nome do vendedor, copiado no momento da gravação.
    
- [Obrigatório, decimal (precisão 12, escala 2), calculado, auditado] 
  **totalValue** — valor bruto: soma dos subtotais dos itens, sem descontos.
    
- [Obrigatório, decimal (precisão 12, escala 2), calculado, auditado] 
  **valueAfterDiscounts** — valor após a aplicação dos descontos de produto e do desconto extra.
    
- [Obrigatório, decimal (precisão 12, escala 2), calculado, auditado] 
  **receivableValue** — valor a receber: valor após descontos menos os pagamentos registrados.
    
- [Obrigatório, decimal (precisão 12, escala 2), calculado, auditado] 
  **receivedValue** — valor efetivamente recebido: soma dos pagamentos menos os subtotais dos itens estornados.
    
- [Obrigatório, ao menos um item, coleção um-para-muitos com cascata total e remoção órfã, auditado] 
  **items** — lista de itens de venda (`SaleItem`): os produtos vendidos.
    
- [Coleção um-para-muitos com cascata total e remoção órfã, auditado] 
  **refundedItems** — lista de itens estornados (`SaleRefundedItem`): devoluções com justificativa e valor pós-desconto.
    
- [Obrigatório, enumeração textual, tamanho máximo: 8 caracteres, auditado] 
  **situation** — situação da venda, definida pela enumeração `SaleSituation`: OPEN (1, aberta), CLOSED (2, fechada, estoque já baixado), INVOICED (3, faturada), CANCELED (4, cancelada) e REFUNDED (5, estornada).
    
- [Coleção um-para-muitos com cascata total e remoção órfã, auditado] 
  **payments** — lista de pagamentos da venda (`SalePayment`).
    
- [Opcional, relacionamento muitos-para-um, auditado] 
  **extraDiscount** — desconto extra (avulso, de uso único) aplicado à venda.
    
- [Coleção muitos-para-muitos (tabela `sale_product_discounts`), auditado]
  **productDiscounts** — descontos de produto aplicados à venda.
    
- [Opcionais, data/hora, auditados] 
  **closingDate**, **invoiceDate**, **cancellationDate**, **refundDate** — marcos temporais de cada transição de estado.

### Visão Geral

A **Venda** tem a responsabilidade de orquestrar todo o **ciclo de vida de uma transação comercial de produtos**, do registro inicial até a conclusão financeira ou seu estorno. Ela é o ponto de convergência de vários outros contextos: agrega **itens de produto** (que congelam preço, nome, marca e código no momento da venda), **descontos** (de produto, por item; e extra, sobre o total), **pagamentos** (com suas formas e taxas) e os vínculos com **cliente** e **usuário/vendedor**. Encapsula ainda toda a **lógica de cálculo monetário** — valor bruto, valor após descontos, valor a receber e valor recebido — recalculada automaticamente a cada persistência.

A venda é direcionada por estados de situação (`SaleSituation`), em que cada transição tem pré-condições e efeitos colaterais definidos: abrir (OPEN), fechar com baixa de estoque (CLOSED), faturar com pagamentos (INVOICED), cancelar com restauração de estoque (CANCELED) e estornar itens (REFUNDED). É essa alteração de estados que garante a integridade do estoque, da contabilidade da venda e do controle de descontos de uso único.

No sistema como um todo, a Venda é uma das duas principais fontes de **receita** ao lado das Ordens de Serviço. Ela alimenta relatórios de faturamento e lucratividade, dispara a verificação automática de reposição de estoque (pedidos de compra) ao fechar, e consome descontos marcando-os como usados. Por meio dela é possível: registrar o que foi vendido, a quem e por quem; aplicar descontos; baixar e restaurar estoque; receber e conciliar pagamentos; processar devoluções; e consultar o histórico comercial sob diversos recortes.

### Funcionalidades

As operações são expostas pelo `SaleController` sob o prefixo `/vollachia/sales`, executadas de forma assíncrona (`CompletableFuture`). As de escrita passam por validação de DTO e pelo mecanismo de **retry** (`RetryHandler`). Quase todas exigem a permissão `SALE_CCCIUR` ou `ALL`; a atualização de itens estornados é exclusiva do Gerente (`ALL`).

#### 1. Abrir nova venda (`POST /`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** DTO `Register` — id de cliente (opcional), id de usuário (opcional), lista de itens (obrigatória, ao menos um), id de desconto extra (opcional) e lista de ids de descontos de produto (opcional).
- **Validações:** validação de bean; ids opcionais bem formados; se houver usuário, ele precisa ter permissão de venda; cliente e usuário não podem ser a mesma pessoa; os itens devem referenciar produtos ativos existentes; o desconto extra não pode já ter sido usado; cada desconto de produto deve estar ativo, não expirado e corresponder a um produto presente na venda.
- **Criação em memória:** monta a venda na situação **OPEN**, instancia os itens (com snapshot do produto e subtotais), vincula descontos e calcula os valores.
- **Retorno:** DTO `Find` completo. HTTP 201.

#### 2. Atualizar venda aberta (`PUT /{id}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** id + DTO `Update` (mesma estrutura de `Register`).
- **Validações:** id obrigatório; a venda **deve estar OPEN**; mesmas regras de usuário/cliente e de descontos da abertura.
- **Atualização em memória:** sincroniza os itens (adiciona/atualiza/remove); redefine vínculos de cliente e usuário quando alterados; reaplica desconto extra (nulo remove o existente) e descontos de produto (lista vazia remove todos; nula também). Recalcula os valores.
- **Retorno:** DTO `Find` atualizado. HTTP 200.

#### 3. Consultar venda por ID (`GET /{id}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Validações:** id obrigatório; a venda deve existir e estar ativa.
- **Retorno:** DTO `Find` (itens, pagamentos, estornos, descontos, valores e marcos temporais). HTTP 200.

#### 4. Fechar venda (`PATCH /close/{id}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Validações:** a venda deve estar **OPEN**; cliente e usuário **não podem ser nulos**.
- **Efeito:** **baixa do estoque** de cada item vendido; muda a situação para **CLOSED** e registra a data de fechamento; em seguida, para cada produto, dispara a verificação automática de reposição (pedidos de compra) caso o estoque do produto esteja abaixo do mínimo.
- **Retorno:** DTO `Find`. HTTP 200.

#### 5. Faturar venda (`PATCH /invoice/{id}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** id + DTO `Invoice` (lista de pagamentos, ao menos um).
- **Validações:** a venda deve estar **CLOSED**; após conciliar os pagamentos e recalcular, o **valor a receber deve ser exatamente zero** e a soma dos pagamentos não pode ultrapassar o valor da venda.
- **Efeito:** concilia os pagamentos (aplicando taxas conforme configuração); marca o desconto extra como **usado** (se houver); muda a situação para **INVOICED** e registra a data.
- **Retorno:** DTO `Find`. HTTP 200.

#### 6. Cancelar venda (`PATCH /cancel/{id}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Validações:** a venda deve estar **OPEN** ou **CLOSED** (não se cancela venda faturada/estornada).
- **Efeito:** se **OPEN**, a venda é **removida fisicamente** (ainda não impactou estoque); se **CLOSED**, **restaura o estoque** dos itens, muda a situação para **CANCELED**, marca como inativa e registra a data.
- **Retorno:** DTO `Find` (mesmo no caso de remoção, o DTO é capturado antes). HTTP 200.

#### 7. Estornar itens da venda (`PATCH /refund/{id}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** id + DTO `Refund` (lista de itens a estornar: produto, quantidade, justificativa).
- **Validações:** a venda deve estar **INVOICED** ou **REFUNDED**; cada produto deve constar nos itens originais; quantidade maior que zero e compatível com a unidade de medida; a quantidade acumulada estornada não pode exceder a vendida.
- **Criação em memória:** para cada item, calcula o valor a estornar **proporcional aos descontos** efetivamente aplicados (desconto de produto + rateio do desconto extra), gera os `SaleRefundedItem` e os agrega à venda; muda a situação para **REFUNDED** e registra a data.
- **Retorno:** DTO `Find`. HTTP 200.

#### 8. Atualizar itens estornados — Gerente (`PUT /refund/{id}`)

- **Autorização:** `ALL` (exclusivo do Gerente).
- **Input:** id + DTO `UpdateRefund` (lista de itens de estorno; itens com id são atualizados, sem id são criados, ausentes são removidos; `items` nulo remove todos).
- **Validações:** a venda deve estar **INVOICED** ou **REFUNDED**; quantidades não nulas/zero e compatíveis com a unidade de medida; itens referenciados devem existir; produtos devem constar nos itens originais; a quantidade total estornada por produto não pode exceder a original.
- **Efeito:** reconcilia a lista de estornos (recalculando valores); se ao final não restarem estornos e a venda estava REFUNDED, ela **volta para INVOICED**; havendo estornos, mantém-se REFUNDED.
- **Retorno:** DTO `Find`. HTTP 200.

#### 9. Listar todas as vendas (`GET /`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** paginação (padrão por `code` desc).
- **Retorno:** página de DTOs `FindAll` (resumo: código, data, situação, nomes/telefone do cliente, vendedor e valor a receber). HTTP 200.

#### 10. Listar vendas por situação (`GET /situation/{code}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** código da situação (1 a 5) + paginação.
- **Comportamento:** converte o código em `SaleSituation` e filtra vendas ativas naquela situação.
- **Retorno:** página de DTOs `FindAll`. HTTP 200.

#### 11. Listar vendas por usuário (`GET /user/{userId}`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** id do usuário + paginação.
- **Validações:** id obrigatório.
- **Retorno:** página de DTOs `FindAll` das vendas do vendedor informado. HTTP 200.

#### 12. Listar minhas vendas (`GET /me`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Comportamento:** identifica o usuário autenticado e retorna suas vendas (reaproveita a busca por usuário).
- **Retorno:** página de DTOs `FindAll`. HTTP 200.


---

## Ordens de Serviço (OS)

Documentação funcional do contexto `service_orders`. O registro principal trabalhado neste contexto é a **Ordem de Serviço** (`ServiceOrder`), entidade que representa e governa todo o ciclo de vida de um atendimento de manutenção, da abertura até a finalização ou cancelamento.
### Atributos

A Ordem de Serviço herda atributos genéricos comuns a todas as entidades do sistema (definidos em `GenericModel`) e adiciona os atributos específicos do contexto. A entidade inteira é **auditada** (versionamento histórico via Envers), salvo os campos marcados como não auditados.

**Atributos específicos da Ordem de Serviço**

- [Opcional] 
  **client** — Cliente solicitante do atendimento. Relacionamento opcional; uma OS pode ser aberta sem cliente associado, mas torna-se obrigatório a partir do orçamento.

- [Opcional, derivado, tamanho máximo: 100 caracteres] 
  **clientName** — Nome do cliente, copiado automaticamente do cadastro do cliente na persistência/atualização. É `null` quando não há cliente.

- [Opcional] 
  **user** — Usuário/técnico responsável pela OS. Relacionamento opcional na abertura, mas torna-se obrigatório a partir do orçamento.

- [Opcional, derivado, tamanho máximo: 100 caracteres] 
  **userName** — Nome do técnico, copiado automaticamente do cadastro do usuário. É `null` quando não há técnico.

- [Obrigatório, tamanho máximo: 20 caracteres, enumerado] 
  **situation** — Situação atual da OS no ciclo de vida. Valores possíveis: `OPEN` (aberta), `IN_BUDGET` (em orçamento), `IN_PROGRESS` (em manutenção/execução), `DISPATCH` (aguardando retirada/despacho), `FINISHED` (finalizada), `CANCELED` (cancelada).

- [Obrigatório, tamanho máximo: 30 caracteres, enumerado, default: UNDEFINED] 
  **objectCategory** — Categoria do equipamento atendido. Valores: `UNDEFINED` (0), `COMPUTER` (1), `NOTEBOOK` (2), `PRINTER` (3), `SMARTPHONE` (4), `TABLET` (5), `GAME_CONSOLE` (6), `OTHER` (7).

- [Opcional, tamanho máximo: 60 caracteres] 
  **objectModel** — Modelo/descrição do equipamento (ex.: "Notebook Dell Inspiron 15").

- [Opcional, tamanho máximo: 60 caracteres] 
  **objectSerialNumber** — Número de série ou TAG do equipamento.

- [Opcional, tamanho máximo: 255 caracteres] 
  **objectAcessories** — Itens/acessórios que acompanham o objeto (ex.: carregador, case).  
- [Opcional, tamanho máximo: 500 caracteres] 
  **problemDescription** — Relato do problema apresentado pelo cliente.

- [Opcional, tamanho máximo: 500 caracteres] 
  **internalObservation** — Observação interna, visível apenas a usuários do sistema.

- [Opcional, tamanho máximo: 500 caracteres] 
  **externalObservation** — Observação externa, destinada a ser visível ao cliente.  

- [Opcional, lista, cascata total, remoção órfã] 
  **usedProducts** — Itens/produtos (peças) utilizados na OS. Cada item carrega produto, quantidade e subtotal.

- [Opcional, lista, cascata total, remoção órfã] 
  **services** — Serviços (mão de obra) executados na OS. Cada categoria de serviço pode aparecer no máximo uma vez (não há serviços repetidos).

- [Opcional, lista, cascata total, remoção órfã] 
  **payments** — Pagamentos vinculados à OS (de garantia, no orçamento, ou de quitação, no despacho).

- [Opcional, relação N-N] 
  **productDiscounts** — Descontos de produto aplicados à OS.

- [Opcional, relação N-N] 
  **serviceDiscounts** — Descontos de serviço aplicados à OS.

- [Opcional, cascata total] 
  **extraDiscount** — Desconto extra (avulso) aplicado sobre o valor total.

- [Opcional, cascata total, remoção órfã] 
  **cancellationDiscount** — Desconto de cancelamento, gerado automaticamente quando uma OS com pagamento de garantia é cancelada.  

- [Obrigatório, default: 0, derivado] 
  **productsCost** — Custo total dos produtos (soma dos subtotais dos itens).

- [Obrigatório, default: 0, derivado] 
  **laborCost** — Custo total dos serviços (soma dos valores dos serviços).

- [Obrigatório, default: 0, derivado] 
  **total** — Soma de `productsCost` + `laborCost`, antes de descontos.

- [Obrigatório, default: 0, derivado] 
  **valueAfterDiscounts** — Valor da OS após a aplicação de todos os descontos.

- [Obrigatório, default: 0, derivado] 
  **receivable** — Valor ainda a receber (`valueAfterDiscounts` − pagamentos), nunca negativo.

- [Obrigatório, default: 0, derivado] 
  **received** — Valor total já recebido (soma dos pagamentos).

- [Obrigatório, default: false] 
  **hasGuaranteeValue** — Indica se a OS exige pagamento de garantia para iniciar a manutenção.

- [Opcional] 
  **budgetDate** — Data/hora em que a OS entrou em orçamento.

- [Opcional] 
  **maintenanceDate** — Data/hora em que a OS entrou em manutenção.

- [Opcional] 
  **dispatchDate** — Data/hora em que a OS entrou em despacho.

- [Opcional] 
  **finishDate** — Data/hora de finalização.

- [Opcional] 
  **cancelDate** — Data/hora de cancelamento.

  
**Observações:**
- Todos os valores monetários são **recalculados automaticamente** pela própria entidade sempre que ela é persistida ou atualizada (e sob demanda, antes de montar o retorno), garantindo consistência. Não são informados diretamente pelo cliente da API.

### Visão geral

A Ordem de Serviço é o registro central do fluxo de manutenção da empresa. Sua responsabilidade é **representar e controlar todo o ciclo de vida de um atendimento**: desde a chegada do equipamento (abertura), passando pela elaboração de um orçamento técnico, execução da manutenção, encerramento financeiro (despacho/pagamentos) e finalização — ou, alternativamente, o cancelamento.

Dentro do próprio contexto, a OS atua como **agregador**: ela consolida os produtos (peças) consumidos, os serviços prestados, os pagamentos efetuados e os diversos tipos de desconto aplicáveis (de produto, de serviço, extra e de cancelamento). A partir desses componentes, a OS **calcula automaticamente seus valores financeiros** (custo de produtos, custo de mão de obra, total, valor após descontos, valor recebido e valor a receber), centralizando toda a lógica monetária do atendimento.

No sistema como um todo, a OS é o ponto de integração entre vários contextos:

- **Clientes e Usuários** — define para quem o serviço é prestado e qual técnico é responsável.

- **Produtos e Itens** — ao iniciar a manutenção, a OS dá baixa no estoque dos produtos utilizados e dispara a verificação de reposição automática (geração de pedidos de compra) caso os produtos tenham ficado abaixo do estoque mínimo.

- **Pagamentos** — registra e valida os pagamentos, incluindo regras de garantia e de quitação.

- **Descontos** — aplica e marca como usados os descontos vinculados.

- **Relatórios** — fornece dados para movimentação diária e ganhos por colaborador.

Por meio da OS é possível, portanto, gerir comercialmente o atendimento (precificação, descontos, recebimentos), operacionalmente (situação, técnico responsável, baixa de estoque) e gerencialmente (estatísticas, pesquisa, relatórios e auditoria histórica de cada alteração).

### Ciclo de vida
  
A situação da OS evolui por transições controladas. O fluxo principal é:

- **OPEN** → pode ir para **IN_BUDGET** (colocar em orçamento) ou ser cancelada.

- **IN_BUDGET** → pode ir para **IN_PROGRESS** (iniciar manutenção) ou ser cancelada.

- **IN_PROGRESS** → pode ir para **DISPATCH** (concluir e aguardar retirada) ou ser cancelada.

- **DISPATCH** → pode ir para **FINISHED** (após quitação) ou retornar para **IN_PROGRESS**.

- **CANCELED** e **FINISHED** são estados terminais.

A categorização numérica das situações (`OPEN`=1, `IN_PROGRESS`=2, `IN_BUDGET`=3, `FINISHED`=4, `DISPATCH`=5, `CANCELED`=6) é usada nos endpoints de consulta por código; ela **não reflete a ordem lógica** do fluxo.

### Funcionalidades

As funcionalidades estão expostas sob o caminho base `/vollachia/service-orders`. Todas executam de forma assíncrona e exigem autorização por permissões (entre parênteses, as authorities aceitas; `ALL` sempre é aceita). As operações de escrita usam um mecanismo de *retry* que reexecuta as validações de DTO e de IDs em caso de conflito transacional.

#### Operações de ciclo de vida (transições e atualizações)

##### 1. Abrir nova OS — `POST /` (permissões: SO_UCo, SO_CUC)

- **Inputs:** dados iniciais, **todos opcionais** — `clientId`, `userId`, `objectCategory` (0–7), `objectModel`, `problemDescription`, `objectSerialNumber`, `objectAcessories`.

- **Validações:** validação do DTO (tamanhos máximos); IDs de cliente e usuário, se informados, devem existir e estar ativos; cliente e técnico **não podem ser a mesma pessoa**; se houver técnico, ele precisa ter permissão para ser técnico de OS (`SO_CUC` ou `ALL`).

- **Criação em memória:** monta-se uma nova OS na situação **OPEN**, com `isActive = true`, `hasGuaranteeValue = false`, categoria `UNDEFINED` quando não informada, e código sequencial gerado pelo sistema. Os valores monetários são calculados (todos zerados nesse momento).

- **Retorno:** representação completa da OS criada (`Find`), com status **201 Created**.

##### 2. Atualizar dados de abertura — `PUT /open/{id}` (permissões: SO_UCo, SO_CUC)

- **Inputs:** mesmos campos opcionais da abertura + o ID da OS.

- **Validações:** a OS deve estar na situação **OPEN**; cliente e técnico não podem ser a mesma pessoa; técnico informado precisa ter permissão. Informar `clientId`/`userId` em branco **desvincula** o respectivo cliente/técnico.

- **Criação em memória:** atualiza os dados de identificação do objeto e os vínculos de cliente/técnico.

- **Retorno:** OS atualizada (`Find`), status **200**.

##### 3. Colocar em orçamento — `PATCH /budget/{id}` (permissões: SO_CUC)

- **Inputs:** apenas o ID da OS.

- **Validações:** a OS deve estar em **OPEN**; cliente **e** técnico são **obrigatórios**; não podem ser a mesma pessoa; técnico precisa de permissão; o operador autenticado deve ser o próprio técnico responsável, gerente ou administrador; a categoria do objeto **não pode ser** `UNDEFINED`; modelo do objeto e descrição do problema **não podem estar vazios**.

- **Criação em memória:** muda a situação para **IN_BUDGET** e grava `budgetDate`.

- **Retorno:** OS atualizada (`Find`), status **200**.

##### 4. Registrar orçamento técnico — `PUT /budget/{id}` (permissões: SO_CUC)

- **Inputs:** ID da OS + dados do orçamento: `userId` (obrigatório), categoria/modelo/série/acessórios/descrição do problema do objeto (obrigatórios), observações interna e externa (obrigatórias, podem ser vazias), listas opcionais de `usedProducts` (peças), `services`, IDs de desconto (`extraDiscountId`, `productDiscountIds`, `serviceDiscountIds`), flag `hasGuaranteeValue` e lista opcional de `payments` (de garantia).

- **Validações:**

	- A OS deve estar em **IN_BUDGET**; operador deve ser o técnico/gerente/admin; cliente e técnico válidos e distintos.
	- **Troca de técnico:** se o `userId` informado difere do técnico atual, somente gerentes/admin podem efetuá-la.
	- Lista de serviços validada; não pode haver serviços de categoria repetida.
	- Descontos de produto devem corresponder a produtos presentes na OS; descontos de serviço devem corresponder a categorias de serviço presentes e não podem ser repetidos.
	- **Pagamentos só são permitidos no orçamento se `hasGuaranteeValue = true`.**
	- O pagamento de garantia, quando exigido, deve corresponder **exatamente a 50%** do valor após descontos (nem mais, nem menos).
	- A soma dos pagamentos não pode exceder o valor a receber.

- **Criação/alteração em memória:** resolve produtos e reconcilia os itens da OS; atualiza dados do objeto e observações; associa descontos e a flag de garantia; reconcilia/atualiza pagamentos de garantia; recalcula todos os valores. O desconto extra é marcado como **usado** se houver garantia, ou **não usado** caso contrário.

- **Retorno:** OS com orçamento registrado (`Find`), status **200**.

##### 5. Iniciar manutenção — `PATCH /maintenance/{id}` (permissões: SO_CUC)

- **Inputs:** apenas o ID da OS.

- **Validações:** a OS deve estar em **IN_BUDGET** ou **DISPATCH**; deve haver **pelo menos um serviço**; operador deve ser técnico/gerente/admin; consistência da garantia (se `hasGuaranteeValue`, o pagamento de garantia de 50% deve estar presente; se não, não pode haver pagamentos vinculados).

- **Efeitos colaterais:** quando a transição vem de **IN_BUDGET**, dá **baixa no estoque** de cada produto utilizado e, após salvar, dispara a verificação de reposição automática (que pode gerar pedidos de compra) para cada produto.

- **Criação em memória:** muda a situação para **IN_PROGRESS** e grava `maintenanceDate`.

- **Retorno:** OS atualizada (`Find`), status **200**.

##### 6. Atualizar execução da manutenção — `PUT /maintenance/{id}` (permissões: SO_CUC)

- **Inputs:** ID da OS + `userId` (obrigatório), `problemDescription` (obrigatório), `objectAcessories`, observações interna/externa, `usedProducts` e `services` (**pelo menos um serviço obrigatório**).

- **Validações:** a OS deve estar em **IN_PROGRESS**; operador deve ser técnico/gerente/admin; cliente e técnico válidos e distintos; troca de técnico restrita a gerentes/admin; pelo menos um serviço; descrição do problema não vazia; sem serviços repetidos.

- **Criação/alteração em memória:** reconcilia itens e ajusta estoque conforme as diferenças; reconcilia serviços; atualiza descrições/observações; recalcula valores.

- **Retorno:** OS atualizada (`Find`), status **200**.

##### 7. Despachar (aguardar retirada) — `PATCH /dispatch/{id}` (permissões: SO_FUd)

- **Inputs:** apenas o ID da OS.

- **Validações:** a OS deve estar em **IN_PROGRESS**; operador deve ser técnico/gerente/admin.

- **Criação em memória:** muda a situação para **DISPATCH** e grava `dispatchDate`.

- **Efeito colateral:** agenda o envio de uma **notificação por e-mail ao cliente** informando que o equipamento está disponível para retirada. O e-mail é disparado somente após a confirmação (commit) da transação e apenas quando o cliente possui e-mail cadastrado.

- **Retorno:** OS atualizada (`Find`), status **200**.

##### 8. Registrar pagamentos (quitação) — `PUT /dispatch/{id}` (permissões: SO_FUd)

- **Inputs:** ID da OS + lista de `payments` (**pelo menos um pagamento obrigatório**).

- **Validações:** a OS deve estar em **DISPATCH**; a soma dos pagamentos não pode exceder o valor a receber.

- **Criação/alteração em memória:** associa os pagamentos à OS (aplicando configuração de taxas); se houver desconto extra, marca-o como usado; recalcula valores recebido/a receber.

- **Retorno:** OS atualizada (`Find`), status **200**.

##### 9. Finalizar OS — `PATCH /finish/{id}` (permissões: SO_FUd)

- **Inputs:** apenas o ID da OS.

- **Validações:** a OS deve estar em **DISPATCH**; o **valor a receber deve ser zero** (totalmente quitada); a soma dos pagamentos não pode exceder o valor devido.

- **Criação em memória:** muda a situação para **FINISHED** e grava `finishDate`.

- **Retorno:** OS finalizada (`Find`), status **200**.

##### 10. Cancelar OS — `PATCH /cancel/{id}` (permissões: SO_CUC)

- **Inputs:** apenas o ID da OS.

- **Validações:** a operação é **inválida** se a OS já estiver **FINISHED**, **CANCELED** ou em **DISPATCH**.

- **Comportamento condicional:**

- Se a OS está em **OPEN** e **sem descrição de problema**, ela é considerada um rascunho e é **excluída fisicamente** do banco (o DTO é capturado antes da exclusão para o retorno).

- Se está em **OPEN** com descrição preenchida, é apenas marcada como cancelada.

- Se há **pagamento de garantia** e valor após descontos positivo, gera-se automaticamente um **desconto de cancelamento** no valor da base, registrando o crédito/abatimento e recalculando os valores.

- **Criação em memória:** muda a situação para **CANCELED**, marca `isActive = false` e grava `cancelDate` (exceto no caso de exclusão física).

- **Retorno:** OS cancelada (`Find`), status **200**.

#### Operações de consulta (somente leitura)

Todas exigem permissão de leitura (**SO_R** ou `ALL`), salvo indicação contrária, e retornam, por padrão, paginadas e ordenadas por `code` em ordem decrescente (página 0, tamanho 20).

##### 11. Listar todas as OS ativas — `GET /`

- **Inputs:** parâmetros de paginação.

- **Retorno:** página de resumos (`FindAll`) das OS ativas — id, código, situação, nome e telefone do cliente, nome do técnico, modelo do objeto, data de criação e valor a receber.

##### 12. Consultar OS por ID — `GET /{id}`

- **Inputs:** ID da OS.

- **Validações:** ID obrigatório; a OS deve existir e estar ativa.

- **Retorno:** representação completa (`Find`).

##### 13. Listar por situação — `GET /situation/{code}`

- **Inputs:** código da situação (1=OPEN, 2=IN_PROGRESS, 3=IN_BUDGET, 4=FINISHED, 5=DISPATCH, 6=CANCELED) + paginação.

- **Validações:** o código deve corresponder a uma situação válida.

- **Retorno:** página de resumos (`FindAll`) das OS ativas naquela situação.

##### 14. Listar por técnico — `GET /user/{userId}`

- **Inputs:** ID do usuário/técnico + paginação.

- **Validações:** ID obrigatório.

- **Retorno:** página de resumos (`FindAll`) das OS ativas vinculadas ao técnico.

##### 15. Listar as OS do usuário autenticado — `GET /me`

- **Inputs:** apenas paginação; o técnico é inferido do contexto de segurança.

- **Validações:** deve haver um usuário autenticado identificável.

- **Retorno:** página de resumos (`FindAll`) das OS do próprio usuário.

##### 16. Pesquisar por atributos — `GET /search`

- **Inputs:** filtros opcionais e combináveis — `code`, `clientName`, `clientPhone`, `userName`, `objectModel` + paginação. Filtros em branco são ignorados.

- **Validações:** nenhuma obrigatória; os filtros textuais aplicam busca parcial (contém, sem distinção de maiúsculas/minúsculas).

- **Retorno:** página de resumos (`FindAll`) das OS ativas que atendem aos filtros.

##### 17. Estatísticas gerais — `GET /stats`

- **Inputs:** nenhum.

- **Retorno:** objeto de estatísticas (`Stats`) com as contagens de OS ativas por situação (OPEN, IN_BUDGET, IN_PROGRESS, DISPATCH) e o total geral a receber.

##### 18. Listar OS inativas (canceladas) — `GET /inactive` (permissões: ADMIN)

- **Inputs:** paginação.

- **Retorno:** página de resumos (`FindAll`) das OS inativas.

##### 19. Detalhar OS inativa — `GET /inactive/{id}` (permissões: ADMIN)

- **Inputs:** ID da OS.

- **Validações:** ID obrigatório; a OS deve existir e estar inativa.

- **Retorno:** representação completa (`Find`) da OS inativa.

### Regras transversais relevantes

- **Recálculo automático de valores:** sempre que a OS é persistida ou atualizada, ela recalcula custo de produtos, custo de mão de obra, total, valor após descontos, recebido e a receber. Os descontos são aplicados em cascata (produto → serviço → extra → cancelamento) e cada desconto é limitado ao valor ainda disponível (não há valor negativo). O valor a receber nunca é negativo.

- **Desnormalização de nomes:** `clientName` e `userName` são copiados dos cadastros relacionados a cada persistência/atualização, agilizando listagens e pesquisas.

- **Autoria e auditoria:** criador e atualizador são registrados automaticamente a partir do usuário autenticado, e o histórico de alterações da OS é auditado.

- **Controle de acesso por situação e por responsável:** além das permissões de endpoint, várias operações exigem que o operador seja o técnico responsável pela OS (ou gerente/administrador), e a troca do técnico responsável após o orçamento é restrita a gerentes/admin.


---

## Pedidos 

### Atributos

O registro principal do contexto é o **Pedido (`Order`)**, que representa um pedido de compra. Ele herda atributos comuns de auditoria/identidade de `GenericModel` e adiciona seus próprios campos de negócio.

**Próprios do Pedido:**

- [Opcional, auditado] 
  **Fornecedor (`supplier`)** — referência ao fornecedor do pedido. Pode ser nulo em pedidos Abertos e em pedidos automáticos "órfãos".
- [Obrigatório, tamanho máximo: 16 caracteres, armazenado como texto, auditado] 
  **Situação (`situation`)** — estado do ciclo de vida (`OPEN`, `REALIZED`, `DELIVERED`, `CANCELED`). Padrão na criação: `OPEN`.
- [Obrigatório, tamanho máximo: 16 caracteres, armazenado como texto, auditado] 
  **Tipo (`type`)** — origem do pedido (`MANUAL` ou `AUTOMATIC`). Padrão: `MANUAL`.
- [Obrigatório (lista, pode iniciar vazia em memória), cascata total, remoção órfã, auditado] 
  **Itens (`items`)** — itens pedidos (produtos e quantidades).
- [Obrigatório (lista, pode iniciar vazia), cascata total, remoção órfã, auditado] 
  **Itens entregues (`deliveredItems`)** — registros do que foi efetivamente recebido.
- [Obrigatório, precisão 12 / escala 2, derivado, auditado] 
  **Custo dos produtos (`productsCost`)** — soma dos subtotais dos itens; calculado pelo sistema, não informado pelo usuário.
- [Obrigatório, precisão 12 / escala 2, padrão zero, auditado] 
  **Custo extra (`extraCost`)** — frete, taxas e demais acréscimos; nulo é normalizado para zero.
- [Obrigatório, precisão 12 / escala 2, derivado, auditado] 
  **Custo total (`totalCost`)** — `productsCost + extraCost`; calculado pelo sistema.
- [Opcional, auditado] 
  **Data prevista de entrega (`expectedDeliveryDate`)** — não pode ser anterior à data de criação do pedido.
- [Opcional, auditado] 
  **Data de entrega (`deliveryDate`)** — preenchida automaticamente quando o pedido é marcado como Entregue.

**Item do Pedido (`OrderItem`) — tabela `order_items`:**

- [Obrigatório, gerado pelo sistema (UUID), auditado] 
  **ID**.
- [Obrigatório, auditado] 
  **Produto (`product`)** — referência ao produto pedido.
- [Obrigatório, precisão 19 / escala 4, não negativo, auditado] 
  **Quantidade (`quantity`)** — deve ser compatível com a unidade de medida do produto (ver validações).
- [Obrigatório, precisão 12 / escala 2, padrão zero, auditado] 
  **Custo unitário (`unitCost`)**.
- [Obrigatório, precisão 12 / escala 2, derivado, auditado] 
  **Subtotal (`subtotal`)** — `unitCost × quantity`.
- [Obrigatório, tamanho máximo: 70, snapshot do produto, auditado] 
  **Nome do produto (`productName`)**.
- [Obrigatório, tamanho máximo: 50, snapshot do produto, auditado] 
  **Marca do produto (`productBrand`)**.
- [Obrigatório, snapshot do produto, auditado] 
  **Código do produto (`productCode`)**.

Os campos de nome/marca/código são "congelados" (snapshot) a partir do produto no momento da persistência, preservando o histórico mesmo que o produto mude depois.

**Item Entregue (`OrderDeliveredItem`) — tabela `order_delivered_items`:**

Possui os mesmos atributos de `OrderItem` (ID, produto, quantidade, custo unitário, subtotal e snapshots de nome/marca/código), acrescido de:

- [Opcional, tamanho máximo: 255, auditado] 
  **Justificativa (`justification`)** — obrigatória apenas quando a quantidade entregue diverge da pedida (regra aplicada na validação).

### Visão geral

O **Pedido (`Order`)** é o registro central do contexto de Pedidos e representa um **pedido de compra** dirigido a um fornecedor, dentro do fluxo de reposição/aquisição de produtos do sistema.

Sua responsabilidade é **governar todo o ciclo de vida de uma compra**, desde a abertura até a entrega ou cancelamento, mantendo a integridade dos custos, a rastreabilidade (auditoria via Envers e snapshots de produto) e a consistência entre o que foi pedido e o que foi recebido.

O pedido transita por quatro situações, em uma máquina de estados bem definida:

- **Aberto (`OPEN`)** — rascunho editável; itens, fornecedor, custo extra e data prevista podem ser ajustados livremente.
- **Realizado (`REALIZED`)** — pedido confirmado/enviado ao fornecedor; passa a aceitar o preenchimento dos itens entregues.
- **Entregue (`DELIVERED`)** — pedido recebido; **dispara o incremento de estoque** dos produtos e torna-se imutável.
- **Cancelado (`CANCELED`)** — pedido encerrado sem efeito; também imutável.

No sistema em geral, o Pedido é o ponto de integração entre três outros contextos:

- **Produtos** — cada item referencia um produto; a entrega alimenta o **estoque** do produto, e o estoque mínimo/abaixo do padrão é o gatilho dos **pedidos automáticos**.
- **Fornecedores** — o pedido se associa a um fornecedor, e há validação de consistência (todos os produtos do pedido devem estar associados ao fornecedor escolhido).
- **Relatórios** — fornece dados de movimentação diária e o último custo unitário entregue de um produto.

Por meio do Pedido é possível: registrar compras manuais, deixar o sistema gerar compras automaticamente quando o estoque baixa, controlar custos (produtos + extras), comparar o pedido com a entrega real (com justificativas para divergências), repor estoque na entrega e obter visões gerenciais (estatísticas, divergências, pesquisa e listagens filtradas).

### Funcionalidades

Todas as operações são expostas pelo `OrderController` sob o prefixo `/vollachia/orders`, são assíncronas (`CompletableFuture`) e protegidas por autorização. As operações de escrita passam por um `RetryHandler` (re-tentativa em caso de conflito de concorrência) e por validação de DTO antes de chegarem ao serviço de domínio.

#### 1. Criar pedido manual

- **Endpoint / autorização:** `POST /` — perfis `ORDER_C` ou `ALL`.
- **Inputs:** lista de itens (cada um com `productId`, `quantity` e `unitCost` opcional), `extraCost` opcional e `expectedDeliveryDate` opcional.
- **Validações:**
    - Pelo menos um item; cada `productId` com 36 caracteres; quantidade entre `0.0001` e o limite (13 inteiros / 4 decimais); custo extra e unitário não negativos.
    - Não pode haver `productId` duplicado entre os itens.
    - Todos os produtos devem existir e estar ativos (senão, "produto não encontrado ou inativo").
    - Cada produto deve estar ativo e ter fornecedor associado (criação manual sem fornecedor não é permitida); produto sem estoque exige fornecedor.
    - Data prevista não pode ser anterior à data atual.
- **Criação em memória:** monta os itens (com snapshot de produto e subtotal calculado) e um novo pedido `MANUAL`, situação `OPEN`, ativo, com código sequencial e custos recalculados. Persiste em transação própria (`REQUIRES_NEW`).
- **Retorno:** `OrderDTO.Find` (detalhamento completo), HTTP **201**.

#### 2. Listar pedidos ativos

- **Endpoint / autorização:** `GET /` — `ORDER_R` ou `ALL`.
- **Inputs:** paginação (padrão: página 0, 20 itens, ordenado por `code` desc).
- **Validações:** nenhuma específica além da paginação.
- **Retorno:** página de `OrderDTO.FindAll` (resumo: id, código, data, situação, tipo, nome do fornecedor, custo total e contagem de itens), obtida via projeção otimizada.

#### 3. Consultar pedido

- **Endpoint / autorização:** `GET /{id}` — `ORDER_R` ou `ALL`.
- **Inputs:** ID do pedido.
- **Validações:** ID obrigatório; pedido deve existir e estar ativo (senão `EntityNotFoundException`).
- **Retorno:** `OrderDTO.Find` completo, incluindo itens e itens entregues (busca com _fetch join_ de itens e produtos).

#### 4. Atualizar pedido aberto

- **Endpoint / autorização:** `PUT /{id}` — `ORDER_C` ou `ALL`.
- **Inputs:** nova lista de itens (`ItemUpdateOpen`, cada um com `orderItemId` opcional, `productId`, `quantity` e `unitCost`), `supplierId` opcional, `extraCost` e `expectedDeliveryDate` opcionais.
- **Validações:**
    - Pedido deve estar mutável e na situação **Aberto**.
    - Fornecedor, quando informado, deve existir e não estar inativo; informar string vazia remove o fornecedor.
    - IDs de produto únicos; todos os produtos resolvidos e ativos.
    - Data prevista não anterior à criação.
- **Criação/alteração em memória — reconciliação de itens:**
    - Itens cujo `orderItemId` corresponde a um item atual são **preservados** (mesmo ID); os demais itens atuais são **removidos**.
    - Itens existentes só sofrem `UPDATE` quando há mudança real de produto, quantidade ou custo (evita revisões de auditoria desnecessárias).
    - Itens novos são criados; ao final, custos são recalculados.
- **Retorno:** `OrderDTO.Find` atualizado, HTTP **200**.

#### 5. Marcar como realizado

- **Endpoint / autorização:** `PATCH /realize/{id}` — `ORDER_RDC` ou `ALL`.
- **Inputs:** ID do pedido.
- **Validações:** pedido mutável e **Aberto**; fornecedor obrigatório; ao menos um item; cada item com quantidade ≥ 1 e custo unitário > 0; todos os produtos associados ao fornecedor do pedido (consistência).
- **Ação em memória:** recalcula valores e transita a situação para `REALIZED`.
- **Retorno:** `OrderDTO.Find`, HTTP **200**.

#### 6. Atualizar itens entregues (pedido realizado)

- **Endpoint / autorização:** `PUT /realized/{id}` — `ORDER_RDC` ou `ALL`.
- **Inputs:** lista de itens entregues (`DeliveredItemRegister`: `orderItemId`, `quantity` ≥ 0, `justification` opcional ≤ 255).
- **Validações:** pedido mutável e **Realizado**; lista não vazia; o conjunto de `orderItemId` deve **cobrir exatamente** os itens do pedido (sem itens estranhos nem faltantes); quantidade não negativa; **justificativa obrigatória quando a quantidade entregue diverge da pedida** (inclusive zero).
- **Criação/alteração em memória:** substitui/reconcilia os itens entregues indexados por produto — reaproveita linhas existentes (só altera quando há mudança real de quantidade ou justificativa) e cria as ausentes, herdando produto, custo unitário e snapshots do `OrderItem` correspondente. **Não finaliza** o pedido.
- **Retorno:** `OrderDTO.Find`, HTTP **200**.

#### 7. Marcar como entregue

- **Endpoint / autorização:** `PATCH /deliver/{id}` — `ORDER_RDC` ou `ALL`.
- **Inputs:** ID do pedido.
- **Validações:** pedido mutável e **Realizado**; itens entregues já preenchidos; quantidade de itens entregues igual à de itens pedidos; correspondência exata de produtos; justificativa presente onde houver divergência.
- **Ação em memória / efeito colateral:** para cada item entregue com quantidade > 0, **incrementa o estoque** do produto; transita para `DELIVERED`, registra a data de entrega e torna o pedido imutável.
- **Retorno:** `OrderDTO.Find`, HTTP **200**.

#### 8. Cancelar pedido

- **Endpoint / autorização:** `PATCH /cancel/{id}` — `ORDER_RDC` ou `ALL`.
- **Inputs:** ID do pedido.
- **Validações:** só é permitido cancelar nos estados **Aberto** ou **Realizado**.
- **Comportamento:**
    - Pedido **Aberto** → **exclusão física** do registro (o DTO é capturado antes da remoção para retorno).
    - Pedido **Realizado** → marcado como `CANCELED` e `isActive = false` (soft delete), permanecendo no histórico.
- **Retorno:** `OrderDTO.Find` do pedido cancelado/excluído, HTTP **200**.

#### 9. Listar por situação

- **Endpoint / autorização:** `GET /situation/{code}` — `ORDER_R` ou `ALL`.
- **Inputs:** código da situação (1=OPEN, 2=REALIZED, 3=DELIVERED, 4=CANCELED) e paginação.
- **Validações:** código inválido gera erro ("código inválido para situação de pedido").
- **Retorno:** página de `OrderDTO.FindAll`.

#### 10. Listar por fornecedor

- **Endpoint / autorização:** `GET /supplier/{supplierId}` — `ORDER_R` ou `ALL`.
- **Inputs:** ID do fornecedor e paginação.
- **Validações:** ID obrigatório.
- **Retorno:** página de `OrderDTO.FindAll` dos pedidos ativos do fornecedor.

#### 11. Pesquisar por atributos

- **Endpoint / autorização:** `GET /search` — `ORDER_R` ou `ALL`.
- **Inputs:** termo de busca (`term`, opcional, padrão vazio) e paginação.
- **Validações:** termo nulo é tratado como vazio (retorna tudo).
- **Comportamento:** busca, sem distinção de maiúsculas, por nome/marca/código de produto dos itens, nome do fornecedor ou código do pedido.
- **Retorno:** página de `OrderDTO.FindAll`.

#### 12. Listar pedidos com justificativas

- **Endpoint / autorização:** `GET /justifications` — `ORDER_R` ou `ALL`.
- **Inputs:** paginação.
- **Comportamento:** retorna apenas pedidos cujos itens entregues possuem justificativa preenchida (entregas divergentes).
- **Retorno:** página de `OrderDTO.FindAll`.

#### 13. Estatísticas gerais

- **Endpoint / autorização:** `GET /stats` — `ORDER_R` ou `ALL`.
- **Comportamento:** agrega contagens por situação (aberto, realizado, entregue, cancelado) e o custo total dos pedidos entregues; valores nulos são normalizados para zero.
- **Retorno:** `OrderDTO.Stats`.

#### 15. Pedido automático (interno, sem endpoint próprio)

- **Disparo:** método assíncrono `triggerForProduct(product)` do `OrderAutomaticService`, acionado a partir do contexto de Produtos quando o estoque é alterado, em transação própria.
- **Validações/condições de elegibilidade:** produto ativo; estoque mínimo definido e maior que zero; estoque atual abaixo do mínimo; não existir já um pedido **Aberto ou Realizado** contendo o produto.
- **Cálculo de quantidade:** `defaultStock − stockQuantity` (zero se o estoque padrão for zero ou se o resultado for negativo).
- **Criação em memória (decisão por fornecedor):**
    - Produto com **exatamente um** fornecedor e **com pedido Aberto** desse fornecedor → **acrescenta o item** ao pedido existente (se ainda não contiver o produto) e recalcula valores.
    - Produto com um fornecedor **sem** pedido Aberto → cria novo pedido `AUTOMATIC` para esse fornecedor.
    - Produto com **nenhum ou múltiplos** fornecedores → cria pedido `AUTOMATIC` **órfão** (sem fornecedor), para posterior atribuição manual.
    - Os itens automáticos nascem com custo unitário zero (a ser preenchido antes de Realizar).
- **Retorno:** `CompletableFuture<Void>` (operação de background; falhas são encapsuladas no future).


---

## Pagamentos

### Atributos

O registro principal do contexto é o **Pagamento (`Payment`)**, uma superclasse abstrata que padroniza todo registro de pagamento do sistema. Ela não é instanciada diretamente: é materializada por **`SalePayment`** (pagamento de venda) e **`ServiceOrderPayment`** (pagamento de ordem de serviço). Há ainda a **Configuração de Taxa (`PaymentFeeConfig`)**, entidade de apoio que define a taxa percentual de cada método de pagamento.

**Pagamento base (`Payment`) — superclasse mapeada (`@MappedSuperclass`):**

- [Obrigatório, gerado pelo sistema (UUID), chave primária, auditado] 
  **ID** — gerado na persistência.
- [Obrigatório, precisão 12 / escala 2, padrão zero, auditado] 
  **Valor (`value`)** — valor total do pagamento; formatado/validado monetariamente no setter.
- [Obrigatório, padrão 1, auditado] 
  **Parcelas (`installments`)** — número de parcelas; só pode ser maior que 1 para cartão de crédito.
- [Obrigatório, tamanho máximo: 11, armazenado como texto, auditado] 
  **Método (`method`)** — forma de pagamento (`PIX`, `CREDIT_CARD`, `DEBIT_CARD`, `CASH`).
- [Obrigatório, precisão 5 / escala 2, padrão zero, snapshot, auditado] 
  **Percentual de taxa (`feePercentage`)** — cópia congelada da taxa do método no momento da criação/associação do pagamento.
- [Obrigatório, não atualizável, auditado] 
  **Data/hora (`dateTime`)** — momento de realização do pagamento, preenchido automaticamente na persistência.

Observação: diferentemente do padrão `GenericModel` dos outros contextos, `Payment` **não** possui `code`, `version`, `isActive`, `creatorId`/`updaterId` nem `creationDate`/`updateDate` separados — sua única marcação temporal é o `dateTime`.

**Pagamento de Venda (`SalePayment`) — tabela `sale_payments`:**

- Não adiciona atributos próprios: herda integralmente os campos de `Payment`. Existe como entidade concreta para ser persistida como parte do agregado **Venda (`Sale`)**.

**Pagamento de Ordem de Serviço (`ServiceOrderPayment`) — tabela `service_order_payments`:**

Herda todos os campos de `Payment` e acrescenta:

- [Obrigatório, tamanho máximo: 8, armazenado como texto, não atualizável, somente leitura, auditado] 
  **Tipo de pagamento (`paymentType`)** — `NORMAL` ou `WARRANTY` (garantia). Definido automaticamente conforme a situação da O.S. e imutável após a criação (não possui setter público).

**Configuração de Taxa (`PaymentFeeConfig`) — tabela `payment_fee_configs`:**

Estende `GenericModel` (portanto possui ID, código, versão, datas, criador/atualizador e `isActive`), acrescentando:

- [Obrigatório, único, tamanho máximo: 11, armazenado como texto] 
  **Método (`method`)** — método de pagamento ao qual a taxa se aplica; **único** (uma configuração por método).
- [Obrigatório, precisão 5 / escala 2, padrão zero] 
  **Percentual de taxa (`feePercentage`)** — taxa percentual cobrada para o método.

### Visão geral

O **Pagamento (`Payment`)** é o registro central do contexto e representa **como uma transação financeira foi quitada** dentro do sistema — o valor, o método, o número de parcelas e a taxa aplicada. Por ser uma superclasse abstrata, sua responsabilidade é **padronizar as regras de pagamento** que valem para qualquer origem, garantindo que toda forma de pagamento — seja de uma venda, seja de uma ordem de serviço — obedeça às mesmas restrições de valor, parcelamento e coerência de método.

Os pagamentos **não têm ciclo de vida independente nem endpoints próprios**: eles existem sempre como parte de um agregado maior. `SalePayment` é gerenciado dentro do contexto de **Vendas** e `ServiceOrderPayment` dentro do contexto de **Ordens de Serviço**. São esses contextos que criam, reconciliam e persistem os pagamentos (via cascata), enquanto o contexto de Pagamentos fornece as **entidades, as regras de domínio e os utilitários de mapeamento/reconciliação** reaproveitados por ambos.

A finalidade prática do contexto é tripla:

- **Registrar e validar pagamentos** — assegurar que valor e parcelamento sejam coerentes (ex.: parcelamento só em cartão de crédito) e calcular o valor de cada parcela.
- **Aplicar taxas por método** — por meio do `PaymentFeeConfig`, manter uma tabela global de taxas (uma por método) que é consultada no momento em que o pagamento é criado e **congelada** no próprio pagamento (`feePercentage`), preservando o valor histórico mesmo que a taxa mude depois.
- **Diferenciar a natureza do pagamento de O.S.** — distinguir pagamentos normais de pagamentos em garantia (`paymentType`), conforme a situação da ordem de serviço.

Por meio desses registros, o sistema consegue compor o total financeiro de vendas e ordens de serviço, refletir custos de taxa por método e dar suporte a relatórios e conciliações financeiras.

### Funcionalidades

Como o pagamento é uma entidade de agregado, seu comportamento se manifesta por _callbacks_ de ciclo de vida, métodos de domínio e utilitários de mapeamento/reconciliação invocados pelos contextos de Vendas e Ordens de Serviço. Apenas a **Configuração de Taxa** possui endpoints HTTP próprios, sob `/vollachia/payments/fees`.

#### Regras de domínio do Pagamento

**1. Persistência do pagamento (callback de criação)**

- **Disparo:** automaticamente antes da inserção (`@PrePersist`).
- **Criação em memória:** gera o ID (UUID) e grava a data/hora atual em `dateTime`.
- **Validações:** coerência entre método e parcelas (ver funcionalidade 3).
- **Retorno:** nenhum.

**2. Atualização do pagamento (callback de atualização)**

- **Disparo:** automaticamente antes de um update (`@PreUpdate`).
- **Validações:** revalida a coerência entre método e parcelas.
- **Retorno:** nenhum.

**3. Validar coerência de método (`validateMethodCompatibility`)**

- **Validações:** se o método **não** for cartão de crédito e o número de parcelas for diferente de 1, lança erro ("método de pagamento não é coerente com o número de parcelas"). Ou seja, parcelamento só é permitido em `CREDIT_CARD`.
- **Retorno:** nenhum (lança exceção quando incoerente).

**4. Definir valor (`setValue`)**

- **Inputs:** valor do pagamento.
- **Validações:** formatação/validação monetária via `MonetaryFormatter` (precisão/escala e regras monetárias).
- **Alteração em memória:** grava o valor formatado.
- **Retorno:** nenhum.

**5. Calcular valor da parcela (`getInstallmentAmount`)**

- **Inputs:** os valores atuais de `value` e `installments`.
- **Cálculo:** divide o valor pelo número de parcelas, **arredondando para cima** (`CEILING`), e valida o resultado monetariamente.
- **Retorno:** valor de cada parcela (`BigDecimal`). Usado na montagem dos DTOs de consulta.

#### Mapeamento e reconciliação (utilitários usados por Vendas e O.S.)

**6. Reconciliar pagamentos de uma venda (`SalePaymentMapper.reconcilePayments`)**

- **Inputs:** lista atual de `SalePayment`, lista de pagamentos informados (DTOs) e o serviço de taxas.
- **Comportamento em memória:** preserva os pagamentos cujo `id` foi informado (mantém o registro original), remove os que não vieram na lista e, para cada novo (sem `id`), consulta a taxa do método e cria a entidade já com `feePercentage` congelado.
- **Retorno:** nenhum (altera a lista recebida por referência).

**7. Associar pagamentos a uma O.S. (`ServiceOrderPaymentMapper.associatePaymentsWithServiceOrder`)**

- **Inputs:** a ordem de serviço, a lista de pagamentos informados e o serviço de taxas.
- **Comportamento em memória:** inicializa a lista de pagamentos se necessário; mantém os pagamentos com `id` informado, remove os ausentes; para cada item, consulta a taxa do método e então: cria novo pagamento (sem `id`) com o `paymentType` derivado da situação da O.S., ou atualiza o existente (com `id`).
- **Retorno:** nenhum (altera o agregado da O.S.).

**8. Criar entidade de pagamento de O.S. (`ServiceOrderPaymentMapper.dtoToEntity`)**

- **Inputs:** DTO de pagamento, situação da O.S. e percentual de taxa.
- **Regra de tipo:** se a situação for **DISPATCH**, o tipo é `NORMAL`; caso contrário, `WARRANTY` (garantia).
- **Criação em memória:** monta o `ServiceOrderPayment` com valor formatado, método, parcelas, tipo e taxa congelada.
- **Retorno:** a entidade `ServiceOrderPayment`.

**9. Atualizar pagamento de O.S. (`ServiceOrderPaymentMapper.entityUpdate`)**

- **Inputs:** pagamento existente, DTO e percentual de taxa.
- **Comportamento:** atualiza parcelas, valor e método; o `feePercentage` só é re-congelado **se o método mudou** (mantém a taxa histórica quando o método permanece).
- **Retorno:** o pagamento atualizado. (O `paymentType` nunca é alterado nesta operação, por ser imutável.)

#### Configuração de Taxa (`PaymentFeeConfig`) — com endpoints próprios

**10. Definir/atualizar taxa de um método**

- **Endpoint / autorização:** `PATCH /vollachia/payments/fees` — restrito ao perfil `ADMIN`.
- **Inputs:** código do método (1–4) e percentual de taxa (entre 0,00% e 100,00%).
- **Validações:** DTO validado (método obrigatório no intervalo 1–4; percentual não nulo, não negativo, até 100,00%); código de método convertido para o enum (código inválido gera erro).
- **Comportamento em memória:** se já existe configuração para o método, atualiza o percentual; senão, cria uma nova configuração ativa com código sequencial (`maior código + 1`). Executado em transação própria (`REQUIRES_NEW`) com re-tentativa em conflito.
- **Retorno:** vazio — HTTP **204 No Content**.

**11. Listar taxas configuradas**

- **Endpoint / autorização:** `GET /vollachia/payments/fees` — basta estar autenticado.
- **Comportamento:** retorna todas as configurações de taxa existentes.
- **Retorno:** lista de `PaymentFeeConfigDTO.Find` (método + percentual), HTTP **200**.

**12. Consultar taxa por método (`getFeePercentageByMethod`) — interno**

- **Inputs:** o método de pagamento.
- **Comportamento:** retorna o percentual configurado para o método ou **zero** caso não haja configuração.
- **Uso:** invocado pelos mappers no momento de criar/associar pagamentos, para congelar a taxa no registro.
- **Retorno:** percentual (`BigDecimal`).


---

## Empresa

### Atributos

O registro principal do contexto é a **Empresa** (`Company`), entidade que representa a própria organização que **utiliza** o sistema (a empresa proprietária da instalação), e não um terceiro. É um **registro único** (singleton de negócio): existe, no máximo, uma empresa cadastrada. Diferentemente das entidades de domínio, a `Company` **não estende `GenericModel`** — possui modelo de atributos próprio e enxuto, sem versionamento, código sequencial, datas de criação/atualização, operadores ou flag de ativação, e **não é auditada** (não há anotação de auditoria).

**Atributos da Empresa:**

- [Obrigatório, chave primária] 
  **id** — identificador único (UUID), gerado na persistência.
    
- [Obrigatório, único, tamanho máximo: 100 caracteres] 
  **name** — nome ou razão social da empresa. É marcado como único no banco.
    
- [Obrigatório, tamanho máximo: 100 caracteres, formatado e validado] 
  **email** — e-mail de contato da empresa. Validado e formatado como e-mail.
    
- [Obrigatório, ao menos um item, coleção em tabela `company_phones`] 
  **phoneNumbers** — lista de telefones da empresa, cada um com **ddd** (enumeração) e **number** (formatado e validado).
    
- [Obrigatório, embarcado] 
  **address** — endereço da empresa, composto por CEP (formatado/validado), logradouro, número, complemento, bairro, cidade e estado (enumeração `AddressState`).
    
- [Obrigatório, tamanho: 14 dígitos, formatado e validado] 
  **cnpj** — CNPJ da empresa. Formatado (sem máscara) e validado com dígito verificador.

Observação: embora `contactInfo` apareça nos DTOs como um agrupador de e-mail + telefones, na entidade esses dados **não** são um objeto embarcado único — o e-mail é uma coluna direta e os telefones são uma coleção própria. O agrupamento `contactInfo` existe apenas na camada de DTO.

### Visão Geral

A **Empresa** tem a responsabilidade de armazenar, dentro do seu próprio contexto, os **dados cadastrais da organização que opera o sistema** — nome/razão social, CNPJ, contato (e-mail e telefones) e endereço. É um registro de **configuração institucional**, conceitualmente um _singleton_: o sistema trabalha com uma única empresa, e as operações de escrita são idempotentes nesse sentido — sempre criam o registro se ele ainda não existe, ou atualizam o existente.

Sua finalidade é fornecer a **identidade da empresa** para uso em todo o sistema: dados que tipicamente alimentam emissão de documentos, cabeçalhos de relatórios, comunicações (e-mails) e a identificação fiscal do estabelecimento. Por concentrar essas informações em um ponto único e editável, evita-se a dispersão de dados institucionais pelo código ou por configurações externas.

No sistema como um todo, o contexto é **periférico e de apoio**: não participa de fluxos transacionais (vendas, ordens, estoque) nem se relaciona com pessoas, clientes ou usuários. Ele apenas mantém e disponibiliza os dados da própria empresa. Por meio dele é possível: registrar/atualizar os dados institucionais (operação restrita ao Admin) e consultá-los (operação aberta a qualquer requisitante autenticado, sem restrição de permissão explícita).

### Funcionalidades

As operações são expostas pelo `CompanyController` sob o prefixo `/vollachia/company`, executadas de forma assíncrona (`CompletableFuture`). A operação de escrita passa por validação de DTO e pelo mecanismo de **retry** (`RetryHandler`).

#### 1. Cadastrar ou atualizar dados da empresa (`PUT /`)

- **Autorização:** `ADMIN` (restrito ao perfil Admin).
- **Input:** DTO `Register` — nome (obrigatório, até 100 caracteres), CNPJ (obrigatório, até 18 caracteres com máscara), informações de contato (e-mail e telefones, obrigatórias e validadas) e endereço (obrigatório e validado).
- **Validações:** validação de bean; formatação e validação de CNPJ (dígito verificador), e-mail, CEP e telefones; conversão de DDD e estado a partir de seus códigos.
- **Comportamento (upsert):** verifica se já existe alguma empresa cadastrada; se **existir**, atualiza o registro corrente com os dados do DTO; se **não existir**, cria um novo registro. Em ambos os casos persiste e retorna o resultado. Isso garante a unicidade lógica do registro.
- **Retorno:** DTO `Find` com os dados salvos (id, nome, CNPJ, contato e endereço). HTTP 200.

#### 2. Obter dados da empresa (`GET /`)

- **Autorização:** basta estar autenticado.
- **Comportamento:** recupera o primeiro (e único) registro de empresa cadastrado.
- **Validações/erros:** se não houver nenhuma empresa cadastrada, lança "Nenhum dado de empresa cadastrado".
- **Retorno:** DTO `Find` completo. HTTP 200 (ou 404 quando não há dados).


---

## Auditoria

A auditoria é feita com **Hibernate Envers**, o módulo de versionamento de entidades do Hibernate. Ele cria automaticamente uma "linha do tempo" de cada alteração nas entidades marcadas como auditáveis, sem código manual em cada operação de escrita.

### O que é auditado

A anotação `@Audited` está em `GenericModel`, a superclasse de todas as entidades. Como o Envers herda essa marcação, **toda entidade do domínio é auditada por padrão**.

Alguns campos são explicitamente **excluídos** da auditoria com `@NotAudited`:

- `version` (controle de lock otimista)
- `creationDate` e `updateDate` (datas técnicas)

Os campos `creatorId` e `updaterId` são preenchidos automaticamente nos callbacks `@PrePersist`/`@PreUpdate`, capturando o ID do usuário autenticado a partir do `SecurityContextHolder` (`GenericModel`). Ou seja, cada registro guarda **quem criou e quem alterou por último**.

### Como é armazenado

Para cada tabela auditada, o Envers mantém uma tabela espelho com sufixo `_aud`, mais uma tabela central `revinfo` que registra cada revisão (número + timestamp). Cada alteração gera uma revisão com um tipo:

- `ADD` (inserção)
- `MOD` (modificação)
- `DEL` (exclusão)

Configuração em `application.properties`: `hibernate.envers.cascade_delete_revision=true`.

### Leitura da auditoria (API REST)

O contexto de auditoria expõe **apenas leitura**, restrita a `ADMIN` ou `ALL` (`AuditAplicationService`). O `AuditController` oferece 3 endpoints sob `/vollachia/audit`:

|Endpoint|Função|
|---|---|
|`GET /{context}/{entityId}`|Lista paginada de revisões de uma entidade (ordenada por revisão DESC)|
|`GET /{context}/{entityId}/period`|Mesma lista, filtrada por `startDate`/`endDate`|
|`GET /{context}/{entityId}/revisions/{revisionNumber}`|**Snapshot completo** do estado da entidade naquela revisão|

O acesso é por **slug de contexto**, definido no enum `AuditableContext`. Embora todas as entidades sejam fisicamente auditadas, **só 10 contextos estão expostos para consulta**: `clients`, `service-discounts`, `users`, `suppliers`, `products`, `orders`, `extra-discounts`, `sales`, `service-orders`, `product-discounts`. Cada entrada do enum amarra o slug → classe da entidade → função que converte a entidade no DTO `Find` daquele contexto. _(Para expor um novo contexto, basta adicionar uma linha no enum.)_

O `AuditDomainService` encapsula o `AuditReader`/`AuditQuery` do Envers. Vale notar que o snapshot é montado **dentro da transação** (`getSnapshot`) justamente para evitar `LazyInitializationException` ao reconstruir associações `@OneToMany`/`@ManyToMany` auditadas.


---

## Relatórios

### Atributos

O contexto de Relatórios é, por natureza, **distinto dos demais**: ele **não possui um registro de domínio persistido** (não há entidade, tabela, repositório próprio nem auditoria). Seu "registro principal" é o **Relatório** enquanto **artefato gerado sob demanda** — um documento produzido em tempo de execução (em **PDF** ou em **JSON**) a partir da consulta e agregação de dados de outros contextos. Por isso, os "atributos" relevantes não são colunas de uma tabela, mas sim os **parâmetros de entrada** (requisições) e a **estrutura dos dados de saída**, modelados como _records_ no `ReportDTO`.

A única classe de domínio do contexto é o `PagingPageEvent`, um auxiliar de infraestrutura para numeração de páginas ("X / N") nos PDFs gerados — não um registro de negócio.

**Parâmetros de entrada (atributos das requisições):**

- [Obrigatório] 
  **startDate / endDate** — período do relatório (data inicial e final). Presente em quase todos os relatórios. Para relatórios analíticos, a inicial não pode ser posterior à final; para relatórios de ganhos de colaborador, o período deve ser **um mês civil completo**.
- [Obrigatório, em ganhos de colaborador] 
  **userId** — identificador do colaborador.
- [Obrigatório, em ganhos de colaborador] 
  **saleCommissionPercentage / serviceOrderCommissionPercentage** — percentuais de comissão sobre vendas e ordens de serviço (≥ 0).
- [Obrigatório, em notas/termo] 
  **serviceOrderId / saleId** — identificador da OS ou da venda para gerar nota/termo.

**Estrutura de saída (atributos dos dados retornados):** cada relatório tem seu próprio conjunto de _records_ — por exemplo, `ProductProfitRow` (código, nome, preço, quantidades vendida/usada em OS/total, estoque, faturamento), `ClientProfitRow` e `UserProfitRow` (código, nome, nº de vendas, nº de OS, faturamento), `SupplierRecurrenceRow` (código, nome, nº de pedidos, total gasto), além das estruturas compostas de movimentações diárias, ganhos de colaborador e das notas/termo (que agregam dados de empresa, identificação, itens, descontos, pagamentos e totais).

### Visão Geral

O contexto de **Relatórios** tem a responsabilidade de **produzir documentos gerenciais e operacionais** a partir dos dados já existentes nos demais contextos, sem manter estado próprio. É um contexto **somente leitura e de saída**: ele consulta (via projeções e repositórios de outros contextos), **agrega/calcula** e **formata** os resultados em dois formatos intercambiáveis — **PDF** (para impressão/download) e **JSON** (para consumo por telas/integrações). Para cada relatório existe um par de endpoints equivalentes (PDF e JSON) que compartilham a mesma lógica de dados.

Sua finalidade é dar **visão analítica e documental** do negócio, dividindo-se em três famílias: (1) **relatórios analíticos por período** — lucratividade de produtos, clientes e vendedores/técnicos, recorrência de fornecedores e movimentações diárias/fluxo de caixa; (2) **folha de ganhos de colaboradores** — salário proporcional aos dias trabalhados somado às comissões sobre vendas e OS, individual ou consolidado; e (3) **documentos transacionais** — nota de venda, nota de ordem de serviço e termo de aceitação.

No sistema como um todo, o contexto de Relatórios é um **consumidor transversal**: depende de praticamente todos os outros contextos (produtos, clientes, usuários, fornecedores, vendas, ordens de serviço, pedidos de compra, descontos, pagamentos e empresa) e não é dependência de nenhum — situa-se na "ponta de saída" do sistema. Por meio dele é possível: avaliar desempenho comercial e de estoque; apurar lucratividade por diferentes dimensões; acompanhar o caixa diário; calcular a remuneração variável dos colaboradores; e emitir os documentos formais que acompanham vendas e ordens de serviço.

### Funcionalidades

As operações são expostas pelo `ReportController` sob o prefixo `/vollachia/reports`, executadas de forma assíncrona (`CompletableFuture`). Os relatórios analíticos e de ganhos exigem a permissão `REPORT_R` ou `ALL`; as notas/termo exigem permissões do respectivo contexto (OS ou venda). Os relatórios em PDF retornam o arquivo como anexo (`Content-Disposition: attachment`, tipo `application/pdf`); as variantes JSON retornam os mesmos dados estruturados.

#### Relatórios analíticos por período (par PDF + JSON cada)

##### 1. Produtos recorrentes (`GET /product-profit` e `/product-profit/json`)

- **Autorização:** `REPORT_R` ou `ALL`.
- **Input:** período (startDate, endDate).
- **Validações:** datas obrigatórias; inicial não posterior à final.
- **Comportamento:** consulta o faturamento e as quantidades movimentadas de cada produto (vendido e usado em OS) no período; agrega por produto.
- **Retorno:** PDF "produtos-recorrentes.pdf" ou lista de `ProductProfitRow`.

##### 2. Clientes mais lucrativos (`GET /client-profit` e `/client-profit/json`)

- **Autorização:** `REPORT_R` ou `ALL`.
- **Input/validações:** período (mesmas regras).
- **Comportamento:** agrega por cliente o nº de vendas, nº de OS e faturamento total.
- **Retorno:** PDF "clientes-mais-lucrativos.pdf" ou lista de `ClientProfitRow`.

##### 3. Vendedores/técnicos mais lucrativos (`GET /user-profit` e `/user-profit/json`)

- **Autorização:** `REPORT_R` ou `ALL`.
- **Input/validações:** período.
- **Comportamento:** agrega por usuário (vendedor/técnico) o nº de vendas, nº de OS e faturamento.
- **Retorno:** PDF "usuarios-mais-lucrativos.pdf" ou lista de `UserProfitRow`.

##### 4. Fornecedores recorrentes (`GET /supplier-recurrence` e `/supplier-recurrence/json`)

- **Autorização:** `REPORT_R` ou `ALL`.
- **Input/validações:** período.
- **Comportamento:** agrega por fornecedor o nº de pedidos e o total gasto em pedidos realizados ou entregues.
- **Retorno:** PDF "fornecedores-recorrentes.pdf" ou lista de `SupplierRecurrenceRow`.

##### 5. Movimentações diárias e fluxo de caixa (`GET /daily-movements` e `/daily-movements/json`)

- **Autorização:** `REPORT_R` ou `ALL`.
- **Input/validações:** período.
- **Comportamento:** agrupa por dia as vendas, ordens de serviço e pedidos (realizados/entregues), calculando totais agregados de receita, despesa e lucro líquido. **Dias sem movimentação são omitidos.**
- **Retorno:** PDF "movimentacoes-diarias.pdf" ou `DailyMovementsResponse` (dias + totais).

#### Folha de ganhos de colaboradores (par PDF + JSON cada)

##### 6. Ganhos mensais do colaborador (`GET /collaborator-earnings` e `/collaborator-earnings/json`)

- **Autorização:** `REPORT_R` ou `ALL`.
- **Input:** userId, período (mês civil), percentuais de comissão de venda e de OS.
- **Validações:** userId obrigatório; o usuário deve ter **data de admissão cadastrada** (caso contrário a geração é bloqueada); o período deve ser **um único mês civil completo** (primeiro ao último dia); percentuais obrigatórios e ≥ 0; admissão não pode ser posterior ao fim efetivo do período.
- **Comportamento/cálculo:** determina o "fim efetivo" (se for o mês corrente, limita ao dia de hoje); calcula o **salário proporcional** aos dias trabalhados; soma **comissões** — sobre vendas faturadas (base = valor após descontos) ou estornadas (base = valor recebido), e sobre OS (base = valor após descontos; OS canceladas geram comissão zero).
- **Retorno:** PDF "ganhos-colaborador.pdf" ou `CollaboratorEarningsResponse` (linhas de vendas e OS + totais).

##### 7. Ganhos mensais de todos os colaboradores (`GET /collaborator-earnings-all` e `/collaborator-earnings-all/json`)

- **Autorização:** `REPORT_R` ou `ALL`.
- **Input:** período (mês civil) + percentuais de comissão.
- **Validações:** mesmas regras de mês civil e percentuais. **Colaboradores sem data de admissão ou admitidos após o período são omitidos automaticamente** (sem erro).
- **Comportamento:** consolida, por colaborador ativo elegível, salário base, salário proporcional e comissões.
- **Retorno:** PDF "ganhos-colaboradores.pdf" ou `AllCollaboratorsEarningsResponse` (lista de colaboradores + totais agregados).

#### Documentos transacionais (par PDF + JSON cada)

##### 8. Nota de ordem de serviço (`GET /service-order-note` e `/service-order-note/json`)

- **Autorização:** `SO_R` ou `ALL`.
- **Input:** id da OS.
- **Validações:** id obrigatório; **deve existir um registro de Empresa cadastrado** (senão a geração é bloqueada); a OS deve existir. Pode ser gerada para OS em **qualquer situação**.
- **Comportamento:** monta a nota com dados da empresa, identificação, objeto de manutenção, produtos usados, serviços, descontos (produto/serviço/extra), pagamentos e totais.
- **Retorno:** PDF "nota-ordem-de-servico.pdf" ou `ServiceOrderNoteResponse`.

##### 9. Nota de venda (`GET /sale-note` e `/sale-note/json`)

- **Autorização:** `SALE_CCCIUR` ou `ALL`.
- **Input:** id da venda.
- **Validações:** id obrigatório; deve existir Empresa cadastrada; a venda deve existir. Pode ser gerada para venda em **qualquer situação**.
- **Comportamento:** monta a nota (formatada para bobina térmica de 80 mm no PDF) com empresa, identificação, produtos, itens estornados, descontos, pagamentos e totais.
- **Retorno:** PDF "nota-de-venda.pdf" ou `SaleNoteResponse`.

##### 10. Termo de aceitação (`GET /acceptance-term` e `/acceptance-term/json`)

- **Autorização:** `SO_UCo`, `SO_CUC` ou `ALL`.
- **Input:** id da OS.
- **Validações:** id obrigatório; deve existir Empresa cadastrada; a OS deve existir; a OS **deve estar OPEN**; **deve ter cliente associado**; **deve ter objeto registrado** (modelo + categoria definida); o usuário autenticado deve ser identificável.
- **Comportamento:** gera o termo (A4) com duas vias idênticas (loja/cliente) separadas por linha de corte, contendo empresa, identificação, objeto e prazo de retirada.
- **Retorno:** PDF "termo-de-aceitacao.pdf" ou `AcceptanceTermResponse`.


---

## Rotinas

### Atributos

O contexto de **Rotinas** é, assim como o de Relatórios, **distinto dos contextos de domínio**: ele **não possui um registro persistido próprio** (não há entidade, tabela, DTO, repositório dedicado, mapper nem controller). Seu "registro principal" não é um dado, mas sim a **própria rotina agendada** — uma tarefa de manutenção executada automaticamente pelo sistema em intervalos pré-definidos. Toda a sua existência se concentra em uma única classe de serviço de domínio (`SchedulerDomainService`).

Como não há um modelo de dados, os "atributos" relevantes são as **características de configuração** que definem cada rotina:

- [Obrigatório, expressão cron, configurável por propriedade] 
  **agendamento (cron)** — todas as rotinas compartilham a mesma expressão, definida na propriedade `standard.scheduler_period.cron`, cujo valor atual é `0 0 0 * * *` — ou seja, **execução diária à meia-noite**.
    
- [Obrigatório, fuso horário fixo] 
  **zona (zone)** — todas as rotinas executam no fuso **America/Sao_Paulo**, garantindo consistência com o horário comercial brasileiro independentemente do fuso do servidor.
    
- [Característica de execução: assíncrona] 
  **modo de execução** — cada rotina é marcada como assíncrona (`@Async`), executando fora da thread principal de agendamento.
    
- [Característica transacional: transação nova e isolada] 
  **transação** — cada rotina abre sua própria transação independente (`REQUIRES_NEW`), de modo que a falha de uma não afeta as demais.

A habilitação do agendamento é feita globalmente na aplicação (anotação de _scheduling_ na classe principal), e não no contexto em si.

### Visão Geral

O contexto de **Rotinas** tem a responsabilidade de executar, de forma **automática e periódica**, as tarefas de **manutenção e higiene de dados** do sistema — operações que não dependem de uma requisição de usuário, mas que precisam ocorrer regularmente para manter a base consistente, enxuta e em conformidade com as regras temporais do negócio. É um contexto **orquestrador e transversal**: ele não detém dados próprios, mas **aciona operações pertencentes a outros contextos** (descontos, auditoria, e — quando habilitado — clientes/empresa) no momento programado.

Sua finalidade é centralizar, em um único ponto, o "relógio" do sistema: em vez de cada contexto gerenciar seus próprios agendamentos, todas as tarefas recorrentes ficam reunidas aqui, compartilhando a mesma cadência (diária, à meia-noite) e o mesmo fuso. Isso torna previsível e auditável quando cada limpeza/expiração acontece.

No sistema como um todo, as rotinas são o que dá **vida às regras de expiração e retenção** que outros contextos apenas declaram: é o agendador que efetivamente inativa descontos vencidos, remove descontos extras nunca usados e expurga registros de auditoria antigos. Por meio dele, garante-se que estados temporais (validade de descontos) e políticas de retenção (idade máxima da auditoria) sejam aplicados sem intervenção manual.

### Funcionalidades

As rotinas **não são expostas por API** (não há endpoints). São disparadas exclusivamente pelo agendador do Spring, conforme o cron configurado. Todas executam de forma assíncrona, em transação própria e isolada.

#### 1. Remover descontos extras não utilizados (`hardDeleteAllUnusedExtraDiscounts`)

- **Acionamento:** diário (cron), assíncrono.
- **Comportamento:** delega ao repositório de descontos extras a **remoção física** (DELETE definitivo, não inativação lógica) de todos os descontos extras que **nunca foram usados** e que **não estão associados** a nenhuma venda ou ordem de serviço.
- **Finalidade:** evitar o acúmulo de descontos avulsos criados mas nunca aplicados — coerente com a natureza descartável do desconto extra.
- **Retorno:** nenhum (operação de manutenção).

#### 2. Expurgar registros de auditoria expirados (`hardDeleteAllExpiredAuditRegisters`)

- **Acionamento:** diário (cron), assíncrono.
- **Comportamento:** calcula um limite temporal de **1 ano e 6 meses atrás** (no fuso de São Paulo); descobre dinamicamente todas as tabelas de auditoria (terminadas em `_aud`) consultando o catálogo do banco; para cada tabela, **remove fisicamente** as revisões cujo timestamp seja anterior ao limite; por fim, expurga os registros-pai correspondentes na tabela central de revisões (`revinfo`).
- **Finalidade:** política de **retenção de auditoria** — manter o histórico apenas pelos últimos 18 meses, controlando o crescimento das tabelas de trilha.
- **Observação:** a query nativa é montada dinamicamente, mas os nomes de tabela vêm do próprio catálogo do banco (não de entrada externa), o que mitiga risco de injeção.
- **Retorno:** nenhum.

#### 3. Inativar descontos de produto expirados (`disableExpiredProductDiscounts`)

- **Acionamento:** diário (cron), assíncrono.
- **Comportamento:** delega ao repositório de descontos de produto a **inativação lógica** (não remoção) de todos os descontos cuja data de validade (`availabilityEnd`) seja anterior à data atual.
- **Finalidade:** efetivar a expiração automática mencionada na documentação do contexto de Desconto de Produto, garantindo que descontos vencidos deixem de ser aplicáveis e de aparecer nas listagens de ativos.
- **Retorno:** nenhum.

#### 4. Inativar descontos de serviço expirados (`disableExpiredServiceDiscounts`)

- **Acionamento:** diário (cron), assíncrono.
- **Comportamento:** análogo ao anterior, porém para os descontos de serviço — inativa logicamente os que têm validade vencida.
- **Finalidade:** efetivar a expiração automática do contexto de Desconto de Serviço.
- **Retorno:** nenhum.

#### 5. Envio de e-mail aos aniversariantes do dia (`sendMailToDailyBirthdayPeople`)

- **Estado atual:** diário (cron), assíncrono.
- **Comportamento:** obtém os dados da empresa, busca os clientes aniversariantes do dia (via consulta `findBirthdayPeople` do contexto de Clientes) e enviaria um e-mail de felicitações a cada um.


---

## Infraestrutura

Este documento detalha as escolhas técnicas presentes no arquivo de propriedades da aplicação e no diretório de infraestrutura, que juntos definem como a API se conecta ao banco, executa tarefas, se protege e expõe sua documentação.

### Configuração da aplicação (`application.properties`)

#### Banco de dados e pool de conexões

A aplicação se conecta a um **PostgreSQL** via driver `org.postgresql.Driver`. No arquivo atual, a URL aponta para um banco local de desenvolvimento (`jdbc:postgresql://localhost:5432/teste`) com credenciais fixas. Há, comentadas, as variáveis de ambiente (`SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`) usadas quando a aplicação roda em container — alternar entre os dois modos é uma questão de comentar/descomentar esses blocos.

O pool de conexões usa o **HikariCP** (padrão do Spring Boot), dimensionado com no máximo **15 conexões** e mínimo de **8 conexões ociosas**, equilibrando capacidade de carga e consumo de recursos.

#### Servidor HTTP (Tomcat)

O Tomcat embarcado é ajustado para até **35 threads** de trabalho, com mínimo de **10 threads de reserva**, controlando a concorrência de requisições atendidas simultaneamente.

#### JPA / Hibernate / Envers

- O dialeto é fixado em `PostgreSQLDialect`.
- O esquema do banco é gerenciado em modo `ddl-auto=update`, ou seja, o Hibernate ajusta as tabelas conforme as entidades.
- A inicialização por scripts SQL está sempre ativa (`spring.sql.init.mode=always`) e é **adiada** (`defer-datasource-initialization=true`) para rodar após o Hibernate criar o esquema — permitindo que `schema.sql` e `data.sql` sejam aplicados sobre as tabelas já existentes.
- O **Hibernate Envers** está configurado com `cascade_delete_revision=true`, propagando a exclusão de revisões de auditoria.
- `show-sql=true` imprime as queries SQL no console — útil em desenvolvimento, mas verboso para produção.

#### Observabilidade e logs

- O **Actuator** expõe **todos** os endpoints de gerenciamento (`management.endpoints.web.exposure.include=*`).
- Os níveis de log de `spring.web` e `spring.security` estão em **DEBUG**, fornecendo rastreamento detalhado das requisições e do fluxo de autenticação.

#### Segredos e integrações

- `api.security.token.secret` é lido da variável de ambiente `JWT_SECRET`, com fallback inseguro `my-secret-key` — adequado apenas para desenvolvimento.
- `standard.scheduler_period.cron=0 0 0 * * *` define a periodicidade padrão das tarefas agendadas: **diariamente à meia-noite**.
- `api.resend.api_key` configura a integração de e-mails com o **Resend**, novamente via variável de ambiente (`API_KEY`) com um valor de fallback embutido.

#### `async/` — Execução assíncrona

`AsyncConfig` habilita o processamento assíncrono (`@EnableAsync`) e define **dois pools de threads** distintos, ambos encapsulados em `DelegatingSecurityContextAsyncTaskExecutor` para **propagar o contexto de segurança** às threads secundárias:

|Executor|Core|Máx|Fila|Uso|
|---|---|---|---|---|
|`authExecutor`|3|8|50|Tarefas sensíveis à autenticação/autorização|
|`taskExecutor` (`@Primary`)|10|30|200|Tarefas gerais: e-mails, logging, integrações|

O `taskExecutor` é o executor padrão injetado quando há ambiguidade.

#### `config/` — Configurações web

- **`CorsConfig`** define uma política de CORS **totalmente permissiva** (`/**` com origens, métodos e cabeçalhos liberados via `*`). O próprio código comenta que isso visa facilitar desenvolvimento e deve ser restringido em produção.
- **`SwaggerConfig`** configura a documentação OpenAPI ("API Vollachia", v1.0) e registra o esquema de segurança `bearerAuth` do tipo HTTP Bearer com formato **JWT**, integrando a autenticação por token diretamente à interface do Swagger.

#### `retry/` — Tratamento de concorrência

`RetryHandler` é uma classe utilitária genérica que executa operações dentro de um esquema de **até 3 tentativas**, voltado especificamente para lidar com `ObjectOptimisticLockingFailureException` (falhas de _optimistic locking_ no banco). Possui duas variantes:

- Uma que recebe apenas `Runnable...` (ações sem retorno).
- Outra que recebe um `Callable<T>` (ação com retorno) mais ações auxiliares.

Ambas retornam `CompletableFuture`, integrando-se ao modelo assíncrono. Erros de validação (`IllegalArgumentException`) e demais exceções são repassados imediatamente, sem nova tentativa.

#### `security/` — Autenticação e autorização

A segurança é stateless, baseada em JWT, dividida em três peças:

**`config/SecurityConfiguration`** — Define a `SecurityFilterChain`:

- Habilita segurança web e **segurança em nível de método** (`@EnableMethodSecurity`), permitindo anotações como `@PreAuthorize` nos serviços/controladores.
- Desabilita CSRF e força sessão **STATELESS** (sem estado no servidor).
- Libera publicamente: requisições `OPTIONS` (preflight), dispatches `ASYNC`/`FORWARD`, o login (`POST /vollachia/people/users/login`), a recuperação de senha (`/forgot-password`), os endpoints do Swagger/OpenAPI e a rota `/error`. **Todo o restante exige autenticação.**
- Insere o `SecurityFilter` antes do `UsernamePasswordAuthenticationFilter`.
- Expõe o `AuthenticationManager` e define o `PasswordEncoder` como **BCrypt**.

**`filters/SecurityFilter`** — Um `OncePerRequestFilter` que, a cada requisição:

- Extrai o token do cabeçalho `Authorization` (formato `Bearer <token>`).
- Valida via `TokenService`, lê o `subject` (id do usuário) e a claim `roles`.
- Popula o `SecurityContextHolder` com as autoridades do usuário.
- Em caso de token inválido/expirado, responde diretamente com **401 Unauthorized** e um JSON de erro customizado, em vez de propagar uma exceção 500.

**`services/TokenService`** — Centraliza o ciclo de vida dos tokens JWT (algoritmo **HMAC256**, issuer fixo `vollachia-api`):

- `generateToken` — emite token com id do usuário e roles, válido por **2 horas** (calculado em fuso `-03:00`).
- `validateToken` — verifica assinatura, issuer e expiração, lançando `BadCredentialsException` (→ 401) em caso de falha.
- `renewToken` — renova um token somando **30 minutos** sobre a expiração anterior, preservando subject e roles.