# INTRODUÇÃO AO JAVA COM DOCKER

Este README documenta o processo básico para iniciar um projeto em Java 17, utilizando Docker como ambiente de desenvolvimento. <br />

A proposta é construir uma base sólida para criar classes, desenvolver métodos, organizar pacotes, compilar arquivos `.java` e executar aplicações Java sem depender de uma JDK instalada diretamente na máquina. <br />

Todo o ambiente Java será executado dentro de containers Docker, utilizando a distribuição Eclipse Temurin da OpenJDK 17. Em vez de repetir comandos `docker run` longos, abrimos um terminal interativo com `./dev` e trabalhamos dentro dele, como em um projeto Node.js. <br />

**Pré-requisitos:** Linux Mint 22.3 (ou outra distribuição Linux), Docker Engine, Terminal / Shell (Bash) e editor de código (VS Code, por exemplo). Não é necessário instalar Java, JDK, JRE, `javac` ou Maven diretamente no sistema operacional.

# <strong>SUMÁRIO</strong>
- ## [1 - PREPARANDO O AMBIENTE JAVA](#1---preparando-o-ambiente-java)
    - #### [1.1 - Baixar a imagem Java 17](#11---baixar-a-imagem-java-17)
    - #### [1.2 - Verificar a versão do Java](#12---verificar-a-versão-do-java)
    - #### [1.3 - Verificar o compilador Java](#13---verificar-o-compilador-java)
    - #### [1.4 - Verificar o Maven](#14---verificar-o-maven)

- ## [2 - INICIANDO UM PROJETO](#2---iniciando-um-projeto)
    - #### [2.1 - Criar a pasta do projeto](#21---criar-a-pasta-do-projeto)
    - #### [2.2 - Criar a estrutura de diretórios](#22---criar-a-estrutura-de-diretórios)
    - #### [2.3 - Criar o atalho para o terminal Java](#23---criar-o-atalho-para-o-terminal-java)
    - #### [2.4 - Criar a primeira classe Java](#24---criar-a-primeira-classe-java)

- ## [3 - HELLO, WORLD!](#3---hello-world)
    - #### [3.1 - Escrever a classe principal](#31---escrever-a-classe-principal)
    - #### [3.2 - Compilar o código Java](#32---compilar-o-código-java)
    - #### [3.3 - Executar a aplicação](#33---executar-a-aplicação)

- ## [4 - MODULARIZANDO O CÓDIGO E ESTRUTURA DE PROJETO](#4---modularizando-o-código-e-estrutura-de-projeto)
    - #### [4.1 - Criar uma classe com método reutilizável](#41---criar-uma-classe-com-método-reutilizável)
    - #### [4.2 - Organizar dados em um pacote dedicado](#42---organizar-dados-em-um-pacote-dedicado)
    - #### [4.3 - Consumir classes: importação e iteração](#43---consumir-classes-importação-e-iteração)
    - #### [4.4 - Rodar tudo com um comando (Maven)](#44---rodar-tudo-com-um-comando-maven)

- ## [5 - JAVA COM DOCKER](#5---java-com-docker)
    - #### [5.1 - Criar o Dockerfile](#51---criar-o-dockerfile)
    - #### [5.2 - Entendendo o Dockerfile](#52---entendendo-o-dockerfile)
    - #### [5.3 - Criar o `.dockerignore`](#53---criar-o-dockerignore)

- ## [6 - EXECUTANDO O PROJETO COM DOCKER](#6---executando-o-projeto-com-docker)
    - #### [6.1 - Construir a imagem](#61---construir-a-imagem)
    - #### [6.2 - Rodar o container](#62---rodar-o-container)
    - #### [6.3 - Imagem de produção x terminal de desenvolvimento](#63---imagem-de-produção-x-terminal-de-desenvolvimento)

- ## [7 - ESTRUTURA FINAL DO PROJETO](#7---estrutura-final-do-projeto)
    - #### [7.1 - Árvore de diretórios e modos de execução](#71---árvore-de-diretórios-e-modos-de-execução)
    - #### [7.2 - Conceitos importantes desta etapa](#72---conceitos-importantes-desta-etapa)
    - #### [7.3 - Comparação com o Node.js](#73---comparação-com-o-nodejs)

