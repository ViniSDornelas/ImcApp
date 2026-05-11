# 📱 IMCApp v2 — Cadastro e Cálculo de IMC

Aplicativo Android para cadastrar usuários, calcular o **Índice de Massa Corporal (IMC)** e armazenar os dados em banco de dados **SQLite**.

Desenvolvido em **Java** para Android Studio, baseado no projeto `260417_BancoDados` da Fatec Centro Paula Souza.

---

## 📋 Funcionalidades

- Cadastrar usuário com nome, idade, altura e peso
- Calcular o IMC automaticamente ao gravar
- Consultar cadastro por nome em uma tela de detalhes
- Atualizar os dados de um usuário existente
- Deletar um cadastro pelo nome
- Listar todos os cadastros salvos em uma tela dedicada
- Classificar o IMC conforme a tabela da OMS

---

## 🗂️ Estrutura do Projeto

```
IMCApp_v2/
├── app/src/main/
│   ├── java/br/gov/sp/cps/bancodados/
│   │   ├── MainActivity.java        # Tela principal — formulário CRUD
│   │   ├── DetalhesActivity.java    # Tela de detalhes do cadastro consultado
│   │   ├── ListaActivity.java       # Tela com todos os cadastros
│   │   └── DatabaseHelper.java      # SQLite — operações de banco de dados
│   ├── res/layout/
│   │   ├── activity_main.xml        # Layout do formulário principal
│   │   ├── activity_detalhes.xml    # Layout da tela de detalhes
│   │   └── activity_lista.xml       # Layout da lista de cadastros
│   └── AndroidManifest.xml
├── gradle/
│   ├── libs.versions.toml
│   └── wrapper/gradle-wrapper.properties
├── build.gradle
└── settings.gradle
```

---

## 🗄️ Banco de Dados SQLite

**Arquivo:** `dados.db`  
**Tabela:** `pessoas`

| Coluna  | Tipo    | Descrição                      |
|---------|---------|--------------------------------|
| ID      | INTEGER | Chave primária (autoincrement) |
| NOME    | TEXT    | Nome do usuário                |
| IDADE   | INTEGER | Idade em anos                  |
| ALTURA  | REAL    | Altura em metros (ex: 1.75)    |
| PESO    | REAL    | Peso em quilogramas (ex: 70.5) |
| IMC     | REAL    | IMC calculado automaticamente  |

### Operações disponíveis

| Método                  | Operação SQL | Descrição                          |
|-------------------------|--------------|------------------------------------|
| `inserirDados()`        | INSERT       | Grava novo usuário                 |
| `obterDadosPorNome()`   | SELECT       | Busca um usuário pelo nome         |
| `obterTodos()`          | SELECT ALL   | Retorna todos os cadastros         |
| `atualizarDados()`      | UPDATE       | Atualiza dados de um usuário       |
| `deletaDados()`         | DELETE       | Remove um usuário pelo nome        |

---

## 📐 Fórmula do IMC

```
IMC = Peso (kg) / Altura² (m)
```

### Classificação (tabela OMS)

| IMC            | Classificação       |
|----------------|---------------------|
| Abaixo de 16,0 | Magreza Grave       |
| 16,0 – 16,9    | Magreza Moderada    |
| 17,0 – 18,4    | Magreza Leve        |
| 18,5 – 24,9    | Peso Normal ✓       |
| 25,0 – 29,9    | Sobrepeso           |
| 30,0 – 34,9    | Obesidade Grau I    |
| 35,0 – 39,9    | Obesidade Grau II   |
| 40,0 ou mais   | Obesidade Grau III  |

---

## 🖥️ Telas do Aplicativo

### 1. Tela Principal (`MainActivity`)
Formulário com os campos:
- **Nome** — texto
- **Idade** — número inteiro
- **Altura** — número decimal em metros (ex: `1.75`)
- **Peso** — número decimal em kg (ex: `70.5`)

Botões disponíveis:
- **Gravar** — salva o cadastro e calcula o IMC
- **Consultar** — busca pelo nome e abre a tela de detalhes
- **Atualizar** — recalcula o IMC e atualiza o registro
- **Deletar** — remove o cadastro pelo nome
- **Ver Todos os Cadastros** — abre a lista completa

### 2. Tela de Detalhes (`DetalhesActivity`)
Exibe todos os dados do usuário consultado:
- Nome, Idade, Altura, Peso
- IMC calculado
- Classificação da OMS
- Botão **Voltar**

### 3. Tela de Lista (`ListaActivity`)
Exibe todos os registros salvos no banco, ordenados pelo mais recente. Cada item mostra nome, idade, altura, peso, IMC e classificação. Botão **Voltar** para retornar ao formulário.

---

## 🚀 Como Importar e Executar

### Requisitos
- Android Studio Hedgehog ou superior
- JDK 11
- Android SDK API 24 ou superior (Android 7.0+)

### Passos

1. Extraia o arquivo `IMCApp_v2.zip` em uma pasta **sem acentos e sem espaços** no caminho (ex: `C:\Projetos\IMCApp_v2`)
2. Abra o **Android Studio**
3. Clique em **File → Open** e selecione a pasta `IMCApp_v2`
4. Aguarde o Gradle sincronizar
5. Conecte um dispositivo ou inicie um emulador
6. Clique em **▶ Run** (ou `Shift + F10`)

### Gerar APK

```
Build → Build Bundle(s) / APK(s) → Build APK(s)
```

O arquivo gerado fica em:
```
app\build\outputs\apk\debug\app-debug.apk
```

---

## ⚙️ Configurações do Projeto

| Item            | Valor                        |
|-----------------|------------------------------|
| Linguagem       | Java                         |
| Pacote          | br.gov.sp.cps.bancodados     |
| Min SDK         | 24 (Android 7.0)             |
| Target SDK      | 36 (Android 16)              |
| Gradle          | 8.13                         |
| AGP             | 8.12.3                       |
| Banco de Dados  | SQLite (nativo Android)      |

---

## 👨‍💻 Origem do Projeto

Baseado no projeto `260417_BancoDados` desenvolvido na disciplina de Banco de Dados da **Fatec Centro Paula Souza**, com extensão para incluir cálculo de IMC, tela de detalhes e listagem de cadastros.
