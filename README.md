# 🔐 Password Generator

[![Flutter](https://img.shields.io/badge/Flutter-3.9.0+-blue.svg)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-3.0+-blue.svg)](https://dart.dev/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Um aplicativo Flutter para geração segura de senhas baseado em algoritmos criptográficos. O Password Generator permite criar senhas únicas e seguras usando uma combinação de serviço, nome de usuário e frase-base, garantindo que as mesmas entradas sempre produzam a mesma senha.

## ✨ Funcionalidades

- 🔒 **Geração Determinística**: Mesmas entradas sempre geram a mesma senha
- 🎯 **Algoritmos Criptográficos**: Suporte a MD5, SHA-1 e SHA-256
- 📏 **Comprimento Configurável**: Senhas de 8 a 32 caracteres
- 🎨 **Personalização**: Controle sobre maiúsculas, números e símbolos
- 📱 **Interface Responsiva**: Design Material 3 adaptável a diferentes dispositivos
- 📋 **Cópia Rápida**: Botão para copiar senha para área de transferência
- 💪 **Medidor de Força**: Indicador visual da robustez da senha gerada

## 🏗️ Arquitetura do Projeto

```
lib/
├── main.dart                 # Ponto de entrada da aplicação
├── screens/
│   └── home_screen.dart     # Tela principal
├── services/
│   └── password_service.dart # Lógica de geração de senhas
├── widgets/
│   └── password_form.dart   # Formulário de entrada
└── utils/
    └── validators.dart      # Validações de formulário
```

### Estrutura de Arquivos

- **`main.dart`**: Configuração do app, tema e roteamento
- **`home_screen.dart`**: Tela principal que contém o formulário
- **`password_service.dart`**: Serviço responsável pela geração criptográfica
- **`password_form.dart`**: Widget do formulário com validações e UI
- **`validators.dart`**: Funções de validação reutilizáveis

## 🚀 Instalação e Execução

### Pré-requisitos

- [Flutter SDK](https://flutter.dev/docs/get-started/install) 3.9.0 ou superior
- [Dart](https://dart.dev/get-dart) 3.0 ou superior
- [Android Studio](https://developer.android.com/studio) ou [VS Code](https://code.visualstudio.com/)
- Dispositivo Android/iOS ou emulador

### Passos para Instalação

1. **Clone o repositório**

   ```bash
   git clone https://github.com/seu-usuario/password-generator.git
   cd password-generator
   ```

2. **Instale as dependências**

   ```bash
   flutter pub get
   ```

3. **Execute o aplicativo**
   ```bash
   flutter run
   ```

### Build para Produção

```bash
# Android APK
flutter build apk --release

# iOS
flutter build ios --release

# Web
flutter build web --release
```

## 📱 Como Usar

1. **Preencha os campos obrigatórios**:

   - **Serviço/Site**: Nome do serviço ou site (ex: "Gmail", "GitHub")
   - **Frase-base**: Sua senha mestra ou frase secreta

2. **Configure as opções**:

   - **Nome de usuário**: Opcional, para maior unicidade
   - **Comprimento**: Deslize para escolher entre 8-32 caracteres
   - **Caracteres**: Marque as opções desejadas (maiúsculas, números, símbolos)
   - **Algoritmo**: Escolha entre MD5, SHA-1 ou SHA-256

3. **Gere e copie**:
   - Clique em "Gerar Senha"
   - Use o botão "Copiar" para copiar a senha gerada

## 🔧 Tecnologias Utilizadas

- **Flutter**: Framework de desenvolvimento multiplataforma
- **Dart**: Linguagem de programação
- **crypto**: Biblioteca para algoritmos criptográficos
- **Material Design 3**: Sistema de design moderno

## 🧪 Testes

```bash
# Executar testes unitários
flutter test

# Executar testes com cobertura
flutter test --coverage
```

## 📦 Dependências

### Produção

- `flutter`: SDK do Flutter
- `crypto: ^3.0.0`: Algoritmos criptográficos
- `cupertino_icons: ^1.0.8`: Ícones iOS

### Desenvolvimento

- `flutter_test`: Framework de testes
- `flutter_lints: ^5.0.0`: Regras de linting

## 🎯 Funcionalidades Técnicas

### Algoritmo de Geração

1. **Combinação de Entradas**: Concatena serviço, usuário e frase-base
2. **Hash Criptográfico**: Aplica algoritmo selecionado (MD5/SHA-1/SHA-256)
3. **Mapeamento de Caracteres**: Converte bytes do hash para caracteres válidos
4. **Personalização**: Aplica configurações de maiúsculas, números e símbolos

### Segurança

- **Determinístico**: Entradas idênticas produzem senhas idênticas
- **Criptográfico**: Baseado em algoritmos hash seguros
- **Configurável**: Controle sobre complexidade da senha
- **Sem Armazenamento**: Senhas não são salvas localmente
