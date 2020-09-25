# The Memory Object

## What is it?

The Memory Object (MO) is a helpful API that will save data in between deployments. That is, if you save data for version 1 of your bot and push version 2, your data will still be there, waiting for you!

It's also a cross-language API; if you switch from the Python to the Java API or vice-versa, the Memory Object provides similar functionality.

## The API

Currently, the Memory Object supports storing `string`, `int`, `boolean`, and `double` types.

## Java

- `int getValueInt(String key)`
- `double getValueDouble(String key)`
- `boolean getValueBoolean(String key)`
- `String getValueString(String key)`

These functions return the specified value stored at string `key`. If `key` is not a valid key, or there is no `key` _for the specific return type of the function_, we return a default value of that type. 
- `getValueInt("myInt")` will return `10`, e.g.
- `getValueInt("myString")` will return `0`, even if such a key existed.

## Python

- `(val, is_type: bool) get_value(key, data_type)`

This function will return a tuple, where element `0` is the value found at `key`, and `is_type` is a boolean which is `True` iff `key` exists and the value at `key` matches the `data_type`
- `get_value("myInt", int)` will return `(10, True)`
- `get_value("noSuchKey", str)` will return `("", False)`
- `get_value("myInt", bool)` will return `(10, False)`

## Both Languages

- `bool remove_key(String key)` 

This function returns `True` iff the `key` exists and is successfully removed.

- `SetValueResult set_value(String key, Object value)`

Returns an enum `SetValueResult`, which can hold the following values
- `OPERATION_SUCCESS` if the key was properly set
- `REDIS_NOT_CONNECTED` if there is a connection error with the Memory Object. If this happens frequently, please let us know! 
- `INVALID_OBJECT_TYPE` if the type of `value` is not `String`, `int`, `double`, or `boolean`