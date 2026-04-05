### Dashcode examples (By creator)

# Advanced start (1.1.0):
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

# Animation (1.2.0):
```python
import chronolight as cl

def boom():
    for lol in range(100):
        print("\n")

tl = cl.Timeline()

tookwings = False
maxvalue = 9
torchguy = "  o\n -|-! \n _|_"
torchguyandwings = "  o\n -|-!          <->\n _|_"
torchguyandrealwings = "  o\n <|>! \n _|_"
boom()
print("ooo wings!")
print(torchguyandwings)

def walk(value:int):
    boom()
    text = ""
    for igu in range(value):
        text += " "
    text += "  o\n "
    for igu in range(value):
        text += " "
    if not tookwings:
        text += "-|-! "
    else:
        text += "<|>! "
    if not tookwings:
        for igu in range(maxvalue - value):
            text += " "
        text += "<->"
    text += "\n "
    for igu in range(value):
        text += " "
    text += "_|_"
    print(text)

def jump(value:int):
    boom()
    print(torchguyandrealwings + "\n" * value)

tl.wait(2)

for i in range(10):
    tl.call(walk, i)
    tl.wait(0.6)

tl.run()
tl.reverse()
tookwings = True
tl.run()

jumptl = cl.Timeline()
jumptl.call(lambda: boom())
jumptl.call(lambda: print("Yay I can fly now!"))
jumptl.call(lambda: print(torchguyandrealwings))
jumptl.wait(2)
for i in range(10):
    jumptl.call(jump, i)
    jumptl.wait(0.6)
jumptl.run()
```