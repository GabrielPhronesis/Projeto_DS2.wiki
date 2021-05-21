
![](https://cdn.discordapp.com/attachments/820389075022118975/833053505463517204/NAREGUA_Casos_de_uso.png)

## Diagrama
![](https://cdn.discordapp.com/attachments/820389075022118975/844700848080027668/UseCaseDiagram1.jpg)

###  Registrar Cliente
**Atores:** Cliente

**Resumo:** Faz um cadastro para acesso do cliente ao sistema

**Pré-condições:** Dados do Cliente.

**Fluxo Principal:** 
1. Cliente acessa o aplicativo.
2. Sistema mostra opção de cadastro e login.
3. Cliente escolhe opção de cadastro.
4. Sistema mostra tela de cadastro.
5. Cliente coloca seus dados.
6. Sistema verifica dados.
7. Sistema autoriza registro.
8. Sistema aloca cliente nos dados.
9. Sistema redireciona para tela inicial do aplicativo.

**Fluxo Alternativo (Verificação de dados repetidos):**
1. Sistema verifica que dados utilizados estão sendo usados por outro cliente.
2. Volta ao passo 4.

**Fluxo Alternativo (Verificação de dados inválidos):**
1. Sistema verifica alguma invalidade nos dados.
2. Volta ao passo 4.

### Manter Perfil
**Atores:** Cliente

**Resumo:** Mantém os dados do cliente atualizado.

**Pré-condições:** Dados do Cliente

**Fluxo Principal:** 
1.	Cliente coloca na tela de perfil
2.	Sistema exibe perfil com a opção de editar
3.	Cliente seleciona editar perfil
4.	Sistema mostra campos para edição
5.	Cliente coloca seus dados e envia
6.	Sistema verifica dados
7.	Sistema autoriza edição
8.	Sistema aloca dados do cliente.
9.	Sistema redireciona para de perfil.

**Fluxo Alternativo (Verificação de dados repetidos):**
1. Sistema verifica que dados utilizados estão sendo usados por outro cliente.
2. Volta ao passo 4.

**Fluxo Alternativo (Verificação de dados inválidos):**
1. Sistema verifica alguma invalidade nos dados.
2. Volta ao passo 4.

### Fazer Pedido
**Atores:** Cliente, Sistema de pagamento e Profissional

**Resumo:** Seleciona o profissional desejado no aplicativo e os serviços desejados

**Pré-condição:** Ter registro no aplicativo, ter algum profissional na área escolhida

**Fluxo Principal:**
1. Sistema mostra todos os profissionais disponíveis na área de cadastro
2. Cliente faz busca por um profissional que ele deseja e seleciona
3. Sistema mostra informações do profissional e serviços que podem ser realizados por aquele profissional
4. Cliente seleciona um serviço
5. Sistema mostra especificações daquele serviço
6. Cliente coloca quantidade dos serviços desejados e confirma
7. Sistema mostra informações mostra total, informações de pagamento e agenda o horário.
8. Cliente verifica e confirma pedido.
9. Sistema de pagamento verifica o pagamento feito pelo cliente 
10. Profissional confirma pedido
11. Sistema registra pedido e envia confirmação do profissional para o cliente

**Fluxo Alternativo (Pagamento inválido):**
1. Sistema de pagamento verifica o pagamento foi inválido
2. Sistema mostra que pagamento foi inválido
3. Volta para o passo 7

**Fluxo Alternativo (Profissional recusa):**
1. Profissional recusa pedido.
2. Volta para o passo 1

### Avalia Serviço
**Atores:** Cliente

**Resumo:** Faz avaliação sobre o serviço realizado

**Pré-condição:** Após o pedido estar concluído

**Fluxo Principal:**
1. Sistema mostra avaliação após o serviço ser executado
2. Cliente coloca a nota e uma comentário sobre o serviço
3. Sistema registra avaliação no perfil do profissional.


### Registrar Profissional
**Atores:** Profissional

**Resumo:** Faz um cadastro para acesso do profissional ao sistema

**Pré-condições:** Dados do profissional

**Fluxo Principal:**
1. Profissional acessa o aplicativo.
2. Sistema mostra opção de cadastro e login.
3. Profissional escolhe opção de cadastro.
4. Sistema mostra tela de cadastro.
5. Profissional coloca seus dados e envia.
6. Sistema verifica dados.
7. Sistema autoriza registro.
8. Sistema aloca profissional nos dados.
9. Sistema redireciona para tela inicial do aplicativo.

**Fluxo Alternativo (Verificação de dados repetidos):**
1. Sistema verifica que dados utilizados estão sendo usados por outro profissional.
2. Volta ao passo 4.

**Fluxo Alternativo (Verificação de dados inválidos):**
1. Sistema verifica alguma invalidade nos dados.
2. Volta ao passo 4.

### Manter Perfil
**Atores:** Profissional

**Resumo:** Mantém os dados do profissional atualizado.

**Pré-condições:** Dados do Cliente

**Fluxo Principal:** 
1. Profissional coloca na tela de perfil
2. Sistema exibe perfil com a opção de editar
3. Profissional seleciona editar perfil
4. Sistema mostra campos para edição
5. Profissional coloca seus dados e envia
6. Sistema verifica dados
7. Sistema autoriza edição
8. Sistema aloca dados do profissional
9. Sistema redireciona para de perfil.

Fluxo Alternativo (Verificação de dados repetidos):
1. Sistema verifica que dados utilizados estão sendo usados por outro profissional
2. Volta ao passo 4.
Fluxo Alternativo (Verificação de dados inválidos):
1. Sistema verifica alguma invalidade nos dados.
2. Volta ao passo 4.


### Registrar serviço
**Atores:** Profissional

**Resumo:** Coloca os serviços do profissional para venda no aplicativo

**Pré-condições:** Profissional estar registrado no aplicativo.

**Fluxo Principal:** 
1. Sistema mostra opção de registrar serviço 
2. Profissional seleciona opção de registrar serviço
3. Sistema mostra campos para registrar serviço
4. Profissional coloca informações do serviço e confirma 
5. Sistema registrar serviço

### Registra atendimento
**Atores:** Profissional

**Atores Secundarios:** Cliente

**Resumo:** Registra o processo de atendimento

**Pré-condições:** A solicitação de fazer pedido ter sido aceita

**Fluxo Principal:** 
1. Sistema mostra agendamentos dos cortes
2. Profissional seleciona agendamento do hórario
3. Sistema mostra opção de iniciar processo
4. Profissional inicia o processo  
5. Sistema manda mensagem para cliente que o profissional está a caminho
6. Sistema mostra para profissional opção de check-in
7. Profissional vai ate a casa e escolhe opção de check-in
8. Sistema manda mensagem para cliente que profissional chegou
9. Sistema mostra para profissional opção de adicionar itens ao pedido e de fininalizar
10. Profissional faz serviço e finaliza Serviço
11. Sistema mostra para profissional quantidade que foi recebida e adiciona no saldo.

### Avalia Cliente
**Atores:** Profissional

**Resumo:** Faz avaliação sobre o cliente

**Pré-condição:** Após o serviço estar concluído

**Fluxo Principal:**
1. Sistema mostra avaliação após o serviço ser executado
2. Profissional coloca a nota e uma comentário sobre o cliente
3. Sistema registra avaliação no perfil do cliente
