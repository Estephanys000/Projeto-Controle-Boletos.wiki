# Projeto Controle Boletos

## 1. Visão Geral

O projeto a ser desenvolvido é uma aplicação web que visa gerenciar e organizar documentos (pdf, docx, txt), o focoprincipal do software é um sistema para fazer upload e download de arquivos, registrar quem usou o sistema com nomedo usuário e data e hora. A aplicação vai ser desenvolvida como um projeto piloto, para futuras alterações, melhorias eimplementações de novas funções.

### 1.2 Público-Alvo e Propósito
* **Público-Alvo:** Inicialmente, a equipe de gerentes e o setor financeiro. O documento também deve ser acessívelpara futuros colaboradores que possam se juntar ao projeto.
* **Objetivo Principal:** Servir como um guia técnico detalhado para a equipe de desenvolvimento e para futuroscolaboradores. A documentação será um manual de onboarding para aqueles que precisarem realizar melhoriasou atualizações no sistema.

### 1.3 Escopo do Projeto
* **Entregáveis Principais:** Uma aplicação web para gestão de documentos, com as seguintes funcionalidades:
  * **Módulo de Autenticação:** Tela de login e controle de permissões de usuário.
  * **Módulo de Upload:** Permite o upload de arquivos nos formatos PDF, DOCX, TXT.
  * **Módulo de Download:** Permite o download dos arquivos armazenados.
  * **Módulo de Registro (Log):** Registra o nome do usuário, a data e a hora de cada ação de upload, download,exclusão e comentários.

## 2. Arquitetura e Tecnologia

* **Tecnologias Utilizadas:**

  * **Front-end:** HTML5, CSS, JavaScript
  * **Back-end:** Java com Spring Boot
  * **Banco de Dados:** Postgresql
* **Estrutura da Arquitetura:** O sistema segue um modelo cliente-servidor. O front-end se comunicará com oback-end que irá processar e retornar os dados através de endpoints. O banco de dados Postgresql armazenará osregistros de uso e os metadados dos arquivos. Os arquivos em si serão salvos em um diretório no servidor local

### 2.1 Marcos e Prazos
* **Fase 1:** Prototipação e design da interface.
* **Fase 2:** Implementação do módulo de autenticação de usuários.
* **Fase 3:** Desenvolvimento do módulo de upload, download e edição de documentos.
* **Fase 4:** Implementação do módulo de registro (log) de ações.
* **Fase 5:** Testes, revisão e implantação da versão piloto.

## 3. Requisitos

### Requisitos Funcionais

***

* RF1 - Gerenciamento de Documentos (Upload):
  * O sistema deve permitir que um usuário com permissão de “Gerente” autenticado selecione e faça oupload de um ou mais arquivos.
  * O sistema deve aceitar apenas arquivos nos formatos `.pdf, .docx, .txt.`
  * O sistema deve armazenar o arquivo em um diretório no servidor.
* RF2 - Gerenciamento de Documentos (Download):
  * O sistema deve exibir uma lista de todos os documentos disponíveis.
  * O sistema deve permitir que um usuário selecione um documento e inicie o download.
* RF3 - Gerenciamento de Documentos (Edição/Substituição):
  * O sistema deve permitir que os usuários com permissão de "Gerente" substituam um documentoexistente por um novo arquivo.
  * A substituição deve manter o registro original do documento, mas com o novo arquivo e uma nova datade upload.
* RF4 - Gerenciamento de Documentos (Exclusão):
  * O sistema deve permitir que os usuários com permissão de "Gerente" apaguem um documento.
  * A exclusão deve remover o arquivo do diretório do servidor.
* RF5 - Log de Atividades:
  * O sistema deve registrar o nome do usuário, a data, a hora e a ação realizada (upload, download, exclusãoou substituição) para cada documento.
  * O sistema deve armazenar essas informações no banco de dados.
* RF6 - Funcionalidade de Busca:
  * O sistema deve fornecer um campo de busca para que os usuários possam encontrar documentos.
  * A busca deve permitir filtros por data de vencimento, data de upload, nome do fornecedor, nome dogerente e status (pago/pendente).

## Requisitos não Funcionais (RNFs)

***
### 1. Requisitos de Usabilidade
* **RNF1.1 - Interface Intuitiva:** A interface do usuário (UI) deve ser limpa, clara e fácil de navegar, permitindo que osusuários realizem tarefas como upload e download de arquivos com o mínimo de cliques e sem a necessidade detreinamento extensivo.
* **RNF1.2 - Mensagens de Erro Claras:** Em caso de falha (por exemplo, upload de arquivo com formato incorreto oucredenciais de login inválidas), o sistema deve exibir mensagens de erro informativas e amigáveis, orientando ousuário sobre como corrigir o problema.
* **RNF1.3 - Consistência Visual:** A UI deve manter um padrão visual consistente em todas as páginas, incluindotipografia, cores e layout de elementos.

