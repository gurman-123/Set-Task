# Set-Task

# Task-1

## Input:

```
s = {"apple","banana","cherry"}
print("Initial fruits set: ",s)
s.add("mango")
print("After adding mango: ",s)
s3= {"orange","grapes"}
s.update(s3)
print("After adding multiple:",s)
s.remove("banana")
print("After removing banana:",s)
s.discard("kiwi")
print("After discarding kiwi (no error):",s)
s2={"mango","papaya","pineapple"}
s4= s.union(s2)
print("Union:",s4)
s5= s.intersection(s2)
print("Intersection:",s5)
x= s.difference(s2)
print("Difference:",x)
print("Length of fruits:",len(s))
s.clear()
print("Tropical after clear:",s)
```

## Output:

```
Initial fruits set:  {'banana', 'apple', 'cherry'}
After adding mango:  {'banana', 'mango', 'apple', 'cherry'}
After adding multiple: {'grapes', 'mango', 'apple', 'cherry', 'orange', 'banana'}
After removing banana: {'grapes', 'mango', 'apple', 'cherry', 'orange'}
After discarding kiwi (no error): {'grapes', 'mango', 'apple', 'cherry', 'orange'}
Union: {'grapes', 'pineapple', 'papaya', 'mango', 'apple', 'cherry', 'orange'}
Intersection: {'mango'}
Difference: {'orange', 'grapes', 'apple', 'cherry'}
Length of fruits: 5
Tropical after clear: set()
```
