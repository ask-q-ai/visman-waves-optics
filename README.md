# VisMan Waves & Optics

`visman-waves-optics` is a standalone marketplace package for reusable waves and optics demonstration components in VisMan.

It ships:

- `q-marketplace.json`
- `components/waves-optics.yaml`
- `scenes/wave-types-demo.yaml`
- `scenes/lens-demo.yaml`

## Components

The package exports three reusable components from `components/waves-optics.yaml`:

- `sound_wave` — point source emitting expanding wavefront rings, animated via `onInterval`
- `light_reflection` — mirror surface with incident ray, reflected ray, and normal line
- `lens` — converging lens body, parallel input rays, focal point marker, and canvas f-length display

## Component Bindings

### `sound_wave`

| Binding | Description |
|---|---|
| `frequency` | Wave frequency in Hz (controls animation speed) |
| `wavelength` | Spatial wavelength in scene units |
| `sourceColor` | Color of the point source sphere |

### `light_reflection`

| Binding | Description |
|---|---|
| `incidentAngle` | Angle of incidence in degrees (0–90) |

### `lens`

| Binding | Description |
|---|---|
| `focalLength` | Focal length in scene units |

## Publish Notes

- publish target: marketplace VisMan component group
- git ref: `main`
- manifest file: `q-marketplace.json`
- topic: `q-visman-physics`

Example repo id after publish:

- `ask-q-ai/visman-waves-optics`
- `github:ask-q-ai/visman-waves-optics`
