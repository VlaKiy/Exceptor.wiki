# Exceptor 2.1.0
Date of release: **31.05.2023**

## New features
### ThrowIfNull (Array)

Now you can load as **many arguments** as you like into the function and it will check everything for **null**.

```csharp
ThrowIfNull(params object[] objects)
```

**Example:**
```csharp
private void DoSomething(GameObject first, GameObject second, Transform third) 
{
	ThrowIfNull(first, second, third);
}
```


***

### ThrowIfValid (Array)

Now you can load as **many conditions** as you like into the function and it will check everything for **TRUE**.

```csharp
ThrowIfValid(params bool[] conditions)
```

**Example:**
```csharp
private void DoSomething(bool first, bool second, bool third) 
{
	ThrowIfValid(first, second, third);
}
```

***

### ThrowIfInvalid (Array)

Now you can load as **many conditions** as you like into the function and it will check everything for **FALSE**.

```csharp
ThrowIfInvalid (params bool[] conditions)
```

**Example:**
```csharp
private void DoSomething(bool first, bool second, bool third) 
{
	ThrowIfInvalid (first, second, third);
}
```
