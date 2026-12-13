# For Revision- https://youtu.be/8uiZC0l4Ajw?si=iI62yRa1z77iFrUL
# 1: **String**
### fmt.Println leave a line at the end, Printf formats the string means we can do operations like %v and %T and Print is raw
```go
fmt.Print("hi")              // raw, no newline
fmt.Println("hi")            // adds newline at the end
fmt.Printf("hi %s\n", "bro") // formatted string
```
![[Pasted image 20261206045434.png|615]]         ![[Pasted image 20261206045540.png|293]]        ![[Pasted image 20261206045550.png|444]]

## %T: DataType of Variable:
```go
x := 42
fmt.Printf("%T\n", x) // int
```
![[Pasted image 20261206061543.png|653]]

## %v: Default Repersentation:
- Prints the default format of any value (works for ints, strings, structs, etc.).
```go
fmt.Printf("val: %v\n", 42) // val: 42
```
### ![[Pasted image 20261206054609.png|667]]  **==🔴%v is replaced by the first parameter that comes after the template==**

## %s:
```go
fmt.Printf("name: %s\n", "Ayaan")
```
![[Pasted image 20261206054642.png|647]]

## %d: as in C++ makes it a number, without it would have shown binary like in second image
```go
fmt.Printf("age: %d\n", 17)
```
![[Pasted image 20261206054849.png|653]]                                         ![[Pasted image 20261206055111.png|323]]

## %f:
- Formats floats (`%.2f` = 2 decimal places).
```go
fmt.Printf("pi: %.2f\n", 3.14159) // pi: 3.14
```
![[Pasted image 20261206055154.png]]

### Sprintf:  `fmt.Sprintf` formats the string just like `Printf`, but **returns it as a `string`** instead of printing it:
```go
msg := fmt.Sprintf("hi %s, age %d", "Ayaan", 17)
```
![[Pasted image 20261206055907.png|730]]           ![[Pasted image 20261207050247.png|501]]


# 2: **DataTypes**
##### unint: is just ints with only positive numbers, float is normal, also the number after the the datatypes are just their size/room in bits. Rune is one character of a string. If for eg we make a variable of data type int, uint it will by default alias to the int32 or int 64 datatype depending on the cpu architecture
- `rune` is an alias for **`int32`** (a Unicode code point — which is why it can hold emojis, not just ASCII).
- `byte` is an alias for **`uint8`** (0–255).
![[Pasted image 20261206051455.png|386]]  ![[Pasted image 20261206052325.png|531]] ![[Pasted image 20261206052518.png|388]]

### we can declare like this too-> 
- `:=` declares and infers type automatically (only works inside functions).
```go
name := "Ayaan"       // string
age, ok := 17, true   // multiple declarations
```
![[Pasted image 20261206052618.png|561]] ![[Pasted image 20261206053117.png|458]] ![[Pasted image 20261206053728.png|421]]

### We can convert the variables to another datatype like this 
- Go has **no implicit type conversion** — you must convert explicitly:
```go
a := 5
b := float64(a)
// so now here b=5.0
```
![[Pasted image 20261206053613.png|771]]

### Constants as in Const:
- `const` values are fixed at compile time (cannot use `:=`).
```go
const pi = 3.14
```
![[Pasted image 20261206053931.png|660]] 

# 3: **Conditionals : IF/ELSE**
#### we can use the syntax which is in second image which is useful cause the length variable's scope is only till the if condition
```go
if length := len(email); length < 1 {
    fmt.Println("invalid")
}
// length does NOT exist out here
```
![[Pasted image 20261206060342.png|588]]  ![[Pasted image 20261206061042.png|835]]

# **4: Functions: This Is Basically Type Script But Better**
## Example->
```go
func add(x int, y int) int {
    return x + y
}
```
![[Pasted image 20261206061653.png|537]]  ![[Pasted image 20261206061924.png|423]]  ![[Pasted image 20261206062410.png|434]]

#### Multiple Return Values                                                                                      In here the `_` is not just a name but is the variable that is literally ignored by the compiler
```go
func getCoords() (int, int) {
    return 3, 4
}
x, _ := getCoords() // ignores y
```
![[Pasted image 20261206063547.png|570]]                     ![[Pasted image 20261206063634.png|720]]

