# Cenários

## Cenário 001

**Título:** 	Uso do WhatsApp

**Objetivo:** 	Descrever as várias formas de usar o WhatsApp

**Contexto:** 	
* **Situação** - Necessidade de interação
* **Pré-condição** - possuir celular, a aplicação e internet

**Atores:** 	Usuários

**Recursos:**
* Internet              
* Smartphone
* Aplicação instalada

**Episódios:**
	
**1**. Usuário abre o WhatsApp no seu Smartphone

**2**. Usuário escolhe ENVIAR MENSAGEM

**3**. Usuário escolhe FAZER VÍDEO-CHAMADA

**4**. Usuário escolhe FAZER LIGAÇÃO

**5**. Usuário escolhe INSERIR  STATUS TEMPORÁRIO


**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada.

**Exceção:**	Interrupção do fornecimento de Internet

## Cenário 02

**Título:** 	Enviar Mensagem
 
**Objetivo:**	Descrever o processo de envio de mensagem
 
**Contexto:**
* **Situação** - usuário precisa interagir com outro usuário (conversa, propaganda, trabalho,...)
* **Pré-condição** - usuário possuir celular, a aplicação instalada e internet
 
**Atores:** 	Emissor (usuário1) e Receptor (usuário2) da mensagem
 
**Recursos:**

* Internet

* Smartphone

* Atores devem possuir a aplicação

* Número do Usuário2 na lista de contato
 
**Episódios:**  

**1**. Usuário1 deseja comunicar-se com o Usuário2.

**2**. Usuário1 pega o celular e abre a aplicação

**3**. Se houver conversa entre os usuários, então ABRIR CONVERSAS

**4**. Se não, ABRIR CONTATOS

**5**. Usuário1 envia mensagem para o Usuário2

**6**. Usuário1 fez sua parte!
 
**Restrição:**      
* Possuir internet.
* Possuir aplicação instalada.
* Número do Usuário2 salvo na lista de contato do Usuario1.
 
Exceção:        
* Queda no servidor de internet
* Usuário1 decidir não enviar mais a mensagem

## Cenário 003

**Título:** Abrir Conversas

**Objetivo:** Descrever como funciona o histórico de conversas do usuário

**Contexto:** 
* **Situação** - retornar à uma conversa já efetuada anteriormente
* **Pré-condição** - possuir o outro usuário em CONTATOS da aplicação já ter tido uma conversa com o mesmo pela aplicação

**Atores:** Usuários

**Recursos:**	
* Internet
* Smartphone
* Aplicação instalada

**Episódios:**	

**1**. Usuário1 está na área de conversas e entra na conversa com o Usuário2

**2**. Usuário1 escolhe ENVIAR MENSAGEM

**3**. Usuário1 escolhe ADICIONAR ANEXO

**4**. Usuário1 escolhe GRAVAR E ENVIAR ÁUDIO

**5**. Usuário1 escolhe FAZER VÍDEO-CHAMADA

**6**. Usuário1 escolhe FAZER LIGAÇÃO

**7**. Usuário1 faz a ação desejada e espera resposta do usuário2


**Restrições:**	
* Possuir internet.
* Possuir aplicação instalada.

**Exceção:**	Não possuir conversas com o outro usuário

## Cenário 004

**Título:** Abrir Contatos

**Objetivo:** Descrever os aspectos que rodeiam os Contatos

**Contexto:** 
* **Situação** - Comunicar-se com alguém da agenda
* **Pré-condição** - possuir contatos salvos na agenda celular

**Atores:** Usuários

**Recursos:** 
* Internet
* Smartphone
* Aplicação instalada

**Episódios:**

**1**. Usuário está na área de contatos

**2**. Usuário buscar contato

**3**. Usuário seleciona e entra no contato

**4**. Usuário escolhe ENVIAR MENSAGEM

**5**. Usuário escolhe ADICIONAR ANEXO

