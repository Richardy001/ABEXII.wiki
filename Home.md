                            **_EM CONSTRUÇÃO_**
<tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td>
             <img
          src=https://github.com/radamesp7/UnoEngenharia-I-2023/blob/main/BRASAO_UNO_AZUL.png align=right
             width="70"
             height="85" />
            </td>
        </tr>
        <tr>
  </tbody> 

# UNIVERSIDADE COMUNITÁRIA REGIONAL DE CHAPECÓ - UNOCHAPECÓ 
# ESCOLA POLITÉCNICA



                #  ABEX II


## Equipe (engenheiro e desenvolvedores):	
	
Richardy Zaparolli; 

Guilherme Scherer dos Santos; 

Jair Boschetti Júnior; 

João Victor Tonello Figueiro; 

Alisson Souza Schreiner; 

Local e data: 
Chapeco, 19.10.2023 

# 2.1	Resumo do Projeto:

- O Purivigor é um aplicativo intuitivo e prático que oferece uma variedade de produtos naturais, desde alimentos orgânicos até produtos de cuidados pessoais e bem-estar. Com uma interface amigável, os usuários podem navegar facilmente por diferentes categorias, encontrar informações detalhadas sobre os produtos e realizar compras de forma segura. Além disso, o app oferece avaliações de clientes, promoções exclusivas e opções de pagamento convenientes, proporcionando uma experiência completa e confiável para quem busca uma vida mais saudável e sustentável..

# 2.2	Requisitos funcionais


<table style="border-collapse: collapse; width: 100%; color: #000080;">
    <thead style="width: 25%; border: 2px solid black;">
        <th style="width: 25%; border: 2px solid black;">
            Diagrama de Casos de Uso
        </th>
    </thead>
    <tbody style="width: 25%; border: 2px solid black;">
        <tr>
            <td colspan="2" class="bold-title">
              <b>DESCRIÇÃO TEXTUAL DOS CASOS DE USO (Ver: 1.1.1 Descrição Textual.)</b>
Descrição Textual

Joana é uma jovem que se preocupa com sua saúde e bem-estar. Ela gosta de consumir produtos naturais, orgânicos e sustentáveis, mas nem sempre encontra esses produtos nas lojas próximas de sua casa. Um dia, ela descobre o aplicativo Purivigor, que oferece uma variedade de produtos naturais, desde alimentos até cosméticos. Ela decide baixar o app e se cadastrar, usando seu e-mail e senha.

Ao entrar no app, Joana se depara com uma interface amigável e intuitiva, que mostra as principais categorias de produtos, como frutas, verduras, grãos, laticínios, pães, bolos, doces, bebidas, suplementos, higiene, beleza e outros. Ela pode filtrar os produtos por categoria, promoção e valor, e também pode buscar por um produto específico usando a barra de pesquisa. Ela fica impressionada com a variedade e a qualidade dos produtos oferecidos pelo Purivigor, e decide fazer sua primeira compra.

Ela escolhe alguns produtos que lhe interessam e os adiciona ao carrinho. Ela pode ver o valor total de sua compra e o frete, que é grátis para compras acima de R$ 100,00. Ela também pode agendar a entrega para o dia e horário de sua preferência, e escolher a forma de pagamento, que pode ser na entrega ou pelo aplicativo. Ela opta por pagar pelo aplicativo, usando seu cartão de crédito. Ela confirma sua compra e recebe um e-mail com os detalhes do pedido e o código de rastreamento.

No dia da entrega, Joana recebe seus produtos em sua casa, embalados com cuidado e higiene. Ela fica satisfeita com a rapidez e a qualidade do serviço, e decide avaliar os produtos que comprou pelo app. Ela dá notas e comentários para cada produto.
Ela também recebe uma mensagem do Suporte Purivigor, agradecendo sua avaliação e oferecendo assistência caso ela tenha algum problema ou dúvida.

Joana se torna uma cliente fiel do Purivigor, e passa a fazer compras regulares pelo app. Ela também recomenda o app para seus amigos e familiares, que também se interessam pelos remédios e produtos naturais.
![imagem ](https://github.com/Richardy001/ABEXII/blob/main/imagem.jpeg)


## Codigo:

@startuml

actor "Usuário Purivigor" as User
actor "Admin Purivigor" as Admin
actor "Suporte Purivigor" as Support

left to right direction


rectangle "Casos de Uso Purivigor" {

  usecase "Cadastrar Usuário" as cad
  usecase "Autenticar Usuário" as aut
  usecase "Buscar Produtos" as bus
  usecase "Filtrar Produtos por Categoria" as fpc
  usecase "Filtrar Produtos por Promoções e Valores" as fppv
  usecase "Adicionar Produto ao Carrinho" as apc
  usecase "Visualizar Detalhes do Produto" as vdp
  usecase "Gerenciar Carrinho" as gc
  usecase "Pagar Encomenda" as pag
  usecase "Agendar Entrega" as agen
  usecase "Oferecer Frete Grátis" as ofg
  usecase "Realizar Pagamento na Entrega" as rpe
  usecase "Realizar Pagamento pelo Aplicativo" as rpa
  usecase "Relatar Problema" as rp
  usecase "Acessar Suporte pelo Aplicativo" as asa
  usecase "Acessar Suporte pelo WhatsApp" as asw
  usecase "Rastrear Pedido" as ras
  usecase "Avaliar Produto" as ava


  User --> cad
  User --> bus
  User --> vdp
  User --> pag
  User --> rp

  cad ..> aut : include
  bus <.. fpc : extend
  bus <.. fppv : extend
  bus <.. apc : extend
  apc ..> gc : include
  gc <.. agen : extend
  agen <.. ofg : extend
  pag <.. rpe : extend
  pag <.. rpa : extend
  pag ..> ras : include
  ras ..> ava : inlcude
  rp <.. asa : extend
  rp <.. asw : extend

  Admin --> (Gerenciar Catálogo)
  Admin --> (Gerenciar Pedidos)

  Support --> (Receber Relato de Problema)
}

@enduml