Python has built-in support for complex numbers through the `complex` type. This lets you work with complex numbers directly in your code.

# Creating Complex Numbers

There are two ways to create complex numbers in Python:

## Using the `complex()` Function

Pass the real and imaginary parts as arguments:

```py-cell
c1 = complex(1, 2)      # 1 + 2i
c2 = complex(0, 5)      # 5i
c3 = complex(3, 0)      # 3 (same as the number 3, but as complex)

print(c1)
print(c2)
print(c3)
```

## Using the j Notation

In Python, `j` (not i) represents the imaginary unit. You can write complex numbers directly using this notation:

```py-cell
c1 = 1.1 + 2j     # 1.1 + 2i
c2 = 5j          # 5i (purely imaginary)
c3 = 3           # Real number (can be treated as 3 + 0j)

print(c1)
print(c2)
```

Note that `j` is used instead of `i` for historical reasons (originally to avoid confusion with the variable `i` in some programming contexts).

# Accessing Real and Imaginary Parts

You can access the real and imaginary parts of a complex number using the `.real`{.python} and `.imag`{.python} attributes:

```py-cell
c = 3 + 4j

print(c.real)
print(c.imag)
```

# Using Complex Numbers

Once created, complex numbers can be used in arithmetic operations, passed to functions, and stored in variables just like any other numeric type.
