# Data Structure

All migrations are created using abstract schema changes, see the [Database section in the README][1] for more details.

## Entities

| Entity Name   | Description                                                                                                                                       |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| ITEM_TYPE     | A type given to an ITEM, allowing categorisaton of ITEMs. For example "Tool" or "Consumable".                                                     |
| ITEM          | The items being tracked, they have an ITEM_TYPE and a LOCATION. An optional page link is used to link to a page describing the ITEM.              |
| LOCATION_TYPE | A type given to a LOCATION, alowing categorisation of LOCATIONs. For example "Room" or "Drawer".                                                  |
| LOCATION      | Locations of ITEMs being tracked. Heirarchical locations are possible by referencing parent loctions. For example "Room" > "Cupboard" > "Drawer". |


## Entity Relationship Diagrams

```mermaid
erDiagram
    LOCATION_TYPE {
        int id PK
        string name UK
    }

    LOCATION {
        int id PK
        int parent_id FK
        int location_type_id FK
        string key UK
        strin description
    }

    ITEM_TYPE {
        int id PK
        string name UK
    }

    ITEM {
        int id PK
        int item_type_id FK
        int location_id FK
        string name UK
        string page_link
    }

    LOCATION }o--|| LOCATION_TYPE : "has a"
    LOCATION }o--o| LOCATION : parent
    ITEM ||--o{ LOCATION : "is in"
    ITEM }o--|| ITEM_TYPE : "has an"
```

[1]: https://github.com/hackhitchin/mediawiki-extension-inventory#database "Project Readme - Database section"