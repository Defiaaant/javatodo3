# ✅ JavaToDo 3 (Versão do Javatodo de Emanoel Barreiros, adequada às implementações da equipe 3)

Aplicação desktop de gerenciamento de tarefas desenvolvida em **Java** com interface gráfica em **Swing**. O sistema conta com autenticação de usuários (uma conta cadastrada por vez), organização em abas e persistência local de dados.

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![Swing](https://img.shields.io/badge/GUI-Java%20Swing-blue?style=for-the-badge)

---

## 🗂️ Arquitetura do Projeto

O projeto segue a seguinte separação de responsabilidades

```text
src/main/java/br/upe/
├── Main.java                  # Ponto de entrada da aplicação
├── controller/
│   └── TarefaControlador.java # Regras de negócio e intermediação entre UI e Model
├── model/
│   ├── Tarefa.java            # Entidade principal de tarefa
│   └── TarefaTableModel.java  # Modelo customizado para exibição na JTable
├── savetool/
│   └── GerenciarSaves.java    # Persistência (leitura/escrita) das tarefas
├── security/
│   ├── ArquivoUsuario.java    # Manipulação de dados de usuários
│   └── TelaLogin.java         # Interface de autenticação
└── ui/
    ├── TelaAbas.java          # Gerenciamento das abas da interface
    ├── TelaPrincipal.java     # Janela principal da aplicação
    └── TelaPrincipal.form     # Layout visual (IntelliJ GUI Designer)
```
🛠️ Tecnologias Utilizadas

    Java 21
    Java Swing + IntelliJ IDEA GUI Designer (.form)
    Apache Maven (pom.xml)

🚀 Como Executar
Pré-requisitos

    JDK 11 (ou superior) instalado

    Maven instalado (ou IntelliJ IDEA, recomendado por conta do arquivo TelaPrincipal.form)

Passo a passo

  Clone o repositório:

    git clone [https://github.com/Defiaaant/javatodo3.git](https://github.com/Defiaaant/javatodo3.git)
    cd javatodo3

  Abra o projeto no IntelliJ IDEA (recomendado para compilar corretamente o layout .form do GUI Designer):

  Aguarde o Maven sincronizar as dependências do pom.xml.

  Execute a classe br.upe.Main.
