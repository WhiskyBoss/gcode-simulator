# G-code 刀路模擬器與切片預覽 (CNC G-code Simulator + Slicer)

Single-file, no-dependency educational tool. G-code mode parses a subset
(G0/G1/G2/G3 arcs with I/J, G90/G91, G20/G21, G28, F, E; M codes and other
unsupported commands are ignored with on-page notes), renders the toolpath
with playback, estimates time/bounding box/filament. Slicer mode slices
box/cylinder/cone/sphere into layers with perimeters + grid infill preview,
filament/time estimates, and can emit G-code back into the simulator.

Simplifications (labelled on-page): time = path length / feedrate (no
acceleration), analytic cross-sections only, no supports/retraction/heating.

⚠️ Educational simulation only — not for controlling real CNC machines or
3D printers.
