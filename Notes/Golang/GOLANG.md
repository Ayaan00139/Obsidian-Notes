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

![[Pasted image 20261206055907.png|576]]


# 2: DataTypes
##### unint: is just ints with only positive numbers, float is normal, also the number after the the datatypes are just their size/room in bits. Rune is one character of a string. If for eg we make a variable of data type int, uint it will by default alias to the int32 or int 64 datatype depending on the cpu architecture
![[Pasted image 20261206051455.png|386]]  ![[Pasted image 20261206052325.png|531]] ![[Pasted image 20261206052518.png|388]]

### we can declare like this too-> 
![[Pasted image 20261206052618.png|561]] ![[Pasted image 20261206053117.png|458]] ![[Pasted image 20261206053728.png|421]]

### %T here tells go to print the type of the variable rather then the value
![[Pasted image 20261206052926.png|1115]]

### We can convert the variables to another datatype like this 
![[Pasted image 20261206053613.png|771]]

### Constants as in Const:

![[Pasted image 20261206053931.png|660]] 

# 3: Conditionals :
#### we can use the syntax which is in second image which is useful cause the length variable's scope is only till the if condition
![[Pasted image 20261206060342.png|588]]  ![[Pasted image 20261206061042.png|835]]

# 4: Functions: This Is Basically Type Script But Better
![[Pasted image 20261206061653.png|537]]  ![[Pasted image 20261206061924.png|423]]  ![[Pasted image 20261206062410.png|434]]

#### Multiple Return Values                                                                                      In here the `_` is not just a name but is the variable that is literally ignored by the compiler
![[Pasted image 20261206063547.png|570]]                     ![[Pasted image 20261206063634.png|720]]

###    ==🔴A Crazy Good Shortcut==  : But is advised not to use this 
![[Pasted image 20261206064151.png|442]]

# 5: Structs:
![[Pasted image 20261206065234.png|459]]  ![[Pasted image 20261206065255.png|490]] ![[Pasted image 20261206065537.png|461]]

### Anonymous Structs: ==🔴Should Avoid==
![[Pasted image 20261206065644.png|642]]   ![[Pasted image 20261206065717.png|695]]

### Embedded Structs: Basically Inheritance but not truly cause go is not a oop lang so its not the work but basically the same lvl of working
![[Pasted image 20261206065846.png|649]]


