### Working with Multiple Processes
##### A Simple Process
```elixir
defmodule SpawnBasic do
  def greet do
    IO.puts "Hello"
  end
end
```

Now lets run it in a separate process.
``` elixir
iex> spawn(SpawnBasic, :greet, [])
Hello
#PID<0.42.0>
```
The spawn return a process identifier called PID.

