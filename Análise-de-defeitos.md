
**_Elabore um relatório que contenha os resultados da análise realizada. Enumere as imperfeições detectadas e indique os locais onde foram identificadas. Organize os defeitos de acordo com suas categorias e avalie sua gravidade._**

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/joaov/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/joaov/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">



DEFEITO | Tipos de defeitos | CRITICIDADE | CLASSE | FUNÇÃO | LINHA
-- | -- | -- | -- | -- | --
Condicional if dentro do FOR   não segue o interador(I) | Controle | Alta | TicketMachine | inserir | 25
Erro genérico, sem tratamento   descritivo da classe | Dados | Baixa | PapelMoedaInvalidaException | - | 7
Erro genérico, sem tratamento   descritivo da classe | Dados | Baixa | SaldoInsuficienteException | - | 7
Get sem retorno esperado,   retornando NULL | Excesso | Média | TicketMachine | getTroco | 35
Nota de 2 sobreescrevendo a   nota de 5 dentro do array, a posição correta do array seria 0 | Dados | Alta | PapelMoeda | Troco | 44
For com contador errado, o   certo seria ir subtraindo | Comissão | Alta | TrocoIterator | hasNext | 61
For com contador errado, o   certo seria ir subtraindo | Comissão | Alta | TrocoIterator | PapelMoeda | 72
Nome da variável não segue a   padronização do diagrama de classe | Comissão | Baixa | TicketMachine | TicketMachine | 17
Erro de laços de repetição,   laço infinto | Desempenho | Média | Troco | Troco | 16
Erro de laços de repetição,   laço infinto | Desempenho | Média | Troco | Troco | 21
Erro de laços de repetição,   laço infinto | Desempenho | Média | Troco | Troco | 26
Erro de laços de repetição,   laço infinto | Desempenho | Média | Troco | Troco | 31
Erro de laços de repetição,   laço infinto | Desempenho | Média | Troco | Troco | 36
Erro de laços de repetição,   laço infinto | Desempenho | Média | Troco | Troco | 41
Condicional desnecessária   "!=Null" | Desempenho | Baixa | Troco | PapelMoeda | 72



</body>

</html>
