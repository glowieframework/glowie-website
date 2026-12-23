# Basic MVC concepts

[toc]

### What is MVC?
**Model-View-Controller** (MVC) is an architectural pattern that separates an application into three main logical components: the model, the view, and the controller. Each of these components is built to handle specific development aspects of an application. MVC is one of the most used industry-standard development patterns, and Glowie was built on top of it.

- **The model** corresponds to all the data-related logic that the user works with (see [Models](docs/%%version%%/forms-and-data/models)).

- **The view** is used for all the UI logic of the application. Basically, the display of your application data (see [Views](docs/%%version%%/basic-application-modules/views)).

- **The controller** acts as a "glue" between your application models and views, besides handling user requests and processing business logic (see [Controllers](docs/%%version%%/basic-application-modules/controllers)).

### The application flow
The following diagram illustrates the basics of a Glowie application flow:

```plaintext
Request ──> Router ──> Middlewares ──> Controller ──> Response
               │             │             │
               │             │             ├──> Model (database)
               │             │             └──> View / Layout
               │             │
               │             └──> 403 Forbidden (validation failed)
               │
               ├──> 404 Not Found (no matching route)
               └──> 405 Method Not Allowed (wrong HTTP method)
```

At its core, every **Request** made to your server is sent to `app/public/index.php`, which boots the application. The bootstrapper loads your [environment and configuration](docs/%%version%%/getting-started/app-configuration), registers the [error handler](docs/%%version%%/extra/error-handling), starts the [session](docs/%%version%%/forms-and-data/session), loads your [routes](docs/%%version%%/basic-application-modules/routes) and [plugins](docs/%%version%%/extra/plugins), and finally hands the request to the **Router**.

If a matching route is found, the request is sent to the next step. If there is no matching route, a **404 Not Found** error is thrown. If the route exists but does not accept the request HTTP method, a **405 Method Not Allowed** error is thrown.

Now, if the matching route is protected by any **Middlewares**, the request will be handled by each one of them. If all middlewares pass, the request is sent to the **Controller**. Otherwise, the middleware decides what to do, and by default a **403 Forbidden** error is thrown. If the route is not protected, this step is skipped.

In the **Controller**, the application business logic is applied and a **Response** is sent back to the user. In this step, your application can also interact with the **Model** and **View** layers.

All errors in this flow are sent to your application [Error controller](docs/%%version%%/extra/error-handling), so you can customize every error page.
