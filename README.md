# Quiz Online

Um aplicativo web de quiz interativo desenvolvido em Go, que permite aos usuários testarem seus conhecimentos em diferentes temas através de perguntas de múltipla escolha.

## Funcionalidades

- Seleção de temas para o quiz (Atualidades, Entretenimento)
- Tela de carregamento com contagem regressiva
- Interface interativa para responder perguntas
- Pontuação final com mensagem personalizada
- Design responsivo com TailwindCSS

## Estrutura do Projeto

```
├── controllers/
│   └── quiz.go         # Controladores para gerenciar as rotas e requisições
├── models/
│   └── pergunta.go     # Modelos de dados para perguntas e alternativas
├── views/
│   ├── index.html      # Página inicial para escolha de temas
│   ├── loading.html    # Página de carregamento com contagem regressiva
│   └── quiz.html       # Página do quiz com perguntas e alternativas
├── static/             # Diretório para arquivos estáticos (criado automaticamente)
├── go.mod              # Arquivo de configuração do módulo Go
└── main.go             # Ponto de entrada da aplicação
```

## Tecnologias Utilizadas

- **Backend**: Go (Golang)
- **Frontend**: HTML, JavaScript
- **Estilização**: TailwindCSS
- **Servidor Web**: Servidor HTTP nativo do Go

## Como Executar

1. Certifique-se de ter o Go instalado em seu sistema
2. Clone este repositório
3. Navegue até o diretório do projeto
4. Execute o comando:

```bash
go run main.go
```

5. Acesse o aplicativo em seu navegador: http://localhost:8080

## Fluxo da Aplicação

1. **Página Inicial**: O usuário seleciona um tema para o quiz
2. **Página de Carregamento**: Uma contagem regressiva de 5 segundos é exibida
3. **Página do Quiz**: O usuário responde a 10 perguntas de múltipla escolha
4. **Resultado**: Ao final, é exibida a pontuação e uma mensagem personalizada

## Personalização

Para adicionar novos temas e perguntas, edite o arquivo `models/pergunta.go` e adicione novas entradas ao array `BancoDePerguntas`.

## Licença

Este projeto está licenciado sob a licença MIT - veja o arquivo LICENSE para mais detalhes.