## Modelagem de Software
### Diagrama de Casos de Uso

![DiagramaDeCasosDeUso drawio (1)](https://github.com/user-attachments/assets/0555fca5-c332-40fc-8413-645106113ee2)

## :mag: Diagrama de Domínio
```mermaid
classDiagram

  ALUNO "1" -- "1..*" PROFESSOR : ESCOLHE
  ALUNO "1" -- "1..*" AULA : AGENDA
  ALUNO "1" -- "1" PAGAMENTO : PAGA
  ALUNO "1" -- "1" AVALIAÇÃO : AVALIA
  PROFESSOR "1" -- "1..*" AULA : AGENDA
  PROFESSOR "1" -- "1" PAGAMENTO : RECEBE
  PROFESSOR "1" -- "1" AVALIAÇÃO : AVALIA

  class ALUNO
  ALUNO : - nome string
  ALUNO : - endereço string
  ALUNO : - cpf int
  ALUNO : - contato int
  ALUNO : - senha string
  ALUNO : - nível de escolaridade string

  class PROFESSOR
  PROFESSOR : - nome string
  PROFESSOR : - endereço string
  PROFESSOR : - cpf int
  PROFESSOR : - contato int
  PROFESSOR : - senha string
  PROFESSOR : - disciplinas string

  class AULA
  AULA : - data date
  AULA : - duração int
  AULA : - horário time
  AULA : - modelo string

  class PAGAMENTO
  PAGAMENTO : - tipo de pagamento string
  PAGAMENTO : - dados bancários int
  PAGAMENTO : - valor float
  PAGAMENTO : - comprovante string

  class AVALIAÇÃO
  AVALIAÇÃO : - nota int
  AVALIAÇÃO : - texto avaliativo string
```