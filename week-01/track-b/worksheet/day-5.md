# Track B — Day 5 Worksheet — Iterators, generators, decorators

**Name:** Kavya Srivastava  **GitHub handle:** https://github.com/kavyasrivastava769-bot
**Track:** Track B (Advanced Python)  **Day:** 5  **Date:** Friday 16 Oct 2026

> Fill in the gaps. Run every program and paste the **real** output.

---

## Question 1 — A generator

Write a generator `countdown(n)` that `yield`s numbers from `n` down to `1`. Consume it with a `for`
loop.

**Your code:**

```python
def countdown(n):
    while n >= 1:
        yield n
        n -= 1

for num in countdown(5):
    print(num)
# write your program here


```

**Output (n = 5):**

```
5
4
3
2
1
```

**What is the difference between this and returning a list of the same numbers?**
A generator is better for large sequences because it generates values only when needed, while a list stores every value upfront.

---

## Question 2 — A timing decorator

Write a decorator `timer` that prints how long the decorated function took (use `time.perf_counter()`).
Apply it to a function that sums the numbers 1 to 1,000,000.

**Your code:**

```python
# write your program here
import time
from functools import wraps

def timer(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        start = time.perf_counter()
        result = func(*args, **kwargs)
        end = time.perf_counter()
        print(f"Execution time: {end - start:.6f} seconds")
        return result
    return wrapper

@timer
def sum_numbers():
    return sum(range(1, 1_000_001))

print("Sum:", sum_numbers())


```

**Output:**

```
Execution time: 0.0XXXXX seconds
Sum: 500000500000
```

---

## Question 3 — Case study: streaming a large file

Write a generator that yields one line at a time from a text file, and use it to count lines and the
number of characters **without** reading the whole file into memory.

**Your code:**

```sample.txt
Hello World
Python is fun
Welcome ```


```python
# write your program here
def read_lines(filename):
    with open(filename, "r") as file:
        for line in file:
            yield line

line_count = 0
char_count = 0

for line in read_lines("sample.txt"):
    line_count += 1
    char_count += len(line)

print("Total lines:", line_count)
print("Total characters:", char_count)


```

**Output:**

```
Total lines: 3
Total characters: 35
```

**Why does a generator use far less memory than `f.readlines()` on a large file?**
A generator reads and yields one line at a time, so it doesn't store the entire file in memory.

In contrast, f.readlines() reads all lines and stores them in a list in memory at once.

Therefore, generators use far less memory for large files because they process data one line at a time.