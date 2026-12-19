<div align="center">

# 🔐 App_Login_Android

**Um sistema de autenticação nativo desenvolvido para a plataforma Android com validação de formulários e navegação entre Activities.**

[![Java](https://img.shields.io/badge/Java-100%25-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.java.com)
[![Android](https://img.shields.io/badge/Android-Studio-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/studio)
[![Gradle](https://img.shields.io/badge/Gradle-Build_System-02303A?style=for-the-badge&logo=gradle&logoColor=white)](https://gradle.org)
[![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Finalizado-25D366?style=for-the-badge)]()

</div>

---

> ![Estudo](https://img.shields.io/badge/📚-Projeto%20de%20Estudo-8957e5?style=for-the-badge)
>
> Feito no curso de desenvolvimento Android da DIO para praticar telas de login e navegação. Não é um produto em produção: o objetivo é registrar o aprendizado.

---

## 📌 Sobre o Projeto

Este projeto é um **sistema de autenticação nativo** desenvolvido para a plataforma Android. O foco está na implementação de fluxos de navegação, validação de formulários e gerenciamento de estados de interface entre múltiplas Activities, utilizando exclusivamente **componentes nativos do Android** com Java.

> 🎯 Foco em UX, validação de dados, navegação com Intents e layouts responsivos.

---

## ✨ Funcionalidades

| Recurso | Descrição |
|---|---|
| 🔐 **Autenticação Local** | Interface intuitiva para entrada de credenciais (usuário e senha) |
| ✅ **Validação Dinâmica** | Verificação de campos de entrada para garantir a integridade dos dados |
| 🔄 **Navegação entre Telas** | Fluxo de transição otimizado utilizando `Intents` para a SegundaActivity |
| 📐 **Layout Responsivo** | Interfaces construídas com `ConstraintLayout` para diferentes tamanhos de tela |

---

## 🛠️ Tecnologias & Ferramentas

<div align="center">

| Tecnologia | Versão / Detalhe |
|---|---|
| ☕ Java | Linguagem principal (100%) |
| 🤖 Android Studio | IDE de desenvolvimento |
| 📐 XML | Interface com ConstraintLayout |
| 🔧 Gradle | Build System |
| 📦 Git & GitHub | Versionamento |

</div>

---

## 🚀 Como Executar

### Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- ✅ [Android Studio](https://developer.android.com/studio) (versão recente)
- ✅ SDK do Android configurado
- ✅ Emulador ou dispositivo físico Android

### Passo a Passo

```bash
# 1. Clone o repositório
git clone https://github.com/RDEsley/App_Login.git

# 2. Acesse a pasta do projeto
cd App_Login
```

```
3. Abra o Android Studio
   → File > Open > selecione a pasta do projeto clonado

4. Aguarde o Gradle Sync finalizar
   → Todas as dependências serão baixadas automaticamente

5. Selecione seu dispositivo/emulador e clique em ▶ Run
```

---

## 📂 Estrutura do Projeto

```
App_Login/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/                  # Código-fonte Java
│   │       │   ├── MainActivity.java          # Tela de login e validação
│   │       │   └── SegundaActivity.java       # Tela de boas-vindas/dashboard
│   │       ├── res/                   # Recursos
│   │       │   └── layout/
│   │       │       ├── activity_main.xml      # Layout da tela de login
│   │       │       └── activity_segunda.xml   # Layout da tela de boas-vindas
│   │       └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
└── settings.gradle
```

---

## 📖 Aprendizados

Durante o desenvolvimento deste projeto, foram praticados e aprofundados:

- 📐 Construção de layouts responsivos com **ConstraintLayout**
- 🧭 Navegação entre telas com **Intents**
- ✅ **Validação de formulários** e feedback ao usuário
- 🎨 Organização de recursos em **XML**
- 🏗️ Ciclo de vida de **Activities** no Android
- 🔧 Configuração de build com **Gradle**

---

## 🪪 Licença

Este projeto está sob a licença **MIT**. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

<div align="center">

<a href="https://github.com/RDEsley"><img src="https://github.com/RDEsley.png?size=200" width="100" alt="Richard Oliveira"></a>

**Richard Oliveira**<br>
Full Stack Developer · Fundador da [Fate Eight Tech](https://fateeight.com.br)

[GitHub](https://github.com/RDEsley) · [LinkedIn](https://linkedin.com/in/richardesley) · [Portfólio](https://richardesley.dev)

<sub>Feito em Brasília, DF</sub>

</div>
