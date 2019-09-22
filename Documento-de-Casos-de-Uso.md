## Caso de Uso 1

1. **Nome do Caso de Uso**

    Cadastro de novo Usuário

2. **Resumo**

    Ex-Aluno se cadastra no ECI-Alumni como um novo usuário

3. **Atores**

    Ex-Alunos não cadastrados no ECI-Alumni

4. **Pré-condições**

    * Usuário não pode ter sido cadastrado anteriormente no ECI-Alumni
    * Usuário precisa ser um EX-Aluno formado do curso de Engenharia de Computação e Informação

5. **Pós-condições**

    Usuário não poderá efetuar um novo cadastro ao ter efetuado o cadastro

6. **Fluxo**

    >6.1. **Básico**

        1. Usuário ainda não cadastrado entra no ECI-Alumni
        2. Usuaário inicia uma nova inscrição
        3. Usuário preenche o formulário com os dados pessoais
        4. Usuário preenche o formulário com os dados profissionais
        5. Usuário envia documento comprovando vínculo com ECI e comprovando que é Ex-Aluno
        6. Usuário confirma a inscrição

    >6.2. **Alternativo**

        1. Usuário ainda não cadastrado entra no ECI-Alumni
        2. Usuaário inicia uma nova inscrição
        3. Usuário preenche o formulário com os dados pessoais
        4. Usuário preenche o formulário com os dados profissionais
        5. Usuário envia documento comprovando vínculo com ECI e comprovando que é Ex-Aluno
        6. Usuário cancela a inscrição
        7. Usuário volta para a tela inicial do ECI-Alumni sem ter efetuado o cadastro

    >6.3. **Exceção**

        1. Usuário ainda não cadastrado entra no ECI-Alumni
        2. Usuaário inicia uma nova inscrição
        3. Usuário preenche o formulário com os dados pessoais
        4. Usuário preenche o formulário com os dados profissionais
        5. Usuário envia documento comprovando vínculo com ECI e comprovando que é Ex-Aluno
        6. Usuário confirma a inscrição
        7. Usuário recebe um aviso que a inscrição não foi efetuado por algum problema do servidos e usuário volta para a tela inicial do ECI-Alumni


## Caso de Uso 2

1. **Nome do caso de uso**

    Participação de grupos

2. **Resumo**

    Usuário (Ex-Aluno) poderá fazer parte de grupos específicos de email.

3. **Atores**

    Ex-Aluno

4. **Pré-condições**

    Usuário deve ter uma conta no ECI-Alumni e estar logado.

5. **Pós-condições**

    Usuário fará parte de um grupo

6. **Fluxo**

    >6.1. **Básico**

        1. Usuário entra no ECI-Alumni
        2. Usuário vai na aba de Grupos
        3. Usuário clica em um dos grupos existentes
        4. Usuário se inscreve no grupo
        5. Usuário confirma que quer fazer parte do grupo
        6. Usuário passa a receber emails sobre esse grupo

    >6.2. **Alternativo**

        1. Usuário entra no ECI-Alumni
        2. Usuário vai na aba de Grupos
        3. Usuário clica em um dos grupos existentes
        4. Usuário se inscreve no grupo
        5. Usuário não confirma que quer fazer parte do grupo
        6. Usuário é redirecionado para tela de Grupos sem ter sido inscrito em nenhum grupo.

    >6.3. **Exceção**

        1. Usuário entra no ECI-Alumni
        2. Usuário vai na aba de Grupos
        3. Usuário clica em um dos grupos existentes
        4. Usuário se inscreve no grupo
        5. Usuário confirma que quer fazer parte do grupo
        6. Usuário recebe um erro informando que não foi possível concluir a requisição por algum erro no sistema


## Caso de Uso 3

1. **Nome do caso de uso**

    Postagem de Ex-Aluno

2. **Resumo**

    Usuário (Ex-Aluno) faz uma postagem no Mural do ECI Alumni.

3. **Atores**

    Ex-Aluno

4. **Pré-condições**

    Usuário deve ter uma conta no ECI-Alumni e estar logado.

5. **Pós-condições**

    Uma nova postagem no Mural deve estar registrada.

6. **Fluxo**

    >6.1. **Básico**

        1. Usuário entra no ECI-Alumni
        2. Usuário vai na aba de Mural
        3. Usuário clica em "Nova Postagem"
        4. Usuário escreve uma nova postagem
        5. Usuário salva nova postagem

    >6.2. **Alternativo**

        1. Usuário entra no ECI-Alumni
        2. Usuário vai na aba de Mural
        3. Usuário clica em "Nova Postagem"
        4. Usuário escreve uma nova postagem
        5. Usuário cancela nova postagem
        6. Postagem é deletada e usuário volta para o Mural

    >6.3. **Exceção**

        1. Usuário entra no ECI-Alumni
        2. Usuário vai na aba de Mural
        3. Usuário clica em "Nova Postagem"
        4. Usuário escreve uma nova postagem
        5. Usuário salva nova postagem
        6. Usuário recebe um erro informando que não possível salvar a postagem por algum erro no sistema



## Caso de Uso 3

1. **Nome do Caso de Uso**

    Visualização de postagens no Mural

2. **Resumo**

    Usuário (seja Ex-Aluno ou não) entra no ECI_Alumni e visualiza as postagens do Mural.

3. **Atores**

    Ex-Alunos, alunos atuais ou qualquer pessoa com acesso a internet.

4. **Pré-condições**

    Não existem pré-condições.

5. **Pós-condições**

    Não existem pós-condições.

6. **Fluxo**

    >6.1. **Básico**

        1. Usuário entra no ECI-Alumni
        2. Usuário vaina aba de Mural
        3. Usuário visualiza as postagens existentes