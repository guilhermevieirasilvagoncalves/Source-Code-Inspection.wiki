# Especificação - Ticket Machine

**Autor**: Calebe de Paula Bianchini

## 1. Requisitos

As estações de trem frequentemente possuem máquinas de venda de bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. Essas máquinas mantêm um total acumulado do dinheiro coletado durante sua operação.

### 1.1 Catálogo dos Atores

| Ator    | Descrição                          |
|---------|------------------------------------|
| Cliente | Usuário da máquina de vender bilhetes. |

### 1.2 Diagrama dos Casos de Uso
![Casos de Uso](https://github.com/amandapollosarlo/Source-Code-Inspection/raw/master/doc/CasosDeUso.jpeg)


### 1.3 Especificação dos Casos de Uso

#### 1.3.1 CSU01 – Inserir Dinheiro

| Identificador | CSU01            |
|---------------|-------------------|
| Nome          | Inserir Dinheiro  |
| Atores        | Cliente           |
| Sumário       | Uma quantia de dinheiro é inserida na máquina. Importante ressaltar que a quantia é representada por uma única nota de papel-moeda. |
| Complexidade  | Médio             |
| Pós-condição  | O valor inserido é adicionado ao saldo total disponível. |

**Fluxo Principal**

| Ações do Ator                            | Ações do Sistema                                                                 |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1. O Cliente insere uma nota de papel-moeda. | 2. O Sistema mostra uma mensagem para o Cliente aguardar.                         |
|                                          | 3. O Sistema valida a nota de papel-moeda.                                         |
|                                          | 4. O Sistema adiciona o valor ao saldo disponível.                                 |
|                                          | 5. O Sistema informa que a nota foi aceita.                                        |
|                                          | 6. O Sistema informa o saldo atual.                                               |

**Fluxo de Exceção 1**: Nota inválida

| Ações do Ator                            | Ações do Sistema                                                                 |
|------------------------------------------|-----------------------------------------------------------------------------------|
|                                          | 1. O Sistema devolve a nota.                                                      |
|                                          | 2. O Sistema informa que a nota é inválida.                                        |
| 3. O Cliente retira a nota.              |                                                                                   |
|                                          | 4. Volta ao passo 6 do Fluxo Principal.                                           |

#### 1.3.2 CSU02 – Solicitar Bilhete

| Identificador | CSU02            |
|---------------|-------------------|
| Nome          | Solicitar Bilhete |
| Atores        | Cliente           |
| Sumário       | Um único bilhete de transporte é impresso.                           |
| Complexidade  | Fácil             |
| Pós-condição  | Um bilhete é impresso e seu valor é debitado do saldo.               |

**Fluxo Principal**

| Ações do Ator                            | Ações do Sistema                                                                 |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1. O Cliente solicita a impressão do bilhete. | 2. O Sistema verifica o saldo e emite o bilhete.                                 |
|                                          | 3. O Sistema informa o saldo atual.                                               |

**Fluxo de Exceção 1**: Saldo insuficiente

| Ações do Ator                            | Ações do Sistema                                                                 |
|------------------------------------------|-----------------------------------------------------------------------------------|
|                                          | 1. O Sistema informa que o saldo é insuficiente.                                   |
|                                          | 2. Volta ao passo 3 do Fluxo Principal.                                           |

#### 1.3.3 CSU03 – Solicitar Troco

| Identificador | CSU03            |
|---------------|-------------------|
| Nome          | Solicitar Troco   |
| Atores        | Cliente           |
| Sumário       | O troco é devolvido em nota de papel-moeda.                          |
| Complexidade  | Fácil             |
| Pós-condição  | O saldo é devolvido em nota de papel-moeda e o saldo disponível é zerado. |

**Fluxo Principal**

| Ações do Ator                            | Ações do Sistema                                                                 |
|------------------------------------------|-----------------------------------------------------------------------------------|
| 1. O Cliente solicita o troco.            | 2. O Sistema verifica o saldo e devolve a quantidade em notas de papel-moeda.      |
|                                          | 3. O Sistema zera o saldo.                                                        |
|                                          | 4. O Sistema informa o saldo atual.                                               |