###    ==🔴A Crazy Good Shortcut==  : But is advised not to use this 
- **Named return values + naked `return`**: hard to read in longer functions.
![[Pasted image 20261206064151.png|442]]

# 5: **Structs: A custom data type that groups related fields (variables) together — _what something has_.
## Example->
```go
type user struct {
    name string
    age  int
}
u := user{name: "Ayaan", age: 17}
```
![[Pasted image 20261206065234.png|459]]  ![[Pasted image 20261206065255.png|490]] ![[Pasted image 20261206065537.png|461]]

## Anonymous Structs: ==🔴Should Avoid==
![[Pasted image 20261206065644.png|642]]   ![[Pasted image 20261206065717.png|695]]

## Embedded Structs: Basically Inheritance but not truly cause go is not a oop lang so its not the work but basically the same lvl of working
- Promoted fields can be accessed directly (`t.name` instead of `t.car.name`).
![[Pasted image 20261206065846.png|701]]   ![[Pasted image 20261207001038.png|507]]

## Methods Of Structs: func (r rect) area () int{} is how we create a method
```go
func (r rect) area() int {
    return r.width * r.height
}
```
![[Pasted image 20261207001415.png|489]]                              ![[Pasted image 20261207002946.png|609]]

## ==🔴IMP!!!:==
![[Pasted image 20261207003457.png|513]]      ![[Pasted image 20261207003438.png|892]]

# 6: **Interfaces: A contract listing a set of method signatures** : 
#### what something can do_ (any struct that implements those methods automatically satisfies it). ==🔴The Second image is a really good example of interfaces== 
###### great to me in go interfaces are implemented implicitly and what that means is when we have a type like in our last example we had the rectangle type that implemented the shape interface we never had to explicitly write anywhere on the rectangle struct that it was intended to implement the shape interface because it satisfied all the requirements of the shape interface it just kind of automatically implemented it and that's fairly unique to go in a language like Java we might have to write something like this um we could take a look at
```go
type shape interface {
    area() float64
}
```
![[Pasted image 20261207005510.png|373]]   ![[Pasted image 20261207013154.png|698]]

## Multiple Interfaces:
A single struct can satisfy multiple interfaces at once — having extra methods never breaks an interface.
- If Interface A (`expense`) requires `cost()` and Interface B (`printer`) requires `print()`, a struct with both `cost()` and `print()` satisfies **both** `expense` and `printer`.
- A function like `func test(e expense, p printer)` can take two different structs, or the **same** struct passed for both arguments if it implements both interfaces.
- And then to call the function of the interface that is in this case test we will call it by test(e,e) cause the `email` struct (`e`) implements **both** `cost()` (so it qualifies as an `expense`) and `print()` (so it qualifies as a `printer`).
![[Pasted image 20261207015619.png|565]]     ![[Pasted image 20261207023526.png|814]] 
                 ![[Pasted image 20261207033937.png]]

## Type Assertions:  
Unwraps an interface value back into its underlying concrete struct type at runtime so you can access struct-specific fields or handle a specific type differently.
- Syntax: `val, ok := iface.(ConcreteType)` (`ok` is `true` if it matches, `false` if not).

![[Pasted image 20261207031344.png|592]]  ![[Pasted image 20261207031353.png|796]]

# 7: **Error Handling:**
## Example:
Go has no `try/catch`. Errors are just **values** returned from functions using the built-in `error` interface (`Error() string`).

- Functions return `(result, error)`.
- `nil` means no error; anything else means an error happened.
- You must explicitly check `if err != nil` right after calling a function.
- `err` only catches errors that a function explicitly returns — unexpected crashes (divide by zero, nil pointer) are **panics** and still crash the program.
```go
res, err := doSomething()
if err != nil {
    return err
}
```
![[Pasted image 20261207040124.png|493]]   ![[Pasted image 20261207040336.png|856]]

## Creating Our Own Error:
Since `error` is just an interface (`Error() string`), any struct with an `Error() string` method automatically satisfies `error` and can be returned as one.
- Useful when you want to attach extra data (like `name`, status codes, etc.) to an error instead of just a plain string.
- Second Image just uses the same interface thingy in simpler ways and just to return a string as a error......

![[Pasted image 20261207050845.png]]   ![[Pasted image 20261207051207.png|557]]

