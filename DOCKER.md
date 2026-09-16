# AGRUPA com Docker

## Pré-requisito

Instale e abra o Docker Desktop. Aguarde até ele indicar que o mecanismo do Docker está em execução.

## Iniciar o sistema

Abra um terminal nesta pasta (`Backend-Alunos`) e execute:

```powershell
docker compose up --build
```

Na primeira execução, o Docker baixa as imagens e dependências, portanto o processo pode demorar alguns minutos.

Quando os dois serviços estiverem prontos, acesse:

- Front-end: http://localhost:4200
- Saúde do back-end: http://localhost:8080/actuator/health

Para permitir que alunos na mesma rede acessem o sistema, substitua `localhost` pelo IPv4 do computador do professor, por exemplo `http://192.168.0.10:4200`.

## Comandos úteis

Executar em segundo plano:

```powershell
docker compose up --build -d
```

Ver o estado dos serviços:

```powershell
docker compose ps
```

Ver os registros de execução:

```powershell
docker compose logs -f
```

Encerrar e remover os contêineres:

```powershell
docker compose down
```

## Como a solução foi organizada

- O serviço `database` executa PostgreSQL e mantém os dados no volume `agrupa-data`.
- O `Dockerfile` do back-end compila o projeto com Java 25 e gera uma imagem menor contendo apenas o JRE e o arquivo JAR.
- O `Dockerfile` do front-end compila o Angular com Node 22 e entrega os arquivos estáticos pelo Nginx.
- O `nginx.conf` redireciona rotas do Angular para `index.html`, permitindo abrir páginas internas diretamente.
- O `compose.yaml` inicia banco, back-end e front-end, publica as portas 8080 e 4200 e controla a ordem usando verificações de saúde.
- O PostgreSQL persiste os dados mesmo após reiniciar os contêineres. `docker compose down -v` remove também o volume e apaga os dados.

## Roteiro sugerido para apresentação

1. Mostre os dois `Dockerfile` e explique a compilação em duas etapas: uma etapa constrói o programa e a outra executa somente o resultado.
2. Mostre o `compose.yaml` e explique que ele coordena os dois serviços e suas portas.
3. Execute `docker compose up --build -d` e depois `docker compose ps` para comprovar que os três contêineres estão ativos.
4. Abra o front-end, crie uma atividade e mostre a lista de grupos.
5. Abra o QR Code, copie o link da sessão e entre como aluno em uma janela anônima.
6. Escolha um grupo e confirme que o aluno aparece no painel do professor.
7. Gere o relatório PDF para demonstrar a integração completa.
8. Finalize com `docker compose down`.

## Correções funcionais verificadas

- A rota do front-end foi alinhada com `/cadastrar-trabalho-grupos` no back-end.
- O botão “Sim, entrar” passou a chamar `confirmarGrupo()`.
- A edição do nome do grupo voltou a chamar o serviço do back-end.
- A geração do relatório ignora posições vazias e não tenta acessar um usuário inexistente.
- O botão para copiar o link da sessão foi adicionado à tela de QR Code, aproveitando a função que já existia.
