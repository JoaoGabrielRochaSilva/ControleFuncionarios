# Controle de Funcionários

Aplicativo Android para cadastro e consulta de funcionários, desenvolvido em **Kotlin** com **Jetpack Compose**. Os dados ficam no **Firebase Firestore** e podem ser copiados para um **backup local** feito com **Room** (SQLite).

Projeto acadêmico desenvolvido no curso de Análise e Desenvolvimento de Sistemas (IFTM), com foco em programação para dispositivos móveis.

## Funcionalidades

- **CRUD de funcionários**: adicionar, alterar e excluir, com validação dos campos antes de gravar.
- **Busca**: por CPF, por nome (prefixo do nome) ou por setor. Sem filtro, lista todos.
- **Estatísticas**: idade média, maior salário e quantidade de funcionários.
- **Backup e restauração**:
  - **Backup** copia os dados do Firestore para o banco local (substitui o backup anterior em uma única transação).
  - **Restaurar** grava no Firestore os dados que estão no backup local.
  - **Limpar** apaga o backup local.

### Regras de validação

| Campo   | Regra                    |
|---------|--------------------------|
| CPF     | Obrigatório e único      |
| Nome    | Obrigatório              |
| Idade   | 18 anos ou mais          |
| Salário | R$ 1.600,00 ou mais      |
| Setor   | Obrigatório              |

## Tecnologias

- Kotlin
- Jetpack Compose + Material 3
- Navigation Compose
- Firebase Firestore
- Room (com KSP)
- Corrotinas e ViewModel
- Gradle com Kotlin DSL e catálogo de versões (`gradle/libs.versions.toml`)

## Arquitetura

O código é organizado em camadas, seguindo uma estrutura próxima do MVVM:

```
app/src/main/java/com/example/controlefuncionarios/
├── MainActivity.kt              # Ponto de entrada e rotas de navegação
├── view/                        # Telas em Compose
│   ├── TelaPrincipal.kt
│   ├── TelaFormFuncionario.kt
│   ├── TelaBuscarFuncionario.kt
│   ├── TelaEstatisticas.kt
│   └── TelaDadosBackup.kt
├── viewModel/                   # Regras de apresentação e validação
│   ├── FuncionarioViewModel.kt
│   └── EstatisticasViewModel.kt
├── data/
│   ├── model/                   # Funcionario (modelo de domínio)
│   ├── remote/                  # FireDataSource (Firestore)
│   ├── local/                   # Room: AppDatabase, FuncionarioDAO, FuncionarioEntity
│   └── repository/              # FuncionarioRepository (une remoto e local)
└── ui/theme/                    # Tema do Compose
```

Fluxo principal: **Tela → ViewModel → Repository → (Firestore | Room)**.

O Firestore é a fonte principal dos dados. O Room guarda apenas o backup local.

## Como executar

### Pré-requisitos

- Android Studio em versão recente, compatível com o Android Gradle Plugin definido em `gradle/libs.versions.toml`
- Dispositivo ou emulador com **Android 15 (API 35) ou superior** (`minSdk = 35`)
- Uma conta Google para criar o projeto no Firebase
- O projeto define um toolchain de JDK para o Gradle em `gradle/gradle-daemon-jvm.properties`. O Android Studio normalmente resolve isso sozinho.

### 1. Clonar o repositório

```bash
git clone https://github.com/JoaoGabrielRochaSilva/ControleFuncionarios.git
cd ControleFuncionarios
```

### 2. Configurar o Firebase

O arquivo `google-services.json` **não é versionado**, porque contém as credenciais do projeto Firebase. Cada pessoa precisa usar o seu.

1. No [console do Firebase](https://console.firebase.google.com/), crie um projeto.
2. Adicione um app Android com o pacote **`com.example.controlefuncionarios`**.
3. Baixe o `google-services.json` e coloque em `app/google-services.json`. O arquivo `google-services.json.example`, na raiz do repositório, mostra o formato esperado.
4. No console, abra **Firestore Database** e crie o banco.

O app usa uma coleção chamada `funcionario`. Cada documento tem o **CPF como ID** e os campos `cpf`, `nome`, `idade`, `salario` e `setor`. A coleção é criada automaticamente no primeiro cadastro.

> **Regras de segurança:** o modo de teste do Firestore deixa o banco aberto para qualquer pessoa por tempo limitado. Para qualquer uso além de estudo, configure regras de segurança adequadas.

### 3. Rodar

Abra a pasta no Android Studio, aguarde a sincronização do Gradle e execute o módulo `app` em um emulador ou dispositivo.

Pelo terminal:

```bash
./gradlew assembleDebug
```

## Aviso sobre dados pessoais

O app trabalha com CPF e salário. Ao testar ou demonstrar o projeto, use apenas **dados fictícios**.

## Possíveis melhorias

- Validar o CPF (hoje só se verifica se o campo não está vazio).
- Criar os ViewModels com `viewModel()` e uma factory, e abrir o banco Room uma única vez, para respeitar o ciclo de vida da Activity.
- Expor o estado das telas com `StateFlow` em vez de callbacks.
- Escrever testes para as regras de validação (hoje existem apenas os testes de exemplo do template).

## Autor

**João Gabriel Rocha Silva**, estudante de Análise e Desenvolvimento de Sistemas no IFTM.

## Licença

Projeto acadêmico, feito para fins de estudo.
