# Phase 1: Enigma Simulator

This is a **Enigma-inspired Simulator** for Computer Programming I class assignment.

Phase 1 includes:
- `enigma_starter_simplified.py` - code that complete all TODO 
- `test_enigma_public_simplified.py`

## Class

### Class Plugboard
#### Attributes
- `_pairs`: stored pairs of letter that will use to swap

#### Methods
- `swap(signal)`: return the pair of the input, if there are none, return itself.
- read-only @property pairs 

### Class Rotor
#### Attributes
- `_name`: name of the rotor.
- `_forward`: the permutation wiring in form of tuple of index.
- `_reverse`: the wiring in reverse
- `_notch`: the notch(turnover window) of the rotor
- `_at_notch`: bool whether it is at its notch position or not.
- `_position`: current window of the rotor

#### Methods
- `advance()`: move the rotor's position by one.
- `forward()`: return an index of letter that get in forward.
- `backward()`: return an index of the letter backward.
- position getter/setter
- read-only name
- `at_notch`: bool of whether the position is at its notch or not.


### Class Reflector
#### Attributes
- `_mapping`: mapping of the index of each letter in reflector
#### Methods
- `reflect(signal)` return the letter reflected.

### Class EnigmaMachine
#### Attributes
- `_left`: the left rotor
- `_middle`: the middle rotor
- `_right`: the right rotor
- `_reflector`: the reflector used
- `_plugboard`: the plug board
- `_positions`: the positions of all rotors
#### Methods
- `_step_rotors()`: advance rotors before encrypting
- `encipher_letter()`:runs the machine to get the encipher letter.
- `process_text()`: encrypt all letters and make a new encipher message
- `set_positions()`: Reset all rotor windows.
- read-only @property positions

## Run

```bash
python -m doctest -v enigma_starter_simplified.py
python -m unittest -v test_enigma_public_simplified.py
python enigma_starter_simplified.py
```

# Phase 2: Bombe Simulator

Phase 2 includes:
- `bombe_starter_simplified.py` - code that complete all TODO 
- `test_bombe_public_simplified.py`

## Run

```bash
python -m doctest -v bombe_starter_simplified.py
python -m unittest -v test_bombe_public_simplified.py
python bombe_starter_simplified.py
python test_bombe_public_simplified.py
```

## Limitations

-   All ring settings are fixed at `A`.
-   Only rotors I, II, and III and Reflector B are included.
-   The Phase 2 core is a pedagogical rotor-only model.
-   The Bombe-inspired propagation is partial and depends on a guessed
    plugboard partner.
-   A partial stop does not establish that all plugboard connections are
    known.
-   Results are limited to the simplified model implemented in these
    files, they should not be treated as historical Bombe results or
    modern cryptographic security.