## 1 - Gerenciamento de repositórios

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Serão mantidos dois repositórios principais dentro da organização no GitHUb: 
* [Este repositório](https://github.com/mind-scape/mindscape), sendo o repositório principal, onde é mantido o código fonte do jogo MindScape, e utilizado para controle de versões e desenvolvimento colaborativo deste.
* O [repositório de suporte](https://github.com/PlataformaJogosUnB), onde serão mantidos arquivos necessários à configuração de ambientes de desenvolvimento e empacotamento do jogo.

### 1.1 - Política de Commits

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os commits realizados no repositório do projeto deverão seguir o padrão definido abaixo:
- Mensagem do commit em inglês, com verbo no infinitivo indicando o propósito do commit. Se necessário, utilizar-se de comentário adicionais com o formato definido abaixo:
   Explicação genérica do propósito do commit:
     -Explicação mais específica do propósito do commit;
     -Explicação mais específica do propósito do commit;

- Ao commitar utilizar-se da linha de comando $git commit -s. Deve-se também citar, utilizando a menção "Signed-off-by", o nome de usuário e email dos membros que colaboraram com o desenvolvimento do código que está sendo commitado.

### 1.2 - Política de Branches

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A branch <i>devel</i> será sempre atualizada a partir da branch master deste repositório. As branchs de desenvolvimento das funcionalidades deverão ser criadas sempre a partir da branch <i>devel</i>. Uma vez que as funcionalidades estejam concluídas deve ser aberto o Pull Request para a branch <i>devel</i>.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Os Pull Requests só serão integrados à branch <i>devel</i> uma vez que o código desenvolvido tenha sido devidamente revisado por pelo menos outro membro da equipe de desenvolvimento.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Nos pontos de entrega definidos, será aberto um "Pull Request" da branch <i>devel</i> para a branch <i>master</i> do repositório oficial. Desta forma visa-se garantir a estabilidade da branch master do repositório oficial, que será utilizada para empacotamento do jogo.

1.3 - Utilização das Branches

       Sempre que um ou mais membros da equipe for começar a trabalhar no desenvolvimento de uma nova funcionalidade ,correção de erros ou melhorias no jogo, deve-se criar uma branch a partir da branch <i>devel</i>, com o padrão definido abaixo:

Padrão para novas funcionalidades:

    Nome da branch indicando a funcionalidade a ser desenvolvida, com palavras em minúsculo separadas por underline.
    Ex: game_mechanics;

Padrão para correção de erros ou melhorias:

    Nome da branch com o formato "issue_x_nome_da_issue", onde 'x' indica o número da issue a que está relacionado o que será desenvolvido, essa issue já deve estar mapeada no repositório, e o restante do nome da branch será feito a partir de um breve resumo do nome da issue. 
    Ex: issue_10_melhorar_privacidade;

1.4 - Política de aprovação

       Para que o "Pull Request" das funcionalidades seja devidamente aceito, esta deve estar devidamente testada e conforme os padrões de commit e estilo de código. Além disso, a build da Integração Contínua deve estar "passando" para tal funcionalidade.
1.5 - Uso das Issues

       Durante a segunda release, deverão ser utilizadas issues para mapear as demandas das Histórias de Usuário, de modo que cada issue deve ser identificada com labels que facilitem o seu mapeamento com as Histórias. Haverão labels para cada história desenvolvida, e além destas haverão as seguintes label padrão:

    Bug;
    Documentation;
    Software configuration Management;
    Extras;

       Desta forma, por exemplo, caso uma issue esteja mapeando um bug relacionado à História Inserir Jogo, deve adicionar à ela as tags bug e Inserir Jogo.


