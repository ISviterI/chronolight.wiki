Chronolight Documentation (1.1.0)


# Installation

```bash
pip install chronolight
```

# API Reference

## Timeline
Main class for creating timelines


### `.call(function, *args, **kwargs)`
Calls a function

### `.wait(seconds:float)`
Waits N seconds in timeline

### `.run(threaded:bool)`
Runs the timeline

## `.delay(seconds:float, function, *args, **kwargs)`
Waits N seconds and then activates threaded function

## `.after_delay(seconds:float, function, *args, **kwargs)`
Same as `.delay()` but it doesn't activate threaded function but returns the returned value

## Chain
Main class for building chains

### `.then(seconds:float, function, *args, **kwargs)`
Same as `.delay()`, returns `self` also activates only if the last result was true

### `.then_if(seconds:float, function, result, *args, **kwargs))`
Same as `.then()`, compares the last result from `.then()` with `result` argument

### `.then_else(seconds:float, function, *args, **kwargs)`
Same as `.then()`, only works if the last result from `.then_if()` was false

# Quick start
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

# Advanced start
```python
import chronolight as cl

# bruh

def bruh(three:bool=False):
    if three:
        print("bruh3")
    else:
        print("bruh")
    return 5

# creating timeline

tl = cl.Timeline()
tl.call(bruh)
tl.wait(1)
tl.call(bruh, True)
tl.run(True)

# creating chain

cl.Chain(1,lambda: print("bruh1")).then(1,lambda: print("bruh2")).then(1,bruh, True).then_if(1,lambda:print("gud bruh"),5).then_else(1,lambda:print("not gud bruh"))

# using delay and after_delay

cl.delay(2,bruh,three=True)
print(cl.after_delay(1,bruh))
```