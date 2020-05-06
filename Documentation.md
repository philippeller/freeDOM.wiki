## Transformation Layers

### Transformation for hits + parameters:

Inputs:
* hits: (x, y, z) DOM position, hit time, hit charge (unused)
* params: (x, y, z, t) vertex, (zen, az) neutrino direction, E_trck, E_cscd

Outputs:
* `delta`: difference to speed-of-light travel between hit and event vertex
* `dist`: distance event vertex - hit DOM position (= length of `d`)
* `costheta`: zenith angle between event vertex and hit DOM position
* `absdeltaphidir` : absolute angular offset of neutrino direction from the line between event vertex and hit DOM position
* `dir` : 3-component, normalized vector: the neutrino direction
* `d` : 3-component vector, distance between event vertex and hit DOM position
* `v` : 3-component vector, absolute vertex position
* `E_trck` : track energy
* `E_cscd` : cascade energy