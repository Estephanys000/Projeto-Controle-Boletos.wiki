# Projeto Controle Boletos

## 1. Visão Geral

O projeto a ser desenvolvido é uma aplicação web que visa gerenciar e organizar documentos (pdf, docx, txt), o foco principal do software é um sistema para fazer upload e download de arquivos, registrar quem usou o sistema com nome do usuário e data e hora. A aplicação vai ser desenvolvida como um projeto piloto, para futuras alterações, melhorias e implementações de novas funções.

### 1.2 Público-Alvo e Propósito
* **Público-Alvo:** Inicialmente, a equipe de gerentes e o setor financeiro. O documento também deve ser acessível para futuros colaboradores que possam se juntar ao projeto.
* **Objetivo Principal:** Servir como um guia técnico detalhado para a equipe de desenvolvimento e para futuros colaboradores. A documentação será um manual de onboarding para aqueles que precisarem realizar melhorias ou atualizações no sistema.

### 1.3 Escopo do Projeto
* **Entregáveis Principais:** Uma aplicação web para gestão de documentos, com as seguintes funcionalidades:
  * **Módulo de Autenticação:** Tela de login e controle de permissões de usuário.
  * **Módulo de Upload:** Permite o upload de arquivos nos formatos PDF, DOCX, TXT.
  * **Módulo de Download:** Permite o download dos arquivos armazenados.
  * **Módulo de Registro (Log):** Registra o nome do usuário, a data e a hora de cada ação de upload, download,exclusão e comentários.

***

## 2. Arquitetura e Tecnologia

* **Tecnologias Utilizadas:**

  * **Front-end:** HTML5, CSS, JavaScript
  * **Back-end:** Java com Spring Boot
  * **Banco de Dados:** Postgresql
* **Estrutura da Arquitetura:** O sistema segue um modelo cliente-servidor. O front-end se comunicará com o back-end que irá processar e retornar os dados através de endpoints. O banco de dados Postgresql armazenará os registros de uso e os metadados dos arquivos. Os arquivos em si serão salvos em um diretório no servidor local

### 2.1 Marcos e Prazos
* **Fase 1:** Prototipação e design da interface.
* **Fase 2:** Implementação do módulo de autenticação de usuários.
* **Fase 3:** Desenvolvimento do módulo de upload, download e edição de documentos.
* **Fase 4:** Implementação do módulo de registro (log) de ações.
* **Fase 5:** Testes, revisão e implantação da versão piloto.

***

## 3. Requisitos

### 3.1 - Requisitos Funcionais

**UC01: Fazer Upload de Documento**
* **Ator:** Gerente.
* **Descrição:** O Gerente, após autenticado, pode selecionar um ou mais arquivos em formato .pdf, .docx ou .txt e enviá-los para o sistema. O sistema armazena o arquivo no servidor e registra a ação.
* **Pós-condição:** O arquivo é salvo no diretório do servidor e um registro de log de "Upload" é criado.

**UC02: Fazer Download de Documento**
* **Ator:** Gerente, Usuário do Financeiro.
* **Descrição:** Um usuário autenticado pode visualizar a lista de documentos disponíveis e baixar qualquer um deles para sua máquina local.
* **Pós-condição:** O arquivo é transferido para o usuário e um registro de log de "Download" é criado.

**UC03: Substituir Documento**
* **Ator:** Gerente.
* **Descrição:** O Gerente pode substituir um arquivo existente por uma nova versão. O sistema atualiza o arquivo e a data de modificação, mantendo o histórico do registro.
* **Pós-condição:** O arquivo antigo é substituído pelo novo, a data de upload é atualizada e um registro de log de "Substituição" é criado.

**UC04: Excluir Documento**
* **Ator:** Gerente.
* **Descrição:** O Gerente pode remover permanentemente um documento do sistema.
* **Pós-condição:** O arquivo é removido do diretório do servidor e um registro de log de "Exclusão" é criado.

**UC05: Buscar Documentos**
* **Ator:** Gerente, Usuário do Financeiro.
* **Descrição:** O usuário pode procurar documentos utilizando filtros como data de vencimento, data de upload, nome do fornecedor, nome do gerente e status (pago/pendente).
* **Pós-condição:** O sistema exibe uma lista de documentos que correspondem aos critérios de busca.

