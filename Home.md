# Preparation
Go to https://potterapi.com/ and sign-up for an API-Key. 
Replace the `<INSERT API-KEY HERE>` with your key in the creds.py file:
```Python
api_key="<INSERT API-KEY HERE>"
```
# How to use
## Random Harry-Potter-Character
The following code-snippet will return a random _Harry-Potter-Character_:
```Python
from rand_hp import rand_hpc
random_character=rand_hpc()
```
## Random Harry-Potter-Spell
The following code-snippet will return a random _Harry-Potter-Spell_:
```Python
from rand_hp import rand_spell
random_spell=rand_spell()
```