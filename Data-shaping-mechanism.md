### Single resource shaping

Single resource can be shaped by the extension method for `object` class. It's available in the `ObjectExtensions` class:
```csharp
public static ExpandoObject ShapeData<TSource>(this TSource source, string fields)
```
It takes string with fields names as a parameter. Fields names are separated by the comma. It returns `ExpandoObject` with is an object that has only the requested properties.

Example:
```csharp
return Ok(user.ShapeData(fields));
```

***

### Resources collection shaping

Collection can by shaped by the extension method for `IEnumerable` interface. It's available in the `IEnumerableExtensions` class:
```csharp
public static IEnumerable<ExpandoObject> ShapeData<TSource>(this IEnumerable<TSource> source, string fields)
```
It takes string with fields names as a parameter. Fields names are separated by the comma. It returns `IEnumerable` collection of `ExpandoObject` with is an collection of objects that have only the requested properties.

Example:
```csharp
return Ok(users.ShapeData(parameters.Fields));
```

***

### Requested fields checking

URL query may contain names of properties that doesn't exist in the requested type of resource. To check if resource has this properties and can be shaped in the given way, we can use `PropertiesExists` method from `PropertyManager` class:
```csharp
public static bool PropertiesExists<T>(string properties)
```
It takes type of the resource that is to be checked and string with properties names that are desired. Returns true or false, depending on whether all properties exist or not.

Example:
```csharp
if (!PropertyManager.PropertiesExists<User>(parameters.Fields))
{
    return BadRequest();
}
```