# Cenarios

## Versionamento
| **Data** | **Descrição** | **Versao** |
| :------: | :-----------: | :-----------: |
| 18/09/17 | Inicio do Documento | 1.0 |
| 26/09/17 | Complemento e ajustes | 1.1 |
| 08/11/17 | Novos Cenários | 1.2 |

## Sumário
| **ID** | **Nome** |
| :------: | :-----------: |
| [C01](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-001) | Uso do Whatsapp |
| [C02](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-02) | Enviar mensagens |
| [C03](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-003) | Abrir conversas |
| [C04](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-004) | Abrir contatos |
| [C05](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-005) | Fazer video-chamada |
| [C06](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-006) | Gravar e enviar áudio |
| [C07](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-007) | Fazer ligação |
| [C08](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-008) | Adicionar anexo |
| [C09](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-09) | Compartilhar áuido |
| [C10](https://github.com/lucasmidlhey/FGA-Requisitos09-Whatsapp/wiki/Cen%C3%A1rios#cen%C3%A1rio-010) | Compartilhar Contato Agenda |
| [C11] | Complemento e ajustes |
| [C12] | Novos Cenários |
| [C13] | Uso do Whatsapp |
| [C14] | Complemento e ajustes |
| [C15] | Novos Cenários |
| [C16] | Uso do Whatsapp |
| [C17] | Complemento e ajustes |
| [C18] | Novos Cenários |
| [C19] | Uso do Whatsapp |
| [C20] | Complemento e ajustes |
| [C21] | Novos Cenários |
| [C22] | Uso do Whatsapp |
| [C23] | Complemento e ajustes |
| [C24] | Novos Cenários |


## Cenário 001

**Título:** 	Uso do WhatsApp

**Objetivo:** 	Descrever as várias formas de usar o WhatsApp

**Contexto:** 	
* **Situação** - interação entre pessoas
* **Pré-condição** - possuir celular,  aplicação e internet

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

**6**. Usuário escolhe CRIAR NOVO GRUPO

**7**. Usuário escolhe FAZER TRANSMISSÃO

**8**. Usuário escolhe FAZER CONFIGURAÇÕES


**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada.

**Exceção:**	Interrupção do fornecimento de Internet


## Cenário 02

**Título:** 	Enviar Mensagem
 
**Objetivo:**	Descrever o processo de envio de mensagem
 
**Contexto:**
* **Situação** - usuário precisa interagir com outro usuário (conversa, propaganda, trabalho,...)
* **Pré-condição** - usuário possuir celular, a aplicação instalada, internet, contato do Usuário2 na aplicação
 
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

**6**. Usuário1 faz a ação desejada e aguarda resposta do Usuário2
 
**Restrição:**      
* Possuir internet.
* Possuir aplicação instalada.
* Número do Usuário2 salvo na lista de contato do Usuario1.
 
Exceção:        
* Interrupção do fornecimento de internet
* Usuário1 decidir não enviar mais a mensagem
* Usuário2 não responder a mensagem

## Cenário 003

**Título:** Abrir Conversas

**Objetivo:** Descrever como funciona o histórico de conversas do usuário

**Contexto:** 
* **Situação** - retornar à uma conversa já efetuada anteriormente
* **Pré-condição** -Possuir celular, aplicação, internet, contato do Usuário2 na aplicação, Já ter tido uma conversa com o Usuário2 pela aplicação


**Atores:** Usuários

**Recursos:**	
* Internet
* Smartphone
* Aplicação instalada
* Contatos na aplicação
* Conversa entre os usuários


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

**Exceção:**	
* Não possuir conversas com o outro usuário
* Usuário2 não responder a conversa

## Cenário 004

**Título:** Abrir Contatos

**Objetivo:** Descrever os aspectos que rodeiam os Contatos

**Contexto:** 
* **Situação** - Comunicar-se com alguém da agenda
* **Pré-condição** -Possuir celular, aplicação, internet, contatos na aplicação


**Atores:** Usuários

**Recursos:** 
* Internet
* Smartphone
* Aplicação instalada
* Contatos na aplicação

**Episódios:**

**1**. Usuário acessa seus contatos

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
* **Situação** - Usuário1 deseja falar e ver o Usuário2
* **Pré-condição** - Possuir celular, aplicação, internet, contato do Usuário2 na aplicação, câmera funcionando

**Atores:** Usuário1 (emissor) Usuário2 (recpetor)
 
**Recursos:**	
* Internet
* Smartphone
* Aplicação instalada
* Aparelho com câmera
* Contato com recpetor
 
**Episódios:**	

**1**. Usuário1 acessa o contato do Usuário2 para fazer vídeo-chamada

**2**. Usuário1 clica no ícone câmera de vídeo

**3**. Usuário1 entra no contato do Usuário2

**4**. Usuário2 aceita chamada em vídeo

**5**. Usuários conversam visualmente

**Restrição:**	
* Possuir internet
* Possuir aplicação
* Usuário2 deve aceitar chamada em vídeo do Usuário1
* Usuários devem possuir câmera em seus aparelhos
* Usuários devem estar conectados à internet
 
**Exceção:**
* Sinal de internet ruim
* Usuário2 nega chamada em video de Usuário1
* Usuário1 desistir de fazer a vídeo-chamada

## Cenário 006
**Título:** 	Gravar e enviar áudio

**Objetivo:** 	Descrever a forma de se enviar uma mensagem de áudio

**Contexto:**
* **Situação** - Necessidade de interação de forma rápida
* **Pré-condição** - Possuir celular, aplicação, internet, contato do Usuário2 na aplicação, microfone funcionando.


**Atores:**  Emissor (Usuário1) e Receptor (Usuário2)

**Recursos:**
* Internet
* Smartphone
* Aplicação instalada
* Microfone funcionando
* Contato do Receptor

**Episódios:**	

**1**. Usuário1 está na área na conversa com o Usuário2

**2**. Usuário1 deseja comunicar-se enviando mensagem de áudio

**3**. Usuário1 faz uso da funcionalidade GRAVAR E ENVIAR ÁUDIO

**4**. Usuário1 pressiona o microfone na conversa e grava o áudio desejado

**5**. Usuário1 solta o microfone e o áudio é enviado para o Usuário2

**6**. Usuário1 fez o que desejava e aguarda resposta do Usuário2
		
**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada
* Possui microfone funcionando

**Exceção:**	
* Interrupção do fornecimento de Internet
* Microfone com defeito (levando baixa qualidade do áudio)
* Usuário1 arrastar áudio para a lixeira e não enviar
* Usuário2 não responder a mensagem de áudio


## Cenário 007
**Título:** 	Fazer Ligação

**Objetivo:**	Descrever a forma de se fazer ligações pelo aplicativo

**Contexto:**
* **Situação** - Usuário1 deseja falar com o Usuário2
* **Pré-condição** - Possuir celular, aplicação, internet, contato do Usuário2 na aplicação, microfone funcionando

**Atores:** Usuário1 (emissor), Usuario2 (receptor)

**Recursos:**	

* Internet
* Smartphone
* Aplicação instalada
* Microfone funcionando
* Contato do receptor

**Episódios:**

**1**. Usuário1 acessa o contato do Usuário2 para fazer chamada

**2**. Usuário1 clica no ícone do telefone

**3**. Usuário1 entra no contato do Usuário2

**4**. Usuário2 aceita a chamada

**5**. Usuários conversam
		
**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada
* Usuário2 aceitar a ligação
* Aparelhos celular possuir microfone em bom funcionamento

**Exceção:**	
* Interrupção do fornecimento de Internet
* Sinal ruim da internet
* Microfone com defeito (levando baixa qualidade do áudio)
* Usuário1 desistir de fazer a ligação
* Usuário2 não atender a ligação





## Cenário 008
**Título:** 	Adicionar Anexo

**Objetivo:** 	Descrever a forma de se enviar anexos na conversa

**Contexto:**
* **Situação** - Necessidade de enviar arquivos para outro usuário
* **Pré-condição** - Possuir celular, aplicação, internet, contato do Usuário2 na aplicação, arquivo para ser anexado


**Atores:** 	Usuário1 (emissor), Usuário2 (receptor)

**Recursos:**
* Internet
* Smartphone
* Aplicação instalada
* Contato com receptor
* Mídia

**Episódios:**

**1**. Usuário1 está na área na conversa com o Usuário2

**2**. Usuário1 seleciona a funcionalidade anexo

**3**. Usuário1 escolhe COMPARTILHAR DOCUMENTO

**4**. Usuário1 escolhe COMPARTILHAR LOCALIZAÇÃO

**5**. Usuário1 escolhe COMPARTILHAR ÁUDIO

**6**. Usuário1 escolhe COMPARTILHAR CONTATO AGENDA

**7**. Usuário1 escolhe COMPARTILHAR ARQUIVOS DA GALERIA

**8**. Usuário1 escolhe ABRIR CAMERA

**9**. Usuário1 envia o anexo

**14**. Usuário1 aguarda resposta do Usuário2
		
**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada
* Possuir arquivos

**Exceção:**	
* Interrupção do fornecimento de Internet
* Não possuir arquivos para anexar
* Usuário1 desiste de enviar anexo ao Usuário2
* Usuário2 não responder a mensagem


## Cenário 09
**Título:** 	Compartilhar Áudio

**Objetivo:**	Descrever a forma de se enviar áudio na conversa

**Contexto:**
* **Situação** - Usuário1 deseja enviar áudio por mensagem via a galeria do próprio aparelho
* **Pré-condição** - Possuir celular, aplicação, internet, contato do Usuário2 na aplicação, áudio para ser anexado


**Atores:** 	Usuário1 (emissor) e Usuário2 (receptor)

**Recursos:**
* Internet
* Smartphone
* Aplicação instalada
* Contato do Receptor
* Mídias de áudio


**Episódios:** 

**1**. Usuário1 está na área na conversa com o Usuário2

**2**. Usuário1 seleciona a funcionalidade anexo, opção áudio

**3**. Usuário1 acessa os arquivos de áudios no celular

**4**. Usuário1 escolhe e envia o áudio para o Usuário2

**5**. Usuário1 aguarda resposta do Usuário2

		
**Restrição:**
* Possuir internet.
* Possuir aplicação instalada
* Possuir arquivos de áudios

**Exceção:**
* Interrupção do fornecimento de Internet
* Não possuir áudios para anexar na conversa
* Usuário1 desistir de enviar áudio para o Usuário2
* Usuário2 não responder mensagem



## Cenário 010
**Título:** 	Compartilhar Contato Agenda

**Objetivo:** 	Descrever a forma de se enviar um contato pelo WhatsApp

**Contexto:** 
* **Situação** - Usuário1 deseja enviar contato da sua agenda para Usuário2
* **Pré-condição** - Possuir celular, aplicação, internet, contato do Usuário2 na aplicação, contatos na agenda para ser anexado

**Atores:** 	Usuário1 (emissor) e Usuário2 (receptor)

**Recursos:**
* Internet
* Smartphone
* Aplicação instalada
* Contato do Receptor
* Agenda de contatos


**Episódios:**
**1**. Usuário1 está na área na conversa com o Usuário2

**2**. Usuário1 seleciona a funcionalidade anexo, opção contato agenda

**3**. Usuário1 tem acesso a sua agenda

**4**. Usuário1 escolhe e envia o contato para o Usuário2

**5**. Usuário1 aguarda resposta do Usuário2
		
**Restrição:**
* Possuir internet.
* Possuir aplicação instalada
* Possuir contatos na agenda

**Exceção:**
* Interrupção do fornecimento de Internet
* Não possuir contato na agenda
* Usuário1 desistir de enviar contato para o Usuário2
* Usuário2 não responder a mensagem


## Cenário 014
**Título:** 	Abrir Câmera

**Objetivo:** 	Descrever a forma de tirar foto ou fazer vídeos

**Contexto:**
* **Situação**        - Necessidade de interação
* **Pré-condição** - Aparelho celular possuir câmera

**Atores:** 	Usuários

**Recursos:**
* Internet
* Smartphone
* Câmera
* Aplicação instalada

**Episódios:**
**1**. Usuário1 abre o WhatsApp no seu Smartphone

**2**. Usuário1 deseja enviar anexos para o Usuario2

**3**. Se houver conversa entre os usuários, então ABRIR CONVERSAS

**4**. Se não, ABRIR CONTATOS

**5**. Usuário1 abre conversa com Usuário2

**6**. Usuário1 faz uso da funcionalidade anexo, câmera

**7**. Usuário1 abre a câmera

**8**. Se usuário1 deseja tirar foto, então pressionar uma vez no círculo branco na tela

**9**. Se usuário1 deseja fazer vídeo, então ficar pressionando o círculo branco na tela

**10**. Usuário1 fez sua parte!


		
**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada
* Possuir câmera

**Exceção:**	
* Interrupção do fornecimento de Internet
* Não possuir arquivos para anexar











## Cenário 015
**Título:** Abrir Câmera WhatsappWeb

**Objetivo:** 	Utilizar Whatsapp pelo computador

**Contexto:**
* **Situação**        - Necessidade de interação da aplicação via computador
* **Pré-condição** - Aparelho celular e computador possuir conexão com internet simultaneamente, aparelho possuir camera

**Atores:** 	Usuários

**Recursos:**
* Internet
* Smartphone
* Computador
* Camera
* Aplicação instalada

**Episódios:**

**1**. Usuário1 abre o WhatsApp no seu Smartphone

**2**. Usuário1 abre página referente ao WhatsApp no computador

**3**. Usuario1 analisa conexões já utilizadas em outros computadores

**4**. Usuario1 abre ferramenta WhatsappWeb pelo Smartphone

**5**. Usuário1 tira uma foto pelo Smartphone do QRcode da tela do computador
	
**6**. Usuário1 fez sua parte!


		
**Restrição:**	
* Possuir internet.
* Possuir aplicação instalada
* Possuir câmera

**Exceção:**	
* Interrupção do fornecimento de Internet
* interrupção caso outro computador conectado