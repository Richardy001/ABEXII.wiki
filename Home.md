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



## 2.2 Requisitos funcionais
### 2.2.1 Diagramas de casos de uso (Modelo UML de Casos de Uso)
```diff
@startuml

actor "Usuário Purivigor" as User
actor "Admin Purivigor" as Admin
actor "Suporte Purivigor" as Support

left to right direction

rectangle "Casos de Uso Purivigor" {
  User --> (Cadastrar Usuário)
  User --> (Autenticar Usuário)
  User --> (Buscar Produtos)
  User --> (Filtrar Produtos por Categoria)
  User --> (Filtrar Produtos por Promoções e Valores)
  User --> (Oferecer Frete Grátis)
  User --> (Agendar Entrega)
  User --> (Adicionar Produto ao Carrinho)
  User --> (Gerenciar Carrinho)
  User --> (Realizar Pagamento na Entrega)
  User --> (Realizar Pagamento pelo Aplicativo)
  User --> (Visualizar Detalhes do Produto)
  User --> (Rastrear Pedido)
  User --> (Avaliar Produto)
  User --> (Relatar Problema)
  User --> (Acessar Suporte pelo Aplicativo)
  User --> (Acessar Suporte pelo WhatsApp)

  Admin --> (Gerenciar Catálogo)
  Admin --> (Gerenciar Pedidos)

  Support --> (Receber Relato de Problema)
}

@enduml
```

Local e data: 
Chapeco, 19.10.2023 

Introdução
Projeto de software ABEXII
