# <h1 align='center'> Documento de Casos de Uso</h1>


** **
### Índice
- **[Casos de Uso](#casos-de-uso)**
- **[Mensagens](#mensagens)**

** **
### Casos de Uso

| UC01 | Cadastro de novo Usuário |
| --- | --- |
| Resumo | Ex-Aluno se cadastra no ECI-Alumni como um novo usuário |
| Atores | Usuário não autenticado |
| Pré-Condições | <ol><li>Usuário não pode ter sido cadastrado anteriormente no ECI-Alumni</li><li>Usuário precisa ser um EX-Aluno formado do curso de Engenharia de Computação e Informação</li></ol> |
| Fluxo Principal |<ol><li>Usuário ainda não cadastrado entra no ECI-Alumni</li><li>Usuário inicia uma nova inscrição **[A1]**</li><li>Usuário preenche o formulário com os dados pessoais **[A1]**</li><li>Usuário preenche o formulário com os dados profissionais **[A1]**</li><li>Usuário envia documento comprovando vínculo com ECI e comprovando que é Ex-Aluno **[A1]**</li><li>Usuário confirma a inscrição **[A2]**</li></ol>|
| Fluxos Alternativos |**[A1] Cancelar cadastro**<ol><li>Usuário seleciona a opção de cancelar a inscrição</li><li>Usuário é redirecionado para a tela inicial do ECI-Alumni sem ter efetuado o cadastro</li></ol>**[A2] Email já cadastrado no sistema**<ol><li>O Sistema invalida as informações</li><li>O sistema exibe a mensagem de erro **[[MSG3]](#mensagens)** </li><li>O sistema retorna para o passo 1 do fluxo principal</li></ol>|
| Fluxo de Exceção | <ol><li>Após o passo do fluxo principal, usuário recebe um aviso que a inscrição não foi efetuado por algum problema do servidos e usuário volta para a tela inicial do ECI-Alumni</li></ol> |
| Pós-Condições ||

| UC02 | Autenticar usuário |
| --- | --- |
| Resumo | Autenticar um usuário no sistema |
| Atores | Usuário não autenticado | 
| Pré-Condições | |
| Fluxo Principal |<ol><li>O usuário informa o nome de usuário e a senha </li><li>O sistema valida as informações  **[A1][A2]** </li> <li>O sistema autentica o usuário</li><li>O usuário entra no site </li> </ol>|
| Fluxos Alternativos | **[A1]Nome de usuário inválido** <ol><li>O sistema invalida a autenticação</li><li>O sistema informa o erro utilizando a mensagem de erro **[[MSG01]](#mensagens)**</li> <li>O sistema redireciona o usuário para pagina de login</li> </ol>**[A2]Senha inválida**<ol><li>O sistema invalida a autenticação</li> <li>O sistema informa o erro utilizando a mensagem de erro **[[MSG02]](#mensagens)**</li> <li>O sistema redireciona o usuário para pagina de login</li></ol> |
| Fluxo de Exceção | |
| Pós-Condições | |



| UC03 | Participação de grupos |
| --- | --- |
| Resumo | Usuário (Ex-Aluno) poderá fazer parte de grupos específicos de email. |
| Atores | Usuário autenticado |
| Pré-Condições || 
| Fluxo Principal |<ol><li>Usuário entra no ECI-Alumni</li><li>Usuário vai na aba de Grupos</li><li>Usuário seleciona um dos grupos existentes</li><li>Usuário se inscreve no grupo **[A1]**</li><li>Usuário confirma que quer fazer parte do grupo</li></ol>|
| Fluxos Alternativos | **[A1] Não confirmação da inscrição**<ol><li>Usuário não confirma que quer fazer parte do grupo</li><li>Usuário é redirecionado para tela de Grupos sem ter sido inscrito em nenhum grupo.</li></ol> |
| Fluxo de Exceção | |
| Pós-Condições |Usuário fará parte de um grupo, passando a receber e-mails sobre esse grupo |

| UC04 | Envio de mensagem no grupo |
| --- | --- |
| Resumo | Usuário (Ex-Aluno) envia uma mensagem para o grupo que está participando. |
| Atores | Usuário autenticado |
| Pré-Condições |Usuário deve estar logado e participando do grupo.|
| Fluxo Principal |<ol><li>Usuário entra no ECI-Alumni </li><li>Usuário vai na aba de Grupos</li><li>Usuário seleciona a opção de enviar mensagem</li><li>Usuário seleciona grupo no qual faz parte que gostaria de mandar a mensagem **[A1]**</li><li>Usuário escreve a mensagem **[A1]**</li><li>Usuário seleciona a opção de enviar</li></ol>|
| Fluxos Alternativos | **[A1] Cancelar envio**<ol><li>Usuário cancela o envio da mensagem </li><li>Usuário é redirecionado para a aba de grupos</li></ol>|
| Fluxo de Exceção | |
| Pós-Condições |Envio da mensagem para os demais participantes do grupo.|

| UC05 | Postagem de Ex-Aluno no Mural |
| --- | --- |
| Resumo | Usuário (Ex-Aluno) faz uma postagem no Mural do ECI Alumni. |
| Atores | Usuário autenticado |
| Pré-Condições |Usuário deve ter uma conta no ECI-Alumni e estar logado.|
| Fluxo Principal |<ol><li> Usuário entra no ECI-Alumni</li><li>Usuário vai na aba de Mural</li><li>Usuário seleciona a opção de "Nova Postagem" **[A1]**</li><li>Usuário escreve uma nova postagem **[A1]**</li><li>Usuário salva nova postagem</li></ol> |
| Fluxos Alternativos |**[A1] Cancelar postagem**<ol><li>Usuário cancela nova postagem</li><li>Postagem é deletada e usuário volta para o Mural</li></ol>  |
| Fluxo de Exceção | |
| Pós-Condições |Uma nova postagem no Mural deve estar registrada. |

| UC06 | Deletar postagem no Mural |
| --- | --- |
| Resumo | Usuário (Ex-Aluno) deleta uma postagem que ele fez no Mural do ECI Alumni. |
| Atores | Usuário autenticado |
| Pré-Condições |Usuário deve ter uma conta no ECI-Alumni e estar logado.|
| Fluxo Principal |<ol><li> Usuário entra no ECI-Alumni</li><li>Usuário vai na aba de Mural</li><li>Usuário seleciona a opção de "Deletar"  **[[MSG04]](#mensagens)** </li><li>Usuário confirma que quer deletar a postagem **[A1]**</li><li>Usuário retorna para a página de Mural</li></ol> |
| Fluxos Alternativos |**[A1] Não confirmar a ação**<ol><li>Usuário não confirma que quer deletar</li><li>Usuário é redirecionado para a página do Mural</li></ol>  |
| Fluxo de Exceção | |
| Pós-Condições |A postagem não aparece mais no mural. |


| UC07 | Visualização de postagens no Mural |
| --- | --- |
| Resumo | Usuário (seja Ex-Aluno ou não) entra no ECI_Alumni e visualiza as postagens do Mural. |
| Atores | Usuário autenticado e Usuário não autenticado|
| Pré-Condições | |
| Fluxo Principal |<ol><li>Usuário entra no ECI-Alumni</li><li>Usuário seleciona a aba de Mural</li><li>Usuário visualiza as postagens existentes</li> </ol>|
| Fluxos Alternativos | |
| Fluxo de Exceção |  |
| Pós-Condições |  |

| UC08 | Logout do usuário |
| --- | --- |
| Resumo | Usuário realiza o logout do site|
| Atores | Usuário autenticado|
| Pré-Condições |  |
| Fluxo Principal |<ol><li>Usuário seleciona a opção de sair do site</li><li>Usuário é redirecionado para a página inicial</li> </ol>|
| Fluxos Alternativos | |
| Fluxo de Exceção |  |
| Pós-Condições |  |

| UC09 | Editar Perfil |
| --- | --- |
| Resumo | Usuário edita suas informações pessoais que aparecerão na sua página de Usuário. |
| Atores | Usuário autenticado|
| Pré-Condições | |
| Fluxo Principal |<ol><li>Usuário entra no ECI-Alumni</li><li>Usuário seleciona a aba de Perfil</li><li>Usuário seleciona a opção de editar</li> <li>Usuário edita os campos que desejar **[A1]** </li> <li>Usuário seleciona a opção de salvar as alterações **[A1]**</li> </ol>|
| Fluxos Alternativos |**[A1] Cancelar edição**<ol><li>Usuário cancela a edição</li><li>Usuário retorna a página de Perfil sem campos editáveis.</li></ol> |
| Fluxo de Exceção |  |
| Pós-Condições |  |

| UC10 | Pesquisar Aluno |
| --- | --- |
| Resumo | Usuário pesquisa por um usuário específico para visualizar suas informações |
| Atores | Usuário autenticado e Usuário não autenticado|
| Pré-Condições |  |
| Fluxo Principal |<ol><li>Usuário seleciona a aba de Alunos</li><li>Usuário informa o nome do aluno que está procurando para o sistema</li> <li>Sistema retorna o usuário procurado **[A1]**</li> </ol>|
| Fluxos Alternativos |**[A1] Aluno não existe ** <ol><li>Sistema não retorna nada</li></ol> |
| Fluxo de Exceção |  |
| Pós-Condições |  |

| UC11 | Visualizar Aluno |
| --- | --- |
| Resumo | Usuário visualiza as informações de um determinado aluno. |
| Atores | Usuário autenticado e Usuário não autenticado|
| Pré-Condições |  |
| Fluxo Principal |<ol><li>Usuário seleciona a aba de Alunos</li><li>Usuário seleciona um aluno específico</li> <li>Usuário é redirecionado para uma página com as informações do aluno selecionado</li> </ol>|
| Fluxos Alternativos | |
| Fluxo de Exceção |  |
| Pós-Condições |  |


** **
### Mensagens
| **Código** | **Descrição da Mensagem** |
| --- | --- |
| MSG01 | Usuário inválido |
| MSG02 | Senha inválida |
| MSG03 | Email informado já consta no sistema |