# 8: **Loops: For Loops In Go can omit any section, and every section is optional**
## Example:
- Standard `for`: `for i := 0; i < 5; i++ {}`
- `while`-style: `for condition {}`
- Infinite loop: `for {}`
![[Pasted image 20261207052750.png|415]] ![[Pasted image 20261207052822.png|528]]  ![[Pasted image 20261207052905.png|485]]

# 9: **Slices**:
## -->
A dynamically-sized, flexible view into an underlying array — **unlike arrays, slices can grow and shrink at runtime**.
- Arrays have a fixed size (`[3]int`), while slices have no fixed size (`[]int`).
- Built on top of arrays under the hood.
- Use `make([]int, length)` to create a slice with a runtime size, and `append(slice, val)` to add elements.
```go  
nums := []int{1, 2, 3}  
nums = append(nums, 4) // [1 2 3 4]  
  
grid := make([]int, n) // runtime size n  
```

![[Pasted image 20261207061130.png|499]]   ![[Pasted image 20261207061207.png|494]]    ![[Pasted image 20261207054708.png|425]]
![[Pasted image 20261207064442.png|504]]

## Variadic Function:                                                                                  Spread Operators:
- Variadic (`...int`) accepts any number of args as a slice; spread (`nums...`) unpacks a slice into args.
```go
func sum(nums ...int) int { ... }
sum(mySlice...) // spread slice
```
![[Pasted image 20261207070045.png|605]]      ![[Pasted image 20261207070119.png|807]]

## Append:                                                                                                            Range: Like in python to iterate over value in a slice
```go
for i, v := range nums {
    fmt.Println(i, v)
}
```
![[Pasted image 20261207070434.png|637]]     ![[Pasted image 20261207072252.png|603]]

# 10: **Maps == Dicts**:
## ->
```go
ages := map[string]int{"Ayaan": 17}
ages["Bob"] = 20
val, ok := ages["Bob"] // ok is true if key exists
delete(ages, "Bob")
```
![[Pasted image 20261208005200.png|609]]     ![[Pasted image 20261208010632.png|609]]

## **Mutations/Accessing Dicts**:
![[Pasted image 20261208013425.png|414]]     

## ==🔴**IMPPPPPP**== :
- **Map keys** must be comparable (`==`). **No** slices, maps, or functions.
- **Nested map (`map[string]map[string]int`)** = annoying, because you have to `make()` the inner map every time before writing or it panics.
- **Struct key (`map[Key]int`)** = clean, one-liner:
![[Pasted image 20261208024447.png|483]]  ![[Pasted image 20261208024728.png|457]]   ![[Pasted image 20261208024913.png|492]]

# **11: Advance Functions:**
## -->
- Functions are values in Go — you can pass them as arguments or return them.
![[Pasted image 20261208035947.png|559]]
![[Pasted image 20261208035638.png|556]]  ![[Pasted image 20261208035714.png|686]]

## Defer:
- **`defer`** schedules a function call to run **right before the surrounding function returns** (even on early returns).
- **Main use:** cleanup (`file.Close()`, `conn.Close()`, `mu.Unlock()`) right next to where you open it.
- **Order:** **LIFO** (Last-In, First-Out) — last `defer` runs first.
```go
f, _ := os.Open("file.txt")
defer f.Close() // runs right before function returns
```
 ![[Pasted image 20261208041556.png|575]]         ![[Pasted image 20261208041536.png|823]]

## Closures:
- A **closure** is a function that **captures variables from its outer scope** (if it doesn't use any outer variables, it's just a normal function).
- The **returned function** is the closure; the outer variable (`count` / `doc`) is the **captured variable** it keeps alive across calls.
- Each call to the outer function creates a **separate** copy of that captured variable.
```go  
func counter() func() int {  
    count := 0 // captured variable  
    return func() int { // closure  
        count++  
        return count  
    }  
}  
```
![[Pasted image 20261208042159.png|876]]    ![[Pasted image 20261208042457.png|561]]          


# 12: **Pointers**:
## -->
- **`*T`**: pointer type (holds memory address of a `T`). Zero value is `nil` (dereferencing `nil` panics).
- **`&x`**: get address of `x`.
- **`*p`**: dereference `p` (read/write the value at that address).
- **No pointer arithmetic** (`p++` is illegal in Go).
- **Pointer receivers** (`func (u *User) ...`): use when a method needs to **mutate** the struct (or avoid copying a big struct).
```go
x := 10
p := &x  // *int pointing to x
*p = 20  // x is now 20
```

