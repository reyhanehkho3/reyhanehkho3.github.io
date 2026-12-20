---
title: Axios
publish: true
date created: 2026-12-20
flashcards:
  q-dwt6: { nid: 1797772893009, hash: a734qa8c, sync: mvfr5c2d }
  q-deib: { nid: 1797772893082, hash: zj7sfsze, sync: a567gryd }
  q-kjsm: { nid: 1797772893158, hash: yrv5pc6r, sync: cuviviv4 }
  q-zz3m: { nid: 1797772893238, hash: t9iavvse, sync: 9w9aj75e }
  q-yrk2: { nid: 1797772893291, hash: hvkpzpp7, sync: pmzn9fft }
  q-8ej4: { nid: 1797772893328, hash: yaw4j7dd, sync: bnhj7d29 }
  q-uhw5: { nid: 1797772893376, hash: 3e48riq7, sync: t4sn3e85 }
---
## Axios #card

**Axios** is a JavaScript library used to send HTTP requests from the frontend to a backend server.

When a frontend application needs data from a backend, it communicates with the backend through an API. Axios makes this communication easier.

> [!example] Example
> Imagine you have a website that displays a list of users. The frontend needs to request user data from the backend. Axios can send that request and receive the response.

**Why use Axios?** JavaScript already provides a built-in API called `fetch()` for making HTTP requests. Axios provides several useful features:

- **Simpler syntax:** Makes sending HTTP requests easier.
- **Automatic JSON handling:** Automatically converts JSON responses into JavaScript objects.
- **Error handling:** Provides a convenient way to handle HTTP errors.
- **Request and response interceptors:** Allows you to execute code before sending requests or after receiving responses.
- **Timeout support:** Allows you to specify how long to wait for a response.
- **Request configuration:** Makes it easier to configure headers, URLs, and other request settings.
^q-dwt6

## Installing Axios

You can install Axios using npm:

```bash
npm install axios
```

Then import it into your JavaScript or TypeScript file:

```javascript
import axios from "axios";
```

## Making HTTP Requests with Axios

Axios provides methods for different HTTP operations.

**GET Request** — Used to retrieve data from the backend.

```javascript
const response = await axios.get(
  "https://api.example.com/users"
);

console.log(response.data);
```

**POST Request** — Used to send data to the backend, usually to create a new resource.

```javascript
const response = await axios.post(
  "https://api.example.com/users",
  {
    name: "Reyhane",
    age: 25
  }
);

console.log(response.data);
```

**PUT Request** — Used to replace an existing resource.

```javascript
await axios.put(
  "https://api.example.com/users/1",
  {
    name: "Reyhane",
    age: 26
  }
);
```

**PATCH Request** — Used to partially update an existing resource.

```javascript
await axios.patch(
  "https://api.example.com/users/1",
  {
    age: 26
  }
);
```

**DELETE Request** — Used to delete a resource.

```javascript
await axios.delete(
  "https://api.example.com/users/1"
);
```

## Axios Response Object #card

When Axios receives a response from the backend, it returns an object containing information about that response.

```javascript
const response = await axios.get(
  "https://api.example.com/users"
);
```

|Property|Description|
|---|---|
|`response.data`|Data returned by the backend|
|`response.status`|HTTP status code (e.g. 200, 404)|
|`response.headers`|Response headers|
|`response.config`|Configuration used for the request|

Usually, you mainly work with `response.data`.

**Important:** Axios automatically parses JSON responses. You don't need to call `.json()` as you do with `fetch()`.
^q-deib

## Axios Error Handling #card

Sometimes an API request fails (for example, the server is unavailable, the resource doesn't exist, the user lacks permission, or the request times out).

You can handle these errors using `try...catch`:

> [!example] Error handling example
> ```javascript
> try {
>   const response = await axios.get(
>     "https://api.example.com/users"
>   );
>
>   console.log(response.data);
> } catch (error) {
>   console.error("Something went wrong:", error);
> }
> ```
>
> Axios also provides information about the error:
>
> ```javascript
> try {
>   const response = await axios.get("/api/users");
> } catch (error) {
>   console.log(error.response?.status);
>   console.log(error.response?.data);
> }
> ```

`error.response` contains the server's response when the server responds with an unsuccessful HTTP status.
^q-kjsm

## Axios Instance #card

In a real application, you might send requests to the same backend many times. Instead of writing the complete API URL every time, you can create a reusable **Axios instance**.

> [!example] Example
> ```javascript
> import axios from "axios";
>
> const api = axios.create({
>   baseURL: "https://api.example.com",
>   timeout: 5000,
>   headers: {
>     "Content-Type": "application/json"
>   }
> });
>
> export default api;
> ```
>
> Now you can use:
>
> ```javascript
> const response = await api.get("/users");
> ```
>
> Instead of:
>
> ```javascript
> axios.get("https://api.example.com/users");
> ```

This makes your code cleaner and easier to maintain.
^q-zz3m

## Axios Interceptors #card

**Interceptors** allow you to execute code before a request is sent or after a response is received.

There are two types:

- **Request Interceptor:** Runs before a request is sent to the backend.
- **Response Interceptor:** Runs after a response is received.

> [!example] Request & response interceptors
> **Request Interceptor** — automatically attach an authentication token to every request:
>
> ```javascript
> api.interceptors.request.use((config) => {
>   config.headers.Authorization = `Bearer ${token}`;
>
>   return config;
> });
> ```
>
> **Response Interceptor** — handle authentication errors in one place:
>
> ```javascript
> api.interceptors.response.use(
>   (response) => response,
>   (error) => {
>     if (error.response?.status === 401) {
>       console.log("Unauthorized!");
>     }
>
>     return Promise.reject(error);
>   }
> );
> ```

This avoids repeating the same logic in every API request.
^q-yrk2

## Axios Request Flow #card

```text
User interacts with the frontend
            |
            v
Frontend calls an API function
            |
            v
Axios sends an HTTP request
            |
            v
Backend receives the request
            |
            v
Backend processes the request
            |
            v
Backend sends an HTTP response
            |
            v
Axios receives the response
            |
            v
Frontend processes the response
            |
            v
UI updates with the received data
```
^q-8ej4

## Axios vs. Fetch #card

Both Axios and Fetch are used to make HTTP requests.

|Feature|Axios|Fetch|
|---|---|---|
|Type|External library|Built into browsers|
|JSON handling|Automatic|Requires `.json()`|
|HTTP error handling|Rejects unsuccessful HTTP statuses|Does not automatically reject for HTTP errors|
|Interceptors|Built-in|Not built-in|
|Timeout|Built-in configuration|Supported through `AbortController`|
|Installation|Required|Not required|

Both are valid choices. Axios is often convenient for applications that make many API requests and need shared configuration and interceptors.
^q-uhw5

## Key Takeaways

- **Axios** is a JavaScript library for communicating with backend APIs.
- It sends HTTP requests such as `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.
- `response.data` contains the data returned by the backend.
- `try...catch` can be used to handle request errors.
- **Axios Instance** allows you to reuse common request configurations.
- **Interceptors** allow you to execute common logic before requests or after responses.
- Axios is an alternative to JavaScript's built-in `fetch()` API.

---
[[Frontend]]
[[API]]
[[HTTP]]
[[Interceptor]]
[[fetch-library]]
[[JavaScript]]
[[TypeScript]]
