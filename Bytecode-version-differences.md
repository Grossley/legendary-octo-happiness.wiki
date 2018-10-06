### v15 vs v16
TODO: test if these are actually bytecode related, or just a newer version of GMS runtime (like with the padding or GMS2 stuff)

v15 | v16
--- | ---
No LANG chunk | Contains a new LANG chunk
No ROOM.GameObject.Unknown | Contains a new uint32 unknown field at the end

These two changes is literally all I could see. Let me know if you can find anything else.

### v14 vs v15
Not researched by me yet. Feel free to compare https://pcy.ulyssis.be/undertale/unpacking with https://pcy.ulyssis.be/undertale/unpacking-corrected and see what you can figure out.