![[Pasted image 20261208043854.png|629]]  ![[Pasted image 20261208044713.png|507]]


# 13: **Go Routine:**
## **Full Flow**:
- Normally, Go runs line 1, waits for it to finish, then runs line 2. Put `go` in front of a function, and it runs **at the same time** in the background:
- Now you have 2 things running at the same time. How does the background goroutine send a result back? Through a **channel**:
	- `ch <-` = **put in**
	- `<- ch` = **take out** (waits if the pipe is empty)
- **Normal channel (`make(chan string)`):** holds **0** items. Whoever puts data in (`ch <-`) has to **freeze and wait** until someone takes it out (`<-ch`).
- **Buffered channel (`make(chan string, 3)`):** holds **3** items. You can put 3 items in (`ch <-`) **without waiting**, and only freeze if all 3 slots are full.

## **--------------------------------------------------------In Detail Below This ---------------------------------------------------------**

## Go Routine
A **goroutine** is a lightweight thread managed by Go (you can spawn thousands of them cheaply).
- Put `go` in front of any function call to run it **concurrently** in the background.
- **Gotcha:** if `main()` finishes, the program exits immediately and kills all running goroutines.
```go
go sendEmail("user@test.com") // runs in background
fmt.Println("Sent!")          // runs immediately, doesn't wait
```
_(Note: if `main()` finishes first, the program exits and kills background goroutines.)_

## **Channels**
A **channel** is a typed pipe that lets goroutines safely send/receive values and **sync up** without race conditions.
- `ch <- val` = **send**
- `<-ch` = **receive** (and **blocks** until data arrives — which also prevents `main()` from exiting early)
```go
ch := make(chan string) // create channel

go func() {
    ch <- "done!" // SEND into channel (blocks until someone receives)
}()

msg := <-ch // RECEIVE from channel (blocks until someone sends)
fmt.Println(msg) // "done!"
```

![[Pasted image 20261209032718.png]]  ![[Pasted image 20261209015954.png|742]]

## **Buffered Channel:**
By default, channels are **unbuffered** (size 0: sender blocks until receiver is ready). A **buffered** channel holds `N` items before blocking:
**How To Take the Values Out?** --->
- `x := <-ch` pulls **one** item out (First-In, First-Out) and removes it from the channel.
- If the channel is **empty**, `<-ch` freezes and waits until a goroutine sends something.
```go
ch := make(chan int, 2) // holds 2 items without blocking
ch <- 1
ch <- 2
// ch <- 3  <-- would block until someone reads
a := <-ch // 1 (First-In, First-Out)
b := <-ch // 2
```

![[Pasted image 20261209032816.png]]

## **Closing Channels:**
- **`close(ch)`** tells receivers: _"no more values are coming."_
- Needed so `for val := range ch` knows when to stop instead of waiting forever (deadlock).
- Only the **sender** should `close(ch)` (never the receiver).
- **Receiving** from a closed channel returns the zero value (`0`, `""`, `nil`) and `ok == false`.
```go
ch := make(chan int, 2)
ch <- 1
ch <- 2
close(ch) // no more sends allowed

for val := range ch {
    fmt.Println(val) // prints 1, 2, then exits loop cleanly
}
```

![[Pasted image 20261209032801.png|652]]    ![[Pasted image 20261209032848.png|766]]

## **Select:**
- Like `switch`, but for **channels** — waits on multiple channels at once and runs whichever one is ready first.
- If multiple cases are ready at the same time, Go picks one **at random**.
- Adding `default:` makes it **non-blocking** (runs immediately if no channel is ready).
- **Read-only (`<-chan T`):** can **only receive** (`<-ch`), cannot send or `close(ch)`.
- **Write-only (`chan<- T`):** can **only send** (`ch <- val`) and `close(ch)`, cannot receive.
![[Pasted image 20261209034101.png|499]]  ![[Pasted image 20261209034638.png|458]] ![[Pasted image 20261209034842.png|454]]

