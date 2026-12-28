# Resumo: API serverless em Rust com Lambda, API Gateway, DynamoDB e IAM

*Primeira entrega do PDI (linha "10% Aprender"). Vitor Tavares, dezembro de 2026.*

## Como as quatro peças se ligam

```
Cliente HTTP → API Gateway → Lambda (binário Rust) → DynamoDB
                                   ↑
                    IAM: quem pode chamar quem
```

O API Gateway recebe a requisição HTTP e chama a função Lambda de forma síncrona, mandando um JSON que representa a requisição. A função em Rust processa, lê ou grava no DynamoDB pelo SDK da AWS para Rust e devolve a resposta, que o API Gateway repassa ao cliente. O IAM amarra tudo: uma política no recurso da função deixa o API Gateway invocá-la, e a função de execução (execution role) deixa a Lambda acessar o DynamoDB.

## AWS Lambda com Rust

- **Sem runtime dedicado.** Rust compila para código nativo, então a função roda num runtime só de sistema operacional, o `provided.al2023`, que a AWS mantém atualizado com patches. O suporte a Rust no Lambda é GA (disponível de forma geral) desde 14/11/2025, com AWS Support e SLA.
- **Crates principais.** `lambda_runtime` faz a ponte entre o código e o ambiente do Lambda. `lambda_http` traz tipos HTTP nativos (`Request`, `Response`) e funciona igual com API Gateway, Application Load Balancer e function URLs. `aws_lambda_events` tem os tipos de evento de cada serviço.
- **Esqueleto mínimo:**

```rust
use lambda_http::{run, service_fn, Error, IntoResponse, Request, Response};

async fn handler(_req: Request) -> Result<impl IntoResponse, Error> {
    Ok(Response::builder().status(200).body("ok".to_string())?)
}

#[tokio::main]
async fn main() -> Result<(), Error> {
    run(service_fn(handler)).await
}
```

- **Boas práticas.** Criar clientes do SDK e conexões fora do handler (no `main`), para reaproveitar entre invocações. Passar parâmetros, como o nome da tabela, por variáveis de ambiente. Escrever código idempotente, que aguenta eventos duplicados.

## Cargo Lambda

Extensão open source de terceiros para o Cargo que simplifica build e deploy.

| Comando | O que faz |
|---|---|
| `cargo lambda new minha-api` | Cria o projeto (responder "sim" para função HTTP) |
| `cargo lambda watch` | Emula o Lambda localmente em `http://localhost:9000`, recompilando a cada mudança |
| `cargo lambda build --release --arm64` | Compila para Graviton (ARM); gera o binário `bootstrap` |
| `cargo lambda deploy minha-api` | Cria a função e uma execution role (ou usa uma existente com `--iam-role`) |
| `cargo lambda invoke --remote ...` | Testa a função já publicada |

## Amazon API Gateway

- **HTTP API ou REST API.** A HTTP API tem menos recursos e custa menos, com deploy automático e autorizador JWT. A REST API traz chaves de API, planos de uso, cache, validação de requisição, AWS WAF e endpoints privados. A própria AWS recomenda HTTP API quando esses recursos não são necessários, que é o caso do projeto do PDI.
- **Integração proxy.** O evento leva headers, caminho e método. A função responde com `statusCode`, `headers` e `body`. A HTTP API usa o formato de evento 2.0, mais simples.

## Amazon DynamoDB

- **Modelo.** Tabela, itens (como linhas) e atributos (como colunas). Fora a chave primária, não há esquema fixo.
- **Chave primária.** Simples (só partition key) ou composta (partition key + sort key). O DynamoDB passa a partition key por uma função de hash que define em qual partição física o item fica. Itens com a mesma partition key ficam juntos, ordenados pela sort key.
- **Índices.** GSI (chaves diferentes das da tabela, até 20 por tabela) e LSI (mesma partition key, outra sort key, até 5).
- **Capacidade.** On-demand é o padrão recomendado: paga por requisição e escala sozinho. Provisioned serve para carga estável e previsível.

## AWS IAM

- **Execution role.** Papel do IAM que a Lambda assume ao rodar. A trust policy precisa liberar o principal `lambda.amazonaws.com`. A política gerenciada `AWSLambdaBasicExecutionRole` dá só permissão de gravar logs no CloudWatch.
- **Acesso ao DynamoDB.** Adicionar à role uma política com só as ações usadas (por exemplo `dynamodb:GetItem` e `dynamodb:PutItem`) e só no ARN da tabela. É o princípio do menor privilégio; o IAM Access Analyzer gera uma política a partir do que a função de fato usou.
- **API Gateway → Lambda.** Permissão `lambda:InvokeFunction` para o principal `apigateway.amazonaws.com`, numa política baseada em recurso da função. Console e SAM criam isso sozinhos.

## Próximo passo no PDI

Aplicar isso na linha "70%": publicar uma API em Rust no Lambda, atrás de uma HTTP API do API Gateway, gravando no DynamoDB, com uma execution role de menor privilégio.

## Fontes (consultadas em 28/12/2026)

- [Building Lambda functions with Rust](https://docs.aws.amazon.com/lambda/latest/dg/lambda-rust.html)
- [Define Lambda function handlers in Rust](https://docs.aws.amazon.com/lambda/latest/dg/rust-handler.html)
- [Processing HTTP events with Rust](https://docs.aws.amazon.com/lambda/latest/dg/rust-http-events.html)
- [Deploy Rust Lambda functions with .zip file archives](https://docs.aws.amazon.com/lambda/latest/dg/rust-package.html)
- [AWS Lambda adds support for Rust (14/11/2025)](https://aws.amazon.com/about-aws/whats-new/2025/11/aws-lambda-rust)
- [Cargo Lambda: o que é](https://www.cargo-lambda.info/guide/what-is-cargo-lambda.html) e [comando watch](https://www.cargo-lambda.info/commands/watch.html)
- [Invoking a Lambda function using an API Gateway endpoint](https://docs.aws.amazon.com/lambda/latest/dg/services-apigateway.html)
- [Choose between REST APIs and HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [Core components of Amazon DynamoDB](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/HowItWorks.CoreComponents.html)
- [DynamoDB throughput capacity](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/capacity-mode.html)
- [Lambda execution role](https://docs.aws.amazon.com/lambda/latest/dg/lambda-intro-execution-role.html)
