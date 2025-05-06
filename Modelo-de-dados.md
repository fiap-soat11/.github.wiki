# Dicionário de Dados — Banco de Dados Lanchonete FIAP

---

## Tabelas e Campos:

### 1. **Cliente**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| cpf | CHAR(11) | CPF do cliente (chave primária). |
| nome | VARCHAR(100) | Nome do cliente. |
| email | VARCHAR(100) | E-mail de contato do cliente. |

---

### 2. **Status_Pedido**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_status | INT | Identificador do status (chave primária). |
| nome | VARCHAR(50) | Nome do status (ex.: "Em produção", "Finalizado"). |
| descricao | VARCHAR(200) | Descrição mais detalhada do status. |

---

### 3. **Categoria**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_categoria | INT | Identificador da categoria (chave primária). |
| nome | VARCHAR(50) | Nome da categoria (ex.: "Lanches", "Bebidas"). |

---

### 4. **Produto**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_produto | INT | Identificador do produto (chave primária). |
| nome | VARCHAR(100) | Nome do produto. |
| id_categoria | INT | Categoria a qual o produto pertence. |
| preco | DECIMAL(10,2) | Preço de venda do produto. |
| imagem | VARCHAR(400) | URL ou caminho da imagem do produto. |

---

### 5. **Pedido**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_pedido | INT | Identificador único do pedido (chave primária). |
| cpf | CHAR(11) | CPF do cliente que fez o pedido. |
| id_status_atual | INT | Status atual do pedido. |
| valor_total | DECIMAL(10,2) | Valor total do pedido. |
| data_pedido | DATE | Data em que o pedido foi realizado. |

---

### 6. **Pedido_Produto**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_produto_pedido | INT | Identificador único do item no pedido (chave primária). |
| id_pedido | INT | Pedido ao qual o produto pertence. |
| id_produto | INT | Produto selecionado no pedido. |
| quantidade | INT | Quantidade do produto no pedido. |
| observacao | VARCHAR(200) | Observações específicas para o produto (ex.: "sem cebola"). |

---

### 7. **Ingrediente**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_ingrediente | INT | Identificador do ingrediente (chave primária). |
| nome | VARCHAR(100) | Nome do ingrediente. |
| unidade_medida | VARCHAR(10) | Unidade de medida (ex.: "kg", "g", "ml"). |
| preco_unitario | DECIMAL(10,2) | Custo unitário do ingrediente. |
| estoque_minimo | DECIMAL(10,2) | Estoque mínimo recomendado. |
| estoque_atual | DECIMAL(10,2) | Estoque disponível atualmente. |

---

### 8. **Produto_Ingrediente**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_ingrediente_produto | INT | Identificador da relação ingrediente-produto (chave primária). |
| id_ingrediente | INT | Ingrediente utilizado. |
| id_produto | INT | Produto que usa o ingrediente. |
| quantidade | DECIMAL(10,2) | Quantidade do ingrediente utilizada no produto. |

---

### 9. **Preparo**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_preparo | INT | Identificador do preparo (chave primária). |
| id_pedido | INT | Pedido que está sendo preparado. |
| status | INT | Status atual do preparo (relacionado à tabela Status). |
| data_status | DATETIME | Data e hora em que o status foi registrado. |

---

### 10. **Forma_pagamento**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_forma_pagamento | INT | Identificador da forma de pagamento (chave primária). |
| nome | VARCHAR(50) | Nome da forma de pagamento (ex.: "Cartão de Crédito", "Dinheiro"). |
| descricao | VARCHAR(200) | Detalhes adicionais sobre a forma de pagamento. |
| ativo | TINYINT(1) | 1 para ativo e 0 para inativo. |

---

### 11. **Status_Pagamento**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_status_pagamento | INT | Identificador do status do pagamento (chave primária). |
| nome | VARCHAR(50) | Nome do status (ex.: "Pago", "Aguardando Pagamento"). |
| descricao | VARCHAR(200) | Descrição mais detalhada do status. |

