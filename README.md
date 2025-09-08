
# MBA_CHALLENGE2

MBA_CHALLENGE2 é uma ferramenta de stress test HTTP desenvolvida em Go como parte de um desafio do MBA. O objetivo do projeto é permitir que usuários testem a performance e a resiliência de serviços web, realizando múltiplas requisições simultâneas a uma URL informada e gerando um relatório detalhado dos códigos de status HTTP recebidos.

Com esta aplicação, é possível:
- Definir o número total de requisições a serem feitas;
- Controlar o nível de concorrência (quantidade de chamadas simultâneas);
- Obter estatísticas detalhadas sobre o tempo de execução e a distribuição dos códigos de resposta HTTP (1xx, 2xx, 3xx, 4xx, 5xx).

O projeto é ideal para desenvolvedores e equipes que desejam validar a robustez de APIs e serviços web sob carga.

## Estrutura do Projeto

- `cmd/main.go`: Ponto de entrada da aplicação.
- `configs/`: Diretório para arquivos de configuração.
- `configs/logger/logger.go`: Implementação de logging.
- `Dockerfile`: Configuração para containerização da aplicação.
- `go.mod` e `go.sum`: Gerenciamento de dependências Go.

## Como rodar o projeto

### Pré-requisitos
- [Go](https://golang.org/doc/install) 1.18 ou superior
- [Docker](https://www.docker.com/) (opcional, para rodar via container)

### Executando localmente

```bash
# Instale as dependências
 go mod tidy

# Execute a aplicação
 go run ./cmd/main.go
```

### Executando com Docker

```bash
docker build -t mba_challenge2 .
# Exemplo de uso:
docker run --rm mba_challenge2 \
	-url "https://sua-url.com" \
	-requests 1000 \
	-concurrency 10

# Parâmetros obrigatórios:
#   -url           URL do serviço a ser testado
#   -requests      Total de requisições a serem feitas
#   -concurrency   Número de chamadas simultâneas
```

## Estrutura sugerida para novos módulos
- Coloque novos comandos em `cmd/`
- Coloque configurações em `configs/`
- Utilize boas práticas de logging e modularização

## Autor
- Julio Sandroni

---

Sinta-se à vontade para contribuir ou sugerir melhorias!
