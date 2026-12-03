# INTRODUÇÃO AO JAVA COM DOCKER

Este README documenta o processo básico para iniciar um projeto em Java 17, utilizando Docker como ambiente de desenvolvimento. <br />

A proposta é construir uma base sólida para criar classes, desenvolver métodos, organizar pacotes, compilar arquivos `.java` e executar aplicações Java sem depender de uma JDK instalada diretamente na máquina. <br />

Todo o ambiente Java será executado dentro de containers Docker, utilizando a distribuição Eclipse Temurin da OpenJDK 17. <br />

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
    - #### [2.3 - Criar a primeira classe Java](#23---criar-a-primeira-classe-java)

- ## [3 - HELLO, WORLD!](#3---hello-world)
    - #### [3.1 - Escrever a classe principal](#31---escrever-a-classe-principal)
    - #### [3.2 - Compilar o código Java](#32---compilar-o-código-java)
    - #### [3.3 - Executar a aplicação](#33---executar-a-aplicação)

- ## [4 - MODULARIZANDO O CÓDIGO E ESTRUTURA DE PROJETO](#4---modularizando-o-código-e-estrutura-de-projeto)
    - #### [4.1 - Criar uma classe com método reutilizável](#41---criar-uma-classe-com-método-reutilizável)
    - #### [4.2 - Organizar dados em um pacote dedicado](#42---organizar-dados-em-um-pacote-dedicado)
    - #### [4.3 - Consumir classes: importação e iteração](#43---consumir-classes-importação-e-iteração)

- ## [5 - JAVA COM DOCKER](#5---java-com-docker)
    - #### [5.1 - Criar o Dockerfile](#51---criar-o-dockerfile)
    - #### [5.2 - Entendendo o Dockerfile](#52---entendendo-o-dockerfile)
    - #### [5.3 - Criar o `.dockerignore`](#53---criar-o-dockerignore)

- ## [6 - EXECUTANDO O PROJETO COM DOCKER](#6---executando-o-projeto-com-docker)
    - #### [6.1 - Construir a imagem](#61---construir-a-imagem)
    - #### [6.2 - Rodar o container](#62---rodar-o-container)
    - #### [6.3 - Desenvolvimento interativo (modo live)](#63---desenvolvimento-interativo-modo-live)

- ## [7 - ESTRUTURA FINAL DO PROJETO](#7---estrutura-final-do-projeto)
    - #### [7.1 - Árvore de diretórios e modos de execução](#71---árvore-de-diretórios-e-modos-de-execução)
    - #### [7.2 - Conceitos importantes desta etapa](#72---conceitos-importantes-desta-etapa)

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
    O Maven será utilizado em etapas posteriores para gerenciamento de dependências; por enquanto trabalharemos diretamente com `javac` e `java`:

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

- ### <strong>2.3 - Criar a primeira classe Java</strong>
    Crie o arquivo `Hello.java` dentro do pacote `app`:

    ```sh
    touch src/main/java/app/Hello.java
    ```

    Estrutura agora:

    ```text
    my_java_project/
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
    Executamos o `javac` dentro do Docker passando `-u "$(id -u):$(id -g)"` para que a pasta `out/` pertença ao seu usuário local (e não ao `root`), montando o projeto em `/app` e salvando o bytecode com `-d out`:

    ```sh
    docker run --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
        bash -c 'mkdir -p out && javac -d out src/main/java/app/Hello.java'    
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
    docker run --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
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

    Compilando e executando o teste:

    ```sh
    docker run --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
        javac -d out src/main/java/app/Greet.java

    docker run --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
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

    Compile todas as classes de uma vez usando `find` e execute `app.Loop`:

    ```sh
    docker run --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
        javac -d out $(find src/main/java -name "*.java")

    docker run --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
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

- ### <strong>6.3 - Desenvolvimento interativo (modo live)</strong>
    Para desenvolver sem reconstruir a imagem a cada alteração, abra um shell interativo montando o diretório local com as permissões do seu usuário:

    ```sh
    docker run -it --rm \
        -u "$(id -u):$(id -g)" \
        -v "$(pwd)":/app \
        -w /app \
        maven:3.9-eclipse-temurin-17 \
        bash
    ```

    *(Nota: o prompt `I have no name!@container_id:/app$` é normal ao usar `-u` com um UID ausente no `/etc/passwd` do container e não afeta a execução.)*

    Dentro do container, recompile e execute sempre que editar arquivos `.java`. Se renomear ou apagar classes em `src/`, limpe `out/` antes de recompilar para não manter arquivos `.class` obsoletos:

    ```sh
    rm -rf out/* && javac -d out $(find src/main/java -name "*.java")

    java -cp out app.Loop
    ```

    Para encerrar a sessão interativa:

    ```sh
    exit
    ```

<br />

## <strong>7 - ESTRUTURA FINAL DO PROJETO</strong>

- ### <strong>7.1 - Árvore de diretórios e modos de execução</strong>
    Organização completa dos arquivos ao final desta etapa:

    ```text
    my_java_project/
    ├── .dockerignore
    ├── Dockerfile
    ├── src/
    │   └── main/
    │       └── java/
    │           └── app/
    │               ├── data/
    │               │   └── People.java
    │               ├── Greet.java
    │               ├── Hello.java
    │               └── Loop.java
    └── out/
        └── app/
            ├── data/
            │   └── People.class
            ├── Greet.class
            ├── Hello.class
            └── Loop.class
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

    **Próximo passo:** avançar nos fundamentos da linguagem Java, aprofundando classes, atributos, construtores, objetos e orientação a objetos.

<br />
<hr>