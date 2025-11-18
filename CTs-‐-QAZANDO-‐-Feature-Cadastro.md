**CENÁRIOS DE TESTES - QAZANDO**

_https://automationpratice.com.br/_

> **Feature Cadastro**

**Cenário: Cadastrado com Sucesso**

* Dado que esteja no Site de teste da Qazando 
* E esteja na tela de Cadastro 
* Quando Digitar os dados corretamente 
* Então Deve informar que o cadastro foi realizado e ir para a tela do usuário

**Cenário: Cadastrado com senha insuficiente**

* Dado que esteja no Site de teste da Qazando 
* E esteja na tela de Cadastro 
* Quando Digitar os dados com senha inferior a 6 dígitos 
* Então Deve informar o texto “O campo senha deve ter pelo menos 6 dígitos”

**Cenário: Cadastrado com email em formato invalido**

* Dado que esteja no Site de teste da Qazando 
* E esteja na tela de Cadastro 
* Quando Digitar os dados com email em formato invalido 
* Então Deve informar o texto “O campo email deve ser preenchido corretamente”