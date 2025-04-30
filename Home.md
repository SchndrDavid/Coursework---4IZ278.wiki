# E-shop předmětů v herním světě

## Stručný popis aplikace
Aplikace simuluje herního vendora, který nabízí fantasy předměty. Uživatel může procházet katalog předmětů podle kategorie specializace (např. Warrior, Druid, Shaman, Warlock), filtrovat podle typu předmětů(helma, meč), zobrazit detail, přidat do košíku a následné zpracování objednávky a její uložení do systému.
Hráč se může zaregistrovat a následně přihlásit a na svém profilu si zaklikat preference a předměty se mu budou filtrovat automaticky.
Admin rozhraní umožňuje správu produktů, kategorií, uživatelů a objednávek.

---

## Funkcionality

- Registrace a přihlášení uživatele (session)
- Uživatelem zvolené preference pro zobrazování produktů

- Seznam produktů

- Filtrování dle specializace (Warrior, Priest)
- Filtrování dle typu (helma, meč)
- Filtrování podle ceny a řazení
- Filtrování volných předmětů (Předměty, které již jsou v objednávkách se stanou nedostupné, v nabídce ale stále zůstanou)

- Vyhledávání podle názvu

- Zobrazení detailu produktu 

- Přidání do košíku a jeho správa
- Vytvoření objednávky
- Správa již vytvořených objednávek

- Admin: CRUD operace nad produkty
- Admin: Spravování košíků
- Admin: Spravování a filtrování uživatelů
- Admin: Správa objednávek

---

## Use Case diagram

