# Pizza Shop Order

## Visao geral
Aplicacao web para pedidos de pizza com acompanhamento em tempo real. Clientes criam um pedido e acompanham o status; admins gerenciam pedidos pelo painel e recebem notificacoes via SSE.

![preview](/real-time.png)

## Stack
- Go (Gin) para HTTP e templates
- GORM + SQLite para persistencia
- Gin sessions (store em GORM)
- Validacoes com go-playground/validator

## Estrutura
- cmd/: entrypoint, rotas, handlers, middleware e notificacoes
- internal/models/: modelos e acesso ao banco
- templates/: templates HTML e assets
- data/: banco SQLite

## Rotas principais
| Metodo | Rota | Descricao |
| --- | --- | --- |
| GET | / | Formulario de novo pedido |
| POST | /new-order | Cria pedido |
| GET | /customer/:id | Status do pedido |
| GET | /notifications?orderId= | SSE para cliente |
| GET | /login | Login admin |
| POST | /login | Autentica admin |
| POST | /logout | Logout admin |
| GET | /admin | Dashboard admin |
| POST | /admin/order/:id/update | Atualiza status |
| POST | /admin/order/:id/delete | Remove pedido |
| GET | /admin/notifications | SSE para admin |
| GET | /static/* | Assets estaticos |

## Configuracao
Variaveis de ambiente (com valores padrao):
- PORT=8080
- DATABASE_URL=./data/orders.db
- SESSION_SECRET_KEY=pizza-order-secret-key

## Banco de dados
O banco SQLite fica em data/orders.db e e migrado automaticamente com as tabelas Order, OrderItem e User.

Para acessar /admin, e necessario ter um usuario na tabela users com senha em bcrypt. Exemplo:

```bash
# gere um hash bcrypt
cat <<'EOF' > /tmp/hash.go
package main
import (
  "fmt"
  "golang.org/x/crypto/bcrypt"
)
func main() {
  b, _ := bcrypt.GenerateFromPassword([]byte("minha-senha"), bcrypt.DefaultCost)
  fmt.Println(string(b))
}
EOF

go run /tmp/hash.go
```

Depois, insira no banco:

```bash
sqlite3 data/orders.db "INSERT INTO users (username, password) VALUES ('admin', '<bcrypt-hash>');"
```

## Como rodar
```bash
go mod download

go run ./cmd
```

Acesse http://localhost:8080

## Notas tecnicas
- As notificacoes em tempo real usam Server-Sent Events (SSE).
- O cookie de sessao esta configurado com Secure=true, entao em HTTP puro a sessao do admin nao persiste. Use HTTPS em ambiente de producao.
