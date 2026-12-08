# For Revision- https://youtu.be/8uiZC0l4Ajw?si=iI62yRa1z77iFrUL
# 1: String
### fmt.Println leave a line at the end, Printf formats the string means we can do operations like %v and %T and Print is raw
![[Pasted image 20261206045434.png|615]]         ![[Pasted image 20261206045540.png|293]]        ![[Pasted image 20261206045550.png|444]]

## %T: DataType of Variable:
![[Pasted image 20261206061543.png|653]]

## %v: Default Repersentation:
 ### ![[Pasted image 20261206054609.png|667]]  **==🔴%v is replaced by the first parameter that comes after the template==**

## %s:
![[Pasted image 20261206054642.png|647]]

## %d: as in C++ makes it a number, without it would have shown binary like in second image

![[Pasted image 20261206054849.png|653]]                                         ![[Pasted image 20261206055111.png|323]]

## %f:
![[Pasted image 20261206055154.png]]

### Sprintf:  `fmt.Sprintf` formats the string just like `Printf`, but **returns it as a `string`** instead of printing it:

![[Pasted image 20261206055907.png|730]]           ![[Pasted image 20261207050247.png|501]]


# 2: DataTypes
##### unint: is just ints with only positive numbers, float is normal, also the number after the the datatypes are just their size/room in bits. Rune is one character of a string. If for eg we make a variable of data type int, uint it will by default alias to the int32 or int 64 datatype depending on the cpu architecture
- `rune` is an alias for **`int32`** (a Unicode code point — which is why it can hold emojis, not just ASCII).
- `byte` is an alias for **`uint8`** (0–255).
![[Pasted image 20261206051455.png|386]]  ![[Pasted image 20261206052325.png|531]] ![[Pasted image 20261206052518.png|388]]

### we can declare like this too-> 
![[Pasted image 20261206052618.png|561]] ![[Pasted image 20261206053117.png|458]] ![[Pasted image 20261206053728.png|421]]

### %T here tells go to print the type of the variable rather then the value
![[Pasted image 20261206052926.png|1115]]

### We can convert the variables to another datatype like this 
![[Pasted image 20261206053613.png|771]]

### Constants as in Const:

![[Pasted image 20261206053931.png|660]] 

# 3: Conditionals : IF/ELSE
#### we can use the syntax which is in second image which is useful cause the length variable's scope is only till the if condition
![[Pasted image 20261206060342.png|588]]  ![[Pasted image 20261206061042.png|835]]

# 4: Functions: This Is Basically Type Script But Better
![[Pasted image 20261206061653.png|537]]  ![[Pasted image 20261206061924.png|423]]  ![[Pasted image 20261206062410.png|434]]

#### Multiple Return Values                                                                                      In here the `_` is not just a name but is the variable that is literally ignored by the compiler
![[Pasted image 20261206063547.png|570]]                     ![[Pasted image 20261206063634.png|720]]

###    ==🔴A Crazy Good Shortcut==  : But is advised not to use this 
![[Pasted image 20261206064151.png|442]]

# 5: Structs: A custom data type that groups related fields (variables) together — _what something has_.
![[Pasted image 20261206065234.png|459]]  ![[Pasted image 20261206065255.png|490]] ![[Pasted image 20261206065537.png|461]]

### Anonymous Structs: ==🔴Should Avoid==
![[Pasted image 20261206065644.png|642]]   ![[Pasted image 20261206065717.png|695]]

### Embedded Structs: Basically Inheritance but not truly cause go is not a oop lang so its not the work but basically the same lvl of working
![[Pasted image 20261206065846.png|701]]   ![[Pasted image 20261207001038.png|507]]

### Methods Of Structs: func (r rect) area () int{} is how we create a method
![[Pasted image 20261207001415.png|489]]                              ![[Pasted image 20261207002946.png|609]]

## ==🔴IMP!!!:==
![[Pasted image 20261207003457.png|513]]      ![[Pasted image 20261207003438.png|892]]

# 6: Interfaces: A contract listing a set of method signatures — _what something can do_ (any struct that implements those methods automatically satisfies it). ==🔴The Second image is a really good example of interfaces== 
###### great to me in go interfaces are implemented implicitly and what that means is when we have a type like in our last example we had the rectangle type that implemented the shape interface we never had to explicitly write anywhere on the rectangle struct that it was intended to implement the shape interface because it satisfied all the requirements of the shape interface it just kind of automatically implemented it and that's fairly unique to go in a language like Java we might have to write something like this um we could take a look at
![[Pasted image 20261207005510.png|373]]   ![[Pasted image 20261207013154.png|698]]

