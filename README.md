# NFV Backend

Backend do **Novo Força de Vendas** - API RESTful em Spring Boot 3.

---

## 📋 Sobre o Projeto

Sistema moderno de força de vendas para gestão completa de pedidos, clientes, produtos e representantes. Este backend fornece todas as APIs necessárias para o funcionamento do sistema.

---

## 🚀 Tecnologias

- **Java 21 LTS**
- **Spring Boot 3.2+**
- **Spring Data JPA** (Hibernate)
- **Spring Security** (JWT Authentication)
- **PostgreSQL 15+**
- **Flyway** (Database Migrations)
- **Maven** (Build Tool)
- **MapStruct** (Entity ↔ DTO Mapping)
- **Lombok** (Boilerplate Reduction)
- **SpringDoc OpenAPI** (Swagger Documentation)

---

## 📁 Estrutura do Projeto

```
src/main/java/com/nfv/
├── config/              # Configurações (Security, JWT, CORS, etc)
├── domain/
│   ├── entity/         # Entidades JPA
│   └── enums/          # Enumerações
├── repository/         # Spring Data JPA Repositories
├── service/            # Lógica de negócio
├── controller/         # REST Controllers
├── dto/
│   ├── request/        # DTOs de entrada
│   ├── response/       # DTOs de saída
│   └── mapper/         # MapStruct Mappers
├── security/           # JWT, Filters, UserDetails
├── exception/          # Exception Handlers
└── util/               # Utilitários

src/main/resources/
├── application.yml           # Configuração principal
├── application-dev.yml       # Config de desenvolvimento
├── application-prod.yml      # Config de produção
└── db/migration/            # Flyway Migrations (V001, V002, ...)
```

---

## ⚙️ Pré-requisitos

Certifique-se de ter instalado:

- [Java 21 JDK](https://adoptium.net/) ou superior
- [Maven 3.8+](https://maven.apache.org/download.cgi) (ou use o Maven Wrapper incluído)
- [PostgreSQL 15+](https://www.postgresql.org/download/)

---

## 🔧 Setup Local

### 1️⃣ Configurar o Banco de Dados

```bash
# Conectar ao PostgreSQL
psql -U postgres

# Criar database e usuário
CREATE DATABASE nfv_dev;
CREATE USER nfv_dev WITH PASSWORD 'dev123';
GRANT ALL PRIVILEGES ON DATABASE nfv_dev TO nfv_dev;

# Sair
\q
```

### 2️⃣ Clonar o Repositório

```bash
git clone <url-do-repositorio>
cd nfv-backend
```

### 3️⃣ Configurar Variáveis de Ambiente (Opcional)

Crie um arquivo `.env` ou configure diretamente no `application-dev.yml`:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/nfv_dev
    username: nfv_dev
    password: dev123
```

### 4️⃣ Executar as Migrations

```bash
# Usando Maven Wrapper (recomendado)
./mvnw flyway:migrate

# Ou usando Maven instalado
mvn flyway:migrate
```

### 5️⃣ Executar a Aplicação

```bash
# Desenvolvimento
./mvnw spring-boot:run

# Ou com profile específico
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

A aplicação estará disponível em: **http://localhost:8080**

---

## 📚 Documentação da API

Após iniciar a aplicação, acesse:

- **Swagger UI:** http://localhost:8080/swagger-ui.html
- **OpenAPI JSON:** http://localhost:8080/v3/api-docs

---

## 🔐 Autenticação

O sistema usa **JWT (JSON Web Token)** para autenticação.

### Login

```bash
curl -X POST http://localhost:8080/api/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "usuario@exemplo.com",
    "senha": "senha123"
  }'
```

**Resposta:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "tipo": "Bearer",
  "expiresIn": 28800,
  "usuario": {
    "id": "uuid",
    "nome": "Nome do Usuário",
    "email": "usuario@exemplo.com"
  }
}
```

### Usar o Token

Adicione o header em todas as requisições autenticadas:

```
Authorization: Bearer {token}
```

---

## 🧪 Testes

```bash
# Executar todos os testes
./mvnw test

# Executar testes com coverage
./mvnw test jacoco:report

# Executar apenas testes de integração
./mvnw test -Dtest=*IT
```

---

## 🏗️ Build

### Build de Desenvolvimento

```bash
./mvnw clean install
```

### Build de Produção

```bash
./mvnw clean package -DskipTests

# O JAR estará em target/nfv-backend-1.0.0.jar
```

### Executar o JAR

```bash
java -jar target/nfv-backend-1.0.0.jar --spring.profiles.active=prod
```

---

## 📊 Principais Endpoints

| Método | Endpoint | Descrição | Auth |
|--------|----------|-----------|------|
| POST | `/api/v1/auth/login` | Login | ❌ |
| GET | `/api/v1/usuarios` | Listar usuários | ✅ |
| POST | `/api/v1/usuarios` | Criar usuário | ✅ |
| GET | `/api/v1/clientes` | Listar clientes | ✅ |
| POST | `/api/v1/clientes` | Criar cliente | ✅ |
| GET | `/api/v1/produtos` | Listar produtos | ✅ |
| POST | `/api/v1/produtos` | Criar produto | ✅ |
| GET | `/api/v1/pedidos` | Listar pedidos | ✅ |
| POST | `/api/v1/pedidos` | Criar pedido | ✅ |
| GET | `/api/v1/pedidos/{id}` | Detalhes do pedido | ✅ |

---

## 🗃️ Migrations do Banco

As migrations são gerenciadas pelo **Flyway** e ficam em `src/main/resources/db/migration/`.

### Convenção de Nomenclatura

```
V{versão}__{descrição}.sql

Exemplos:
V001__criar_tabela_usuarios.sql
V002__criar_tabela_clientes.sql
V003__criar_tabela_produtos.sql
```

### Comandos Úteis

```bash
# Executar migrations pendentes
./mvnw flyway:migrate

# Ver status das migrations
./mvnw flyway:info

# Limpar banco (CUIDADO - apenas em dev!)
./mvnw flyway:clean

# Reparar histórico de migrations
./mvnw flyway:repair
```

---

## 🔍 Logs

Os logs são configurados em `src/main/resources/logback-spring.xml`.

**Níveis de log por ambiente:**

- **Desenvolvimento:** DEBUG para pacote `com.nfv`, INFO para outros
- **Produção:** WARN para root, INFO para `com.nfv`

---

## 🐛 Debug

### No IntelliJ IDEA

1. Abra o projeto
2. Configure o JDK 21 (File → Project Structure)
3. Clique com botão direito em `NfvApplication.java`
4. Selecione "Debug 'NfvApplication'"

### No VS Code

1. Instale a extensão "Extension Pack for Java"
2. Adicione breakpoints
3. Pressione F5 para debug

---

## 🌐 Ambientes

### Desenvolvimento

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
```

- Database: `nfv_dev`
- Porta: `8080`
- Logs: DEBUG

### Produção

```bash
java -jar target/nfv-backend-1.0.0.jar --spring.profiles.active=prod
```

- Database: Configurado via variáveis de ambiente
- Porta: Configurada via `PORT` ou 8080
- Logs: INFO/WARN

---

## 📝 Convenções de Código

### Nomenclatura

- **Classes:** PascalCase (`UsuarioService`, `PedidoController`)
- **Métodos:** camelCase (`buscarPorId`, `criarPedido`)
- **Constantes:** UPPER_SNAKE_CASE (`MAX_ITEMS_PER_PAGE`)

### Camadas

- **Controller:** Recebe requisições HTTP, valida entrada, retorna DTOs
- **Service:** Implementa lógica de negócio, orquestra operações
- **Repository:** Acesso ao banco de dados
- **Entity:** Modelos de domínio (JPA)

### Padrões

- Sempre usar DTOs, nunca expor entidades
- Validação com Bean Validation (@Valid, @NotNull, etc)
- Transações com @Transactional nos services
- Tratamento de erros com @RestControllerAdvice

---

## 🔒 Segurança

- ✅ HTTPS obrigatório em produção
- ✅ CORS configurado
- ✅ JWT com expiração de 8 horas
- ✅ Senhas criptografadas com BCrypt (cost 10)
- ✅ SQL parametrizado (JPA)
- ✅ Validação de entrada em todas as APIs

---

## 📦 Dependências Principais

```xml
<!-- Web & REST -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- JPA & Database -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
</dependency>

<!-- Security -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
</dependency>
```

---

## 🤝 Contribuindo

1. Crie uma branch: `git checkout -b feature/nova-funcionalidade`
2. Commit suas mudanças: `git commit -m 'feat: adiciona nova funcionalidade'`
3. Push para a branch: `git push origin feature/nova-funcionalidade`
4. Abra um Pull Request

### Convenção de Commits

```
feat: nova funcionalidade
fix: correção de bug
docs: documentação
refactor: refatoração
test: testes
chore: manutenção
```

---

## 📄 Licença

[Definir licença do projeto]

---

## 👥 Equipe

- **Tech Lead:** [Nome]
- **Backend Developer:** [Nome]
- **Arquiteto:** [Nome]

---

## 📞 Suporte

Para dúvidas ou problemas, entre em contato com a equipe de desenvolvimento.

---

**Documentação completa:** Consulte a pasta `/docs` na raiz do projeto para documentação técnica detalhada (PRD, Arquitetura, Modelo de Dados, API Specification).
