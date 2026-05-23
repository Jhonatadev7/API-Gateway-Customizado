# 🚪 API Gateway Customizado

Gateway centralizado com autenticação, logging, roteamento dinâmico e circuit breaker.

## 🛠 Tecnologias
- Java 21 + Spring Cloud Gateway
- Resilience4j (circuit breaker)
- Redis (rate limiting)
- Lombok

## 📋 Funcionalidades
- Roteamento dinâmico por path
- Filtro de autenticação JWT centralizado
- Logging global de requisições com tempo de resposta
- Circuit breaker para serviços instáveis
- Header propagation (X-User-Id para serviços downstream)

## 🚀 Como rodar

```bash
docker-compose up -d
./mvnw spring-boot:run
```

## 🗺 Rotas Configuradas

| Path | Serviço destino | Auth |
|------|----------------|------|
| `/api/auth/**` | Auth Service :8084 | ❌ Público |
| `/api/notifications/**` | Notification :8083 | ✅ JWT |
| `/api/orders/**` | Order Service :8086 | ✅ JWT + CB |

## 🔄 Circuit Breaker

Quando o Order Service falha em 50% das requests em uma janela de 10 requisições,
o circuit breaker abre e redireciona para `/fallback/orders`.

---
> Projeto desenvolvido por **Jhonata Breno** — Estudante de ADS | Backend Developer