**UC06: Autenticar Usuário**
* **Ator:** Gerente, Usuário do Financeiro.
* **Descrição:** O usuário insere suas credenciais (login e senha) para acessar o sistema. O sistema valida as informações e concede acesso com base no seu nível de permissão.
* **Pós-condição:** O usuário obtém acesso às funcionalidades permitidas para seu perfil.

**UC07: Log de Atividades**
* **Ator:** Gerente, Usuário do Financeiro.
* **Descrição:** O sistema deve registrar o nome do usuário, a data, a hora e a ação realizada (upload, download, exclusão substituição) para cada documento.
* **Pós-condição:** O sistema deve armazenar essas informações no banco de dados.

***

### 3.2 - Requisitos não Funcionais (RNFs)

#### 1. Requisitos de Usabilidade
* **RNF1.1 - Interface Intuitiva:** A interface deve ser clara e de fácil navegação, permitindo que as tarefas principais sejam executadas com o mínimo de cliques.
* **RNF1.2 - Mensagens de Erro Claras:** O sistema deve fornecer feedback informativo e amigável em caso de erros, orientando o usuário na correção.
* **RNF1.3 - Consistência Visual:** Todos os elementos da interface (cores, fontes, layout) devem seguir um padrão consistente em todas as telas.

***

#### 2. Requisitos de Desempenho
* **RNF2.1 - Tempo de Resposta:** Ações como login, busca e listagem de documentos não devem exceder 2 segundos.
* **RNF2.2 - Velocidade de Upload/Download:** O upload e download de arquivos de até 10MB deve ser concluído em menos de 10 segundos, dependendo da rede do usuário.
* **RNF2.3 - Capacidade de Usuários Concorrentes:** O sistema deve suportar no mínimo 10 usuários simultâneos sem degradação de performance.

***

#### 3. Requisitos de Confiabilidade
* **RNF3.1 - Disponibilidade do Sistema:** O sistema deve permanecer operacional e acessível durante o horário de expediente.
* **RNF3.2 - Integridade dos Dados:** O sistema deve garantir que os metadados e os logs não sejam corrompidos durante as operações.
* **RNF3.3 - Tolerância a Falhas:** Devem existir rotinas de backup atualizadas dos dados para recuperação em caso de falhas críticas.

***

#### 4. Requisitos de Segurança
* **RNF4.1 - Autenticação Segura:** As senhas dos usuários devem ser armazenadas de forma criptografada (hashing).
* **RNF4.2 - Controle de Acesso:** As permissões de usuário devem ser estritamente aplicadas, restringindo ações como upload e exclusão apenas a "Gerentes".
* **RNF4.3 - Proteção contra Ameaças Comuns:** O sistema deve ser protegido contra vulnerabilidades comuns, como SQL Injection e Cross-Site Scripting (XSS).
* **RNF4.4 - Registro de Ações:** Todas as ações relevantes (login, falha de login, upload, download, exclusão) devem ser registradas em log para auditoria.
* **RNF4.5 - Alteração de Senha:** Mensalmente os usuários devem realizar a alteração da senha de acesso ao sistema.
* **RNF4.6 - Duplo Fator de Verificação:** Para usuários da gerência, a autenticação deve ser realizada utilizando duplo fator de verificação.

***

#### 5. Requisitos de Manutenibilidade e Escalabilidade
* **RNF5.1 - Código Limpo e Documentado:** O código-fonte deve ser bem-estruturado e comentado para facilitar futuras manutenções.
* **RNF5.2 - Arquitetura Modular:** A arquitetura deve ser modular para permitir a adição de novas funcionalidades de forma independente.
* **RNF5.3 - Portabilidade:** A aplicação deve ser projetada para ser facilmente implantada em diferentes ambientes de servidor.
* **RNF5.4 - Escalabilidade Futura:** A arquitetura deve ser planejada para suportar um crescimento futuro no volume de documentos e usuários.

***

## 6. Regras de Negócio

* **RN01 - Formatos de Arquivo Permitidos:** O sistema só deve aceitar uploads de arquivos com as extensões .pdf, .docx e .txt.

