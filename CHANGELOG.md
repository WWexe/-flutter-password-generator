# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.

O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/),
e este projeto adere ao [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [1.0.0] - 2024-12-19

### Adicionado

- Geração de senhas baseada em algoritmos criptográficos (MD5, SHA-1, SHA-256)
- Interface de usuário com Material Design 3
- Configuração de comprimento de senha (8-32 caracteres)
- Opções para incluir maiúsculas, números e símbolos
- Campo opcional para nome de usuário
- Medidor de força de senha
- Funcionalidade de copiar senha para área de transferência
- Validação de formulário
- Suporte multiplataforma (Android, iOS, Web, Desktop)

### Funcionalidades Técnicas

- Serviço de geração de senhas determinístico
- Arquitetura modular com separação de responsabilidades
- Widgets reutilizáveis e bem estruturados
- Validações de entrada
- Tema personalizável

### Estrutura do Projeto

- Organização em pastas por funcionalidade (screens, services, widgets, utils)
- Código limpo e bem documentado
- Configuração de análise estática com regras personalizadas
- Arquivos de configuração para diferentes plataformas

## [Próximas Versões]

### Planejado

- [ ] Histórico de senhas geradas
- [ ] Exportação de senhas
- [ ] Temas escuro/claro
- [ ] Backup e sincronização
- [ ] Testes automatizados
- [ ] Internacionalização (i18n)
- [ ] Acessibilidade aprimorada
- [ ] Análise de força de senha mais avançada
- [ ] Integração com gerenciadores de senha
- [ ] Modo offline aprimorado

### Em Consideração

- [ ] Autenticação biométrica
- [ ] Criptografia local de dados
- [ ] Widgets para tela inicial
- [ ] Notificações de expiração de senha
- [ ] Relatórios de segurança