**6**. Usuário escolhe GRAVAR E ENVIAR ÁUDIO

**7**. Usuário escolhe FAZER VÍDEO-CHAMADA

**8**. Usuário escolhe FAZER LIGAÇÃO

**9**. Usuário faz a ação desejada

		
**Restrições:**
* Possuir internet.
* Possuir aplicação instalada.
* Possuir contatos na aplicação

**Exceção:**
* Não possuir contatos na agenda do celular
* Os contatos da agenda, não possuírem WhatsApp


## Cenário 005
**Título:** Fazer Vídeo-Chamada
 
**Objetivo:** Descrever o uso da vídeo-chamada pela aplicação
 
**Contexto:** 
* **Situação** - ver e estar visível com outro usuário durante uma ligação
* **Pré-condição** - aparelho deve possuir câmera

**Atores:** Usuários
 
**Recursos:**	
* Internet
* Smartphone
* Aplicação instalada
* Aparelho com câmera
 
**Episódios:**	

**1**. Usuário1 quer conversar visualmente com Usuário2

**2**. Usuário1 não tem como ir até onde Usuário2 está

**3**. Usuário1 pega o celular e entra na aplicação

**4**. Usuário1 entra no contato do Usuário2 e efetua ligação

**5**. Usuário2 aceita chamada em vídeo

**6**. Usuários podem conversar visualmente

 
**Restrição:**	
* Usuário2 deve aceitar chamada em vídeo do Usuário1
* Usuários devem possuir câmera em seus aparelhos
* Usuários devem estar conectados à internet
 
**Exceção:**
* Sinal de internet ruim
* Usuário2 nega chamada em video de Usuário1

## Cenário 006
**Título:** 	Gravar e enviar áudio

**Objetivo:** 	Descrever a forma de se enviar uma mensagem de áudio

**Contexto:**
* **Situação** - Necessidade de interação
* **Pré-condição** - aparelho possuir microfone funcionando

**Atores:**  Usuários

**Recursos:**
* Internet
* Smartphone
* Aplicação instalada
* Microfone funcionando

**Episódios:**	

**1**. Usuário1 abre o WhatsApp no seu Smartphone

**2**. Usuário1 deseja comunicar-se enviando MENSAGEM de ÁUDIO

**3**. Se houver conversa entre os usuários, então ABRIR CONVERSAS

**4**. Se não, ABRIR CONTATOS

**5**. Usuário1 abre conversa com Usuário2

**6**. Usuário1 faz uso da funcionalidade GRAVAR E ENVIAR ÁUDIO

**7**. Usuário1 fez sua parte!


		
**Restrição:**	Possuir internet.
                        Possuir aplicação instalada

**Exceção:**	
* Interrupção do fornecimento de Internet
* Microfone com defeito (levando baixa qualidade do áudio)



## Cenário 007
**Título:** 	Fazer Ligação

**Objetivo:**	Descrever a forma de se fazer ligações pelo aplicativo

**Contexto:**
* **Situação** - Necessidade de interação
* **Pré-condição** - aparelho possuir microfone funcionando

**Atores:** Usuários

**Recursos:**	

* Internet
* Smartphone
* Aplicação instalada
* Microfone funcionando

**Episódios:**

**1**. Usuário1 abre o WhatsApp no seu Smartphone

**2**. Usuário1 deseja comunicar-se por meio de ligação

**3**. Se houver conversa entre os usuários, então ABRIR CONVERSAS

**4**. Se não, ABRIR CONTATOS

**5**. Usuário1 abre conversa com Usuário2

**6**. Usuário1 faz uso da funcionalidade ligação

**7**. Usuário1 fez sua parte!

		
**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada

**Exceção:**	
* Interrupção do fornecimento de Internet
* Sinal ruim da internet
* Microfone com defeito (levando baixa qualidade do áudio)




## Cenário 008
**Título:** 	Adicionar Anexo

**Objetivo:** 	Descrever a forma de se enviar anexos na conversa

