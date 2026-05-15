# API: MMAPI::Object::GetCategoryIdFromInternalName

> [[API Reference|API-Reference]] / [[MMAPI::Object|API-MMAPI-Object]]

Gets an object category ID from an internal category name.

## Syntax

```cpp
YYTK::RValue GetCategoryIdFromInternalName(const std::string& internal_name);
```

## Parameters

#### internal_name

The internal object category name to look up.

## Usage

```cpp
YYTK::RValue category_id = MMAPI::Object::GetCategoryIdFromInternalName("rock");
```

## Return Value

Returns the object category ID as a `YYTK::RValue`. Returns an undefined `YYTK::RValue` if the category is not found.