## Multiple Interfaces:
A single struct can satisfy multiple interfaces at once — having extra methods never breaks an interface.
- If Interface A (`expense`) requires `cost()` and Interface B (`printer`) requires `print()`, a struct with both `cost()` and `print()` satisfies **both** `expense` and `printer`.
- A function like `func test(e expense, p printer)` can take two different structs, or the **same** struct passed for both arguments if it implements both interfaces.
- And then to call the function of the interface that is in this case test we will call it by test(e,e) cause the `email` struct (`e`) implements **both** `cost()` (so it qualifies as an `expense`) and `print()` (so it qualifies as a `printer`).
![[Pasted image 20261207015619.png|565]]     ![[Pasted image 20261207023526.png|814]] 
                 ![[Pasted image 20261207033937.png]]

### Type Assertions:  
Unwraps an interface value back into its underlying concrete struct type at runtime so you can access struct-specific fields or handle a specific type differently.
- Syntax: `val, ok := iface.(ConcreteType)` (`ok` is `true` if it matches, `false` if not).

![[Pasted image 20261207031344.png|592]]  ![[Pasted image 20261207031353.png|796]]

# 7: Error Handling:
Go has no `try/catch`. Errors are just **values** returned from functions using the built-in `error` interface (`Error() string`).

- Functions return `(result, error)`.
- `nil` means no error; anything else means an error happened.
- You must explicitly check `if err != nil` right after calling a function.
- `err` only catches errors that a function explicitly returns — unexpected crashes (divide by zero, nil pointer) are **panics** and still crash the program.

![[Pasted image 20261207040124.png|493]]   ![[Pasted image 20261207040336.png|856]]

### Creating Our Own Error:
Since `error` is just an interface (`Error() string`), any struct with an `Error() string` method automatically satisfies `error` and can be returned as one.
- Useful when you want to attach extra data (like `name`, status codes, etc.) to an error instead of just a plain string.
- Second Image just uses the same interface thingy in simpler ways and just to return a string as a error......

![[Pasted image 20261207050845.png]]   ![[Pasted image 20261207051207.png|557]]

# 8: Loops: For Loops In Go can omit any section, and every section is optional

![[Pasted image 20261207052750.png|415]] ![[Pasted image 20261207052822.png|528]]  ![[Pasted image 20261207052905.png|485]]

# 9: **Slices**:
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

### Variadic Function:                                                                                              Spread Operators:
![[Pasted image 20261207070045.png|605]]      ![[Pasted image 20261207070119.png|807]]

### Append:                                                                                                                       Range: Like in python to iterate over value in a slice
![[Pasted image 20261207070434.png|637]]     ![[Pasted image 20261207072252.png|603]]

# 10: **Maps == Dicts**:
![[Pasted image 20261208005200.png|609]]     ![[Pasted image 20261208010632.png|609]]

### **Mutations/Accessing Dicts**:
![[Pasted image 20261208013425.png|414]]     

## ==🔴**IMPPPPPP**== :
- **Map keys** must be comparable (`==`). **No** slices, maps, or functions.
- **Nested map (`map[string]map[string]int`)** = annoying, because you have to `make()` the inner map every time before writing or it panics.
- **Struct key (`map[Key]int`)** = clean, one-liner:
![[Pasted image 20261208024447.png|483]]  ![[Pasted image 20261208024728.png|457]]   ![[Pasted image 20261208024913.png|492]]

# 11: Advance Functions:
![[Pasted image 20261208035947.png|559]]
![[Pasted image 20261208035638.png|556]]  ![[Pasted image 20261208035714.png|686]]

### Defer:
- **`defer`** schedules a function call to run **right before the surrounding function returns** (even on early returns).
- **Main use:** cleanup (`file.Close()`, `conn.Close()`, `mu.Unlock()`) right next to where you open it.
- **Order:** **LIFO** (Last-In, First-Out) — last `defer` runs first.
 ![[Pasted image 20261208041556.png|575]]         ![[Pasted image 20261208041536.png|823]]

### Closures:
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
- **`*T`**: pointer type (holds memory address of a `T`). Zero value is `nil` (dereferencing `nil` panics).
- **`&x`**: get address of `x`.
- **`*p`**: dereference `p` (read/write the value at that address).
- **No pointer arithmetic** (`p++` is illegal in Go).
- **Pointer receivers** (`func (u *User) ...`): use when a method needs to **mutate** the struct (or avoid copying a big struct).
- x := 10              p := &x  // *int pointing to x            *p = 20  // x is now 20

![[Pasted image 20261208043854.png|629]]  ![[Pasted image 20261208044713.png|507]]


# 13: **Go Routes:**
A **goroutine** is a lightweight thread managed by Go (you can spawn thousands of them cheaply).
- Put `go` in front of any function call to run it **concurrently** in the background.
- **Gotcha:** if `main()` finishes, the program exits immediately and kills all running goroutines.
```go
go sendEmail("user@test.com") // runs in background
fmt.Println("Sent!")          // runs immediately, doesn't wait
```
_(Note: if `main()` finishes first, the program exits and kills background goroutines.)_

### **Channels**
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

![[Pasted image 20261209015936.png|638]]  ![[Pasted image 20261209015954.png|742]]

