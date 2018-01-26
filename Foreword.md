### What is swapy?

Swapy is a python microframework for building web APIs and web apps.
In the first place, it is designed to build REST APIs. But it is also to build normal HTML websites.

### Why another framework?

I love to build modular apps.
I started a while ago with Flask for building websites and REST APIs but i it wasn't perfect for me.
I tried to make every resource in its own file and failed by circular imports, no access to the app and other things which bothered me.
Maybe someone would say: *"Just use Blueprints"*. Then i would say: *"Ugh! Blueprints!"*.

Another problem was the optimizsation for REST APIs. Yes there are many Flask extensions which optimize it very well. And there are other frameworks like Falcon or Hug. But i want the best combined in one: Easy and modular.

### Philosophy behind swapy
I said already that swapy should be **easy** and **modular**. Another thing is providing a very good documentation like other frameworks like Flask. Beginners should be able to understand and build APIs without any deeper knowledge about *web* and *APIs*.
Additional the base features *(like auto documentation, middlewares and database orms)* should be integrated into the standard library instead providing it as extensions.