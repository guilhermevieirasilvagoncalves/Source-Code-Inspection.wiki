
# Projeto - Ticket Machine

## Autor
Calebe de Paula Bianchini

## 1. Requisitos
As estações de trem frequentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

### 1.1 Catálogo dos Atores
- **Ator**: Cliente
  - **Descrição**: Usuário da máquina de vender bilhetes.

### 1.2 Diagrama dos Casos de Uso
[Diagrama não representado em texto]

### 1.3 Especificação dos Casos de Uso

#### CSU01 – Inserir dinheiro
- **Identificador**: CSU01
- **Nome**: Inserir dinheiro
- **Atores**: Cliente
- **Sumário**: Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.
- **Complexidade**: Médio
- **Pré-condições**: N/D
- **Pós-condição**: O valor inserido é adicionado ao saldo total disponível.

**Fluxo Principal**
1. O Cliente insere uma nota de papel-moeda.
2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.
3. O Sistema valida a nota de papel-moeda inserida.
4. O Sistema adiciona o valor ao saldo disponível.
5. O Sistema informa que a nota de papel-moeda foi aceita.
6. O sistema informa o saldo atual. Caso de Uso é encerrado.

**Fluxo de Exceção 1**:
- Se a nota não for validada, o Sistema devolve a nota de papel-moeda e informa que é inválida até que o cliente a retire.

#### CSU02 – Solicitar bilhete
- **Identificador**: CSU02
- **Nome**: Solicitar bilhete
- **Atores**: Cliente
- **Sumário**: Um único bilhete de transporte é impresso.
- **Complexidade**: Fácil
- **Pré-condições**: N/D
- **Pós-condição**: Um bilhete é impresso e seu valor é debitado do saldo disponível.

**Fluxo Principal**
1. O Cliente solicita impressão do bilhete de transporte.
2. O Sistema verifica o saldo e emite o bilhete.
3. O sistema informa o saldo atual. Caso de Uso é encerrado.

**Fluxo de Exceção 1**:
- Se o saldo for insuficiente, o sistema informa o cliente.

#### CSU03 – Solicitar troco
- **Identificador**: CSU03
- **Nome**: Solicitar troco
- **Atores**: Cliente
- **Sumário**: O troco é devolvido em nota de papel-moeda.
- **Complexidade**: Fácil
- **Pré-condições**: N/D
- **Pós-condição**: O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado.

**Fluxo Principal**
1. O Cliente solicita devolução do saldo restante como troco.
2. O Sistema verifica o saldo e devolve a quantidade em notas de papel-moeda.
3. O Sistema zera o valor do saldo.

## 2. Projeto Orientado a Objetos

### 2.1 Diagrama de Classes Principal
[Diagrama não representado em texto]

### 2.2 Diagrama de Classes de Interação
[Diagrama não representado em texto]

### 2.3 Diagrama de Sequência – Inserir dinheiro
[Diagrama não representado em texto]

### 2.4 Diagrama de Sequência – Solicitar bilhete
[Diagrama não representado em texto]

### 2.5 Diagrama de Sequência – Solicitar troco
[Diagrama não representado em texto]

**Notas**:
- Inconsistência: O método getSaldo deve ser realizado antes do método Imprimir.
- O diagrama não mostra zerar o saldo do usuário, o que é uma falha crítica.

