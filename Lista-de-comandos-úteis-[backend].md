Created: Aug 11, 2020 11:12 AM

## Comandos Docker

```php
# Subir o container 
docker-compose up
```

```php
#Entrar no container
docker exec -it registrocovid-api_php-fpm_1 bash
```

```php
#Instalar dependências no docker 
composer install
```

## Testes unitários phpUnit

```php
#1. Criar um novo banco de dados no **postBird**, client do postgres - Nomear o banco "registrocovid_test"
 
[processo manual]
```

```php
#2. Atualizar o .env adicionando os comandos abaixo igual o env.testing

	DB_HOST_TEST=db
	DB_PORT_TEST=5432
	DB_DATABASE_TEST=registrocovid_test
	DB_USERNAME_TEST=postgres
	DB_PASSWORD_TEST=postgres
```

```php
#3. Rodar comando das migrations e seeders no database específico
#pgsql_test deverá ser criado para realizar testes

php artisan migrate:fresh --seed --database=pgsql_test
```

```php
#4. Para rodar os testes unitários, utilize um dos dois comandos abaixo

php artisan test
#ou
./vendor/bin/phpunit
```

```php
#[Extra] Rodar teste swagger
php artisan l5:generate
```

```php
#[Extra] Verificar se style do código está ok
composer run php-cs:check
```

```php
#[Extra] Corrigir style do código
composer run php-cs:fix
```

## Comandos para banco de dados

```php
# Roda as migrations
php artisan migrate
```

```php
# Deleta as tabelas do banco, roda as migrations e roda os seeds
php artisan migrate:fresh --seed
```

```php
# Cria seeder
php artisan make:seeder NomeSeeder

# [Processo manual] adicione o seeder criado na classe DatabaseSeeder.php (manual, sem comando)
```

```php
# Roda os seeds
php artisan db:seed

# Roda um seed específico
php artisan db:seed --class=NomeSeeder
```

## Resolução de Problemas 

```php
#Problema ao rodar migration fresh —seed executa o comando abaixo e tente novamente

composer dump-autoload

#Comando para resolver problema com o jwt

php artisan jwt:secret

```

## Criando API Simples 

```php
#Criar Model 
php artisan make:model Models\NomeDoModelo -m
```

```php
#Criar Controller 
php artisan make:controller api\NomeDoController --resource
```

```php
#Criar Request 
php artisan make:request NomeRequest
```

```php
#Relacionamento NxN
```

