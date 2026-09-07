# JavaScript APIs

## What is an API?

- An **API** (**Application Programming Interface**) is a way for **two applications to communicate** with each other.
- It delivers a **request** to another device (such as a database) and returns the **response** back.

### The Restaurant Analogy

- Imagine sitting in a restaurant, having selected an order from the menu.
- The **waiter** is the link between you and the kitchen — communicating your order to the kitchen and returning the food back to you.
- An **API** is analogous to the **waiter** — it communicates a request from one device to another and returns the response back to the first device.
- The **menu** in this analogy represents the **API documentation**.
  - If you order something **not on the menu**, the waiter tells you it's invalid.
  - Similarly, each API has documentation outlining **valid requests** and **expected responses** — an invalid request results in an **error**.

> **JavaScript APIs** are Application Programming Interfaces that use **JavaScript scripting** to dynamically **access and modify content**.


## REST Architecture

- Most JavaScript APIs follow the **Representational State Transfer (REST)** architectural style.
- APIs following this style are called **RESTful APIs**, and follow the **CRUD** paradigm.
- **CRUD** = **Create, Read, Update, Delete** — the four basic functionalities used when communicating between services and a database.

### CRUD ↔ HTTP Method Mapping

| CRUD Operation | HTTP Method |
|---|---|
| **Create** | `POST` |
| **Read** | `GET` |
| **Update** | `PUT` |
| **Delete** | `DELETE` |


## Example: Banking API

Imagine an API that communicates with a banking service to process online payments — using all four CRUD operations.

| Method | URL | Description |
|---|---|---|
| `POST` | `api/customer` | Create a new banking customer |
| `GET` | `api/customers/{id}` | Retrieve the information of a customer |
| `PUT` | `api/customers/{id}` | Update information for a specific customer |
| `DELETE` | `api/customers/{id}` | Delete a banking customer |

- The **URLs** are important — they determine the **specific item/customer** being accessed.

### POST — Create

- Creates a **new customer** with the API.
- Depending on the API's specification, this may include options to provide data (e.g., name, credit card details).
- May also **auto-generate** information upon creation, such as an **id**.

### GET — Read

- Retrieves the **information** associated with a customer.
- The API assumes a **unique id** for each customer, used in the URL to specify which customer's information to retrieve.
- The response can come in different formats, such as **JSON** or **XML**, depending on the API.

### PUT — Update

- Updates the information for a **specific customer** — **overwrites** current data with new data.
- Like `GET`, a specific customer is specified using the **id**.
- Some APIs allow a **"body"** — a payload of data sent with the request.

**Example body** (updating first and last name):

```json
{
    "first_name": "Thomas",
    "last_name": "Watson"
}
```

### DELETE — Delete

- Removes a customer entirely by providing their **id**.


## Document Object Model (DOM) API

- The **DOM API** is one of the most basic JavaScript APIs available.
- Connects web pages to scripts by representing the **structure of a document** (e.g., an HTML web page) in **memory**, making it accessible for modification.
- *(Covered in more detail in the accompanying video lectures.)*


## XMLHttpRequest (XHR)

- A popular JavaScript API that allows you to **retrieve data without refreshing the entire page**.
- Important for updating **only part of a page** without disrupting the user's current activity.
- Used heavily in **Asynchronous JavaScript And XML (AJAX)** programming.
- Full documentation: [MDN — XMLHttpRequest](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest)


## Advanced APIs

- More advanced JavaScript APIs exist, each with different uses and specifications.
- Many can be found on the **official Mozilla Developer Network (MDN)** website, or via general web search.
