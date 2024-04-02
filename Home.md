En el siguiente reporte, se explicará todo el proceso de diseño, desarrollo e implementación del Workshop N°4 de la clase de Automatización y Control de Procesos. 
## Diseño
Para el proceso del diseño, lo primero que se realizó fue el diagrama lógico, en el cuál se ingresan 4 entradas, que corresponden a cada estado del tanque. 
La nomenclatura para las entradas que usamos fue: 
* a corresponde al sensor de tanque vacío.
* b corresponde al sensor al nivel mínimo de llenado.
* c corresponde al sensor de cuando el tanque está lleno en su totalidad.

A continuación, se explicarán los distintos estados con su funcionamiento, entradas y salidas, para cumplir los requisitos del taller.
En las columnas de a, b y c, tenemos las entradas. Que en el taller corresponden a los sensores b1, b2, b3. Las columnas restantes, son las salidas:
* Co corresponde al estado correcto.
* MA corresponde al estado de muy alto.
* MB corresponde al estado de muy bajo.
* V corresponde al estado de vacío.
* E corresponde al estado de error.

Así se cumplen los requisitos
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/diego/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/diego/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:"\.";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{border:.5pt solid windowtext;}
.xl66
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl67
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:none;}
.xl68
	{text-align:center;
	vertical-align:middle;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl69
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl70
	{text-align:center;
	vertical-align:middle;}
.xl71
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:none;}
.xl72
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
.xl73
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl74
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:.5pt solid windowtext;
	border-bottom:.5pt solid windowtext;
	border-left:none;}
.xl75
	{font-weight:700;
	border-top:.5pt solid windowtext;
	border-right:.5pt solid windowtext;
	border-bottom:none;
	border-left:.5pt solid windowtext;}
.xl76
	{font-weight:700;
	border-top:.5pt solid windowtext;
	border-right:none;
	border-bottom:.5pt solid windowtext;
	border-left:.5pt solid windowtext;}
-->

</head>

<body link="#467886" vlink="#96607D">


  | a (b1) | b (b2) | c (b3) | Co | MA | MB | V | E
-- | -- | -- | -- | -- | -- | -- | -- | --
0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 0
1 | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 1
2 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1
3 | 0 | 1 | 1 | 0 | 0 | 0 | 0 | 1
4 | 1 | 0 | 0 | 0 | 0 | 1 | 0 | 0
5 | 1 | 0 | 1 | 0 | 0 | 0 | 0 | 1
6 | 1 | 1 | 0 | 1 | 0 | 0 | 0 | 0
7 | 1 | 1 | 1 | 0 | 1 | 0 | 0 | 0

![W4](https://github.com/Dikid16/Workshop-4/assets/65243655/d2f878ff-0ed0-4c05-9160-23d2a51f8d29)

Con base en el diseño anterior, se implementó en CODESYS el diagrama ladder de la siguiente manera:
![Captura de pantalla 2024-03-31 192930](https://github.com/Dikid16/Workshop-4/assets/102059573/d1d2b75b-6e60-4631-9676-9e89f3932eae)

Cada una de las variables que se observan son de tipo boleano y aplicando la lógica se pudo objervar el funcionamiento de la automatización del tanque.
Además, se agregó cómo se vería el proceso de forma visual:

Tanque vacio

![VacioCode](https://github.com/Dikid16/Workshop-4/assets/102059573/cee53c52-08e4-4cc8-a3c5-e034d650366c)

Tanque con nivel muy bajo

![Visualiza](https://github.com/Dikid16/Workshop-4/assets/102059573/7c9069f0-0dbc-4d80-9e46-bc1a0a35685d)

Tanque con nivel correcto

![CorrectoCode](https://github.com/Dikid16/Workshop-4/assets/102059573/8b8d8816-b828-48b8-864a-147798ea3e93)

Tanque con nivel muy alto

![LlenoCode](https://github.com/Dikid16/Workshop-4/assets/102059573/1b27884e-36db-47a9-b3d9-bb2a57a7306e)

Error en los sensores

![ErrorCode](https://github.com/Dikid16/Workshop-4/assets/102059573/ad0884da-6f64-4b49-a05f-1c0f217ff111)

Para tener una guía de la construcción física del prototipo, se realizó un diseño haciendo uso de la herrammienta de Tinkercad utilizando los elementos necesarios como los leds, resistencias, switches y cables. Esto con el objetivo de ahorrar tiempo y recursos a la hora de la implementación real.
![Fantabulous Uusam](https://github.com/Dikid16/Workshop-4/assets/102059573/ea0a1953-43a9-4d9f-afa1-b050da109cce)

## Implementación
Teniendo en cuenta el diseño en Tinkercad, se consiguieron cada uno de los materiales necesarios para la construcción del prototipo. Ya teniendo todo lo necesario como la programación en OpenPLC con la lógica del diseño de automatización, el Arduino UNO y la protoboard, se transfirió el código al arduino desde OpenPLC, haciendo coincidir las variables de entrada y salida creadas con las entradas y salidas digitales del arduino. De esta forma, el siguiente paso es realizar las conexiones teniendo en cuenta que estas deben estar en los pines del arduino adecuados.
Entonces al terminar con la construcción del prototipo lo único que queda es comprobar que al mover los switches sigue la lógica del diseño realizado.
También cabe resaltar que se nos presentaron unos errores al usar las salidas analógicas al momento de correr el programa en OpenPLC, por lo que añadimos una entrada digital en la configuración antes de subirlo al Arduino, lo que le dio solución al problema. Ya que inicialmente, la documentación nos brinda solo 4 salidas digitales y requeriamos 5.
## Pruebas
![Vacio](https://github.com/Dikid16/Workshop-4/assets/102059573/9536c235-c49a-43e4-9a0c-f0178c2b6a25)
![Bajo](https://github.com/Dikid16/Workshop-4/assets/102059573/d9ddbe37-c344-414f-b184-803413cc8581)
![Correcto](https://github.com/Dikid16/Workshop-4/assets/102059573/2d190d37-6912-47a0-9182-5e167a78a39d)
![Alto](https://github.com/Dikid16/Workshop-4/assets/102059573/6c813262-5c8e-44ab-a985-6e68de42b53c)
![Error](https://github.com/Dikid16/Workshop-4/assets/102059573/7597e194-9bb7-4a46-ba4d-601a6ab4d8e2)
</body>

</html>