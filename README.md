Sistema para Gestão de Aluguel de Itens para Festas
1. Visão Geral do Projeto
Este projeto é uma aplicação desktop completa, desenvolvida em Java, para a gestão de microempresas no ramo de aluguer de itens para festas. O sistema foi concebido como parte de um Trabalho de Conclusão de Curso (TCC) para resolver os desafios de gestão enfrentados por pequenos negócios que dependem de controlos manuais, como a "CMD Festas Criativas da Cleide".

A aplicação automatiza e centraliza as operações diárias, proporcionando uma ferramenta robusta para o controlo de stock, gestão de clientes, agendamento de eventos e monitorização do fluxo de caixa.

Autor Original: Reginaldo da Silva Ramos

2. Funcionalidades Principais
O sistema está organizado em módulos intuitivos para cobrir todas as áreas da gestão do negócio:

Gestão de Clientes: Cadastro completo de clientes (adicionar, editar, excluir).

Gestão de Estoque: Controle total do inventário de itens para aluguel, com permissões de edição de preço apenas para administradores.

Gestão de Agendamentos:

Criação de novos eventos, associando clientes e datas.

Adição de múltiplos itens do stock a um pedido.

Cálculo do valor total em tempo real.

Verificação de disponibilidade de stock para a data selecionada.

Gestão de Fluxo de Caixa:

Registo de todas as transações financeiras (receitas e despesas).

Lançamento automático de receitas a partir de novos agendamentos.

Filtro de transações por período.

Geração de relatórios financeiros em formato .csv.

Gestão de Utilizadores: (Apenas para Administradores)

Criação, edição e exclusão de utilizadores do sistema.

Atribuição de perfis (administrador ou convidado).

Regras de segurança para impedir a exclusão do último administrador.

Sistema de Autenticação: Tela de login segura que diferencia os níveis de acesso ao sistema.

3. Tecnologias Utilizadas
Linguagem: Java (versão 8 ou superior)

Interface Gráfica: Java Swing

Banco de Dados: PostgreSQL

Conectividade: JDBC (Java Database Connectivity)

4. Pré-requisitos para Execução
Para compilar e executar este projeto no seu ambiente de desenvolvimento, irá precisar de:

JDK (Java Development Kit): Versão 14 ou superior (necessário para a ferramenta jpackage se desejar criar um instalador).

PostgreSQL: O sistema de gestão de banco de dados instalado e a ser executado.

Driver JDBC do PostgreSQL: O ficheiro .jar que permite a comunicação entre Java e PostgreSQL.

5. Guia de Instalação e Execução
Siga estes passos para configurar e executar a aplicação:

5.1. Configuração do Banco de Dados
Abra o seu gestor de PostgreSQL (ex: pgAdmin 4).

Crie um novo banco de dados com o nome exato: db_festas.

Execute o script completo do ficheiro setup_database.sql neste banco de dados. Isto irá criar todas as tabelas e inserir os dados de exemplo.

5.2. Configuração da Aplicação
Coloque o Driver: Certifique-se de que o ficheiro .jar do driver do PostgreSQL (ex: postgresql-42.7.3.jar) está na mesma pasta que o ficheiro SistemaFestasApp.java.

Defina a Palavra-passe: Abra o ficheiro SistemaFestasApp.java e localize a seguinte linha:

private static final String PASS = "sua_senha_aqui";

Altere "sua_senha_aqui" para a palavra-passe real do seu utilizador postgres.

5.3. Compilar e Executar via Terminal
Abra o terminal na pasta do projeto.

Compile o código (substitua o nome do ficheiro do driver pelo seu):

# No Windows
javac -cp ".;postgresql-42.7.3.jar" SistemaFestasApp.java

Execute a aplicação:

# No Windows
java -cp ".;postgresql-42.7.3.jar" SistemaFestasApp

5.4. Dados de Login Padrão
Utilizador: admin, Palavra-passe: admin123

Utilizador: convidado, Palavra-passe: guest123

6. Como Criar Ficheiros Executáveis
O projeto inclui scripts para automatizar a criação de um .jar executável e de um instalador .msi.

6.1. Criar um Ficheiro .jar
Garanta que os ficheiros criar_jar.bat e manifest.txt estão na pasta do projeto.

Dê um duplo clique em criar_jar.bat.

Um novo ficheiro, SistemaFestas.jar, será criado. Para o executar, mantenha-o na mesma pasta que o driver do PostgreSQL e dê um duplo clique.

6.2. Criar um Instalador .msi (Windows)
Instale o WiX Toolset: Descarregue aqui.

Crie uma pasta chamada dist e copie para dentro dela os ficheiros SistemaFestas.jar e postgresql-42.7.3.jar.

Execute o script criar_instalador.bat.

O instalador Sistema de Gestao de Festas-1.0.msi será criado numa nova pasta chamada output.
