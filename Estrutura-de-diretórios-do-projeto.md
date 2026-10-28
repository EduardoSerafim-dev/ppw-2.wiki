Esta página apresenta a organização dos diretórios e arquivos do projeto PPW2, destacando a aplicação, os arquivos de configuração e os recursos utilizados para executar o ambiente de desenvolvimento.

## 1. Visão geral do projeto

```text
ppw-2/
├── docker/
│   ├── nginx/
│   └── php/
├── src/
│   ├── app/
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   ├── public/
│   ├── resources/
│   ├── routes/
│   ├── storage/
│   └── tests/
├── .dockerignore
├── docker-compose.yml
└── README.md
```

## 2. Infraestrutura Docker

```text
docker/
├── nginx/
│   └── default.conf
└── php/
    ├── Dockerfile
    ├── start-container.sh
    └── supervisord.conf
```

- **Nginx:** configura o servidor web responsável por receber as requisições HTTP.
- **Dockerfile:** define a construção da imagem do ambiente PHP.
- **start-container.sh:** contém o script de inicialização do container.
- **supervisord.conf:** configura o gerenciamento dos processos no container.
- **docker-compose.yml:** define os serviços e as configurações necessárias para executar o ambiente.

## 3.1. Código-fonte — `src/app/`

```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── Auth/
│   │   ├── GenreController.php
│   │   ├── HomeController.php
│   │   ├── ImageController.php
│   │   ├── MovieController.php
│   │   ├── PersonController.php
│   │   ├── ReviewController.php
│   │   └── StudioController.php
│   ├── Middleware/
│   └── Requests/
├── Models/
└── Providers/
```

- **Controllers:** recebem as requisições e coordenam as operações da aplicação.
- **Middleware:** executa verificações intermediárias, como controle de acesso.
- **Requests:** concentra classes de validação dos dados recebidos.
- **Models:** representa as entidades do sistema, como filmes, pessoas, gêneros, estúdios, avaliações e usuários.
- **Providers:** contém os provedores de serviços da aplicação.

## 3.3. Banco de dados — `src/database/`

```text
database/
├── factories/
├── migrations/
└── seeders/
```

- **Factories:** geram registros de dados para testes e desenvolvimento.
- **Migrations:** definem a criação e as alterações da estrutura do banco de dados.
- **Seeders:** permitem inserir dados iniciais, incluindo dados administrativos.

## 3.4. Interface — `src/resources/`

```text
resources/
├── css/
├── img/
├── js/
└── views/
    ├── auth/
    ├── avaliacoes/
    ├── estudios/
    ├── filmes/
    ├── generos/
    ├── imagens/
    ├── layouts/
    ├── pessoas/
    ├── produtos/
    └── profile/
```

- **css/:** contém os arquivos de estilo.
- **js/:** contém os scripts JavaScript.
- **img/:** armazena imagens utilizadas na interface.
- **views/:** reúne as páginas Blade, organizadas por funcionalidade.

## 3.5. Arquivos públicos — `src/public/`

```text
public/
├── imagens/
├── .htaccess
├── favicon.ico
├── index.php
└── robots.txt
```

- **imagens/:** armazena imagens disponibilizadas publicamente.
- **index.php:** ponto de entrada da aplicação Laravel.
- **.htaccess:** contém configurações para servidores compatíveis com Apache.
- **favicon.ico:** ícone do site.
- **robots.txt:** define orientações para robôs de indexação.

## 3.6. Rotas — `src/routes/`

```text
routes/
├── auth.php
├── console.php
└── web.php
```

- **web.php:** define as rotas web da aplicação.
- **auth.php:** reúne rotas relacionadas à autenticação.
- **console.php:** contém definições relacionadas aos comandos de console.

## 3.7. Armazenamento — `src/storage/`

```text
storage/
├── app/
│   ├── private/
│   └── public/
├── framework/
│   ├── cache/
│   ├── sessions/
│   └── views/
└── logs/
```

- **app/:** armazena arquivos utilizados pela aplicação.
- **framework/:** mantém arquivos auxiliares do Laravel, como cache, sessões e views compiladas.
- **logs/:** armazena registros de execução e erros.

## 4. Organização arquitetural

O projeto está organizado em componentes com responsabilidades distintas:

1. **Infraestrutura:** configuração dos containers e serviços Docker.
2. **Lógica da aplicação:** controladores, validações e modelos.
3. **Persistência:** migrações, dados iniciais e entidades do sistema.
4. **Interface:** páginas Blade, estilos CSS e scripts JavaScript.
5. **Rotas:** definição dos caminhos de acesso às funcionalidades.
6. **Armazenamento:** arquivos gerados durante a execução da aplicação.

Essa organização facilita a manutenção, a localização dos arquivos e a evolução das funcionalidades do PPW2.