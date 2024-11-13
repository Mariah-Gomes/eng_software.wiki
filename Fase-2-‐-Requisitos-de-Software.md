## Requisitos de Software
### :chart_with_upwards_trend: Modelo De Software Escolhido

Escolhemos o modelo ágil de processo o Kanban, porque, já aplicamos o Kanban na nossa rotina diária e acreditamos que conseguiremos reproduzir com facilidade em nosso projeto.

### :bust_in_silhouette: Quem São Os Stakeholders?

Os stakeholders do nosso projeto, serão professores e alunos.

### :pushpin: Requisitos Funcionais E Não Funcionais

#### Requisitos Funcionais

**RF01** - O sistema deve registrar as informações do professor. Como, nome, endereço, disciplina ou disciplinas que quer ensinar, contato, dados bancários e CPF.

**RF02** - O sistema deve registrar as informações do aluno. Como, nome, endereço, CPF, contato, nível de escolaridade.

**RF03** - Quando o professor ativar a conta, o sistema deve exibir a foto dele, com o nome, a disciplina que quer ensinar e seus contatos.

**RF04** - O sistema deve disponibilizar um serviço de lista e filtragem para alunos.

**RF05** - Quando o aluno escolher um professor o sistema deve liberar um serviço de comunicação entre eles.

**RF06** - No dia da aula o sistema deve prestar suporte e monitorar a aula.

**RF07** - O sistema após a aula deve oferecer um serviço de pagamento.

**RF08** - O sistema após o pagamento deve oferecer um serviço de avaliação.

#### Requisitos Não Funcionais

**RNF01** - O formato da foto oferecida tanto pelo professor como pelo aluno deve ser em formato JPG

**RNF02** - O tamanho da foto não deve ser superior a 500Kb.

**RNF03** - O sistema na parte de mobile será desenvolvido com React Native com JavaScript

**RNF04** - O sistema na parte de backend será desenvolvido com Python com Flask ou Django

**RNF05** - O sistema na parte de banco de dados será desenvolvido com PostgreSQL

**RNF06** - O sistema na parte de autenticação será desenvolvido com Firebase Authentication

**RNF07** - O sistema na parte de deploy será desenvolvido com Heroku ou Render.com

### :exclamation: Regras De Negócio

**RN01** - O sistema deverá verificar e autenticar os dados dos usuários

**RN02** - O sistema deve prestar suporte aos usuários a qualquer momento

**RN03** - O sistema deve prestar auxílio no momento do pagamento

### :iphone: Protótipos De Telas

[![image](https://github.com/user-attachments/assets/820e441f-f99b-4dea-b450-66e23ee041da)](https://miro.com/welcomeonboard/TVdBOVdjRFl5a0twMTl3MTJHUlhKYXdOelh1dURmeTF5ZVg3S0NtTkZxOG1OaExITTU5MWlxNzRrdDZzZHdYMnwzMDc0NDU3MzY0OTIyNzIyOTU5fDI=?share_link_id=255407610464)

### :books: Histórias de Usuário

**HU01** - Como professor, quero cadastrar uma conta no app para que eu possa utilizá-lo para oferecer aulas.

**HU02** - Como aluno, quero cadastrar uma conta no app para que eu possa utilizá-lo e contratar aulas.

**HU03** - Como professor, ao ativar minha conta, quero que minhas informações sejam listadas para que os alunos possam me encontrar e contratar.

**HU04** - Como aluno, espero que o sistema me forneça uma funcionalidade de listagem e filtragem para que eu possa encontrar o professor ideal para mim.

**HU05.1** - Como professor, ao ser escolhido por um aluno, espero que o sistema me ofereça um meio de comunicação para que eu possa negociar e organizar minhas aulas com ele.

**HU05.2** - Como aluno, ao escolher um professor, espero que o sistema me forneça um meio de comunicação para que eu possa negociar e organizar minhas aulas com ele.

**HU06** - Como aluno ou professor, espero que o sistema monitore e forneça suporte durante as aulas, para que qualquer problema seja corrigido e a aula ocorra conforme o planejado.

**HU07** - Como aluno ou professor, espero que o sistema ofereça suporte a pagamentos para garantir a segurança das transações.

**HU08** - Como aluno ou professor, quero que o sistema permita que alunos avaliem professores e professores avaliem alunos após a realização da aula e do pagamento, para melhorar a experiência e evitar fraudes e problemas futuros.