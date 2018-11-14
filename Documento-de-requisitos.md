# 1. Introdução

Este documento especifica os requisitos do “Sistema Integrado de Matrícula do Estado da Bahia”, fornecendo aos projetistas e desenvolvedores as informações necessárias para o projeto e implementação, assim como para a realização dos testes e homologação do sistema.
1. 
## 1.1  Visão geral do documento

Além desta seção introdutória, as seções seguintes estão organizadas como descrito abaixo.
* Seção 2 ­ Descrição geral do sistema: apresenta uma visão geral do sistema, caracterizando qual é o seu escopo e descrevendo seus usuários.
* Seção 3 ­ Requisitos funcionais (casos de uso): especifica brevemente os casos de uso do sistema.
* Seção 4 ­ Requisitos não funcionais: cita e explica os requisitos não funcionais do sistema.
* Seção 5 ­ Arquitetura do sistema: apresenta uma visão geral de alto nível da arquitetura prevista no sistema, mostrando a distribuição das funções nos módulos do sistema.
* Seção 6 ­ Especificação de requisitos do sistema: descreve requisitos funcionais e não funcionais mais detalhadamente. No caso de requisitos funcionais, descreve os fluxos de eventos, prioridades, atores, entradas e saídas de cada caso de uso a ser implementado.
* Seção 7 ­ Modelos do sistema: estabelece modelos, mostrando os relacionamentos entre os componentes e o sistema e seu ambiente.
* Seção 8 ­ Evolução do sistema: apresenta mudanças e melhorias de sistema previstas.
* Seção 9 ­ Glossário: Apresenta definições de termos técnicos e relevantes.

## 1.2 Convenções, termos e abreviações

A correta interpretação deste documento exige o conhecimento de algumas convenções e termos específicos, que são descritos a seguir.

### 1.2.1 Identificação dos requisitos
Por convenção, a referência a requisitos é feita através do nome da subseção onde  eles  estão  descritos seguidos do  identificador  do  requisito,  de  acordo  com  a especificação a seguir: [nome da subseção. identificador do requisito]
Por   exemplo,   o   requisito   funcional   [Incluir Usuário.RF016]  deve  estar descrito  em  uma  subseção  chamada  “Incluir Usuário”,  em  um bloco  identificado pelo  número  [RF016].  Já  o  requisito  não­-funcional  [Confiabilidade.NF008]  deve estar descrito na seção de requisitos não-­funcionais de Confiabilidade, em um bloco identificado por [NF008].
Os   requisitos   devem  ser   identificados  com  um   identificador   único.   A numeração  inicia  com  o  identificador  [RF001]  ou  [NF001]  e  prossegue  sendo incrementada à medida que forem surgindo novos requisitos.

### 1.2.2 Propriedades dos requisitos
Para  estabelecer  a  prioridade  dos  requisitos,  nas  seções  4  e  5,  foram adotadas as denominações “essencial”, “importante” e “desejável”.
* Essencial é o requisito sem o qual o sistema não entra em funcionamento. Requisitos    essenciais    são    requisitos    imprescindíveis,    que    têm    que    ser implementados impreterivelmente.
* Importante  é  o requisito sem o qual o sistema entra em funcionamento, mas de forma não satisfatória. Requisitos importantes devem ser implementados, mas, se não forem, o sistema poderá ser implantado e usado mesmo assim.
* Desejável é o requisito que não compromete as funcionalidades básicas do sistema, isto é, o sistema pode funcionar de forma satisfatória sem ele. Requisitos desejáveis podem ser deixados para versões posteriores do sistema, caso não haja tempo hábil para implementá-­los na versão que está sendo especificada.



# 2.   Descrição geral do sistema
O sistema "Portal SIM - BA" procura trazer maior integração ao processo de matrícula da rede estadual de ensino da Bahia. Buscando ao máximo a  consolidação das métricas das escolas e o mapeamento estrutural como meio de garantir a oferta efetiva de todas as vagas. Assim como o uso de critérios de alocação e exclusão de filas para garantir a satisfação da população e eficiência do serviço.



# 3.   Requisitos funcionais (casos de uso)

