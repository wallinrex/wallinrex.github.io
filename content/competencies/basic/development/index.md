---
title: "Development"
description: ""
summary: ""
date: 2026-12-08T21:14:14-06:00
lastmod: 2026-12-08T21:14:14-06:00
draft: false
weight: 2
params:
  seo:
    title: "" # custom title (optional)
    description: "" # custom description (recommended)
    canonical: "" # custom canonical URL (optional)
    robots: "" # custom robot tags (optional)
---

## Medium-Scale Abstraction

This project uses a SQL database, but writing SQL queries by hand is slow and boring, and passing custom SQL queries to the database would expose us to a potential SQL injection attack. Instead, all data is handled as Pydantic items in the backend, and zero SQL queries are written by hand. For example, here is a Pydantic item used for inserting data into the database:

```python
class Item(Base):
    __tablename__ = 'items'

    id: Mapped[int] = mapped_column(primary_key=True, init=False)
    name: Mapped[str] = mapped_column(String(64))
    recyclable: Mapped[bool]
    locations: Mapped[str] = mapped_column(JSON)
    redeemable: Mapped[bool]
    redemption_value: Mapped[float]
    notes: Mapped[str | None]
    image: Mapped[str | None]
```

Then all we need to add a row to the database is to `session.add(newRow)` the `Item`. The SQL query is generated automatically behind the scenes by the `add` method without anyone having to type anything. In addition to this abstraction, using these Pydantic objects to store our data allows us to use FastAPI, making communication between the server and the frontend very simple.

## Medium-Scale Architecture

This project uses a client/server/database architectural framework that is very common for web apps. I worked primarily on the backend, with the two major components being the database and the server. The database uses MariaDB to organize and store all the data we serve, as well as making searching the data easy. The server runs on Python using FastAPI and Pydantic to communicate with the frontend and sqlalchemy to communicate with the database. When the frontend makes an HTTP request, the server receives it and translates it to a SQL query which is sent to the database. The database then sends a SQL result back to the server, which translates the response to an HTTP response that can be sent to and read by the front end.

![Basic architecture diagram](Architecture%20Diagram.png)
