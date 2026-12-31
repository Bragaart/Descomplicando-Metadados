# 🎯 Objetivo 

Este projeto não foi criado apenas para exibir códigos ou ferramentas técnicas, mas para servir como uma ponte.

No mundo da tecnologia, é comum que a Cibersegurança pareça um "bicho de sete cabeças", cheia de termos complicados e ferramentas misteriosas. Meu objetivo aqui é o oposto: democratizar o conhecimento sobre segurança digital.

# 💡 Por que este trabalho existe?  
  
Acredito que a segurança de alto nível só é verdadeiramente eficaz quando qualquer pessoa — seja um estudante, um profissional de outra área ou alguém que apenas usa o celular no dia a dia — consegue entender os riscos aos quais está exposta e, principalmente, como se proteger.

O que você encontrará aqui: 
  
🗣️ Linguagem Simples: Explicações diretas, usando exemplos do cotidiano (como livros e etiquetas) em vez de siglas difíceis.  
  
🛠️ Conhecimento Prático: Guias que ensinam você a enxergar o que está "escondido" nos seus arquivos e como apagar esses rastros.  
  
🛡️ Segurança para Todos: Um espaço onde a Perícia Cibernética e a Privacidade deixam de ser temas de filme e se tornam ferramentas reais para proteger a sua identidade digital.  
  
"Minha missão é transformar a complexidade da Cibersegurança em clareza, garantindo que a tecnologia seja uma ferramenta de liberdade, e não uma ameaça oculta."  


# 🔍 O que são Metadados ?  

Para entender esse conceito, é importante explicar a diferença entre dados e metadados.Os dados são a informação principal, e os metadados são as informações extras que vem atrelados ao dado, um exemplo disso é um livro, os dados seriam o texto/história nele presente, e os metadados seriam a capa, autor e o índice.  

#  📑 Qual a função dos metadados ?   

* Organizar: A organização serve para separar os dados e deixar com que eles fiquem agrupados por categorias (ex: Praia, Músicas,fotos), fazendo assim a contextualização deles:

* Identificar: Se a organização separa as coisas em "tickets" (como pastas ou datas), a identificação é o que lê e mostra o conteúdo do jeito certo. É ela que reconhece se aquele arquivo enviado para a rede social é uma foto ou um vídeo, tratando cada um como ele deve ser exibido.  

* Proteção e Rastro: A função é saber quem mexeu e se é verdade. O metadado funciona como uma "câmera de segurança" do arquivo, ele registra quem criou, quem editou por último e se alguém tentou falsificar a data. Isso garante que a informação é confiável e mostra o caminho que ela percorreu.

#  🗂️ Tipos de metadados

* Estruturado: Imagine um “Quebra-Cabeças”  nele só podem ser encaixadas as peças certas, no caso dos metadados estruturados é a mesma coisa, nele já vem uma pré-definição de metadados que podem caber, um exemplo disso seria, CPF, Telefone,Endereço.   
  
* Não estruturado: Diferente do “Estruturado” o Não estruturado permite que você possa encaixar quantas peças quiser, colocando assim todo tipo de informação de metadados.

* Semiestruturado: Ele seria o meio-termo entre os outros dois,ele não é rígido, mas também não é bagunçado como uma folha em branco. Ele possui “Etiquetas” para dizer o que cada coisa é

* Descritivo: Esse metadado é muito importante visto que ele é responsável por etiquetar tudo e separar para que fique tudo de maneira organizada.

* Administrativo: O administrativo é responsável por controlar o tempo de vida daquela informação e quem pode mexer nela, como uma data de validade ou mesmo um histórico de quem modificou o arquivo.

#  🕵🏻 Metadados como Vetor de Reconhecimento da Perícia Cibernética 

Os metadados desempenham um papel crucial na perícia, pois com eles é possível rastrear o passado. Através dessas informações, conseguimos identificar se um documento foi alterado para encobrir rastros ou se a sua história digital condiz com a realidade e sem eles seria como navegar no escuro.

Principais vetores de Reconhecimento 

* A Prova Geográfica: Uma simples foto pode revelar as coordenadas de GPS de onde o suspeito estava.

* A Linha do Tempo: Os metadados provam se um arquivo foi criado na hora do crime ou se ele foi forjado depois do acontecimento.

* A Autoria: Eles revelam qual computador ou usuário gerou aquele arquivo, sendo responsável por ligar o crime ao autor. 

# 🚀 Mostrando na Prática 

Minha vez !

Como o objetivo desta prática é demonstrar como funciona, vou mostrar os metadados através de uma ferramenta chamada ExifTool, essa ferramenta já vem no Kali Linux, (ferramenta de profissionais da segurança). 
  
Normalmente as informações estão espalhadas por categorias, mas como o intuito é demonstrar eu fiz questão de deixar separado em verde para facilitar a visualização. Eu Censurei as informações mais importantes, já que eu não quero me expor, mas o mesmo serve como exemplo de demonstração de como funciona os metadados.


<p align="center">
  <img width="500" alt="fotometadados" src="https://github.com/user-attachments/assets/113795c2-1ad5-440b-8582-86de9d32babf" />
</p>


Sua vez !

Como eu não sei a sua experiência na área, basta usar o seguinte site:

⚠️ Dica de Segurança: Como você está enviando sua foto para um site na internet, evite fazer isso com fotos muito íntimas ou documentos ultra-secretos.

[ExifMeta.com](https://exifmeta.com/)

Nele é possível realizar a verificação de metadados  
  
Basta colocar a imagem e logo após irá carregar todas as informações sobre a foto. 
  
Inclusive se você quiser saber se a foto que colocou apresenta informações de GPS, basta procurar pela opção “EXIF” e depois procurar pela seguinte informação na tabela esquerda “GPSLatitude”, caso não encontre a sua câmera está bloqueada para a opção de localização (Não a mude).


# 🛡️ Guia de Sanitização (Privacy) / Privacidade  

Existem formas simples de tirar essa "etiqueta" antes de enviar o arquivo para alguém ou postar na internet:

* No Computador (Windows): Clique com o botão direito no arquivo > Propriedades > Detalhes > e clique no link azul "Remover Propriedades e Informações Pessoais".

* No Celular: Antes de enviar uma foto, verifique nas configurações da câmera se a "Localização/GPS" está desativada.

As seguintes ferramentas realizam a "faxina pesada", apagando tudo o que é invisível e deixando apenas o que você realmente quer mostrar.

# ⚖️ Metadados e LGPD

Metadados como autor, localização por GPS e data podem identificar uma pessoa e, nesse caso, são dados pessoais (LGPD, art. 5º, I). Antes de compartilhar arquivos, a organização deve manter apenas o necessário (art. 6º, III) e adotar medidas de segurança (art. 46), como a remoção de metadados.

# 🛠️ Ferramentas

* MAT2 (Metadata Archival Toolkit): É a ferramenta favorita de quem preza por privacidade total. Ela é capaz de limpar metadados de quase qualquer tipo de arquivo (PDF, vídeos, imagens e documentos Office).

* ExifTool: A ferramenta que usamos por trás das câmeras. É a mais poderosa do mundo para ler e apagar metadados, usada por peritos digitais.

