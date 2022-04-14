### value types
`null`
`boolean`
`n_double`
`n_int32`
`n_int64`
`n_uint64`
`string`
`binary`
`array`
`object`

### constructors
```cpp
value(type)                         // creates empty, non-initialized value with specific type
value(bool)                         // creates bool value
value(int_type)                     // any signed/unsigned integer or float value whose size does not exceed sizeof(int64_t)
value(string_type)                  // char const* or std::string
value(bytes_t)                      // binary data as json::bytes_t
value(std::initializer_list<value>) // for creating arrays
````
### type checks
```cpp
type get_type() // returns type of value
bool is(enum type)
bool is_null()
bool is_bool()
bool is_number() // returns true for types n_double, n_int32, n_int64 and n_uint64
bool is_double()
bool is_int32()
bool is_int64()
bool is_uint64()
bool is_string()
bool is_array()
bool is_object()
bool is_binary()
```
### type casts
```cpp
template <typename T> operator T () const; // implicit cast to any type
template <typename T> T as() const         // explicit cast to specific type
```
### object access
```cpp
value const&       operator () (std::string const& key) const // returns null value if key does not exist
value&             operator () (std::string const& key)       // creates new key-value pair if key does not exist (implicitly converts 'this' to object)
bool               has_key(std::string const& key) const
void               remove_key(std::string const& key)
obj_order_t const& object() const                             // returns iteratable key-value pairs
size_t             size() const                               // returns number of key-value pairs in object
```
### array access
```cpp
value const& operator [] (std::size_t index) const // returns null value if index is out of array bounds
value& operator [] (std::size_t index)             // implicitly converts 'this' to array and resizes it to index+1 if needed
value&         append(value const& v = value())    // implicitly converts 'this' to array
value&         append(value&& v)                   // implicitly converts 'this' to array
array_t const& array() const                       // returns iteratable array of values
size_t         size() const                        // returns number of elements in array
```
### parsing
If parsing error occurs all methods returns false and stores error message in 'errors' if it is not null.
```cpp
bool from_string(char const* str, std::string* errors = nullptr)         // parses json string
bool from_json_file(char const* filename, std::string* errors = nullptr) // parses text file as json string
bool from_bytes(bytes_t const& data, std::string* errors = nullptr)      // parses binary data as bson
bool from_bson_file(char const* filename, std::string* errors = nullptr) // parses binary file as bson
```
### serialization
```cpp
char const* to_string(serialize_options const& options = serialize_options()) const                          // serializes 'this' to json string
bool        to_json_file(char const* filename, serialize_options const& options = serialize_options()) const // writes 'this' as json string to file
bytes_t     to_bytes() const                                                                                 // serializes 'this' to bson binary data
bool        to_bson_file(char const* filename) const                                                         // writes 'this' as bson binary data to file

```
JSON serialization has following options:
```cpp
struct serialize_options
{
	bool        pretty_print      = true;
	bool        java_style_braces = false;
	bool        utf8_escaping     = true;
	std::string indent            = "  ";
	int         number_precision  = 2;
}
```