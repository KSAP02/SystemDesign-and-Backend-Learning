# REST API design and error responses

**Day 1** · **Status:** 🟨 In progress (REST video watched; quick check pending)

## Study first

- ✅ Watch: [ByteByteGo: What Is REST API? Examples And How To Use It](https://www.youtube.com/watch?v=-mN3VyJuCjM)

## Notes

### 1. What problem does it solve?

An API lets two programs talk to each other. Without shared conventions, every API would name and
structure things differently. **REST** is a set of conventions for building APIs over HTTP, so that once
you know one REST API, the next one feels familiar. REST is a style, not a protocol or a strict standard.

### 2. How does it work internally?

**Everything is a resource with a URL.** The URL says *what*, the HTTP method says *what to do*.

| Action | Good (noun + method) | Avoid (verb in URL) |
|---|---|---|
| List products | `GET /products` | `/getAllProducts` |
| Get one | `GET /products/42` | `/getProduct?id=42` |
| Create | `POST /products` | `/createProduct` |
| Replace | `PUT /products/42` | `/updateProduct` |
| Change part | `PATCH /products/42` | `/changeProductPrice` |
| Delete | `DELETE /products/42` | `/deleteProduct` |

- Use **plural nouns**: `/products`, not `/product`.
- Show ownership by nesting: `GET /products/42/reviews`. Avoid going much deeper than this.
- Data usually travels as **JSON**.
- REST is **stateless**: each request carries everything the server needs to handle it.

### 3. How would you implement or use it?

**Status codes for each action**

| Action | Success | Common failures |
|---|---|---|
| GET | 200 | 404 not found |
| POST | 201 Created | 400 / 422 bad data, 409 conflict |
| PUT / PATCH | 200 | 404, 422 |
| DELETE | 204 No Content | 404, 403 |

**Consistent error responses:** use the same shape for every error, so clients need only one way to handle them.

```json
{"error": {"code": "PRODUCT_NOT_FOUND", "message": "No product with id 42"}}
```

`code` is for programs to check; `message` is for people to read. Don't return `200` with an error inside.

**Pagination**

Returning a whole collection at once is slow and heavy, so the API returns it one page at a time.
The user sees prev / next links or "page 2 of 6"; behind them, the app sends `limit` and `offset`.

*What the two parameters mean*

- `limit` = **how many** items to return at most (the page size).
- `offset` = **how many to skip** first, counting from the start of the list.

Think of a book: "skip 50 pages, then read the next 25."

*Small example:* 10 products, A to J, with `limit=3`

```
Position:   1  2  3  4  5  6  7  8  9  10
Product:    A  B  C  D  E  F  G  H  I  J

limit=3&offset=0   [A  B  C]                           skip 0, take 3
limit=3&offset=3    -  -  - [D  E  F]                  skip 3, take 3
limit=3&offset=6    -  -  -  -  -  - [G  H  I]         skip 6, take 3
limit=3&offset=9    -  -  -  -  -  -  -  -  - [J]      skip 9, only 1 left
limit=3&offset=12   nothing left: return 200 with an empty list, not an error
```

`limit` stays the same; `offset` grows by `limit` on each page.

*The video's example:* `GET /products?limit=25&offset=50` skips items 1-50 and returns up to 25,
so items 51-75. It starts at the 51st item, not the 50th. With only 69 products, it returns 51-69 (19 items).

*Formulas*

| To find | Formula | Example (69 items, limit 25) |
|---|---|---|
| Offset for a page | `(page - 1) * limit` | page 3: `(3 - 1) * 25 = 50` |
| Total pages | `total / limit`, rounded up | `69 / 25 = 2.76`, so 3 pages |
| Next page | `offset + limit` | `25 + 25 = 50` |
| Previous page | `offset - limit`, never below 0 | `50 - 25 = 25` |
| Is there a next page? | `offset + limit < total` | `50 + 25 < 69` is false, so no |

*What happens on the server*

1. Read `limit` and `offset` from the URL. If missing, use defaults such as `limit=25`, `offset=0`.
2. Check them: no negative values, and cap `limit` (say at 100) so nobody can request a million rows.
3. Query the database:
   ```sql
   SELECT * FROM products ORDER BY id LIMIT 25 OFFSET 50;
   ```
   `ORDER BY` is needed: without a fixed order, pages can repeat or miss items.
4. Return the items plus the details the UI needs for its page controls:
   ```json
   {
     "items": ["...19 products..."],
     "total": 69,
     "limit": 25,
     "offset": 50,
     "next": null,
     "prev": "/products?limit=25&offset=25"
   }
   ```

*Where it struggles*

- **Large offsets are slow:** for `offset=100000`, the database reads and throws away 100,000 rows first.
- **Changing data shifts pages:** you view A B C, then someone deletes A. The list is now B C D E F...,
  so `offset=3` starts at E and you never see D.

Cursor pagination ("give me items after id 50") avoids both. It's in the backlog, with Day 3.

**Versioning**

- **Why:** APIs change over time, and a breaking change (removing or renaming a field) would break apps
  already using the API.
- **How:** put the version in the path and run both side by side: `/v1/products` and `/v2/products`.

```
v1:  {"name": "Pen", "price": 10}
v2:  {"name": "Pen", "price": {"amount": 10, "currency": "INR"}}    <- price changed shape
```

Old apps keep calling v1 while new ones use v2. v1 is retired after a notice period.
Adding an optional field usually doesn't need a new version.

**Idempotency:** see [03-idempotency.md](03-idempotency.md).

### 4. Limitations and trade-offs

- **Over- or under-fetching:** an endpoint may return more fields than needed, or need several calls.
- **Large offsets are slow:** the database still walks past every skipped row. Items added or deleted
  while someone is paging can also cause repeats or gaps. Cursor pagination fixes both (backlog, Day 3).
- **Versions cost effort:** each live version must be maintained and tested.
- **Not for real-time:** for live, two-way updates, WebSockets fit better.

### 5. Where does it fit in a real application?

Public APIs (payments, maps, messaging), mobile and web app backends, and service-to-service calls.

## Quick check (answer from memory)

1. What's wrong with `POST /deleteProduct?id=42`? Write it the REST way.
2. You show 20 items per page. What `limit` and `offset` give you page 4?
3. You rename the field `price` to `cost`. Do you need a new version? Why?
4. A client creates a product successfully. Which status code do you return?

## My doubts

## Interview questions

**1. What makes an API RESTful?**

It models data as resources, each with its own URL, and uses standard HTTP methods to act on them, such as
`GET /products/42`. Requests are stateless, so each one carries everything the server needs. It also uses
standard status codes, and responses are commonly JSON.

**2. When would you use PUT and when PATCH?**

PUT replaces the whole resource, so you send every field. PATCH changes only the fields you send. To update just a
product's price, use PATCH; with PUT, any field you leave out could be lost.

**3. When would you use POST and when PUT?**

Use POST to create something when the server chooses the ID: `POST /products`. Use PUT when the client knows the
exact URL: `PUT /products/42`. Sending the same PUT twice leaves the same result, but sending the same POST twice
can create two products.

**4. How would you paginate a large collection, and what goes wrong with large offsets?**

Start with `limit` and `offset`, a fixed sort order and a maximum `limit`. Large offsets are slow because the
database reads and discards every skipped row, and pages can repeat or miss items if data changes while someone is
paging. For large or fast-changing lists, I'd use cursor pagination: "give me 25 items after id 50".

**5. How do you change an API without breaking existing clients?**

Make additive changes where possible, such as a new optional field, since these usually don't break anyone. For
breaking changes, such as renaming or removing a field, release `/v2`, keep `/v1` running, tell clients the
retirement date, and remove v1 once they've moved.

**6. How would you design error responses?**

Use the right status code and the same JSON shape everywhere, with a fixed code for programs and a clear message for
people. Never return 200 for a failure, and never expose internals such as stack traces.

**7. Design the endpoints for products and their reviews.**

`GET /products` (paginated), `POST /products`, `GET /products/{id}`, `PATCH /products/{id}`,
`DELETE /products/{id}`, `GET /products/{id}/reviews` and `POST /products/{id}/reviews`.

## Sources

- [ByteByteGo: What Is REST API? Examples And How To Use It (Crash Course System Design #3)](https://www.youtube.com/watch?v=-mN3VyJuCjM): pagination at 3:56, versioning at 4:20
