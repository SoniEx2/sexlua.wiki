[WIP]

OP_PUSH/POPFENV, 5.1-like function/chunk envs but more powerful
===============================================================
```lua
-- setfenv() sets the default env and overrides all entries on the env stack to point to it
setfenv({print=print})
print "normal stuff"
do -- `do` pushes the current env on the env stack (duplicates it)
  -- `pushfenv` translates to an opcode that pushes the new env, and also pops the current env, so we can handle `do...end`
  pushfenv {print=function() -- inherits current env, in this case we haven't set the env yet
    print "not normal" -- so we can use the old print like this
    -- env stacks are per chunk, functions create new chunks.
  end}
  print() -- prints "not normal"
end -- `end` pops the current env
print "normal stuff, again"
```