* **RN02 - Restrição de Acesso por Perfil:** Apenas usuários com o perfil "Gerente" podem realizar as operações de upload, substituição e exclusão de documentos. Usuários do "Financeiro" têm permissão apenas para visualização e download.
* **RN03 - Obrigatoriedade de Log:** Toda ação de upload, download, substituição e exclusão de um documento deve, obrigatoriamente, gerar um registro de log contendo o nome do usuário, a data e a hora da ação.

* **RN04 - Unicidade de Credenciais:** Cada usuário deve possuir um nome de usuário único no sistema.

* **RN05 - Integridade do Histórico:** Ao substituir um documento, o registro original (metadados) deve ser mantido, apenas atualizando o arquivo associado e a data de modificação para preservar o histórico.

***

## 7. Descrição completa do caso de uso: Substituir documento

### 7.1. Nome do Caso de Uso: Substituir Documento
* ID: UC03
* Ator Primário: Gerente
* Nível: Nível de Usuário

### 7.2. Descrição Breve
Este caso de uso permite que um Gerente autenticado substitua o arquivo de um documento jáexistente no sistema por uma nova versão. O sistema deve atualizar o arquivo, a data de atualização eregistrar a ação, mantendo o histórico e os metadados principais do registro original.

### 7.3. Pré-condições
1. O Gerente deve estar autenticado no sistema.
2. O documento que será substituído já deve existir no sistema.

### 7.4. Pós-condições
* Sucesso:
  1. O arquivo antigo do documento é substituído pelo novo arquivo no servidor.
  2. A data de upload do documento é atualizada para a data e hora atuais.
  3. Um registro de log contendo o nome do Gerente, a data, a hora e a ação"Substituição"(Log) é criado e salvo no banco de dados.
  4. O sistema exibe uma mensagem de sucesso para o Gerente.
* Falha:
  1. O sistema não realiza nenhuma alteração no documento original.
  2. O sistema exibe uma mensagem de erro informando o motivo da falha.

### 7.5. Fluxo Principal (Caminho Feliz) 

1. O Gerente inicia a ação de "Substituir" em um documento específico na lista de documentos.

2. O sistema exibe a interface para substituição, mostrando os detalhes do documento atual e solicitando o novo arquivo.

3. O Gerente seleciona o novo arquivo em seu computador.

4. O sistema valida o formato do arquivo.

5. O sistema substitui o documento anterior pelo novo.

6. O sistema confirma a substituição exibindo a mensagem: "Documento substituído com sucesso!".

### 7.6. Fluxos de Exceções e Alternativo

* 7A. Arquivo em formato inválido:
* No passo 4 do Fluxo Principal, se o Gerente selecionar um arquivo com formato não permitido(ex: .jpg, .zip):
  1. O sistema rejeita o arquivo.
  2. O sistema exibe a mensagem de erro: "Formato de arquivo inválido. Por favor,selecione um arquivo .pdf, .docx ou .txt.".
  3. O caso de uso retorna ao passo 3.

* 7B. Falha no Upload do Arquivo:
* No passo 5 do Fluxo Principal, se ocorrer um erro de rede ou permissão que impeça o upload:
  1. O sistema interrompe a operação.
  2. O sistema exibe a mensagem de erro: "Ocorreu um erro ao enviar o arquivo. Tentenovamente.".
  3. O caso de uso termina.

* 7C. Documento não encontrado no momento da substituição:
* Se, entre o passo 1 e o 6, outro Gerente excluir o documento:
  1. O sistema não consegue encontrar o registro para atualizar.
  2. O sistema exibe a mensagem de erro: "Este documento não existe mais e não podeser substituído.".
  3. O caso de uso termina.

* 7D. Gerente cancela a operação:
  * A qualquer momento antes de confirmar a substituição, o Gerente pode clicar em "Cancelar".
  * O sistema retorna à tela anterior sem realizar nenhuma alteração.
  * O caso de uso termina.

***

## 8. Casos de Uso Resumidos:
O gerente autenticado pode enviar documentos (.pdf, .docx ou .txt) para o sistema, que os armazena no servidor e registra a ação no log; usuários do setor financeiro e gerentes podem visualizar a lista de documentos disponíveis e solicitar o download, sendo a ação registrada no log; usuários também podem buscar documentos por data de vencimento, data de upload, nome do fornecedor, gerente responsável ou status, e o sistema apresenta os arquivos correspondentes; o gerente pode substituir um documento existente, mantendo o histórico e atualizando o log, ou excluir documentos, com a ação registrada;
***

