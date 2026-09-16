# 📖 Manual do Usuário - AGRUPA Back-end

## 1. Visão Geral
Este manual orienta a execução do Back-end e Banco de Dados do sistema de **Gerenciamento de Grupos (AGRUPA)**. O projeto foi desenvolvido em **Java + Spring Boot**, focado na gestão de grupos e organização de fluxo em sala de aula.

---

## 2. Estrutura do Projeto
A arquitetura segue o padrão de camadas para unificar responsabilidades:

| Pacote | Descrição | Exemplo |
| :--- | :--- | :--- |
| `config` | Configurações de infraestrutura e segurança. É onde se define como a aplicação interage com o ambiente externo. | `SecurityConfig`, `SwaggerConfig` |
| `controller` | Pontos de entrada das requisições HTTP (API). Validam parâmetros básicos e delegam a execução, não devem possuir regra de negócio. | `GrupoUsuarioController` |
| `dto` | Data Transfer Object: Classes usadas exclusivamente para trafegar dados. Servem para ocultar dados sensíveis dos models. | `GrupoInformacoesDTO` |
| `form` | Variação de DTO focada na entrada de dados (Input). Representam o corpo de uma requisição e contêm anotações de validação. | `GrupoForm` |
| `models` | Onde residem as entidades de domínio, geralmente mapeadas diretamente para as tabelas do banco de dados. | `Grupo (@Entity)` |
| `repository` | Interfaces responsáveis pela comunicação com o banco de dados. Isolam a persistência do resto da aplicação. | `GrupoRepository` |
| `resource` | Este pacote pode definir de forma variável representando também controller em APIs REST).* | - |
| `service` | O coração da aplicação. Onde as regras de negócio que definem as chamadas aos repositórios. | `GrupoService` |

---

## 3. Conceitos e Ferramentas

### 3.1 Requisições HTTP
Uma requisição HTTP é uma mensagem enviada por um cliente ao servidor. O projeto utiliza os protocolos de forma harmoniosa:
* **GET**: Busca de dados sem alteração de estado.
* **POST**: Envia dados ao servidor para criar um novo recurso.
* **PUT**: Atualiza dados que já existem dentro do servidor.
* **DELETE**: Remove dados.

### 3.2 Banco de Dados em Memória (HSQLDB)
Como a aplicação atual não necessita de armazenamento a longo prazo, utilizamos o **HSQLDB (HyperSQL Database)**. 
* **Vantagem**: Praticidade ao rodar a aplicação sem instalar banco local.
* **Uso**: Ideal para registrar dados em tempo real, gerando relatórios e criando grupos dinamicamente durante a aula.

### 3.3 Data Transfer Object (DTO)
O DTO é uma boa prática utilizada para reduzir a exposição de dados e facilitar a manipulação de informações entre o back-end e o front-end. Instanciamos uma classe apenas com os atributos necessários para envio seguro.

---

## 4. Pré-requisitos

### Execução recomendada com Docker

Para executar o sistema completo, é necessário apenas:

1. **Docker Desktop** instalado e aberto.
2. Os repositórios do back-end e do front-end clonados lado a lado com estes nomes:

```text
Projeto Aluno/
├── Backend-Alunos/
└── Frontend-Alunos/
```

O Docker instala as versões necessárias de Java, Node.js e Nginx dentro das imagens. Portanto, não é necessário instalar essas ferramentas manualmente.

### Execução local sem Docker

Para executar somente o back-end diretamente na máquina, é necessário Java 25. Para executar o front-end diretamente, consulte o README do repositório `Frontend-Alunos`.

---

## 5. Como Rodar com Docker

Abra um terminal na pasta `Backend-Alunos` e execute:

```powershell
docker compose up --build -d
```

Na primeira execução, o Docker baixa as imagens e dependências do projeto. As próximas execuções utilizam o cache e são mais rápidas.

Confira se os serviços estão ativos:

```powershell
docker compose ps
```

O resultado deve exibir:

- `database`: banco PostgreSQL com armazenamento persistente;
- `backend`: aplicação Spring Boot na porta `8080`;
- `frontend`: aplicação Angular servida pelo Nginx na porta `4200`.

Depois, acesse:

- **Sistema:** http://localhost:4200
- **Saúde da API:** http://localhost:8080/actuator/health

> [!NOTE]
> A rota `http://localhost:8080/` não possui uma página visual e retorna 404. Isso é esperado, pois a porta 8080 fornece a API. A interface fica na porta 4200.

### Comandos úteis

Iniciar novamente sem reconstruir as imagens:

```powershell
docker compose up -d
```

Exibir os registros de execução:

```powershell
docker compose logs -f
```

Encerrar e remover os contêineres:

```powershell
docker compose down
```

Encerrar e também apagar todos os dados do banco:

```powershell
docker compose down -v
```

Reconstruir após alterar o código:

```powershell
docker compose up --build -d
```

---

## 6. Acesso pelo Celular e QR Code

O computador e o celular precisam estar conectados à mesma rede Wi-Fi.

No Windows, descubra o IPv4 do computador:

```powershell
ipconfig
```

Localize o campo `Endereço IPv4` do adaptador Wi-Fi e abra o sistema usando esse endereço. Exemplo:

```text
http://192.168.0.10:4200
```

É importante acessar o sistema pelo IP antes de gerar o QR Code. Se o sistema for aberto como `localhost`, o QR Code também apontará para `localhost`, que no celular representa o próprio aparelho.

Se o acesso for bloqueado, autorize as portas `4200` e `8080` no Firewall do Windows e desative temporariamente serviços de VPN.

---

## 7. Arquitetura Docker

| Arquivo | Responsabilidade |
| :--- | :--- |
| `Dockerfile` | Compila o Spring Boot com Java 25 e cria a imagem de execução do back-end. |
| `../Frontend-Alunos/Dockerfile` | Compila o Angular com Node.js e publica os arquivos pelo Nginx. |
| `compose.yaml` | Constrói, inicia e conecta os serviços, além de publicar as portas. |
| `../Frontend-Alunos/nginx.conf` | Configura o servidor e mantém o funcionamento das rotas do Angular. |
| `.dockerignore` | Evita copiar arquivos desnecessários para as imagens. |

O `compose.yaml` inicia três serviços. Primeiro, sobe o PostgreSQL e aguarda sua verificação de saúde. Depois, inicia o back-end e, quando a API está saudável, inicia o front-end.

No Docker, os dados do PostgreSQL são armazenados no volume `agrupa-data` e permanecem disponíveis após reiniciar os contêineres. Para apagar o banco, execute `docker compose down -v`.

Na execução local sem Docker, a aplicação continua usando o HSQLDB em memória como configuração padrão.

---

## 8. Execução Local do Back-end

Como alternativa ao Docker, com o Java 25 instalado, execute:

```powershell
.\mvnw.cmd spring-boot:run
```

Também é possível abrir `Tat3dsApplication.java` na IDE e executar a classe principal.

---

## 9. Documentação Adicional

O arquivo [`DOCKER.md`](DOCKER.md) contém um roteiro sugerido para a apresentação do projeto e outros comandos úteis.