<br />
<hr>
<br />

## <strong>1 - PREPARANDO O AMBIENTE JAVA</strong>

Como utilizaremos Docker, não precisamos instalar a JDK diretamente no Linux Mint. Em vez disso, vamos utilizar uma imagem que já contém o ambiente de desenvolvimento Java 17.

- ### <strong>1.1 - Baixar a imagem Java 17</strong>
    Utilizaremos a imagem `maven:3.9-eclipse-temurin-17`, que já traz Linux base, OpenJDK 17 (Eclipse Temurin), compilador `javac`, JVM e Maven para etapas futuras:

    ```sh
    docker pull maven:3.9-eclipse-temurin-17
    ```

- ### <strong>1.2 - Verificar a versão do Java</strong>
    O comando `java` executa aplicações Java por meio da JVM (Java Virtual Machine):

    ```sh
    docker run --rm maven:3.9-eclipse-temurin-17 java -version
    ```

    Resultado esperado:

    ```text
    openjdk version "17.x.x"
    OpenJDK Runtime Environment Temurin-17...
    OpenJDK 64-Bit Server VM Temurin-17...
    ```

- ### <strong>1.3 - Verificar o compilador Java</strong>
    Diferentemente de Python e PHP, o fluxo tradicional do Java exige uma etapa explícita de compilação com `javac` (que gera bytecode `.class` a partir de `.java`) antes de executar com `java`:

    ```sh
    docker run --rm maven:3.9-eclipse-temurin-17 javac -version
    ```

    Resultado esperado:

    ```text
    javac 17.x.x
    ```

- ### <strong>1.4 - Verificar o Maven</strong>
    O Maven será utilizado em etapas posteriores para gerenciamento de dependências; começaremos com `javac` e `java` para entender o processo, e adotaremos o Maven na etapa 4.4:

    ```sh
    docker run --rm maven:3.9-eclipse-temurin-17 mvn -version
    ```

    Resultado esperado:

    ```text
    Apache Maven 3.9.x
    Maven home: ...
    Java version: 17...
    ```

<br />

## <strong>2 - INICIANDO UM PROJETO</strong>

- ### <strong>2.1 - Criar a pasta do projeto</strong>
    Crie o diretório raiz onde o código ficará armazenado:

    ```sh
    mkdir my_java_project && cd my_java_project
    ```

- ### <strong>2.2 - Criar a estrutura de diretórios</strong>
    Em Java, organizamos as classes em pacotes (`packages`) seguindo a convenção compatível com o Maven (`src/main/java`), separando o pacote principal (`app`) e o subpacote de dados (`data`):

    ```sh
    mkdir -p src/main/java/app/data
    ```

    Estrutura gerada:

    ```text
    my_java_project/
    └── src/
        └── main/
            └── java/
                └── app/
                    └── data/
    ```

- ### <strong>2.3 - Criar o atalho para o terminal Java</strong>
    Na raiz do projeto, crie o script `dev`. Ele guarda o comando Docker longo, para você escrevê-lo uma única vez:

    ```sh
    touch dev && chmod +x dev
    ```

    ```bash
    #!/usr/bin/env bash
    # my_java_project/dev

    # Sempre executa a partir da pasta do projeto
    cd "$(dirname "$0")" || exit 1

    # Cache do Maven (equivalente ao node_modules, evita baixar tudo de novo)
    mkdir -p .m2

    exec docker run -it --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -v "$(pwd)/.m2":/var/maven/.m2 \
        -e MAVEN_CONFIG=/var/maven/.m2 \
        -e MAVEN_OPTS=-Duser.home=/var/maven \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
        "${@:-bash}"
    ```

    Agora abra o terminal Java:

    ```sh
    ./dev
    ```

    Dentro dele, `java`, `javac` e `mvn` funcionam diretamente. Para sair, digite `exit`.

    Também é possível rodar um único comando sem entrar no terminal, como em `./dev java -version`.

    > O prompt `I have no name!@container_id:/app$` é normal: seu UID não existe no `/etc/passwd` do container, e isso não afeta a execução.

    **Onde digitar cada comando:** crie e edite os arquivos no seu editor (no Linux Mint). Compile e execute no terminal aberto pelo `./dev`. Uma boa prática é deixar uma aba do terminal só para ele.