## 9. Modelo de Caso de Uso
Abaixo temos o modelo de caso de uso do projeto, respeitando as regras de negócio e requisitos funcionais impostos pelogrupo

![1000015871](https://github.com/user-attachments/assets/02105ee8-09fc-4bb8-8a2c-483d3e70554b)


**9.1 Código do plantuml**

```plantuml
*Código do plantuml*

@startuml
left to right direction
actor "Usuário (Setor Financeiro)" as Usuario
actor "Gerente" as Gerente

Usuario <|-- Gerente

rectangle "Sistema de Gerenciamento de Boletos" {
    usecase "Fazer Download de Documento" as UC_Download
    usecase "Buscar Documento" as UC_Buscar
    usecase "Fazer Upload de Documento" as UC_Upload
    usecase "Substituir Documento" as UC_Substituir
    usecase "Excluir Documento" as UC_Excluir
    usecase "Registrar Ação (Log)" as UC_Log
}

Usuario --> UC_Download
Usuario --> UC_Buscar
Gerente --> UC_Upload
Gerente --> UC_Substituir
Gerente --> UC_Excluir

UC_Download .> UC_Log : <<include>>
UC_Upload .> UC_Log : <<include>>
UC_Substituir .> UC_Log : <<include>>
UC_Excluir .> UC_Log : <<include>>

@enduml
```

***

## 10. Modelo de Domínio 
<img width="1976" height="800" alt="Diagrama de Domínio " src="https://github.com/user-attachments/assets/2b09fd3d-dfae-481b-b5f7-447ad6c37b18" />

Entidades (Classes)
1. Usuário
A classe Usuário representa qualquer pessoa autorizada a interagir com o sistema. Os atributos que a definem são: o nome completo do indivíduo, o login (seu identificador único para acesso, como um e-mail), a senha para autenticação segura e o cargo que define seu nível de permissão ou função (ex: Gerente).

2. Documento
A classe Documento modela os arquivos gerenciados pela aplicação, como boletos e faturas. Seus atributos incluem: o nome do arquivo (ex: Boleto_marco2025.pdf), o formato (a extensão, como PDF), o caminho que indica sua localização de armazenamento no servidor, a dtUpload (data e hora do carregamento) e o status atual do documento (ex: PAGO, PENDENTE).

3. Log
A classe Log é crucial para a auditoria do sistema, pois registra todas as ações significativas. É composta por dois atributos principais: a acao, que descreve a operação realizada (ex: "login efetuado" ou "download de boleto"), e a dataHora, que registra o momento exato em que essa ação ocorreu.

Relacionamentos (Associações)
O sistema define três associações chave:

Gera (Usuário e Log): Este é um relacionamento de um para muitos (1 : *). Um único Usuário pode Gerar muitos registros de Log ao longo do tempo, mas cada registro de Log pertence e está ligado a exatamente um Usuário.

Acessa (Usuário e Documento): Também um relacionamento de um para muitos (1 : *). Um Usuário tem permissão para Acessar (visualizar, baixar) múltiplos Documentos.

Registra (Log e Documento): Esta associação define a rastreabilidade da ação. Um Documento pode ter suas operações (upload, mudança de status, etc.) Registradas em muitos itens de Log (* : 1). No entanto, cada registro de Log é sobre e está associado a exatamente um Documento.

***

## 11. Prototipação do sistema

### 11.1 - Página de login
![1000003384](https://github.com/user-attachments/assets/1c0187aa-5620-40ff-9bbc-3f6039a79c27)

A Página de login tem como objetivo principal permitir que o usuário acesse o sistema de forma segura. Ela exige a autenticação da identidade para que o usuário possa gerenciar suas operações.

Elementos da Tela:

Identificação: Exibe o Logo "Mundo do Enxoval" no topo, garantindo a identidade visual da aplicação. O título "Login" indica a função da página.

Campos de Entrada: Possui dois campos de texto essenciais: "Usuário", onde o usuário insere seu nome ou e-mail de acesso, e "Senha", onde a informação é digitada de forma mascarada para segurança.

Ação: O botão principal é o "ENTRAR", que submete as credenciais inseridas para tentar a autenticação e acesso ao sistema.



### 11.2 - Página inicial
![1000003387](https://github.com/user-attachments/assets/2b57352c-b6b7-45cf-b255-95f45c4048e4)

Esta tela serve como o dashboard principal para o gerenciamento de boletos. Seu objetivo é permitir ao usuário visualizar, adicionar, filtrar e monitorar o status (pago ou pendente) de todos os seus documentos financeiros.

Elementos da Tela:

Identificação e Navegação: O título indica "Página inicial". No canto superior esquerdo, o Ícone de Menu (Três barras) permite a abertura do menu lateral para navegação entre os módulos do sistema (ver 11.3 - Menu Modal).

Ações Rápidas: Dois botões de ação estão disponíveis para o usuário: "Adicionar Boleto", para carregar novos documentos, e "Filtrar", que abre opções de busca e ordenação por critérios como status ou data.

Tabela de Boletos: A listagem principal é apresentada em uma tabela detalhada. As colunas são:

Nome do Arquivo: O nome do documento PDF.

Status: Indica se o boleto está PAGO ou PENDENTE.

Data de Upload: Data e hora do carregamento do arquivo no sistema.

Gerente: Nome do colaborador responsável pela operação.

Vencimento: Data limite para o pagamento.

Fornecedor: Empresa que emitiu o boleto.

Último Download: Informa quem e quando o boleto foi baixado pela última vez.

Controles: Na parte inferior, os Controles de Paginação com setas para frente e para trás permitem a navegação entre as diferentes páginas da listagem, caso o número de boletos exceda a visualização da tela.

### 11.3 - Menu Modal
![1000003389](https://github.com/user-attachments/assets/636ae581-eb34-49c4-8073-a0b97af5f325)

O Menu Modal tem a finalidade de fornecer um ponto de acesso rápido para a navegação entre os principais módulos do sistema, além de funcionalidades relacionadas ao perfil do usuário. Ele é acionado a partir do ícone de menu na página inicial.

Elementos da Tela:

Fechamento: O Ícone "X" (Fechar) permite que o usuário descarte o menu modal e retorne à tela anterior.

Opções de Navegação: O menu lista os módulos centrais da aplicação:

Boletos: Retorna o usuário à tela de gerenciamento de boletos.

Orçamentos: Leva ao módulo dedicado à gestão de orçamentos.

Gastos: Direciona para o controle e visualização de gastos gerais.

Perfil: Abre a página de configurações e informações da conta do usuário.

Ação de Saída: A opção "Sair" permite que o usuário encerre sua sessão atual (logout) de forma segura.

***
## 12 - Modelos de interação com aplicação de padrões GRASP

![diagrama de sequência](https://github.com/user-attachments/assets/87b64024-91a1-419f-95b1-1d28728d100c)

### 12.1 - Análise do Diagrama de Sequência (GRASP)

Esta seção descreve a aplicação dos padrões GRASP no diagrama de sequência do caso de uso **Fazer Upload de Documento**. O design da interação foi projetado para seguir princípios que garantem um software de alta coesão e baixo acoplamento.

#### Resumo do Fluxo

O diagrama de sequência ilustra o fluxo que ocorre após o `Gerente` interagir com a `:Tela de Upload`:

1.  A `:Tela de Upload` envia a requisição para o `:UploadController`, que atua como ponto de entrada para o back-end.
2.  O `:UploadController` coordena o processo, delegando as responsabilidades para classes de serviço especializadas:
    * Primeiro, ele pede ao `:DocumentoService` para validar as regras do arquivo.
    * Em seguida, solicita ao `:Sistema de Arquivos` que salve o arquivo fisicamente.
    * Recebe o caminho do arquivo salvo e o usa para pedir ao `:DocumentoService` que crie a entidade no banco de dados.
3.  O `:DocumentoService` delega a persistência real ao `:DocumentoRepository`.
4.  Após o documento ser salvo no banco, o `:UploadController` solicita ao `:LogService` que registre a operação de upload.
5.  Finalmente, o `:UploadController` retorna uma resposta de sucesso para a `:Tela de Upload`.

### 12.2 - Descrição da Aplicação dos Padrões GRASP

O design do diagrama aplica os seguintes padrões GRASP para distribuir responsabilidades de forma eficiente:

#### 1. Padrão: Controlador (Controller)

* **Como foi aplicado:** O objeto `:UploadController` é a encarnação do padrão Controlador. Ele é o primeiro objeto da camada de lógica a receber uma requisição vinda da camada de apresentação (`:Tela de Upload`).
* **Motivo da utilização:** Este padrão é usado para desacoplar a interface do usuário da lógica de negócio. A `:Tela de Upload` não sabe (e não precisa saber) como um documento é validado, salvo em disco ou registrado no banco de dados. Ela apenas delega a ação ao controlador, que coordena os especialistas para realizar o trabalho.

#### 2. Padrão: Fabricação (Invenção Pura)

* **Como foi aplicado:** Classes como `:UploadController`, `:DocumentoService`, `:DocumentoRepository` e `:LogService` são "Invenções Puras". Elas não representam conceitos do Modelo de Domínio (como `Documento` ou `Usuário`), mas foram "fabricadas" para agrupar responsabilidades de negócio.
* **Motivo da utilização:** Este padrão é a base para se atingir Alta Coesão e Baixo Acoplamento. Em vez de colocar a lógica de "salvar no banco" dentro da própria classe `Documento` (o que a tornaria complexa e acoplada à tecnologia de persistência), cria-se uma classe especialista, o `:DocumentoRepository`, unicamente para isso.

#### 3. Padrão: Alta Coesão (High Cohesion)

* **Como foi aplicado:** O design promove alta coesão ao garantir que cada classe tenha um conjunto de responsabilidades pequeno e focado:
    * `:DocumentoRepository` só se preocupa com a persistência de dados.
    * `:LogService` só se preocupa em registrar logs.
    * `:Sistema de Arquivos` só se preocupa em gravar bytes em disco.
    * `:UploadController` só se preocupa em *coordenar* o fluxo do caso de uso.
* **Motivo da utilização:** Classes coesas são mais fáceis de entender, manter e reutilizar. Se a regra de log mudar, apenas o `:LogService` precisa ser alterado, sem impactar os outros componentes.

#### 4. Padrão: Baixo Acoplamento (Low Coupling)

* **Como foi aplicado:** Este padrão é um dos principais benefícios deste design. O `Controlador` desacopla a `Tela` dos serviços. Mais importante, o `Controlador` também gerencia o acoplamento entre os diferentes serviços de negócio. Note que o `:DocumentoService` não tem conhecimento sobre o `:LogService` ou o `:Sistema de Arquivos`.
* **Motivo da utilização:** Ao centralizar a coordenação no controlador, os serviços (como `:DocumentoService` e `:LogService`) permanecem independentes. Isso simplifica a manutenção e a evolução do sistema, pois as dependências entre os componentes são minimizadas.

#### 5. Padrão: Especialista na Informação (Information Expert)

* **Como foi aplicado:** Este princípio justifica *como* as responsabilidades foram delegadas. A responsabilidade de salvar a entidade `Documento` foi para o `:DocumentoRepository`, que é o especialista em acesso ao banco de dados. A responsabilidade de salvar o arquivo físico foi para o `:Sistema de Arquivos`, o especialista em operações de disco.
* **Motivo da utilização:** As responsabilidades são atribuídas às classes que possuem a informação ou a capacidade necessária para executá-las. O `:UploadController` não é especialista em SQL ou em I/O de disco, então ele delega essas tarefas para os especialistas corretos.

## 13 - Diagrama de Componentes

![Imagem do WhatsApp de 2025-11-16 à(s) 00 04 53_1053b80d](https://github.com/user-attachments/assets/c67c821c-e2a3-4a4c-9f1e-9040fd9512f5)

### 13.1 - Descrição

### Componente Interface Web
Representa a interface pela qual o usuário interage.

### Componente gerenciaValidaEAutenticaContas
Camada intermediária entre a **Interface Web** e os serviços e Responsável por validar contas, autenticar usuários e registrar login/logoff no banco de dados (via **Registradora**).
Expõe endpoints como: `/login`, `/upload`, `/download`, `/logs`.

### Componente ManipuladorDeDocumentos
Responsável por receber uploads, enviar downloads e validar tipos de arquivos.
Registrar ações no banco de dados (via **Registradora**).

### Componente Registradora
Acessa o banco de dados para registrar: usuário, data, hora e ação feita pelo usuário e buscar documentos cadastrados.

### Componente SGBD
Armazena:
*   usuários
*   documentos
*   logs