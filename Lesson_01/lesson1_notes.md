# Lesson 1 - Introduction to Go

## What is Programming?

Programming means giving instructions to a computer.

Example:

Making Tea

1. Boil water
2. Add tea leaves
3. Add sugar
4. Add milk
5. Serve

A computer also works like this.

It follows instructions one by one.

A program is just a list of instructions.

---

# What is Go?

Go (Golang) is a programming language made by Google.

Go is:

- Easy to learn
- Fast
- Simple
- Good for Backend Development
- Good for APIs
- Good for Cloud Applications

---

# Our First Program

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, World!")
}
```

---

## package main

Every Go program starts with

```go
package main
```

It tells Go:

"This is the main program."

Without it, the program cannot run.

---

## import "fmt"

The `fmt` package helps us print text.

Example

```go
import "fmt"
```

Think of it like borrowing a toolbox.

---

## func main()

```go
func main() {

}
```

Every Go program starts running from here.

The computer always looks for `main()` first.

---

## fmt.Println()

Println means

Print Line

Example

```go
fmt.Println("Hello")
fmt.Println("Go")
```

Output

```
Hello
Go
```

Each `Println()` prints on a new line.

---

# Important Points

- Programs run from top to bottom.
- `main()` is the starting point.
- `fmt.Println()` prints text.
- Text is written inside double quotes.

Example

```go
fmt.Println("Hello")
```

Correct

```go
fmt.Println(Hello)
```

Wrong

Because Hello is not inside quotes.

---

# Summary

Today you learned

✅ What programming is

✅ What Go is

✅ package main

✅ import

✅ func main()

✅ fmt.Println()

You also wrote your first Go program.

Great Job!
