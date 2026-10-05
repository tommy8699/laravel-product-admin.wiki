Welcome to the laravel-product-admin wiki!

# Vysvetlenie riešenia

## 1. Autentifikácia

Prihlásenie je riešené cez Laravel `Auth::attempt()`. CRUD routy produktov sú vložené do `Route::middleware('auth')`,
preto neprihlásený používateľ nemá prístup do administrácie. Registrácia nie je sprístupnená.

## 2. Databáza

`products`: id, name, description, hash, timestamps. Stĺpec `hash` má dĺžku 16 a UNIQUE index.
`categories`: id, name. Kategórie vytvára seeder a nemajú vlastný CRUD.
`category_product`: pivot tabuľka pre vzťah N:M. Jeden produkt môže mať viac kategórií a jedna kategória viac produktov.

## 3. Hash

Pri vytvorení sa generuje `Str::random(16)`. Aplikácia kontroluje kolíziu a databáza navyše garantuje unikátnosť cez
UNIQUE index. Hash sa pri editácii nemení.

## 4. CRUD

`ProductController` obsahuje zoznam, formulár vytvorenia, uloženie, formulár editácie, update a delete. Vstupy sa
validujú. Kategórie sa synchronizujú cez `$product->categories()->sync(...)`.

## 5. Email po 15 minútach

Po vytvorení produktu sa vykoná `Mail::to(...)->later(now()->addMinutes(15), ...)`. Používa sa databázová queue. Worker
`php artisan queue:work` spracuje úlohu až keď uplynie delay. Pri `MAIL_MAILER=log` sa výsledný email zapíše do Laravel
logu; pri SMTP sa reálne odošle.

## 6. Lokalizácia

Texty sú v `lang/sk/messages.php` a `lang/en/messages.php`. Middleware `SetLocale` nastavuje jazyk podľa hodnoty v
session. Prepínače SK/EN menia session cez route `/locale/{locale}`.

## 7. Spustenie

Pozri `README.md`. Pred prvým spustením treba `composer install`, vytvoriť `.env`, vygenerovať APP_KEY, vytvoriť SQLite
súbor a spustiť migrácie so seedermi.


Spustenie projektu:

git clone git@github.com:tommy8699/laravel-product-admin.git
cd laravel-product-admin
composer install
copy .env.example .env
php artisan key:generate
type nul > database\database.sqlite
php artisan migrate --seed
php artisan serve
Aplikácia bude následne dostupná na:

http://127.0.0.1:8000/

Prihlásenie do administrácie:

[admin@test.com](mailto:admin@test.com)
password

Pre spracovanie odloženého odoslania informačného e-mailu je potrebné v druhom termináli spustiť:

php artisan queue:work

## Ukážky aplikácie

<table>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/50333bac-ef2e-4aef-b10d-c67f039ef0d3" width="400">
      <br>
      <sub>Editácia produktu</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/967bddcb-13b8-4b2a-a4ce-fccb638931ee" width="400">
      <br>
      <sub>Prihlasovacia stránka</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/c4b5d57b-8c29-4faf-a3fb-4657152c466c" width="400">
      <br>
      <sub>Zoznam produktov</sub>
    </td>
    <td align="center">
      <img src="https://github.com/user-attachments/assets/dd78f588-a1d6-4200-9606-acce3cfeaf5f" width="400">
      <br>
      <sub>Vytvorenie produktu</sub>
    </td>
  </tr>
</table>

