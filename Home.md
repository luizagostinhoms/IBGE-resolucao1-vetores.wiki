<html>

<head>
<meta http-equiv=Content-Type content="text/html; charset=windows-1252">
<meta name=Generator content="Microsoft Word 15 (filtered)">
<style>
<!--
 /* Font Definitions */
 @font-face
	{font-family:Wingdings;
	panose-1:5 0 0 0 0 0 0 0 0 0;}
@font-face
	{font-family:"Cambria Math";
	panose-1:2 4 5 3 5 4 6 3 2 4;}
@font-face
	{font-family:Calibri;
	panose-1:2 15 5 2 2 2 4 3 2 4;}
@font-face
	{font-family:"Calibri Light";
	panose-1:2 15 3 2 2 2 4 3 2 4;}
@font-face
	{font-family:Consolas;
	panose-1:2 11 6 9 2 2 4 3 2 4;}
 /* Style Definitions */
 p.MsoNormal, li.MsoNormal, div.MsoNormal
	{margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:0cm;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
h1
	{mso-style-link:"Título 1 Char";
	margin-top:12.0pt;
	margin-right:0cm;
	margin-bottom:0cm;
	margin-left:0cm;
	margin-bottom:.0001pt;
	line-height:107%;
	page-break-after:avoid;
	font-size:16.0pt;
	font-family:"Calibri Light",sans-serif;
	color:#2F5496;
	font-weight:normal;}
h2
	{mso-style-link:"Título 2 Char";
	margin-top:2.0pt;
	margin-right:0cm;
	margin-bottom:0cm;
	margin-left:0cm;
	margin-bottom:.0001pt;
	line-height:107%;
	page-break-after:avoid;
	font-size:13.0pt;
	font-family:"Calibri Light",sans-serif;
	color:#2F5496;
	font-weight:normal;}
a:link, span.MsoHyperlink
	{color:blue;
	text-decoration:underline;}
a:visited, span.MsoHyperlinkFollowed
	{color:#954F72;
	text-decoration:underline;}
p.MsoListParagraph, li.MsoListParagraph, div.MsoListParagraph
	{margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:36.0pt;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpFirst, li.MsoListParagraphCxSpFirst, div.MsoListParagraphCxSpFirst
	{margin-top:0cm;
	margin-right:0cm;
	margin-bottom:0cm;
	margin-left:36.0pt;
	margin-bottom:.0001pt;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpMiddle, li.MsoListParagraphCxSpMiddle, div.MsoListParagraphCxSpMiddle
	{margin-top:0cm;
	margin-right:0cm;
	margin-bottom:0cm;
	margin-left:36.0pt;
	margin-bottom:.0001pt;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
p.MsoListParagraphCxSpLast, li.MsoListParagraphCxSpLast, div.MsoListParagraphCxSpLast
	{margin-top:0cm;
	margin-right:0cm;
	margin-bottom:8.0pt;
	margin-left:36.0pt;
	line-height:107%;
	font-size:11.0pt;
	font-family:"Calibri",sans-serif;}
span.Ttulo1Char
	{mso-style-name:"Título 1 Char";
	mso-style-link:"Título 1";
	font-family:"Calibri Light",sans-serif;
	color:#2F5496;}
span.Ttulo2Char
	{mso-style-name:"Título 2 Char";
	mso-style-link:"Título 2";
	font-family:"Calibri Light",sans-serif;
	color:#2F5496;}
.MsoChpDefault
	{font-family:"Calibri",sans-serif;}
.MsoPapDefault
	{margin-bottom:8.0pt;
	line-height:107%;}
@page WordSection1
	{size:595.3pt 841.9pt;
	margin:70.85pt 63.7pt 70.85pt 70.9pt;}
div.WordSection1
	{page:WordSection1;}
 /* List Definitions */
 ol
	{margin-bottom:0cm;}
ul
	{margin-bottom:0cm;}
-->
</style>

</head>

<body lang=PT-BR link=blue vlink="#954F72">

<div class=WordSection1>

<h1>Evoluindo um problema.</h1>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Iremos desenvolver e evoluir um sistema de acordo com um
problema dado.</p>

<p class=MsoNormal>A primeira linguagem que iremos utilizar será C, e a ideia é
que utilizemos a mesma lógica e a cada implementação ir evoluindo esse código,
até chegar na orientação objeto com o Java.</p>

<p class=MsoNormal>Iremos passo a passo na solução do algoritmo, com o objetivo
de atingir estudantes que estão aprendendo a desenvolver, mas que possuem
algumas dificuldades, então se você já é um desenvolvedor experiente, esse
artigo não é para você.</p>

<p class=MsoNormal>Já peço desculpas por qualquer erro de código em C, já que
não sou um desenvolvedor C nos dias de hoje, e faz mais de uma década que não o
faço, portanto se tiverem sugestões e melhorias, por favor fiquem à vontade.</p>

<p class=MsoNormal>&nbsp;</p>

<h1>O problema:</h1>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>O IBGE (Instituto Brasileiro de Geografia e Estatística)
desejou realizar uma estatística nas cidades pertencentes ao estado do Paraná,
verificando dados sobre acidentes de trânsito. Neste estudo, precisava-se obter
alguns dados, que podemos verificar abaixo:</p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>código da cidade;</p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>número de veículos de passeio;</p>

<p class=MsoListParagraphCxSpLast style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>número de acidentes de trânsito com vítimas.</p>

<p class=MsoNormal>Desejava-se saber ainda:</p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>qual o maior e o menor índice de acidentes de trânsito e a que
cidades pertencem;</p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>qual a média de veículos nas cidades juntas;</p>

<p class=MsoListParagraphCxSpLast style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>qual a média de acidentes de trânsito nas cidades com menos de
2000 veículos de passeio.</p>

<p class=MsoNormal>Analisando, assim, o nosso caso problematizador, você,
aluno(a), deverá realizar um algoritmo que resolva este problema.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<h1>Onde desenvolver?</h1>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Para esses exemplos utilizei a plataforma <a
href="https://www.onlinegdb.com/">https://www.onlinegdb.com/</a>, onde temos a
facilidade de desenvolver e testar através do browser.</p>

<p class=MsoNormal>Outra sugestão é a IDE DEV C++ (<a
href="https://sourceforge.net/projects/orwelldevcpp/">https://sourceforge.net/projects/orwelldevcpp/</a>),
e para funcionar o código desenvolvido nesse nosso exemplo, deve-se configurar
o compilador para ISO C99, como a imagem a seguir:</p>

<p class=MsoNormal><img border=0 width=487 height=543 id="Imagem 1"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image001.jpg"></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Desse problema temos que entender que o projeto precisa de
duas etapas:</p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>captar os dados da cidade.</p>

<p class=MsoListParagraphCxSpLast style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>mostrar os relatórios pedidos.</p>

<p class=MsoNormal>&nbsp;</p>

<h1>Primeira Solução – utilizando apenas vetores.</h1>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Para a primeira solução vamos imaginar que o aluno aprendeu
as condicionais, os laços, e o vetores.</p>

<p class=MsoNormal>Como os vetores na linguagem C tem um tamanho fixo, devemos
então saber quantas cidades vamos cadastrar antes da declaração dos vetores,
então essa informação deve ser a primeira informação que devemos perguntar ao
usuário do sistema.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> main() {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> num_cidade;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;==== IBGE ==== \n \n&quot;</span><span style='font-size:
10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;Digite a quantidade de cidades a serem cadastradas: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>    scanf(</span><span style='font-size:10.0pt;
line-height:107%;font-family:Consolas;color:#2A00FF'>&quot;%d&quot;</span><span
style='font-size:10.0pt;line-height:107%;font-family:Consolas;color:black'>,
&amp;num_cidade); </span><span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:#3F7F5F'>// numero de cidades a ser cadastradas</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:#3F7F5F'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>return</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal><u><span style='text-decoration:none'>&nbsp;</span></u></p>

<p class=MsoNormal>Assim a variável declarada num_cidade, receberá a quantidade
de cidades que o usuário deseja cadastrar.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Como a problema necessita de 3 informações, e nesse primeiro
momento o estudante apenas aprendeu a usar vetores, vamos precisar para essa
solução inicial de 3 vetores, cada um para uma informação da qual necessitamos:</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_codigo_cidade[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_numero_veiculos[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_acidente_vitimas[num_cidade];</span></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>O tamanho dos vetores será a quantidade de cidades que o
usuário informou em um primeiro momento na variável num_cidade, e cada cidade
será representada pelas posições dos vetores, ou seja, uma cidade se compõe da
mesma posição dos três vetores.</p>

<p class=MsoNormal>Imaginemos que o número de cidade a serem cadastradas seja
5, então teremos três vetores com 5 posições, a imagem abaixo exemplifica com
valores preenchidos:</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><img border=0 width=567 height=164 id="Imagem 2"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image002.jpg"></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Então se uma cidade se compõe pela mesma posição dos três
vetores a primeira cidade cadastrada, a de posição 0, teria as seguintes
informações:</p>

<p class=MsoNormal>Cidade:</p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Código da cidade: 17</p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Número de veículos: 2020</p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Número de acidentes com vítimas: 633</p>

<p class=MsoListParagraphCxSpLast>&nbsp;</p>

<p class=MsoNormal>E a cidade na posição 3 contém os seguintes valores:</p>

<p class=MsoNormal>Cidade:</p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Código da cidade: 89</p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Número de veículos: 3566</p>

<p class=MsoListParagraphCxSpLast style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Número de acidentes com vítimas: 754</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Como iremos preencher esses vetores? </p>

<p class=MsoNormal>Basta fazermos um laço utilizando o ‘for’, até a quantidade de
cidades que queremos cadastrar, recebidas pela variável num_cidade.</p>

<p class=MsoNormal>Nosso código até agora ficaria dessa forma:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> main() {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> num_cidade;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;==== IBGE ==== \n \n&quot;</span><span style='font-size:
10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;Digite a quantidade de cidades a serem cadastradas: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    scanf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, &amp;num_cidade); </span><span style='font-size:10.0pt;
font-family:Consolas;color:#3F7F5F'>// numero de cidades a ser cadastradas</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\nAgora digite os dados da cidade: \n\n&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_codigo_cidade[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_numero_veiculos[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_acidente_vitimas[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) { </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;------------------------------&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;\n\nCadastro da cidade: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, i+1);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;\nDigite o código da cidade: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        scanf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;
font-family:Consolas;color:black'>, &amp;vet_codigo_cidade[i]);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;Digite o número de veiculos de passeio da
cidade:&quot;</span><span style='font-size:10.0pt;font-family:Consolas;
color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        scanf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;
font-family:Consolas;color:black'>, &amp;vet_numero_veiculos[i]);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;Digite o número de acidentes de trânsito com
vítimas:&quot;</span><span style='font-size:10.0pt;font-family:Consolas;
color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        scanf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;
font-family:Consolas;color:black'>, &amp;vet_acidente_vitimas[i]);</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>    }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>return</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> 0;</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>}</span></p>

<p class=MsoNormal>Pronto, temos a primeira parte do programa, que era a de
captar as informações das cidades.</p>

<p class=MsoNormal>Agora precisamos desenvolver os relatórios. Cada relatório
terá uma lógica própria, e a primeira requisição é: “qual o maior e o menor
índice de acidentes de trânsito e a que cidades pertencem”.</p>

<p class=MsoNormal> Bom dessa frase temos dois relatórios, um de maior índice
de acidentes de trânsito e outro de menor índice de acidentes de trânsito.</p>

<h2>Lógica de maior valor de um vetor:</h2>

<p class=MsoNormal><b><span style='font-size:14.0pt;line-height:107%'>&nbsp;</span></b></p>

<p class=MsoNormal>Vamos primeiro trabalhar a lógica do maior, como descobrimos
o maior valor de um vetor?<br>
Primeiro vamos pegar a primeira posição do vetor que queremos comparar,
declarando uma nova variável que irá receber esse valor.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b><span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:#7F0055;background:#E8F2FE'>int</span></b><span
style='font-size:10.0pt;line-height:107%;font-family:Consolas;color:black;
background:#E8F2FE'> maior_n_acidente = vet_acidente_vitimas[0];</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black;background:#E8F2FE'>&nbsp;</span></p>

<p class=MsoNormal>Exemplificando em imagens, a vaiável maior_n_acidente irá
receber o valor 633:</p>

<p class=MsoNormal><img border=0 width=566 height=81 id="Imagem 3"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image003.jpg"></p>

<p class=MsoNormal><img border=0 width=357 height=101 id="Imagem 6"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image004.jpg"></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Vamos considerar que ele por enquanto é o maior valor de
nosso vetor, o que fazemos a seguir? Varremos o vetor posição por posição e se
esse valor for menor que o próximo valor quer dizer que ele deve receber esse
novo valor pois esse novo é maior que ele, e no fim o maior_n_acidente ficará
com o maior valor de todo o vetor.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> maior_n_acidente = vet_acidente_vitimas[0];  </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(maior_n_acidente &lt; vet_acidente_vitimas[i]){</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>            maior_n_acidente = vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       }</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'> }</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>&nbsp;</span></p>

<p class=MsoNormal>Nesse código exemplificando em imagens passo a passo temos
algo como:</p>

<p class=MsoNormal><img border=0 width=566 height=100 id="Imagem 8"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image005.jpg"></p>

<p class=MsoNormal>Para essa interação do laço, comparamos a variável maior_n_acidente
com o vetor vet_acidente_vitimas na posição i que nesse instante representa a
posição 0, ou seja 633 é menor que 633? A resposta será negativa e iremos para
o próximo passo do laço:</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><img border=0 width=566 height=128 id="Imagem 9"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image006.jpg"></p>

<p class=MsoNormal>Para essa interação do laço, comparamos a variável
maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse
instante representa a posição 1, ou seja 633 é menor que 788? A resposta é sim,
então a variável maior_n_acidente irá receber esse novo valor que é o 788.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Próximo passo do laço:</p>

<p class=MsoNormal><img border=0 width=567 height=77 id="Imagem 10"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image007.jpg"></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Para essa interação do laço, comparamos a variável
maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse
instante representa a posição 2, ou seja 788 (que é novo valor da variável
maior_n_acidente) é menor que 101? Não, portanto não se faz nada e passa para o
próximo passo.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Próximo passo do laço:</p>

<p class=MsoNormal><img border=0 width=567 height=81 id="Imagem 11"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image008.jpg"></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Para essa interação do laço, comparamos a variável
maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse
instante representa a posição 3, ou seja 788 é menor que 754? Não, portanto não
se faz nada e passa para o próximo passo.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Próximo passo do laço:</p>

<p class=MsoNormal><img border=0 width=566 height=79 id="Imagem 12"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image009.jpg"></p>

<p class=MsoNormal>Para essa interação do laço, comparamos a variável
maior_n_acidente com o vetor vet_acidente_vitimas na posição i que nesse
instante representa a posição 4, ou seja 788 é menor que 99? Não, portanto não
se toma nenhuma ação.</p>

<p class=MsoNormal>E assim chegamos ao fim do laço, após percorrer todo o vetor
essa lógica descobriu que o maior número de vítimas de acidentes é 788.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Descobrimos o valor do maior número de vítimas, porém pede-se
também o código da cidade que se teve esse maior números de acidentes, e esse
valor se encontra em outro vetor.</p>

<p class=MsoNormal>Basta declararmos uma variável antes do laço para receber o
código da cidade, caso ele encontre um novo valor de maior, recebe também o
valor do código da mesma posição do vetor de número de acidentes, assim como no
código abaixo:</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> maior_n_acidente = vet_acidente_vitimas[0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> cod_cid_maior_acid = vet_codigo_cidade[0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>  </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(maior_n_acidente &lt; vet_acidente_vitimas[i]){</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     maior_n_acidente = vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     cod_cid_maior_acid = vet_codigo_cidade[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   }</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>}</span></p>

<p class=MsoNormal>Assim temos agora o código da cidade que tem o maior número
de acidentes, basta exibi-los agora.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A cidade com maior indíce de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>,
cod_cid_maior_acid);</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>printf(</span><span style='font-size:10.0pt;line-height:
107%;font-family:Consolas;color:#2A00FF'>&quot;\nE o número de acidentes é:
%d&quot;</span><span style='font-size:10.0pt;line-height:107%;font-family:Consolas;
color:black'>, maior_n_acidente);</span></p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>&nbsp;</span></p>

<h2>Lógica de menor valor de um vetor:</h2>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>A lógica de menor é idêntica a lógica de maior, porém invertemos
o sinal de comparação.</p>

<p class=MsoNormal>Primeiro vamos pegar a primeira posição do vetor que
queremos comparar, declarando uma nova variável que irá receber esse valor.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal><b><span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:#7F0055'>int</span></b><span style='font-size:10.0pt;
line-height:107%;font-family:Consolas;color:black'> menor_n_acidente =
vet_acidente_vitimas[0];</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>&nbsp;</span></p>

<p class=MsoNormal>Vamos considerar que ele por enquanto é o menor valor de
nosso vetor. Varremos o vetor posição por posição e se esse valor for maior que
o próximo valor quer dizer que ele deve receber esse novo valor pois esse novo
é menor que ele, e no fim o <span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:black'>menor_n_acidente</span> ficará com o menor
valor de todo o vetor.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Teremos o código:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> menor_n_acidente = vet_acidente_vitimas[0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(menor_n_acidente &gt; vet_acidente_vitimas[i]) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>            menor_n_acidente = vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        }</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>     }</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>&nbsp;</span></p>

<p class=MsoNormal>Creio que não seja mais necessário exemplificar através das
imagens como fizemos com a lógica do maior, pois é extremamente parecida. </p>

<p class=MsoNormal>Assim como no problema anterior, vamos necessitar do código
da cidade, então basta declaramos uma nova variável para receber o código da
cidade, e depois exibir esse resultado, no fim temos o seguinte código para
esse relatório.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> menor_n_acidente = vet_acidente_vitimas[0]; </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> cod_cid_menor_acid = vet_codigo_cidade[0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(menor_n_acidente &gt; vet_acidente_vitimas[i]) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        menor_n_acidente = vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        cod_cid_menor_acid = vet_codigo_cidade[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A cidade com  menor índice de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>,
cod_cid_menor_acid);</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>printf(</span><span style='font-size:10.0pt;line-height:
107%;font-family:Consolas;color:#2A00FF'>&quot;\nE o número de acidentes é:
%d&quot;</span><span style='font-size:10.0pt;line-height:107%;font-family:Consolas;
color:black'>, menor_n_acidente);</span></p>

<p class=MsoNormal>&nbsp;</p>

<h2>Calcular a média de veículos:</h2>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>O segundo pedido “qual a média de veículos nas cidades
juntas” é um problema dos mais simples, para saber a média de veículos, basta
somar todos os valores do vetor <span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:black'>vet_numero_veiculos</span> e depois dividir
pela quantidade de cidade, que é representada pela variável <span
style='font-size:10.0pt;line-height:107%;font-family:Consolas;color:black'>num_cidade.</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> total_veiculos = 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>  total_veiculos = total_veiculos + vet_numero_veiculos[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>float</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> media_veiculo = total_veiculos / num_cidade;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A méida de veiculos nas cidades juntas é: %.1f&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, media_veiculo);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<h2>Lógica de média com condicionais e contador:</h2>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>No último problema, “qual a média de acidentes de
trânsito nas cidades com menos de 2000 veículos de passeio” temos um pedido um
pouco mais complexo, que utiliza os conceitos que já aprendemos como média,
condicionais dentro do laço e contadores.  </p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Então assim como no problema da média, devemos
declarar uma variável que irá somar todos os valores do vetor <span
style='font-size:10.0pt;font-family:Consolas;color:black;background:#E8F2FE'>vet_acidente_vitimas</span>,
desde que a cidade tenha menos que 2000 veículos.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> total_acident_transito = 0</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Visualmente temos que somar os valores do <span
style='font-size:10.0pt;font-family:Consolas;color:black;background:#E8F2FE'>vet_acidente_vitimas</span>,
apenas os valores circulados, pois eles representam a mesma posição do <span
style='font-size:10.0pt;font-family:Consolas;color:black;background:#E8F2FE'>vet_numero_veiculos</span>
os valores que são menores que 2000.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><img border=0 width=595 height=116 id="Imagem 4"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image010.jpg"></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Então devemos fazer um laço comparando o i da
posição do vetor <span style='font-size:10.0pt;font-family:Consolas;color:black;
background:#E8F2FE'>vet_numero_veiculos</span> ser menor que 2000, mas devemos
somar os valores da posição i do vetor <span style='font-size:10.0pt;
font-family:Consolas;color:black;background:#E8F2FE'>vet_acidente_vitimas</span>.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Então temos o seguinte código:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> total_acident_transito = 0; </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(vet_numero_veiculos[i] &lt; 2000) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>      total_acident_transito = total_acident_transito +
vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>      </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Com essa lógica conseguimos somar todos os
acidentes de trânsitos para cidades com menos de 2000 veículos, porém ainda não
é esse valor que se pede o problema<a name="_Hlk18073507">, e sim</a> a média
desse valor, e agora não poderemos tirar a média com o valor <span
style='font-size:10.0pt;font-family:Consolas;color:black;background:#E8F2FE'>num_cidade</span>,
pois não são todas as cidades que possuem menos de 2000 veículos.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Para resolver esse problema, precisamos descobrir
também a quantidade de cidades com menos de 2000 veículos, pra isso vamos
precisar de um contador.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055;background:#E8F2FE'>int</span></b><span style='font-size:10.0pt;
font-family:Consolas;color:black;background:#E8F2FE'> count_cidades_menor_2000
= 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black;background:#E8F2FE'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>E a lógica para apenas contar a quantidade de
cidade com menos de 2000 veículos ficaria assim:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> count_cidades_menor_2000 = 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(vet_numero_veiculos[i] &lt; 2000) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>         count_cidades_menor_2000++;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Assim descobrimos a quantidade de cidades que deverá
ser utilizada na média. </p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>E podemos resolver esse problema com um laço
apenas, com um código final assim:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> total_acident_transito = 0; </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> count_cidades_menor_2000 = 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>&nbsp;</span></b></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(vet_numero_veiculos[i] &lt; 2000) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>      total_acident_transito = total_acident_transito +
vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>      count_cidades_menor_2000++;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Agora com esses dois valores, retiramos a média:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>float</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> media_acidente_transito = total_acident_transito /
count_cidades_menor_2000;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>E finalizando, exibimos esse resultado ao usuário:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A média de acidentes de trânsito em cidades com menos de
2000 veículos é: %.1f&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, media_acidente_transito);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<h2>Primeira versão:</h2>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Assim terminamos a primeira versão do nosso
problema com o código completo:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>#include</span></b><span style='font-size:10.0pt;font-family:
Consolas;color:black'> </span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&lt;stdio.h&gt;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> main() {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> num_cidade;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;==== IBGE ==== \n \n&quot;</span><span style='font-size:
10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;Digite a quantidade de cidades a serem cadastradas: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> scanf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, &amp;num_cidade); </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:#3F7F5F'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\nAgora digite os dados da cidade: \n\n&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_codigo_cidade[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_numero_veiculos[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> vet_acidente_vitimas[num_cidade];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;------------------------------&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\nCadastro da cidade: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, i+1);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\nDigite o código da cidade: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   scanf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, &amp;vet_codigo_cidade[i]);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;Digite o número de veiculos de passeio da cidade:&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   scanf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, &amp;vet_numero_veiculos[i]);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;Digite o número de acidentes de trânsito com
vítimas:&quot;</span><span style='font-size:10.0pt;font-family:Consolas;
color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   scanf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, &amp;vet_acidente_vitimas[i]);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\nRELATÓRIOS: \n\n&quot;</span><span style='font-size:
10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\n-------------------\n\n&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> maior_n_acidente = vet_acidente_vitimas[0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> cod_cid_maior_acid = vet_codigo_cidade[0</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(maior_n_acidente &lt; vet_acidente_vitimas[i]){</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     maior_n_acidente = vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     cod_cid_maior_acid = vet_codigo_cidade[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A cidade com maior indíce de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, cod_cid_maior_acid);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\nE o número de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, maior_n_acidente);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\n-------------------\n\n&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> menor_n_acidente = vet_acidente_vitimas[0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> cod_cid_menor_acid = vet_codigo_cidade[0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(menor_n_acidente &gt; vet_acidente_vitimas[i]) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>      menor_n_acidente = vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>      cod_cid_menor_acid = vet_codigo_cidade[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'> <span
style='color:black'>}</span></span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A cidade com  menor indíce de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>,
cod_cid_menor_acid);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\nE o número de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, menor_n_acidente);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\n-------------------\n\n&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> total_veiculos = 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   total_veiculos = total_veiculos + vet_numero_veiculos[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>float</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> media_veiculo = total_veiculos / num_cidade;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A méida de veiculos nas cidades juntas é: %.1f&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, media_veiculo);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\n-------------------\n\n&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> total_acident_transito = 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> count_cidades_menor_2000 = 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(vet_numero_veiculos[i] &lt; 2000) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     total_acident_transito = total_acident_transito +
vet_acidente_vitimas[i];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     count_cidades_menor_2000++;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>float</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> media_acidente_transito = total_acident_transito /
count_cidades_menor_2000;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A méida de acidentes de trânsito em cidades com menos de
2000 veículos é: %.1f&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, media_acidente_transito);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>return</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Essa primeira versão do código pode ser encontrada
no github no endereço:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><a
href="https://github.com/luizagostinhoms/IBGE-resolucao1-vetores">https://github.com/luizagostinhoms/IBGE-resolucao1-vetores</a></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span class=MsoHyperlink><span style='text-decoration:
 none'>&nbsp;</span></span></p>

<h1>Segunda Solução – utilizando matriz.</h1>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Para a segunda solução vamos utilizar ao invés de três
vetores, apenas uma variável do tipo matriz, assim diminuindo um pouco a
lógica.</p>

<p class=MsoNormal>Da mesma maneira da primeira solução, devemos saber a
quantidade de cidades que vamos cadastrar pois assim como os vetores, a matriz
também tem um tamanho fixo.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> main() {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> num_cidade;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;==== IBGE ==== \n \n&quot;</span><span style='font-size:
10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;Digite a quantidade de cidades a serem cadastradas: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>    scanf(</span><span style='font-size:10.0pt;
line-height:107%;font-family:Consolas;color:#2A00FF'>&quot;%d&quot;</span><span
style='font-size:10.0pt;line-height:107%;font-family:Consolas;color:black'>,
&amp;num_cidade); </span><span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:#3F7F5F'>// numero de cidades a ser cadastradas</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:#3F7F5F'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>return</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> 0;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal><u><span style='text-decoration:none'>&nbsp;</span></u></p>

<p class=MsoNormal>Assim a variável declarada num_cidade, receberá a quantidade
de cidades que o usuário deseja cadastrar.</p>

<p class=MsoNormal>Como a problema necessita de 3 informações, podemos então
definir que a matriz terá um tamanho de Nx3, ou seja a quantidade de linhas
definido pela variável num_cidade e três colunas, cada uma para uma informação:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal><b><span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:#7F0055'>int</span></b><span style='font-size:10.0pt;
line-height:107%;font-family:Consolas;color:black'> cidades[num_cidade][3];</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>&nbsp;</span></p>

<p class=MsoNormal>Vamos definir que na coluna [0] teremos o código da cidade,
na coluna [1] teremos a quantidade de veículos e na coluna [2] teremos a
quantidade de acidentes de trânsito com vítima. </p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Visualmente teremos algo como (caso o número de cidades a
serem cadastradas seja 5):</p>

<p class=MsoNormal><img border=0 width=397 height=284 id="Imagem 5"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image011.jpg"></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Assim cada linha agora representa uma cidade, e
cada coluna sua informação então na linha 4 temos:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal>Cidade:</p>

<p class=MsoListParagraphCxSpFirst style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Código da cidade: 66</p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Número de veículos: 899</p>

<p class=MsoListParagraphCxSpMiddle style='text-indent:-18.0pt'><span
style='font-family:Symbol'>·<span style='font:7.0pt "Times New Roman"'>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
</span></span>Número de acidentes com vítimas: 99</p>

<p class=MsoListParagraphCxSpMiddle>&nbsp;</p>

<p class=MsoListParagraphCxSpMiddle>&nbsp;</p>

<p class=MsoListParagraphCxSpLast style='margin-left:0cm'>Conseguiremos
trabalhar apenas com uma variável, que é a matriz cidade, agora basta
implementar a lógica para preencher a matriz.</p>

<p class=MsoNormal>Iremos fazer um laço utilizando o ‘for’, até a quantidade de
cidades que queremos cadastrar, recebidas pela variável num_cidade, e vamos preencher
a matriz nas posições das colunas [0], [1] e [2], os valores correspondentes
para o código da cidade,  o número de veículos e o número de acidentes de
transito com vítimas.</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>Nosso código até agora ficaria dessa forma:</p>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> main() {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> num_cidade;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;==== IBGE ==== \n \n&quot;</span><span style='font-size:
10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;Digite a quantidade de cidades a serem cadastradas: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    scanf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;font-family:
Consolas;color:black'>, &amp;num_cidade); </span><span style='font-size:10.0pt;
font-family:Consolas;color:#3F7F5F'>// numero de cidades a ser cadastradas</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'> </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\n\nAgora digite os dados da cidade: \n\n&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> cidades[num_cidade][3]; </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>     </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;------------------------------&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;\n\nCadastro da cidade: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, i+1);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;\nDigite o código da cidade: &quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        scanf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;
font-family:Consolas;color:black'>, &amp;cidades[i][0]);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;Digite o número de veiculos de passeio da
cidade:&quot;</span><span style='font-size:10.0pt;font-family:Consolas;
color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        scanf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;
font-family:Consolas;color:black'>, &amp;cidades[i][1]);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        printf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;Digite o número de acidentes de trânsito com
vítimas:&quot;</span><span style='font-size:10.0pt;font-family:Consolas;
color:black'>);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        scanf(</span><span style='font-size:10.0pt;font-family:
Consolas;color:#2A00FF'>&quot;%d&quot;</span><span style='font-size:10.0pt;
font-family:Consolas;color:black'>, &amp;cidades[i][2]);</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>    }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>  </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>return</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> 0;</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>}</span></p>

<p class=MsoNormal><span style='font-size:10.0pt;line-height:107%;font-family:
Consolas;color:black'>&nbsp;</span></p>

<p class=MsoNormal>Com isso temos a lógica de captar as cidades, devemos então
agora adaptar nossas lógicas de relatórios para comportar a matriz ao invés dos
vetores, vamos utilizar as mesmas fórmulas da primeira solução que utiliza
vetores.</p>

<p class=MsoListParagraph style='margin-left:0cm'>&nbsp;</p>

<h2>Lógica de maior:</h2>

<p class=MsoNormal>&nbsp;</p>

<p class=MsoNormal>A lógica de maior irá funcionar de forma semelhante na
matriz como fizemos com os vetores na primeira solução, teremos que percorrer
as linhas da matriz através do laço, porém iremos comparar a coluna específica que
identifica o número de acidentes de trânsito com vítimas, ou seja a coluna [2].</p>

<p class=MsoNormal>Vamos declarar uma variável que irá receber a primeira
posição da matriz correspondente ao número de acidentes e outra para receber o
código da cidade:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> maior_n_acidente = cidades[0][2];  </span></p>

<p class=MsoNormal><b><span style='font-size:10.0pt;line-height:107%;
font-family:Consolas;color:#7F0055'>int</span></b><span style='font-size:10.0pt;
line-height:107%;font-family:Consolas;color:black'> cod_cid_maior_acid =
cidades[0][0]; </span></p>

<p class=MsoListParagraphCxSpFirst style='margin-left:0cm'>&nbsp;</p>

<p class=MsoListParagraphCxSpLast style='margin-left:0cm'>Visualmente temos:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='color:blue'><img border=0 width=324
height=169 id="Imagem 14"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image012.jpg"></span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Na matriz, no nosso problema iremos sempre
percorrer apenas as linhas, pois definimos que as colunas sempre serão fixa, então
devemos percorrer as linhas e comparar a coluna [2] com a variável maior_n_acidente:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><img border=0 width=359 height=269 id="Imagem 7"
src="Desenvolvimento%20projeto%20IBGE%20explicação%202_arquivos/image013.jpg"></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Em código teremos:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>   </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(maior_n_acidente &lt; cidades[i][2]){ </span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        maior_n_acidente = cidades[i][2];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>        cod_cid_maior_acid = cidades[i][0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Se a variável maior_n_acidente for menor que a
matriz cidade na linha [i] na coluna [2] então ele receberá esse novo valor, no
fim de percorrer toda as linhas da matriz, teremos o maior valor da coluna 2 da
matriz.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Basta exibir as informações captadas:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;A cidade com maior índice de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>,
cod_cid_maior_acid);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>printf(</span><span style='font-size:10.0pt;font-family:Consolas;
color:#2A00FF'>&quot;\nE o número de acidentes é: %d&quot;</span><span
style='font-size:10.0pt;font-family:Consolas;color:black'>, maior_n_acidente);</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<h2>Lógica de menor:</h2>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Assim como na lógica de maior basta invertemos o
sinal de comparação, e comparar a mesma coluna, então teremos:</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> menor_n_acidente = cidades[0][2];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> cod_cid_menor_acid = cidades[0][0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>for</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> (</span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>int</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'> i = 0; i &lt; num_cidade; i++) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    </span><b><span style='font-size:10.0pt;font-family:Consolas;
color:#7F0055'>if</span></b><span style='font-size:10.0pt;font-family:Consolas;
color:black'>(menor_n_acidente &gt; cidades[i][2]) {</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>       menor_n_acidente = cidades[i][2];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>      cod_cid_menor_acid = cidades[i][0];</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>    }</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>}</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'><span style='font-size:10.0pt;font-family:Consolas;
color:black'>&nbsp;</span></p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>Se a variável menor_n_acidente for maior que a
matriz na posição [i][2], ele receberá seu novo valor.</p>

<p class=MsoNormal style='margin-bottom:0cm;margin-bottom:.0001pt;line-height:
normal;text-autospace:none'>&nbsp;</p>

</div>

</body>

</html>
