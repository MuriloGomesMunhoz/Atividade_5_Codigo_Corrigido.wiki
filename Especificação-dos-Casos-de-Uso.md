# CSU01 – Inserir dinheiro

| Identificador     | CSU01                                       |
|-------------------|---------------------------------------------|
| Nome              | Inserir dinheiro                            |
| Ator(es)          | Cliente                                     |
| Sumário           | Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda. |
| Complexidade      | Médio                                       |
| Regras de Negócio | N/D                                         |
| Pré-condições     | N/D                                         |
| Pós-condição      | O valor inserido é adicionado ao saldo total disponível. |
| Pontos de Inclusão| N/D                                         |
| Pontos de Extensão| N/D                                         |

<table>
  <tr>
    <td colspan="2" align="center"><strong>Fluxo Principal</strong></td>
  </tr>
  <tr>
    <td><strong>Ações do Ator</strong></td>
    <td><strong>Ações do Sistema</strong></td>
  </tr>
  <tr>
    <td>1. O Cliente insere uma nota de papel-moeda.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</td>
  </tr>
  <tr>
    <td></td>
    <td>3. O Sistema valida a nota de papel-moeda inserida.</td>
  </tr>
  <tr>
    <td></td>
    <td>4. O Sistema adiciona o valor ao saldo disponível.</td>
  </tr>
  <tr>
    <td></td>
    <td>5. O Sistema informa que a nota de papel-moeda foi aceita.</td>
  </tr>
  <tr>
    <td></td>
    <td>6. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="2" align="center"><strong>Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda</strong></td>
  </tr>
  <tr>
    <td><strong>Ações do Ator</strong></td>
    <td><strong>Ações do Sistema</strong></td>
  </tr>
  <tr>
    <td></td>
    <td>1. O Sistema devolve a nota de papel-moeda.</td>
  </tr>
  <tr>
    <td></td>
    <td>2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.</td>
  </tr>
  <tr>
    <td>3. O Cliente retira a nota de papel-moeda.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>4. Volta ao passo 6 do Fluxo Principal.</td>
  </tr>
</table>


---

# CSU02 – Solicitar bilhete

| Identificador     | CSU02                                       |
|-------------------|---------------------------------------------|
| Nome              | Solicitar bilhete                           |
| Ator(es)          | Cliente                                     |
| Sumário           | Um único bilhete de transporte é impresso. |
| Complexidade      | Fácil                                       |
| Regras de Negócio | N/D                                         |
| Pré-condições     | N/D                                         |
| Pós-condição      | Um bilhete é impresso e seu valor é debitado do saldo disponível. |
| Pontos de Inclusão| N/D                                         |
| Pontos de Extensão| N/D                                         |

<table>
  <tr>
    <td colspan="2" align="center"><strong>Fluxo Principal</strong></td>
  </tr>
  <tr>
    <td><strong>Ações do Ator</strong></td>
    <td><strong>Ações do Sistema</strong></td>
  </tr>
  <tr>
    <td>1. O Cliente solicita impressão do bilhete de transporte.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>2. O Sistema verifica o saldo e emite o bilhete.</td>
  </tr>
  <tr>
    <td></td>
    <td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
  </tr>
</table>


<table>
  <tr>
    <td colspan="2" align="center"><strong>Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete</strong></td>
  </tr>
  <tr>
    <td><strong>Ações do Ator</strong></td>
    <td><strong>Ações do Sistema</strong></td>
  </tr>
  <tr>
    <td></td>
    <td>1. O Sistema informa que o saldo é insuficiente.</td>
  </tr>
  <tr>
    <td></td>
    <td>2. Volta ao passo 3 do Fluxo Principal.</td>
  </tr>
</table>


---

# CSU03 – Solicitar troco

| Identificador     | CSU03                                       |
|-------------------|---------------------------------------------|
| Nome              | Solicitar troco                            |
| Ator(es)          | Cliente                                     |
| Sumário           | O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. |
| Complexidade      | Fácil                                       |
| Regras de Negócio | N/D                                         |
| Pré-condições     | N/D                                         |
| Pós-condição      | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. |
| Pontos de Inclusão| N/D                                         |
| Pontos de Extensão| N/D                                         |

<table>
  <tr>
    <td colspan="2" align="center"><strong>Fluxo Principal</strong></td>
  </tr>
  <tr>
    <td><strong>Ações do Ator</strong></td>
    <td><strong>Ações do Sistema</strong></td>
  </tr>
  <tr>
    <td>1. O Cliente solicita devolução do saldo restante como troco.</td>
    <td></td>
  </tr>
  <tr>
    <td></td>
    <td>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</td>
  </tr>
  <tr>
    <td></td>
    <td>3. O Sistema zera o valor do saldo.</td>
  </tr>
  <tr>
    <td></td>
    <td>4. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
  </tr>
</table>