***

### 2. Requisitos de Desempenho
* **RNF2.1 - Tempo de Resposta:** O tempo de resposta para a maioria das ações do usuário (login, exibição da lista dedocumentos, busca) não deve exceder 2 segundos, mesmo com múltiplos usuários acessando o sistemasimultaneamente.
* **RNF2.2 - Velocidade de Upload/Download:** O tempo de upload e download de arquivos de até 10 MB deve serotimizado para ser rápido, idealmente em menos de 10 segundos, dependendo da velocidade da conexão dousuário.
* **RNF2.3 - Capacidade de Usuários Concorrentes:** O sistema deve suportar no mínimo 10 usuários ativossimultaneamente sem degradação perceptível do desempenho.

***

### 3. Requisitos de Confiabilidade
* **RNF3.1 - Disponibilidade do Sistema:** O sistema deve estar disponível e funcional para uso do dia a dia.
* **RNF3.2 - Integridade dos Dados:** O sistema deve garantir que os metadados dos arquivos e os registros de log nobanco de dados não sejam corrompidos durante as operações de upload, substituição ou exclusão.
* **RNF3.3 - Tolerância a Falhas:** Em caso de os dados serem corrompidos o deve haver um backup atualizado dosdados.

***

### 4. Requisitos de Segurança
* **RNF4.1 - Autenticação Segura:** As senhas dos usuários devem ser armazenadas de forma criptografada.
* **RNF4.2 - Controle de Acesso:** O sistema deve impor corretamente as permissões de usuário, garantindo queapenas os "Gerentes" possam realizar operações como upload, substituição e exclusão de arquivos.
* **RNF4.3 - Proteção contra Ameaças Comuns:** O sistema deve ser desenvolvido com medidas de segurança paraprevenir ataques como SQL Injection.
* **RNF4.4 - Registro de Ações:** Todas as ações críticas (login, falhas de login, uploads, downloads.) devem serregistradas para futuras correções.

***

### 5. Requisitos de Manutenibilidade e Escalabilidade
* **RNF5.1 - Código Limpo e Documentado:** O código-fonte deve ser limpo, bem-estruturado e conter comentáriosclaros para facilitar a compreensão.
* **RNF5.2 - Arquitetura Modular:** A arquitetura do sistema será modular, permitindo a fácil adição de novasfuncionalidades sem a necessidade de reescrever o sistema inteiro, ou localizar trechos de código entre váriosoutros.
* **RNF5.3 - Portabilidade:** O sistema deve ser portável para diferentes ambientes de servidor.
* **RNF5.4 - Escalabilidade Futura:** A arquitetura do banco de dados e a forma de armazenamento dos arquivosdevem ser projetadas para acomodar um aumento significativo no volume de documentos e de usuários nofuturo.

***

### 6. Descrição completa do caso de uso: Substituir documento

***

### 6.1. Nome do Caso de Uso: Substituir Documento
* ID: UC03
* Ator Primário: Gerente
* Nível: Nível de Usuário

### 6.2. Descrição Breve
Este caso de uso permite que um Gerente autenticado substitua o arquivo de um documento jáexistente no sistema por uma nova versão. O sistema deve atualizar o arquivo, a data de atualização eregistrar a ação, mantendo o histórico e os metadados principais do registro original.

### 6.3. Pré-condições
1. O Gerente deve estar autenticado no sistema.
2. O documento que será substituído já deve existir no sistema.

### 6.4. Pós-condições
* Sucesso:
  1. O arquivo antigo do documento é substituído pelo novo arquivo no servidor.
  2. A data de upload do documento é atualizada para a data e hora atuais.
  3. Um registro de log contendo o nome do Gerente, a data, a hora e a ação"Substituição"(Log) é criado e salvo no banco de dados.
  4. O sistema exibe uma mensagem de sucesso para o Gerente.
* Falha:
  1. O sistema não realiza nenhuma alteração no documento original.
  2. O sistema exibe uma mensagem de erro informando o motivo da falha.

### 6.5. Fluxo Principal (Caminho Feliz)
1. O Gerente inicia a ação de "Substituir" em um documento específico na lista de documentos (apartir da tela de busca/listagem).
2. O sistema exibe uma interface para a substituição, mostrando os detalhes do documento atual esolicitando o novo arquivo.
3. O Gerente seleciona o novo arquivo em seu computador local.
4. O sistema valida o formato do novo arquivo (aceitando apenas .pdf, .docx, .txt), conforme o RF1.
5. O sistema faz o upload do novo arquivo para um local temporário no servidor.
6. O sistema substitui o arquivo antigo do documento pelo novo arquivo no diretório final dearmazenamento.
7. O sistema atualiza no banco de dados a referência para o novo nome/caminho do arquivo e adt_upload do registro do documento.
8. O sistema cria um registro de log (conforme RF5) com os seguintes dados: nm_usuario (doGerente), dt_hora (atual), acao ("Substituição"), id_documento.
9. O sistema exibe a mensagem "Documento substituído com sucesso!" ao usuário (Gerente).