## 3.1.   [RF001] Registrar informações pessoais do aluno

Prioridade:               ☒     Essencial           ☐     Importante        ☐     Desejável

O sistema deve realizar o cadastro das informações pessoais do aluno requerente da matrícula.

## 3.2.   [RF002] Ordenar oferta das escolas

Prioridade:               ☒     Essencial           ☐     Importante        ☐     Desejável

O sistema deve ofertar às escolas, por ordem de prioridade, com base nos critérios de alocação e das informações fornecidas pelo usuário.


## 3.3.   [RF003] Registrar transferência interna

Prioridade:               ☐     Essencial          ☒     Importante        ☐     Desejável

O sistema deve permitir a transferência interna dos alunos para outras escolas da rede. 



## 3.4.   [RF004] Matricular alunos da rede


Prioridade:               ☒     Essencial           ☐     Importante        ☐     Desejável

O sistema deve re-matricular os alunos da rede.

## 3.5.   [RF005] Matricular alunos externos à rede

Prioridade:               ☒     Essencial           ☐     Importante       ☐     Desejável

O sistema deve efetivar a matrícula na rede dos requerentes que realizaram ou não a pré-matrícula.


## 3.6.   [RF006] Registrar danos e/ou demandas

Prioridade:               ☐     Essencial           ☒     Importante       ☐     Desejável


O sistema deve permitir o registro de danos e/ou demandas de infraestrutura da escola.


## 3.7.   [RF007] Gerar métricas 

Prioridade:                ☐     Essencial          ☒     Importante        ☐    Desejável

O sistema deve exibir métricas da escola.


## 3.8.   [RF008] Planejar vagas

Prioridade:               ☒     Essencial            ☐   Importante        ☐     Desejável

O sistema deve disponibilizar a quantidade de vagas para as escolas.


## 3.9.   [RF009] Gerar sumário de oferta de vagas

Prioridade:               ☒     Essencial           ☐    Importante        ☐     Desejável

O sistema gerar um sumário de vagas ofertadas para as escolas.


# 4.   Requisitos não funcionais

## 4.1.   [NF001] Segurança
O sistema deve fornecer mecanismos de segurança e autenticação.

## 4.2.   [NF002] Plataforma
O sistema deve ser multiplataforma. Responsivo para desktop, web e dispositivos móveis. 
## 4.3.   [NF003] Aspectos Legais

# 5.   Modelagem do sistema


















# 6.   Especificação de requisitos do sistema

### RS001 Registro de informações pessoais do aluno
* Referência [Registrar informações pessoais do aluno.RF001]
* Sumário O caso de uso é responsável por registrar as informações pessoais do aluno requerente de matrícula.
* Pré-condições
O aluno requerente da matrícula não pode estar matriculado em outra instituição de ensino da rede pública. O período de pré-matrícula ou matrícula deve estar aberto.
* Atores
Responsável pelo aluno, Aluno, Funcionária da secretaria da escola, Diretor
* Descrição
** O usuário acessa a aplicação e pressiona o botão “Registrar-se”
** O sistema exibe uma tela com um formulário solicitando as informações pessoais do requerente da matrícula
** O sistema solicita a digitalização dos documentos do aluno
** O usuário faz um clique no botão “Registrar”
** O sistema registra o aluno e gera uma senha para acesso
*Alternativas
Não existem alternativas.
* Exceção
O registro das informações pessoais não poderá ser concluído caso o usuário deixe de preencher algum campo.

### RS002 Ordenação da oferta das escolas
* Referência
[Ordenar oferta das escolas.RF002], [Planejar vagas.RF009], [Registrar informações pessoais do aluno.RF001]
* Sumário
O caso de uso é responsável por ordenar a oferta de vagas a partir dos critérios de alocação.
* Pré-condições
O sistema deve ter as acesso aos registros dos alunos, requerentes e a quantidade de vagas disponibilizadas para as escolas.
* Atores
Sistema
* Descrição
O sistema acessa as informações pessoais do requerente
O sistema ordena as escolas em ordem crescente da distância em Km até o endereço do requerente
O sistema verifica se o requerente tem irmãos em alguma escola da rede e caso tenha retorno “true”, coloca essa escola em uma posição de “vantagem” na lista já estabelecida pela distância
O sistema verifica se a relação entre a série e a idade do requerente 
O sistema gera uma lista com a ordem de escolas em que o aluno tem mais chances de conseguir uma vaga
* Alternativas
No passo 4, caso a idade do aluno exceda o intervalo de idade estabelecido para a série, as escolas com avaliação melhor no MEC descem na lista
* Exceção
Caso o aluno tenha alguma necessidade especial é dado preferência a escolas com acessibilidade e o passo 4 é ignorado.

