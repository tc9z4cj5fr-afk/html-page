# claude crazy

A single-file, zero-dependency particle toy. ~4k particles get sucked into the
shape of a word, then dragged back out by a flow field, your cursor, and the
occasional shockwave.

Open `index.html` in a browser. That's the whole install.

| input | effect |
| --- | --- |
| click / tap | shockwave from that point |
| drag | shove the swarm around |
| `space` | morph to the next word |
| `x` | chaos mode — the springs let go |
| `c` | toggle trails |
| `enter` | detonate the middle |

Everything is canvas 2D: the words are rasterized offscreen, sampled on a grid,
and each ink pixel becomes a particle target. Colors run clay-and-amber while the
swarm is settled and go full-spectrum when it isn't.
