# dbamig

`dbamig` aplica e reverte migrações numeradas com o [GORM](https://gorm.io/). Cada migração tem uma versão inteira, uma descrição e as funções `Up` e `Down`. `Run` leva o schema até uma versão. `Rollback` volta até uma versão anterior. Cada passo abre a própria transação.

Não existe tabela de versões aplicadas. `Run` executa de novo o `Up` de toda migração cuja versão é menor ou igual ao alvo. O `Up` precisa poder rodar mais de uma vez. Os helpers abaixo servem para isso.

## Instalação

```bash
go get github.com/c1r5/dbamig
```

## Registrar

O registro global recebe migrações de qualquer pacote, em geral num `init`.

```go
package migrations

import (
	"github.com/c1r5/dbamig"
	"gorm.io/gorm"
)

func init() {
	dbamig.Register(dbamig.Migration{
		Version:     1,
		Description: "Cria a tabela de usuários",
		Up: func(tx *gorm.DB) error {
			if dbamig.TableExists(tx, "app", "users") {
				return nil
			}
			return tx.Exec(`CREATE TABLE users (
				id INT PRIMARY KEY,
				name VARCHAR(100)
			)`).Error
		},
		Down: func(tx *gorm.DB) error {
			return tx.Exec("DROP TABLE IF EXISTS users").Error
		},
	})

	dbamig.Register(dbamig.Migration{
		Version:     2,
		Description: "Adiciona a coluna email",
		Up: func(tx *gorm.DB) error {
			if dbamig.ColumnExists(tx, "app", "users", "email") {
				return nil
			}
			return tx.Exec("ALTER TABLE users ADD COLUMN email VARCHAR(100)").Error
		},
		Down: func(tx *gorm.DB) error {
			return tx.Exec("ALTER TABLE users DROP COLUMN email").Error
		},
	})
}
```

Importe o pacote de migrações no `main` com um import em branco, para o `init` rodar.

```go
import _ "example.com/app/migrations"
```

## Executar

`Run` exige a sequência completa. Se o alvo é 2, as versões 1 e 2 precisam estar registradas. Uma versão registrada acima do alvo também é erro.

```go
package main

import (
	"log"

	"github.com/c1r5/dbamig"
	"gorm.io/driver/mysql"
	"gorm.io/gorm"

	_ "example.com/app/migrations"
)

func main() {
	dsn := "user:pass@tcp(127.0.0.1:3306)/app?charset=utf8mb4&parseTime=True&loc=Local"
	db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
	if err != nil {
		log.Fatal(err)
	}

	if err := dbamig.Run(db, 2); err != nil {
		log.Fatal(err)
	}
}
```

`Run` e `Rollback` colocam o logger desse `*gorm.DB` em `Info`.

## Reverter

`Rollback` recebe a versão atual e a versão de destino. O destino tem de ser menor. Migração sem `Down` interrompe o retorno.

```go
if err := dbamig.Rollback(db, 2, 1); err != nil {
	log.Fatal(err)
}
```

## Helpers

Os helpers leem o `information_schema` no formato do MySQL e do MariaDB. O primeiro argumento depois do `*gorm.DB` é o schema, o nome do banco.

```go
dbamig.TableExists(db, "app", "users")
dbamig.ColumnExists(db, "app", "users", "email")
dbamig.IndexExists(db, "app", "users", "idx_users_email")
dbamig.ConstraintExists(db, "app", "users", "fk_users_org")
```

## Outro registro

`NewRegistry` cria um registro separado do global. Serve para teste e para mais de um conjunto de migrações no mesmo processo.

```go
reg := dbamig.NewRegistry()
reg.Register(dbamig.Migration{Version: 1, Description: "inicial", Up: up, Down: down})
if err := reg.Run(db, 1); err != nil {
	log.Fatal(err)
}
```

## Licença

MIT