**Contexto:**
* **Situação** - Necessidade de enviar arquivos para outro usuário
* **Pré-condição** - saber o documento a ser anexado

**Atores:** 	Usuários

**Recursos:**
* Internet
* Smartphone
* Aplicação instalada

**Episódios:**

**1**. Usuário1 abre o WhatsApp no seu Smartphone

**2**. Usuário1 deseja enviar anexos para o Usuario 2

**3**. Se houver conversa entre os usuários, então ABRIR CONVERSAS

**4**. Se não, ABRIR CONTATOS

**5**. Usuário1 abre conversa com Usuário2

**6**. Usuário1 faz uso da funcionalidade anexo

**7**. Usuário1 escolhe ADICIONAR DOCUMENTO

**8**. Usuário1 escolhe INSERIR LOCALIZAÇÃO

**9**. Usuário1 escolhe INSERIR ÁUDIO

**10**. Usuário1 escolhe INSERIR CONTATO AGENDA

**11**. Usuário1 escolhe ADICIONAR ARQUIVOS DA GALERIA

**12**. Usuário1 escolhe ABRIR CAMERA

**13**. Usuário1 envia o anexo

**14**. Usuário1 faz a ação desejada
		
**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada
.

**Exceção:**	
* Interrupção do fornecimento de Internet
* Não possuir arquivos para anexar


## Cenário 009
**Título:** Adicionar Documento

**Objetivo:** 	Descrever como funcionará o envio de documentos

**Contexto:**
* **Situação** - envio de documentação em formato doc, txt, pdf, xls e ppt.
* **Pré-condição** - saber o documento a ser enviado em anexo

**Atores:** Usuários

**Recursos:**
* Internet
* Smartphone
* Aplicação instalada
* Documentos

**Episódios:**

**1**. Usuário1 abre o WhatsApp no seu Smartphone

**2**. Usuário1 deseja enviar anexos para o Usuario 2

**3**. Se houver conversa entre os usuários, então ABRIR CONVERSAS

**4**. Se não, ABRIR CONTATOS

**5**. Usuário1 abre conversa com Usuário2

**6**. Usuário1 faz uso da funcionalidade anexo, opção documento

**7**. Usuário1 acessa o acervo de documentos em seu celular

**8**. Usuário1 escolhe e envia o anexo

**9**. Usuário1 fez sua parte!

		
**Restrição:**	
* Possuir internet.
* Possuir documentos no celular
* Possuir aplicação instalada
.

**Exceção:**	
* Interrupção do fornecimento de Internet
* Não possuir arquivos para anexar


## Cenário 010
**Título:** 	Adicionar Arquivos da Galeria

**Objetivo:** 	Descrever a forma de se enviar imagens e vídeos

**Contexto:** 	
* **Situação** - Necessidade de envio de imagens e vídeos para outro usuário
* **Pré-condição** - Saber a imagem ou vídeo que será anexado

**Atores:** 	Usuários

**Recursos:**
* Internet
* Smartphone
* Arquivos da Galeria
* Aplicação instalada

**Episódios:**	

**1**.Usuário1 abre o WhatsApp no seu Smartphone

**2**. Usuário1 deseja enviar imagens ou vídeos para o Usuario2

**3**. Se houver conversa entre os usuários, então ABRIR CONVERSAS

**4**. Se não, ABRIR CONTATOS

**5**. Usuário1 abre conversa com Usuário2

**6**. Usuário1 faz uso da funcionalidade anexo, opção galeria

**7**. Usuário1 deve acessar o acervo de imagens e vídeos do seu celular

**8**. Usuário1 escolhe um ou mais arquivos e envia

**9**. Usuário1 fez sua parte!


**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada
* Possuir imagens e vídeos no seu celular

**Exceção:** 
* Interrupção do fornecimento de Internet
* Não possuir as imagens ou vídeos para anexar na mensagem





 




