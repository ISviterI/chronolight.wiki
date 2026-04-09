# Chronolight Documentation (1.6.1)

## Installation

```bash
pip install chronolight
```

---

## API Reference

### `@delayed(seconds:float)`
Same as `.delay()` but used as decorator

### `.delay(seconds: float, func, *args, **kwargs)`
Waits for `seconds` seconds and executes `func`.  
- Supports **sync** and **async** functions.  
- Executes in a separate thread or asyncio task if needed.
- Can be cancelled by using `.cancel()`

```python
from chronolight import delay

delay(2, lambda: print("Executed after 2 seconds"))
```

---

### `.on_error(func, callback, *args, **kwargs)`
Tries `func` with `*args` and `**kwargs` and executes `callback` if error occured
- Also can be used as decorator if `func==None`

```python
import chronolight as cl

def plus(num):
    num += 1
    return num

def if_error(error):
    print(error)

cl.on_error(plus, if_error, "0")
```

---

### `after_delay(seconds: float, func, *args, **kwargs)`
Waits for `seconds` seconds, executes `func`, and **returns the result**.  
- Blocks the current thread until the function finishes.  

```python
from chronolight import after_delay

result = after_delay(1, lambda: 5+5)
print(result)  # 10
```

---

### **EventEmitter**
A class for emitting and creating events.

#### `.on(name:str,func)`
Adds function with name to self.events (Can add multiple events on one name)

#### `.emit(name:str,*args,**kwargs)`
Executes functions from self.events

#### `.once(name:str,func)`
Same as `.on()` but can be emitted only once

#### `.off(name:str,func)`
Deletes function from name

---

### **Timeline**
A class for sequentially scheduling function calls and delays.

#### `.call(function, *args, **kwargs)`
Adds a function to the timeline.  

#### `.wait(seconds: float)`
Adds a delay to the timeline.  

#### `.run(threaded: bool = False)`
Executes all actions in the timeline.  
- `threaded=True` uses threads/async delay; `threaded=False` blocks the main thread.

#### `.repeat(times: int = 2, threaded: bool = False)`
Repeats the timeline `times` times.  

#### `.reverse()`
Reverses the order of actions.  

#### `.pause()` and `.resume()`
Pauses or resumes the timeline during execution.

#### `.visualise()`
Prints all the actions and when they are activated

#### `.copy()`
Returns copy of Timeline, good for samples

#### `.add_eventemitter(eventemitter)`
Adds EventEmitter to the timeline, it activates events: run (when `.run()` is activated), call and wait

#### `.every(seconds:float,func=None,times:int=1,until=None,*args,**kwargs)`
Adds delay to timeline and then calls `func` in timeline if `until` is None `times` times
But if `until` is not None it adds as an action to self.actions in timeline
and calls func every `seconds` seconds until `until` is True

#### `.clear()`
Clears actions in Timeline

#### `.length()`
Returns actions length

---

### **AsyncTimeline**
Same as `Timeline` class but with async functions

---
### **Chain(seconds: float, function, logging:bool *args, **kwargs)**
A class for chaining multiple delayed functions with conditional logic.

#### `.then(seconds: float, function, *args, **kwargs)`
Executes `function` after `seconds`. Returns `self` for chaining.  

#### `.then_if(seconds: float, function, result, *args, **kwargs)`
Executes `function` only if the last `.then()` returned `result`.  

#### `.then_else(seconds: float, function, *args, **kwargs)`
Executes `function` if the last `.then_if()` returned false.

---

## Quick Start

```python
import chronolight as cl

# using delay

cl.delay(1,lambda: print("1 second"))

# using timeline

tl = cl.Timeline()
tl.call(lambda: print("Timeline start"))
tl.wait(2)
tl.call(lambda: print("Timeline end"))
tl.run()

print("Timeline end 2")

# pretty cool right?
```

---

## Notes

- All `delay` functions support **asyncio coroutines** and regular functions.  
- CLI commands allow using Chronolight **without writing Python scripts**.  
- Timeline and Chain support threaded execution, pausing, repeating, and conditional flows.