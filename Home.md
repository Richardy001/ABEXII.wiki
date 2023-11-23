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



                 ABEX II


Equipe (engenheiro e desenvolvedores):	
	
Richardy Zaparolli; 

Guilherme Scherer dos Santos; 

Jair Boschetti Júnior; 

João Victor Tonello Figueiro; 

Alisson Souza Schreiner; 

Local e data: 
Chapeco, 19.10.2023 

## 2.2	Requisitos funcionais

### 2.2.1	Diagramas de casos de uso (Modelo UML de Casos de Uso)
```diff
- O Purivigor é um aplicativo intuitivo e prático que oferece uma variedade de produtos naturais, desde alimentos orgânicos até produtos de cuidados pessoais e bem-estar. Com uma interface amigável, os usuários podem navegar facilmente por diferentes categorias, encontrar informações detalhadas sobre os produtos e realizar compras de forma segura. Além disso, o app oferece avaliações de clientes, promoções exclusivas e opções de pagamento convenientes, proporcionando uma experiência completa e confiável para quem busca uma vida mais saudável e sustentável..
```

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
Sistema Purivigor:
O sistema "Purivigor" engloba três atores principais: Usuário Purivigor, Admin Purivigor e Suporte Purivigor. Para o Usuário Purivigor, os casos de uso incluem cadastro, autenticação, busca e visualização de produtos, pagamento de encomendas e relato de problemas. Além disso, existem extensões como filtrar produtos por categoria, adicionar produtos ao carrinho, agendar entregas, realizar pagamentos de diferentes formas, rastrear pedidos e avaliar produtos.

Os Admins têm funções específicas, como gerenciar o catálogo de produtos e os pedidos. Já o Suporte Purivigor é responsável por receber relatos de problemas e oferecer assistência. Esses casos de uso delineiam as interações e funcionalidades disponíveis para cada ator no sistema "Purivigor".

![imagem ](https://github.com/Richardy001/ABEXII/blob/main/imagem.jpeg)


##Codigo:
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