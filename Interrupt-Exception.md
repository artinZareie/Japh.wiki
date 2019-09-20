# Interrupt Exception
This exception is a little like `int 0x80 && hlt` in assembly :/

it tells the kernel: 'hey, stop application and render my renderable'

then the kernel will stop execution, and will render your renderable!

## How to use them ?
Very easy 😐 Just throw it:

```
use App\Core\InterruptException;
throw new InterruptException("Some Stupid Message That have no uses!", new Renderable());
```
> put this part of code in a function that is called by kernel (like firelines, middlewares or controllers). then you will see that your renderable is rendered and execution has been stopped!

## What if I throw a natural exception that is not InterruptException:
If you throw any exception that is not InterruptException; it will given to whoops exception handler to render a user-friendly exception!

Let's try:

```
throw new Exception("Hello World!");
```