![Image](https://github.com/user-attachments/assets/3a22f818-c8d5-40bf-87d8-6b20d49dcf74)

---

## Wireframy + seznam stránek

| Stránka            | Popis                                              |
|--------------------|-----------------------------------------------------|
| `/index.php`       | Úvodní stránka s přehledem produktů                |
| `/product.php`     | Detail produktu                                    |
| `/cart.php`        | Košík                                              |
| `/profile.php`     | Detail profilu                                   |
| `/login.php`       | Přihlášení                                         |
| `/register.php`    | Registrace nového uživatele                        |
| `/admin/dashboard.php` | Admin dashboard                                    |
| `/admin/products.php` | Správa produktů                                |
| `/admin/product.php` | Správa produktu                               |
| `/admin/users.php` | Správa uživatelů                               |
| `/admin/carts.php` | Správa košíků                             |
| `/admin/orders.php` | Správa objednávek                            |

![Image](https://github.com/user-attachments/assets/e3f9d50a-6135-4e64-9c3a-5fcd4b2900db)

![Image](https://github.com/user-attachments/assets/230daad1-85a0-4ff5-a1f1-9d7c70d1c43e)

![Image](https://github.com/user-attachments/assets/bc174f97-c1ac-4c70-8fcc-20722eb26f86)

![Image](https://github.com/user-attachments/assets/dce48989-349a-4044-ad4e-94b39ac9332b)

![Image](https://github.com/user-attachments/assets/7f4d168e-ef45-4cbf-be43-419b2f446ae3)

![Image](https://github.com/user-attachments/assets/ce99f0d0-d7ae-41a3-9f8d-6333a118ed75)

![Image](https://github.com/user-attachments/assets/185605ec-91b3-4551-877e-1bd5482faee2)

![Image](https://github.com/user-attachments/assets/36f2d432-32c4-4d27-806f-247c3183639f)

![Image](https://github.com/user-attachments/assets/50209d2b-9fec-463b-8de9-a14578b616aa)

![Image](https://github.com/user-attachments/assets/7aa54a92-9d54-4677-baae-edea6b6b4426)

![Image](https://github.com/user-attachments/assets/b97cd061-3690-47b1-a253-d20c10050f4e)

![Image](https://github.com/user-attachments/assets/2783a1ab-3d54-4b4b-b9a9-46856963d079)

---

## Architektura aplikace
- **Webový server:** Apache
- **Back-end:** PHP 8+
- **Databáze:** MySQL
- **Návrhový vzor:** MVC (Model–View–Controller)
- **Front-end:** HTML, CSS, Bootstrap (v4/5)
- **Komunikace:** Server vrací HTML + PHP; mezi serverem a databází pomocí MySQLi/PDO

---

## Komunikace aplikace
- Klient odešle požadavek (např. klik na produkt)
- Server (PHP) zpracuje požadavek, načte data z DB přes Model
- Data se předají do View a vygeneruje se HTML
- Odezva se pošle klientovi

---

## Návrh databáze

###  `sp_users`
| Sloupec       | Datový typ | Popis                         |
|---------------|------------|-------------------------------|
| user_id       | int (PK)   | Primární klíč uživatele       |
| name          | varchar    | Jméno uživatele               |
| email         | email      | Emailová adresa               |
| password      | varchar    | Heslo                         |
| class_id      | int        | FK na třídu (`sp_classes`)    |
| privilege_id  | int        | FK na práva (`sp_privileges`) |

---

###  `sp_privileges`
| Sloupec       | Datový typ | Popis                  |
|---------------|------------|------------------------|
| privilege_id  | int (PK)   | Primární klíč          |
| name          | varchar    | Název úrovně práv      |

---

###  `sp_classes`
| Sloupec       | Datový typ | Popis                           |
|---------------|------------|---------------------------------|
| class_id      | int (PK)   | Primární klíč třídy             |
| name          | varchar    | Název třídy                     |
| description   | varchar    | Popis třídy                     |
| url           | url        | Odkaz na obrázek nebo info      |

---

###  `sp_type`
| Sloupec       | Datový typ | Popis                      |
|---------------|------------|----------------------------|
| type_id       | int (PK)   | Primární klíč typu         |
| name          | varchar    | Název typu                 |
| description   | varchar    | Popis                      |

---

### `sp_products`
| Sloupec       | Datový typ | Popis                             |
|---------------|------------|-----------------------------------|
| product_id    | int (PK)   | Primární klíč produktu            |
| name          | varchar    | Název produktu                    |
| price         | int        | Cena                       |
| url           | url        | Odkaz na obrázek produktu  ma wohead archiv       |
| class_id      | int        | FK na `sp_classes`                |
| type_id       | int        | FK na `sp_type`                   |
| description   | varchar    | Popis produktu                    |
| quantity      | int        | Počet kusů skladem                |

---

### `sp_carts`
| Sloupec       | Datový typ | Popis                       |
|---------------|------------|-----------------------------|
| cart_id       | int (PK)   | Primární klíč košíku        |
| user_id       | int        | FK na uživatele (`sp_users`)|

---

###  `sp_cart_items`
| Sloupec       | Datový typ | Popis                              |
|---------------|------------|------------------------------------|
| cart_item_id  | int (PK)   | Primární klíč položky v košíku     |
| cart_id       | int        | FK na `sp_carts`                   |
| product_id    | int        | FK na `sp_products`                |
| quantity      | int        | Počet kusů                         |

---

### `sp_orders`
| Sloupec       | Datový typ | Popis                       |
|---------------|------------|-----------------------------|
| order_id      | int (PK)   | Primární klíč objednávky    |
| user_id       | int        | FK na `sp_users`            |
| order_date    | datetime   | Datum vytvoření objednávky  |
| status        | varchar    | Stav objednávky             |

---

###  `sp_order_items`
| Sloupec       | Datový typ | Popis                               |
|---------------|------------|-------------------------------------|
| order_item_id | int (PK)   | Primární klíč položky v objednávce  |
| order_id      | int        | FK na `sp_orders`                   |
| product_id    | int        | FK na `sp_products`                 |
| quantity      | int        | Počet kusů                          |
| price         | int        | Cena za kus                         |

---

### Fyzický model

![Image](https://github.com/user-attachments/assets/b4d12c7a-7beb-4ab7-aff2-8ee8fa47406e)

---

## Procesní a sekvenční diagram

### Procesní diagram

![Image](https://github.com/user-attachments/assets/143c46f7-ba2b-4317-b984-40fe0b50d9c8)

### Sekvenční diagram

![Image](https://github.com/user-attachments/assets/55848da2-8a14-4a0f-9866-91fb7680d0be)


---


## Poznámky
Design bude laděn do fantasy stylu WoW – ikonky, barevná schémata, přehledné UX/UI. Produkty budou fiktivní herní předměty inspirované světem Warcraftu a web bude přispůsobovám postavám ve světě WoW.