### RS003 Registro de transferência interna
* Referência
[Registrar transferência interna.RF003], [Gerar métricas.RF007], [Planejar vagas.RF008]
* Sumário
O caso de uso é responsável por registrar a transferência interna de alunos da rede.
* Pré-condições
O aluno deve estar matriculado na rede de ensino estadual.
* Atores
Responsável pelo aluno rede, Aluno da rede, Funcionária da secretaria da escola
* Descrição
O usuário acessa a aplicação por meio do sua matrícula e senha
O usuário pressiona o botão “Solicitar transferência interna”
O sistema lista as escolas por bairro  com vagas disponíveis
O usuário seleciona as 3 escolas de preferência
O sistema registra a solicitação
* Alternativas
No passo 2, caso a idade do aluno exceda o intervalo de idade estabelecido para a série, as escolas com avaliação melhor no MEC descem na lista
* Exceção
Não existem exceções.

### RS004 Matrícula de alunos da rede
* Referência
[Matricular alunos da rede.RF004], [Gerar métricas.RF007], , [Planejar vagas.RF008]
* Sumário
O caso de uso é responsável por realizar a matrícula interna de alunos da rede.
* Pré-condições
O aluno não deve exceder o número limite de repetições de ano.
* Atores
Responsável pelo aluno, Aluno, Funcionária da secretaria da escola
* Descrição
O usuário acessa a aplicação por meio do sua matrícula e senha 
O usuário pressiona o botão “Re-matrícula”
O sistema exibe uma tela com as informações pessoais do aluno e pergunta se estão atualizadas
O usuário clica no botão “Confirmar matrícula”
O sistema notifica ao usuário ‘Diretor’
O sistema conclui a re-matricula do aluno
* Alternativas
No passo 2, caso as informações estejam desatualizadas o usuário clica no botão “Atualizar informações” e após o preenchimento e confirmação é levado de volta à tela principal
* Exceção
Não existem exceções.

### RS005 Matrícula de alunos externos à rede
* Referência
[Matricular alunos externos à rede.RF005], [Ordenar oferta das escolas.RF002], [Gerar métricas.RF007]
* Sumário
O caso de uso é responsável por realizar a matrícula de alunos externo à rede.
* Pré-condições
O período de pré-matrícula ou matrícula deve estar aberto.
* Atores
Responsável pelo aluno, Aluno, Funcionária da secretaria da escola
* Descrição
O usuário acessa a aplicação por meio do seu CPF e senha 
O usuário pressiona o botão “Matrícula”
O sistema lista as escolas com base em [Ordenar oferta das escolas.RF002]
O usuário selecionar as 3 escolas que deseja
O usuário clica no botão “Confirmar solicitação”
O sistema registra a solicitação
* Alternativas
No passo 4, o usuário tem um período de tempo pré-estabelecido pelo calendário de matrícula para mudar as escolas selecionadas
No passo 6
Caso nenhuma das escolas solicitadas possua vagas, é estabelecido um prazo para escolha de uma escola que possua vagas disponíveis
Passado o prazo, o aluno é alocado em uma escola no todo da sua lista e que possui vagas
No passo 2, caso o usuário já tenha realizado a pré-matrícula o sistema pula para o passo 5
* Exceção
Não existem exceções.

