It is possible to create custom engines for kemal-session. To do so, you have to create a class that inherits from the abstract class `Session::Engine. This abstract class defines methods that your engine has to provide:

```crystal
def initialize(options : Hash(Symbol, String))
```

Your engine can take a set of optional options upon initializing. For the `FileSystemEngine` this would be the folder to store the sessions in and for a database engine it could be for host, database, user and password.

```crystal
def run_gc
```

This method will be called by Session periodically to clean up old, unremoved sessions. The `FileSystemEngine` simply deletes the corresponding files, a database engine might need to remove entries from a table etc.

```crystal
def int(session_id : String, k: String, v : Int32)
  # set the value of k to v for session session_id in your file, database etc.
end

def int(session_id : String, k: String) : Int32
  # return the value of k for session session_id
end

def int?(session_id : String, k : String) : Int32?
  # return the value of k for session session_id if it is set, otherwise nil
end

def ints(session_id : String) : Hash(String, Int32)
  # return a hash of k => v pairs for session session_id
end
```

All these methods have to be implemented for all supported data types (Int32, String, Bool, Float64, StorableObject). A database engine would have to read/write data to and from tables here.

## StorableObject Details

One of the more unique types that have to be saved in the engine is StorableObject. `StorableObject` is an abstract type that used by the developer to define subclasses in which the instances are saved in session storage. The defined subclasses need to respond to two different methods, `#unserialize` and `.serialize`. When a StorableObject is serialized via the `.serialize` method, it returns a String and that then can be saved by the storage engine. The unserialize class method will recreate an instance of the object defined by the developer. 

The engine must respond to a set of `object` methods handle StorableObject:

```crystal
def object(session_id : String, k: String, v : StorableObject)
  # set the value of k to v for session session_id in your file, database etc.
end

def object(session_id : String, k: String) : StorableObject
  # return the value of k for session session_id
end

def object?(session_id : String, k : String) : StorableObject?
  # return the value of k for session session_id if it is set, otherwise nil
end

def objects(session_id : String) : Hash(String, StorableObject)
  # return a hash of k => v pairs for session session_id
end
```

## Engine Instantiation in kemal-session

If you have created an engine name `MyEngine` you can tell `kemal-session` to use this new engine:

```crystal
Session.config.engine = MyEngine.new({option_for_your_engine: "value"})
```