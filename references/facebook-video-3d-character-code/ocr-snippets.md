# OCR snippets (partial; verify before use)

These are OCR readings from sampled video frames. Recognition errors are likely. Line breaks and punctuation may be inaccurate.

## `src/base.py`

Readable fragments:
```python
J = dict(
    top=(798, 78), chin=(881, 226),
    shoulderL=(896, 314), shoulderR=(713, 318),
    hipL=(838, 582), hipR=(742, 582),
    kneeL=(845, 872), kneeR=(746, 872),
)
W = dict(chest=165, waist=112, hips=226,
         thigh=108, knee=68, calf=78, ankle=44)
```

The first sampled frame also appears to show landmark keys such as `elbowL` and `elbowR`, but their coordinates are not reliably legible.

## `src/coat.py`

OCR fragments include:
- `RO =`
- `LO = [...]`
- `ky = (...)`

The actual arrays/expressions are too unclear to reconstruct safely.

## `src/hair.py`

The video shows repeated `clump(...)` calls with coordinate/shape arguments. A few argument fragments are visible, but the complete calls are not reliable enough to reproduce as code.

## `src/toon.js`

Readable shader fragments:
```javascript
float turned = dot(n, key) * .5 + .5;
return smoothstep(.495, .525, turned);
return skin * vec3(.93, .76, .73)
     + cloth * vec3(.62, .545, .555)
     + gear * vec3(.58, .53, .555)
     + hair * vec3(.68, .60, .74);
```

A separate close-up shows iris colour blending with `mix(...)` and `smoothstep(...)`, but several tokens are unreadable.

## Motion preset fragments

A frame shows a preset labelled `Walk` with values resembling:
```text
name: "Walk"
speed: 3.61
cycle: 8.72
thigh: [...]
knee: [...]
lean: [...]
nod: 2.8
swing: [...]
bend: [...]
```

Another frame shows:
```text
name: "Run_Loop"
speed: 5.78
cycle: 8.63
thigh: [...]
knee: [...]
lean: [...]
nod: 2.2
swing: [...]
bend: [...]
```

Array values are intentionally omitted where OCR is ambiguous.

## Interpretation

The source appears to be a small procedural character pipeline split across Python geometry/character modules and a JavaScript toon shader. This is an interpretation of the footage, not a verified description of the original project architecture.
