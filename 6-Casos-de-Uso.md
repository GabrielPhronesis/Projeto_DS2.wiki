
![](https://cdn.discordapp.com/attachments/820389075022118975/833053505463517204/NAREGUA_Casos_de_uso.png)

## Diagrama
![](https://cdn.discordapp.com/attachments/820389075022118975/833102188896845864/unknown.png)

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
3.	Sistema verifica que dados utilizados estão sendo usados por outro cliente.
4.	Volta ao passo 4.

**Fluxo Alternativo (Verificação de dados inválidos):**
3.	Sistema verifica alguma invalidade nos dados.
4.	Volta ao passo 4.