### 6.6. Fluxos Alternativos e de Exceção

* 6A. Arquivo em formato inválido:
* No passo 4 do Fluxo Principal, se o Gerente selecionar um arquivo com formato não permitido(ex: .jpg, .zip):
  1. O sistema rejeita o arquivo.
  2. O sistema exibe a mensagem de erro: "Formato de arquivo inválido. Por favor,selecione um arquivo .pdf, .docx ou .txt.".
  3. O caso de uso retorna ao passo 3.

* 6B. Falha no Upload do Arquivo:
* No passo 5 do Fluxo Principal, se ocorrer um erro de rede ou permissão que impeça o upload:
  1. O sistema interrompe a operação.
  2. O sistema exibe a mensagem de erro: "Ocorreu um erro ao enviar o arquivo. Tentenovamente.".
  3. O caso de uso termina.

* 6C. Documento não encontrado no momento da substituição:
* Se, entre o passo 1 e o 6, outro Gerente excluir o documento:
  1. O sistema não consegue encontrar o registro para atualizar.
  2. O sistema exibe a mensagem de erro: "Este documento não existe mais e não podeser substituído.".
  3. O caso de uso termina.

* 6D. Gerente cancela a operação:
  * A qualquer momento antes de confirmar a substituição, o Gerente pode clicar em "Cancelar".
  * O sistema retorna à tela anterior sem realizar nenhuma alteração.
  * O caso de uso termina.

***

### 7. Casos de Uso Resumidos:

* **UC01 – Fazer Upload de Documento**
O gerente autenticado pode enviar documentos nos formatos .pdf, .docx ou .txt para o sistema, que serão armazenados no servidor e registrados no log.
* **UC02 – Fazer Download de Documento**
Usuários do setor financeiro e gerentes podem visualizar a lista de documentos disponíveis e realizar o download de qualquer arquivo.
* **UC03 – Buscar Documento**
Usuários podem localizar documentos por filtros como data de vencimento, data de upload, nome do fornecedor, nome do gerente responsável e status (pago/pendente).
* **UC04 – Substituir Documento**
O gerente autenticado pode substituir um documento já existente por uma nova versão, mantendo o histórico e atualizando os registros de log.
* **UC05 – Excluir Documento**
O gerente autenticado pode remover documentos do sistema, sendo a ação registrada no log.
* **UC06 – Registrar Ação (Log)**
Todas as ações importantes realizadas pelos usuários (upload, download, exclusão, substituição, login, falha de login) são registradas automaticamente no sistema, com nome do usuário, data e hora.

***

### 8. Modelo de Caso de Uso
Abaixo temos o modelo de caso de uso do projeto, respeitando as regras de negócio e requisitos funcionais impostos pelogrupo

![1000003381](https://github.com/user-attachments/assets/c05fda85-217c-4c82-995b-742dcd90a66a)

**8.1 Código do plantuml**

```plantuml
@startuml
' Estilo do diagrama
skinparam actorStyle awesome
skinparam packageStyle rectangle
left to right direction

' Atores baseados no Público-Alvo
actor "Usuário (Setor Financeiro)" as Usuario
actor "Gerente" as Gerente

' Limites do sistema
rectangle "Sistema de Gerenciamento de Boletos" {

' Casos de uso do Usuário (Setor Financeiro)
usecase "Fazer Download de Documento" as UC3
usecase "Buscar Documento" as UC7

' Casos de uso exclusivos do Gerente
usecase "Fazer Upload de Documento" as UC2
usecase "Substituir Documento" as UC4
usecase "Excluir Documento" as UC5

' Caso de uso interno
usecase "Registrar Ação (Log)" as UC6
}

' Relação de herança: Gerente é um tipo de Usuário com mais permissões
Gerente --|> Usuario

' Associações do Usuário (Setor Financeiro)
Usuario -- UC3
Usuario -- UC7

' Associações exclusivas do Gerente
Gerente -- UC2
Gerente -- UC4
Gerente -- UC5

' Relações de inclusão: ações que sempre geram um log

UC2 ..> UC6 : <<include>>
UC3 ..> UC6 : <<include>>
UC4 ..> UC6 : <<include>>
UC5 ..> UC6 : <<include>>

@enduml
```

***

## 9. Prototipação do sistema

### 9.1 - Página de login
![1000003384](https://github.com/user-attachments/assets/1c0187aa-5620-40ff-9bbc-3f6039a79c27)

### 8.2 - Página inicial
![1000003387](https://github.com/user-attachments/assets/2b57352c-b6b7-45cf-b255-95f45c4048e4)

### 8.3 - Menu Modal
![1000003389](https://github.com/user-attachments/assets/636ae581-eb34-49c4-8073-a0b97af5f325)
