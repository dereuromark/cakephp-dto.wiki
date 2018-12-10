# Tmp Notes 


## Mark

Open Prio High to finalize:

- Make toArray() and fromArray() work with complex collections (and count > 0)
- Add tests for validation
- Implement serialize() deserialize() methods (using Json as intermediate?) for deep and complex arrays/objects

### Union types
Do we want to support union types: `string|int`/`string|int[]` etc?
Currently one would just use `mixed`. But it could be easily added.

### refactor
Do we need to split the Builder more cleanly? into parsing and validation?
also, the building could be done with a stack of parsers, to have a more clear way of processing.

Do we want to use DTOs or some objects instead of arrays inside Builder?

    Definitions => Definition

Would make it a lot cleaner IMO if those would come in from the parse() result.

### bool xml keys
Do we want them to be renamed to `is...` pattern? `isImmutable`, `isAssociative`, `isCollection` etc?
With a DTO for our internal fields, this would easily be resolved with it.

### get($field), set($field), has($field)
If you have the keys, single lookups via these convenience methods could be useful, compared to the manual inflection to find the method name.

Basically we generate sth like
```php
	/**
	 * @param string $field
	 * @param string $type
	 * @return bool
	 * @throws \RuntimeException
	 */
	public function has($field, $type = self::TYPE_DEFAULT) {
		if ($type !== self::TYPE_DEFAULT) {
			$field = $this->field($field, $type);
		}
		if (!isset($this->_keyMap[$field]['dashed'])) {
			throw new RuntimeException('Field does not exist: ' . $field);
		}
		$method = 'get' . ucfirst($this->_keyMap[$field]['dashed']);

		return $this->$method();
	}

	/**
	 * @param string $field
	 * @param string $type
	 * @return mixed
	 * @throws \RuntimeException
	 */
	public function get($field, $type = self::TYPE_DEFAULT) {
		if ($type !== self::TYPE_DEFAULT) {
			$field = $this->field($field, $type);
		}
		if (!isset($this->_keyMap[$field]['dashed'])) {
			throw new RuntimeException('Field does not exist: ' . $field);
		}
		$method = 'get' . ucfirst($this->_keyMap[$field]['dashed']);

		return $this->$method();
	}

	/**
	 * @param string $field
	 * @param string $type
	 * @return $this
	 * @throws \RuntimeException
	 */
	public function set($field, $type = self::TYPE_DEFAULT) {
		if ($type !== self::TYPE_DEFAULT) {
			$field = $this->field($field, $type);
		}
		if (!isset($this->_keyMap[$field]['dashed'])) {
			throw new RuntimeException('Field does not exist: ' . $field);
		}

		$method = 'set' . ucfirst($this->_keyMap[$field]['dashed']);
		$this->$method($field);

		return $this;
	}
```

Do we want to add it?
This cannot do specific typehinting, though, only internally then.

### array vs []
Right now only `array` is allowed and is a not collection itself

Do we semantically make a difference here?
- `array` => no collection/list, but simple setter/getter (nullable)
- `[]` is a collection/list with adding etc (not nullable) - but e.g. `int[]` also isnt right now.. 

### ArrayAccess
You can do `$myDto['fieldName']` right now.

- Do we annotate it or remove this feature?

### Property

Annotated as `@property-read int $id` one could implement __...() methods and read, write access this way.
Do we want that?

- Do we need a field() method exposed to transform under_score or dashed-case into camelBacked?

```
$field = $myDto->field('my_field', $myDto::TYPE_DASHED); // gives us myField
$myDto->$field // gives us the value
```
Also maybe isset() check could be resolved here - doesnt need the get($field), has($field) checks above then, but also still would need `set($field)` or `with($field)` for setting.

### ignoreMissing
Should this be disabled by default instead for usability? 
The current one is just for being strict here.

### serialize
should we remove the interface for immutable? not really true as non static method (clones anyway).

### missing DI/factory
you can see from the shell setup, that Cake really is missing some factory or DI system
manually creating them on the fly inside communication layer is just annoying.
not sure what we could do here.

### associative collections
also add enum implementations?
I feel like an Enum would also be a VO (Value Object) instead.
