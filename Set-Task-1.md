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

# Task-2

## Input:

```
s1= {1 ,2 ,3 ,4}
s2= {3 ,4 ,5 ,6}
print(s1,s2)
s3 = s1.union(s2)
print("Union: ",s3)
x= s1.intersection(s2)
print("Intersection: ",x)
p= s1.difference(s2)
print("Difference: ",p)
s= s1.symmetric_difference(s2)
print("Symmetric Difference: ",s)
```

## Output

```
{1, 2, 3, 4} {3, 4, 5, 6}
Union:  {1, 2, 3, 4, 5, 6}
Intersection:  {3, 4}
Difference:  {1, 2}
Symmetric Difference:  {1, 2, 5, 6}
```