### RS006 Registro de danos e/ou demandas
* Referência
[Registrar danos e/ou demandas.RF006], [Gerar métricas.RF007], , [Planejar vagas.RF008]
* Sumário
O caso de uso é responsável por registrar danos e/ou demandas de infraestrutura das escolas.
* Pré-condições
Não existem pré-condições.
* Atores
Diretor, Secretária da escola, Diretor de Infraestrutura
* Descrição
O usuário acessa a aplicação por meio do seu login
O usuário pressiona o botão “Registrar dano e/ou demanda”
O sistema exibe uma tela com um formulário requerendo uma descrição do registro
O sistema solicita que o usuário determine a urgência do registro
O registro pode ser classificado em emergencial, alto, normal e baixo 
O registro pode ser classificado como impactante ou não impactante na oferta de matrícula
O sistema gera um relatório e manda para [Gerar méricas.RF007] e notifica o usuário ‘Diretor de Infraestrutura’
O sistema envia o registro para a Secretária de Educação
* Alternativas
Não existem alternativas.
* Exceção
Não existem exceções.

### RS007 Geração de métricas
* Referência
[Gerar métricas.RF007], [Registrar danos e/ou demandas.RF006], [Planejar vagas.RF008], [Registrar transferência interna.RF003]
* Sumário
O caso de uso é responsável pela geração de métricas das escolas da rede.
* Pré-condições
Não existem pré-condições.
* Atores
Diretor, Secretária de Educação, Sured
* Descrição
O sistema registra todos os acontecimentos no sistema e receberá relatórios do [Registrar danos e/ou demandas.RF006]
O usuário acessa a aplicação por meio do seu login
O usuário acessa todos os relatórios e registros
O usuário ‘Sured’ pode acessar os registros de vagas filtrando por escolas dentro da normalidade e fora da normalidade
O usuário ‘Diretor’ pode acrescentar relatórios ao banco 
O usuário ‘Diretor’ pode acessar lista deve mostrar a situação atual da escola através da capacidade física total e número de alunos Matriculados
* Alternativas
Não existem alternativas.
* Exceção
Não existem exceções.


### RS008 Planejamento de vagas
* Referência
[Planejar vagas.RF008], [Gerar métricas.RF007], [Registrar danos e/ou demandas.RF006], [Planejar vagas.RF008]
* Sumário
O caso de uso é responsável pelo planejamento de vagas.
* Pré-condições
Deve ocorrer posterior a abertura do processo de matrícula interna e pré-matrícula.
* Atores
Diretor, Secretária de Educação, DOE
* Descrição
O usuário ‘Diretor’ 
O usuário ‘Diretor’ registra o número de vagas que serão ofertas
O sistema manda o registro para a Secretaria de Educação
O Secretário acessa [Gerar métricas.RF007] e confirma ou não o número de vagas
O diretor tem direito a 1 revogação da decisão tomada
O sistema registra número de vagas disponíveis para a escola
* Alternativas
No passo 3, caso seja confirmado pela Secretaria de Educação a solicitação, o sistema pula para o passo 5
No passo 4, caso o diretor revogue a decisão, o sistema volta para o passo 3 e depois direto para o passo 5
* Exceção
Caso não existam solicitações de danos e/ou demandas pendentes em [Registrar danos e/ou demandas.RF006], o ‘Diretor’ não tem direito de revogar a decisão da Secretaria.

# 7.   Modelos do sistema
# 8.   Evolução do sistema
# 9.   Glossário
# 10.  Métricas



# 11  Referências
SILVA, Felipe Rooke. Módulo de Avaliação Acadêmica no SIGA Ensino ­ 2016. Disponível em: <http://www.ufjf.br/diavi/files/2016/07/DocumentosdeRequisitosdoSistema.pdf> Acesso em: 29 de outubro de 2018.

# 12  Disposições Gerais
O presente artefato visa documentar a proposta de desenvolvimento, apresentado pela Secretaria de Educação do Estado da Bahia e aceita pelo Departamento de Ciência da Computação, contendo todas as informações acerca dos requisitos do sistema, dos recursos necessários para execução do serviço, bem como a descrição do prazo definido. 
Justo e acordado o presente instrumento de documentação, o Secretário de Educação do Estado da Bahia e a responsável pelo Departamento de Ciência da Computação do Estado da Bahia assinam o presente instrumento em 2 (duas) vias de igual teor e forma. 




