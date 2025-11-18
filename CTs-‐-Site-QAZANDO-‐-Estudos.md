CENÁRIOS DE TESTES - QAZANDO

https://automationpratice.com.br/

> **Feature Login**

Cenário: Login com Sucesso

Dado que esteja no Site de teste da Qazando
e esteja na tela de login
Quando digitar os dados do usuário corretamente
Então usuário deve ficar logado na área de usuário

—------
Cenário: Login sem senha

Dado que esteja no Site de teste da Qazando
e esteja na tela de login
Quando digitar os dados do usuário sem a senha
Então Deve aparecer a mensagem “Senha inválida”

—------
Cenário: Login sem email

Dado que esteja no Site de teste da Qazando
e esteja na tela de login
Quando digitar os dados do usuário sem o email
Então Deve aparecer a mensagem “E-mail inválido”

—------
Cenário: Login sem email e senha

Dado que esteja no Site de teste da Qazando
e esteja na tela de login
Quando digitar os dados do usuário sem o email e sem senha
Então Deve aparecer a mensagem “E-mail inválido”

—------
Cenário: Botão Ainda Não tem conta

Dado que esteja no Site de teste da Qazando
e esteja na tela de login
Quando selecionar a opção Ainda não tem conta
Então Deve ir para a página de cadastro de novo usuário


> **Feature Cadastro**

Cenário: Cadastrado com Sucesso

Dado que esteja no Site de teste da Qazando
e esteja na tela de Cadastro
Quando Digitar os dados corretamente
Então Deve informar que o cadastro foi realizado e ir para a tela do usuário

—------
Cenário: Cadastrado com senha insuficiente

Dado que esteja no Site de teste da Qazando
e esteja na tela de Cadastro
Quando Digitar os dados com senha inferior a 6 dígitos
Então Deve informar o texto “O campo senha deve ter pelo menos 6 dígitos”

—------
Cenário: Cadastrado com email em formato invalido

Dado que esteja no Site de teste da Qazando
e esteja na tela de Cadastro
Quando Digitar os dados com email em formato invalido
Então Deve informar o texto “O campo email deve ser preenchido corretamente”

> **Feature Main**

Cenário: Opção Promoções Especiais disponíveis—

Dado que esteja no Site de teste da Qazando
Quando selecionar a opção “Aproveitar” no topo da tela
Então pagina deve ser direcionada para o Shop

—------
Cenário: Opção Electronics—

Dado que esteja no Site de teste da Qazando
e esteja na tela principal
Quando selecionar Menu suspenso Home > Electronics
Então pagina deve ser direcionada para o site com final Electronics

—------
Cenário: Dashboard Logado–

Dado que esteja no Site de teste da Qazando
e esteja logado com algum usuário
Quando selecionar Menu suspenso Pages > Customer DashBoard
Então pagina deve ser direcionada para a área DashBoard

—------
Cenário: Dashboard com usuário Não Logado–

Dado que esteja no Site de teste da Qazando
e esteja na tela principal
Quando selecionar Menu suspenso Pages > Customer DashBoard
Então pagina deve ser direcionada para a área de Login

—------
Cenário: Página About Us–

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Pages > About Us
Então pagina deve ser direcionada para a área “Sobre a QAZANDO”






—------
Cenário: Página Contact Us Two–

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Pages > Contact Us Two
Então pagina deve ser direcionada para a área “Get In Touch”

—------
Cenário: Página Frequently Question–

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Pages > Frequently Question
Então pagina deve ser direcionada para a área “Frequently Question”


—------
Cenário: Página Login pelo menu suspenso–

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Pages > Login
Então pagina deve ser direcionada para a área de Login

—------
Cenário: Página Cart View Two–

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Shop > Cart View Two
Então pagina deve ser direcionada para a Visualização do carrinho

—------
Cenário: Página Checkout View One–

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Shop> Checkout View One
Então pagina deve ser direcionada para a tela de Checkout

—------
Cenário: Página Wishlist–

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Shop > Wishlist
Então pagina deve ser direcionada para a tela de Wishlist

—------
Cenário: Página Order Tracking-

Dado que esteja no Site de teste da Qazando
Quando selecionar Menu suspenso Shop > Order Tracking
Então pagina deve ser direcionada para a tela de Order Tracking

—------
Cenário: Botão Wishlist Ícone Coração

Dado que esteja no Site de teste da Qazando
Quando selecionar a Botão Wishlist Ícone Coração
Então pagina deve ser direcionada para Wishlist

—------
Cenário: Botão Shop Maleta

Dado que esteja no Site de teste da Qazando
Quando selecionar a Botão  Shop ícone Maleta
Então pagina deve ser direcionada para Shop