- ### <strong>2.4 - Criar a primeira classe Java</strong>
    Crie o arquivo `Hello.java` dentro do pacote `app`:

    ```sh
    touch src/main/java/app/Hello.java
    ```

    Estrutura agora:

    ```text
    my_java_project/
    ├── .m2/
    ├── dev
    └── src/
        └── main/
            └── java/
                └── app/
                    ├── data/
                    └── Hello.java
    ```

<br />

## <strong>3 - HELLO, WORLD!</strong>

- ### <strong>3.1 - Escrever a classe principal</strong>
    Em Java, o nome do arquivo deve corresponder ao nome da classe pública (`Hello` em `Hello.java`), e `public static void main(String[] args)` define o ponto de entrada da aplicação:

    ```java
    // src/main/java/app/Hello.java

    package app;

    public class Hello {

        public static void main(String[] args) {
            System.out.println("Hello, world!");
        }

    }
    ```

- ### <strong>3.2 - Compilar o código Java</strong>
    No terminal aberto pelo `./dev`, compile salvando o bytecode em `out/` com `-d out`:

    ```sh
    javac -d out src/main/java/app/Hello.java
    ```

    Após a compilação, o arquivo `.class` (bytecode) é gerado em `out/`:

    ```text
    my_java_project/
    ├── out/
    │   └── app/
    │       └── Hello.class
    └── src/
        └── main/
            └── java/
                └── app/
                    ├── data/
                    └── Hello.java
    ```

- ### <strong>3.3 - Executar a aplicação</strong>
    Com `-cp out` (classpath) indicamos onde estão as classes compiladas e passamos o nome completo da classe incluindo seu pacote (`app.Hello`):

    ```sh
    java -cp out app.Hello
    ```

    Saída esperada:

    ```text
    Hello, world!
    ```

    Fluxo básico do Java:

    ```text
    Hello.java ──(javac)──> Hello.class ──(java / JVM)──> Hello, world!
    ```

    **Atalho para arquivo único** (parecido com `node arquivo.js`): o `java` compila em memória e executa, sem gerar `.class`:

    ```sh
    java src/main/java/app/Hello.java
    ```

    No Java 17, isso só funciona quando o arquivo não depende de outras classes do projeto.

<br />

## <strong>4 - MODULARIZANDO O CÓDIGO E ESTRUTURA DE PROJETO</strong>

- ### <strong>4.1 - Criar uma classe com método reutilizável</strong>
    Crie `src/main/java/app/Greet.java` com um método público e estático (`static` permite invocá-lo sem instanciar a classe). Podemos incluir um `main` temporário para teste rápido:

    ```sh
    touch src/main/java/app/Greet.java
    ```

    ```java
    // src/main/java/app/Greet.java

    package app;

    public class Greet {

        public static String greet(String name) {
            return "- Hi, " + name + "!";
        }

        public static void main(String[] args) {
            System.out.println(greet("Barbie"));
            System.out.println(greet("Ken"));
        }

    }
    ```

    Compilando e executando o teste (dentro do `./dev`):

    ```sh
    javac -d out src/main/java/app/Greet.java
    java -cp out app.Greet
    ```

    Resultado:

    ```text
    - Hi, Barbie!
    - Hi, Ken!
    ```

- ### <strong>4.2 - Organizar dados em um pacote dedicado</strong>
    Crie `src/main/java/app/data/People.java` para isolar os dados em uma lista imutável (`List.of()`) e constante (`public static final`):

    ```sh
    touch src/main/java/app/data/People.java
    ```

    ```java
    // src/main/java/app/data/People.java

    package app.data;

    import java.util.List;

    public class People {

        public static final List<String> PEOPLE = List.of(
            "Ada Lovelace",
            "Alan Turing",
            "Grace Hopper",
            "Linus Torvalds",
            "Margaret Hamilton",
            "Ken Thompson",
            "Dennis Ritchie",
            "Barbara Liskov",
            "Tim Berners-Lee",
            "James Gosling"
        );

    }
    ```

