#Tem Remédio Aí - Stylesheet

<a name="summary1"></a>
<a name="summary2"></a>
<a name="summary3"></a>
<a name="summary4"></a>
<a name="summary5"></a>
<a name="summary6"></a>
<a name="summary7"></a>

## DEFAULT STYLE PROGRAMMING
### SUMÁRIO
1. [Convenções de nomenclatura](#head1)
2. [Indentação](#head2)
3. [Organização dos arquivos](#head3)
3.1 [Arquivos de origem Java] (#head4)
3.1.1 [Começando Comentários] (#head5)
4. [Comentários](#head6)
5. [Declarações](#head7)
6. [Instruções](#head8)
7. [Espaços em branco](#head9)

<a name="head1"></a>
### 1. CONVENÇÕES DE NOMENCLATURA:
###### [Summary](#summary1)

Convenções de nomenclatura tornam os programas mais compreensíveis, tornando-os mais fáceis de ler. Eles também podem dar informação sobre a função de identificador, por exemplo, quando quer se tratar de uma constante, pacote, ou classe que podem ser úteis para a compreensão do código.

<a name="head2"></a>
### 2. INDENTAÇÃO:
###### [Summary](#summary2)

* O recuo deve ter 4 espaços em branco ou um “tab” de 4 espaços;
* Antes e depois de operadores matemáticos ( +, -, *, /, % ), lógicos ( &&, ||, ==, !=, <=, >=, >, < ) e atribuições ( = ) é obrigatório usar 1 espaço em branco;
* Em operações de atribuição ++ e --, não é necessário um espaço em branco entre o atributo e o operador;
* Antes e depois de “{ }” é obrigatório a adição de 1 espaço;
* Após abrir “(“ e antes de fechar “)” não é necessário um espaço em branco;
* Depois do nome de método, é obrigatório o uso de “( )” e não é necessária a separação entre o nome e o parêntese;
* Após if, for, while é obrigatório a inclusão de 1 espaço em branco.

<a name="head3"></a>
### 3. ORGANIZAÇÃO DOS ARQUIVOS:
###### [Summary](#summary3)

Um arquivo consiste de seções que devem ser separados por linhas em branco e um comentário opcional que identifica cada seção.
Arquivos de comprimento superior a 2000 linhas são complicados e devem ser evitados.

<a name="head4"></a>
#### 3.1 Arquivos de origem Java:
Cada arquivo de origem Java contém uma única classe pública ou interface. Quando as classes privadas e interfaces estão associados a uma classe pública, você pode colocá-los no mesmo arquivo de origem como a classe pública. A classe pública deve ser a primeira classe ou interface no arquivo. Os arquivos de origem Java devem ter a seguinte ordenação:

* Começando comentários;
* Pacote e declarações de importação;
* Declarações de classe e de interface.

<a name="head5"></a>
#### 3.1.1 Começando Comentários:
Todos os arquivos de origem deve começar com um comentário usando "//" que lista o nome da classe, informações sobre a versão, a data e o aviso de direitos autorais:

**Example:**
```Java
//
// Classname
// 
// Version information
// 
// Date
//
// Copyright notice
//
```
<a name="head6"></a>
### 4. Comentários:
###### [Summary](#summary4)

<a name="head7"></a>
### 5. Declarações:
###### [Summary](#summary5)


<a name="head8"></a>
### 6. Instruções:
###### [Summary](#summary6)


<a name="head9"></a>
### 7. Espaços em branco:
###### [Summary](#summary7)