---

### 12. **Pagamento**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_pagamento | INT | Identificador do pagamento (chave primária). |
| id_pedido | CHAR(11) | Pedido relacionado ao pagamento. |
| id_forma_pagamento | INT | Forma de pagamento escolhida. |
| valor_pago | DECIMAL(10,2) | Valor efetivamente pago. |
| data_pagamento | DATETIME | Data e hora do pagamento. |
| id_status_pagamento | INT | Status atual do pagamento. |


---

# Fluxo de Funcionamento do Sistema — Lanchonete FIAP

Tudo começa quando um **Cliente** faz um pedido na lanchonete.

1. **Cadastro do Cliente**  
   O cliente informa seu CPF, nome e e-mail, que são armazenados na tabela **Cliente**.

2. **Realização do Pedido**  
   Ao escolher seus produtos, o pedido é registrado na tabela **Pedido**, associando o CPF do cliente caso ele tenha se identificado, o status inicial ("Recebido") e o valor total.

3. **Escolha dos Produtos**  
   Cada produto selecionado é registrado na tabela **Produto_Pedido**, indicando qual produto foi escolhido, a quantidade e, se necessário, uma observação (ex.: "sem alface").

4. **Pagamento**  
   Após a seleção do pedido, o cliente realiza o pagamento. A tabela **Pagamento** registra:
   - Qual foi o pedido pago.
   - Qual a forma de pagamento escolhida (no nosso caso Mercado pago, da tabela **Forma_pagamento**).
   - Valor pago e data do pagamento.
   - Status do pagamento (ex.: "Aguardando pagamento" ou "Pagamento aprovado" ou "Pagamento nao aprovado", da tabela **Status_Pagamento**).

5. **Preparo dos Produtos**  
   A cozinha inicia o preparo dos produtos. Cada etapa do preparo é monitorada na tabela **Preparo**, que cria um registro para cada mudança de status da tabela **Status_Pedido** (Recebido, Em preparação, Pronto, Finalizado) e a data/hora da criação do status.

6. **Controle de Ingredientes**  
   Os produtos são compostos por ingredientes, definidos na tabela **Ingrediente_Produto**. O sistema verifica os ingredientes necessários, atualiza os estoques na tabela **Ingrediente** e alerta se algum item estiver abaixo do estoque mínimo.

7. **Finalização**  
   Com o pedido pronto, o sistema registra o pedido como "Pronto". O cliente é notificado, e o ciclo é encerrado quando o produto é retirado pelo cliente.


# Observações

Podemos reduzir a complexidade:

Removendo as tabelas de status, e alterando a tabela preparo e pagamento da seguinte forma:

### 9. **Preparo**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_preparo | INT | Identificador do preparo (chave primária). |
| id_produto | INT | Produto que está sendo preparado. |
| status | INT | Status atual do preparo (relacionado à tabela Status). |
| data_recebido | DATETIME | Data e hora em que o status foi registrado. |
| data_preparacao | DATETIME | Data e hora em que o preparo é iniciado. |
| data_pronto | DATETIME | Data e hora em que o pedido estará pronto para retirada. |
| data_finalizado | DATETIME | Data e hora em que o pedido foi retirado. |
| data_cancelamento | DATETIME | Data e hora caso o cliente ou a cozinha cancele o pedido. |

### 12. **Pagamento**
| Campo | Tipo | Descrição |
|:---|:---|:---|
| id_pagamento | INT | Identificador do pagamento (chave primária). |
| id_pedido | INT | Pedido relacionado ao pagamento. |
| id_forma_pagamento | INT | Forma de pagamento escolhida. |
| valor_pago | DECIMAL(10,2) | Valor efetivamente pago. |
| data_pagamento | DATETIME | Data e hora do pagamento. |
| status_pagamento| ENUM('Pago', 'Pendente', 'Falha') | Status atual do pagamento |