- ### <strong>4.3 - Consumir classes: importação e iteração</strong>
    Crie `src/main/java/app/Loop.java` importando `app.data.People` (como `Greet` está no mesmo pacote `app`, não exige `import`):

    ```sh
    touch src/main/java/app/Loop.java
    ```

    ```java
    // src/main/java/app/Loop.java

    package app;

    import app.data.People;

    public class Loop {

        public static void main(String[] args) {

            for (String person : People.PEOPLE) {
                System.out.println(Greet.greet(person));
            }

        }

    }
    ```

    Remova o `main()` temporário de `Greet.java`, deixando-a apenas como classe utilitária:

    ```java
    // src/main/java/app/Greet.java

    package app;

    public class Greet {

        public static String greet(String name) {
            return "- Hi, " + name + "!";
        }

    }
    ```

    Compile todas as classes de uma vez usando `find` e execute `app.Loop` (dentro do `./dev`):

    ```sh
    javac -d out $(find src/main/java -name "*.java")
    java -cp out app.Loop
    ```

    Resultado esperado:

    ```text
    - Hi, Ada Lovelace!
    - Hi, Alan Turing!
    - Hi, Grace Hopper!
    - Hi, Linus Torvalds!
    - Hi, Margaret Hamilton!
    - Hi, Ken Thompson!
    - Hi, Dennis Ritchie!
    - Hi, Barbara Liskov!
    - Hi, Tim Berners-Lee!
    - Hi, James Gosling!
    ```

- ### <strong>4.4 - Rodar tudo com um comando (Maven)</strong>
    O Maven faz o papel do `npm`, e o `pom.xml` faz o papel do `package.json`. Crie o arquivo na raiz do projeto:

    ```sh
    touch pom.xml
    ```

    ```xml
    <?xml version="1.0" encoding="UTF-8"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
             xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
             xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
        <modelVersion>4.0.0</modelVersion>

        <groupId>app</groupId>
        <artifactId>my_java_project</artifactId>
        <version>1.0.0</version>

        <properties>
            <maven.compiler.release>17</maven.compiler.release>
            <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
            <!-- Classe executada por padrão -->
            <exec.mainClass>app.Loop</exec.mainClass>
        </properties>

        <build>
            <!-- O que roda quando você digita apenas "mvn" -->
            <defaultGoal>compile exec:java</defaultGoal>

            <plugins>
                <plugin>
                    <groupId>org.codehaus.mojo</groupId>
                    <artifactId>exec-maven-plugin</artifactId>
                    <version>3.5.0</version>
                </plugin>
            </plugins>
        </build>
    </project>
    ```

    Dentro do `./dev`, compile e execute com:

    ```sh
    mvn -q
    ```

    Para executar outra classe:

    ```sh
    mvn -q -Dexec.mainClass=app.Hello
    ```

    A primeira execução precisa de internet e demora mais, pois o Maven baixa os plugins para `.m2/`. O bytecode agora é gerado em `target/classes/`, e a pasta `out/` pode ser apagada (`rm -rf out`).

    Não há recarga automática: depois de salvar uma alteração, rode `mvn -q` novamente. Se renomear ou apagar classes, use `mvn -q clean compile exec:java`.

<br />

## <strong>5 - JAVA COM DOCKER</strong>

- ### <strong>5.1 - Criar o Dockerfile</strong>
    Na raiz do projeto, crie o `Dockerfile`:

    ```sh
    touch Dockerfile
    ```

    ```dockerfile
    # my_java_project/Dockerfile

    FROM eclipse-temurin:17-jdk

    WORKDIR /app

    COPY src ./src

    RUN mkdir -p out && javac -d out $(find src/main/java -name "*.java")

    CMD ["java", "-cp", "out", "app.Loop"]
    ```

- ### <strong>5.2 - Entendendo o Dockerfile</strong>
    - `FROM eclipse-temurin:17-jdk`: usa diretamente a imagem JDK 17 sem o Maven, tornando a imagem final mais enxuta já que o build utiliza apenas `javac`.
    - `WORKDIR /app`: define `/app` como diretório de trabalho dentro do container.
    - `COPY src ./src`: copia o código-fonte do host para `/app/src`.
    - `RUN mkdir -p out && javac ...`: compila todas as classes `.java` para `/app/out` durante o build da imagem.
    - `CMD ["java", "-cp", "out", "app.Loop"]`: define o comando padrão executado ao iniciar o container.

