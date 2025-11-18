**CENÁRIOS DE TESTES - QAZANDO**

_https://automationpratice.com.br/_

> **Feature Login**

**Cenário: Login com Sucesso**

* Dado que esteja no Site de teste da Qazando
* E esteja na tela de login
* Quando digitar os dados do usuário corretamente
* Então usuário deve ficar logado na área de usuário


**Cenário: Login sem senha**

* Dado que esteja no Site de teste da Qazando
* E esteja na tela de login
* Quando digitar os dados do usuário sem a senha
* Então Deve aparecer a mensagem “Senha inválida”


**Cenário: Login sem email**

* Dado que esteja no Site de teste da Qazando
* E esteja na tela de login
* Quando digitar os dados do usuário sem o email
* Então Deve aparecer a mensagem “E-mail inválido”


**Cenário: Login sem email e senha**

* Dado que esteja no Site de teste da Qazando
* E esteja na tela de login
* Quando digitar os dados do usuário sem o email e sem senha
* Então Deve aparecer a mensagem “E-mail inválido”


**Cenário: Botão Ainda Não tem conta**

* Dado que esteja no Site de teste da Qazando
* E esteja na tela de login
* Quando selecionar a opção Ainda não tem conta
* Então Deve ir para a página de cadastro de novo usuário