## **Wait Groups:**
A counter used to wait for a collection of goroutines to finish before continuing (e.g., before `main()` exits).
##### **The 3 Methods**
- `wg.Add(n)` — Increments the counter by `n` (call **before** launching the goroutine).
- `wg.Done()` — Decrements the counter by `1` (usually `defer wg.Done()` at the top of the goroutine).
- `wg.Wait()` — Blocks until the counter hits `0`.
##### Both images are same just the second one is the older version and the image 1 is newer version
![[Pasted image 20261213065156.png|666]]  ![[Pasted image 20261213065211.png|527]]

## **Data Race Bug:**
Occurs when **two or more goroutines** access the **same memory location** concurrently, **at least one** of them is a **write**, and there is **no synchronization**.
##### **Why It's Dangerous:**
- **Silent corruption:** e.g., two goroutines do `count++` at the same time — both read `5`, both write `6`, so one increment is lost.
- **Instant crash on maps:** Concurrent map read/write in Go panics with `fatal error: concurrent map read and map write`.
##### **How to Fix It:**
1. **`sync.Mutex` / `sync.RWMutex`:** Lock around shared state (e.g., inside `Store.Set` / `Store.Get`).
2. **`sync/atomic`:** For simple counters (`atomic.AddInt64`).
3. **Channels:** Share memory by communicating instead of communicating by sharing memory.




### **How to Catch It**
Run with Go's built-in race detector:
```bash
go run -race .

go test -race ./...
```

# **14: Mutexes:**
## -->
- **Mutex** (Mutual Exclusion) = a **lock** so only **1 goroutine** can access/modify shared data at a time (prevents race conditions & map panics).
- Always pair `mu.Lock()` with `defer mu.Unlock()` so it unlocks even if the function returns early.
```go
func protected() {
    mux.Lock()
    defer mux.Unlock()
    // only 1 goroutine can run this at a time
    // any other call to mux.Lock() blocks until Unlock() runs
}

Example Code-->

func (sc safeCounter) inc(key string){
	sc.mux.Lock()
	defer sc.mux.Unlock()
	return sc.counts[key]
}
```
![[Pasted image 20261209040622.png|536]] ![[Pasted image 20261209041434.png|868]]

## **RW Mutex:** Better To Use Then sc.mux.Lock(). Here we can have multiple readers for one lock
- Optimized for **lots of reads, few writes**.
- **`RLock()` / `RUnlock()` (Read Lock):** **many** goroutines can **read** at the same time (as long as nobody is writing).
- **`Lock()` / `Unlock()` (Write Lock):** only **1** goroutine can **write** (blocks all readers and other writers).
```go
var mux sync.RWMutex

func readData() {
    mux.RLock()
    defer mux.RUnlock()
    // multiple goroutines can read here at the same time
}

func writeData() {
    mux.Lock()
    defer mux.Unlock()
    // only 1 goroutine can write here (blocks all readers & writers)
}
```
![[Pasted image 20261209043508.png]]

# **15: Generics:**
## ->
- **Generics** let you write **one** function or struct that works with **multiple types** (instead of duplicating the same code for `int`, `string`, `float64`, etc.).
- `[T any]` = **type parameter** (`T` is a placeholder for whatever type is passed in).
- here T is just a variable name, we could name the type anything like `[MyType any]`
```go
func splitSlice[T any](s []T) ([]T, []T) {
    mid := len(s) / 2
    return s[:mid], s[mid:]
}

a, b := splitSlice([]int{1, 2, 3, 4})       // T becomes int
c, d := splitSlice([]string{"a", "b", "c"}) // T becomes string
```
![[Pasted image 20261209044128.png|589]]     ![[Pasted image 20261209044159.png|575]]  ![[Pasted image 20261209051235.png]]

## **Constraints:**
- **`any`:** literally any type.
- **`comparable`:** any type that supports `==` and `!=` (required for map keys).
- **Custom union:** restrict to specific types:
```go
type Number interface {
    int | float64
}

func add[T Number](a, b T) T {
    return a + b
}
```
![[Pasted image 20261209045647.png|481]]  ![[Pasted image 20261209045720.png|429]] ![[Pasted image 20261209050315.png|512]]

## **Parametric Constraint:**
- A **parametric constraint** is a **generic interface** (an interface that itself takes a type parameter `[T]`).
- Useful when you want an interface whose methods work with **a specific generic type** (like a `store` that sells `book` or `toy`).
```go
type product interface {
    Price() float64
}

// Parametric constraint: an interface that takes a type parameter [P product]
type store[P product] interface {
    Sell(P)
}
```