- ### <strong>5.3 - Criar o `.dockerignore`</strong>
    Evita copiar artefatos compilados localmente e metadados do Git para o contexto de build:

    ```sh
    touch .dockerignore
    ```

    ```dockerignore
    .m2
    target
    out
    *.class
    .git
    .gitignore
    ```

<br />

## <strong>6 - EXECUTANDO O PROJETO COM DOCKER</strong>

- ### <strong>6.1 - Construir a imagem</strong>
    Cria a imagem `my_java_project` a partir do `Dockerfile` no diretório atual (`.`):

    ```sh
    docker build -t my_java_project .
    ```

- ### <strong>6.2 - Rodar o container</strong>
    Executa a aplicação empacotada e remove o container ao finalizar (`--rm`):

    ```sh
    docker run --rm my_java_project
    ```

- ### <strong>6.3 - Imagem de produção x terminal de desenvolvimento</strong>
    | Situação | Comando | Reconstrói a imagem? |
    | :--- | :--- | :--- |
    | Desenvolvendo no dia a dia | `./dev` e depois `mvn -q` | Não |
    | Empacotando para entregar | `docker build` e `docker run` | Sim, a cada alteração |

    O `./dev` monta a sua pasta dentro do container, então as alterações feitas no editor aparecem na hora. O `Dockerfile` copia o código para dentro da imagem.

<br />

## <strong>7 - ESTRUTURA FINAL DO PROJETO</strong>

- ### <strong>7.1 - Árvore de diretórios e modos de execução</strong>
    Organização completa dos arquivos ao final desta etapa:

    ```text
    my_java_project/
    ├── .dockerignore
    ├── .m2/              (cache do Maven)
    ├── Dockerfile
    ├── dev               (abre o terminal Java)
    ├── pom.xml
    ├── src/
    │   └── main/
    │       └── java/
    │           └── app/
    │               ├── data/
    │               │   └── People.java
    │               ├── Greet.java
    │               ├── Hello.java
    │               └── Loop.java
    └── target/           (gerado pelo Maven)
        └── classes/
    ```

    Se usar Git, crie um `.gitignore` para não versionar arquivos gerados:

    ```gitignore
    .m2/
    target/
    out/
    ```

- ### <strong>7.2 - Conceitos importantes desta etapa</strong>

    | Conceito | Significado |
    | :--- | :--- |
    | **JDK** | Kit de desenvolvimento Java (inclui compilador e ferramentas). |
    | **JVM** | Máquina virtual responsável por executar o bytecode. |
    | **JRE** | Ambiente de execução Java (runtime). |
    | **`javac`** | Compilador Java (`.java` → `.class`). |
    | **`java`** | Comando para executar bytecode na JVM. |
    | **`.java` / `.class`** | Arquivo de código-fonte / arquivo compilado em bytecode. |
    | **`package` / `import`** | Organização em namespaces e importação entre pacotes. |
    | **`main()`** | Ponto de entrada da aplicação Java. |
    | **Maven** | Ferramenta de gerenciamento de dependências e build. |

- ### <strong>7.3 - Comparação com o Node.js</strong>
    Comandos executados dentro do `./dev`. São equivalências aproximadas:

    | Node.js | Java | O que faz |
    | :--- | :--- | :--- |
    | `package.json` | `pom.xml` | Descreve o projeto e as dependências. |
    | `node_modules/` | `.m2/` | Guarda as dependências baixadas. |
    | `npm install` | `mvn dependency:resolve` | Baixa as dependências do `pom.xml`. |
    | `npm run dev` | `mvn -q` | Compila e executa (sem recarga automática). |
    | `npx tsc` | `mvn compile` | Apenas compila. |
    | `node arquivo.js` | `java Arquivo.java` | Executa um arquivo independente. |

    **Próximo passo:** avançar nos fundamentos da linguagem Java, aprofundando classes, atributos, construtores, objetos e orientação a objetos.

<br />
<hr>