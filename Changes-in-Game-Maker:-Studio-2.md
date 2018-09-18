***Very work in progress, I'm not sure about half of the stuff***

This document describes the changes to the data format of Game Maker: Studio 2 compared to Game Maker: Studio 1.4. I assume you are familiar with how the old version worked because the changes are not that huge - if you are not, please read some other resources first.

### EMBI

This is a new chunk. Doesn't seem to be commonly used, see https://github.com/krzys-h/UndertaleModTool/issues/4#issuecomment-421844420 for guesses on the format

### GLOB

This chunk exists in GMS1.4 too, but we never saw it used. See https://github.com/krzys-h/UndertaleModTool/issues/2 for discussion on this.
The chunk appears to be a (length-prefixed) list of IDs of Code objects. No idea what it means though.

### GEN8
Half of the old "license data" is set to zeroes. Some new data at the end:
```csharp
            if (Major >= 2)
            {
                reader.ReadBytes(40); // License data or encrypted something? Has quite high entropy
                reader.ReadSingle(); // 30.0, maybe FPS?
                reader.ReadUInt32(); // 1
                reader.ReadBytes(16); // more high entropy data
            }
```

### TXTR

There is one new value prepended before every entry. The value I observed is 1. Everything else is exactly like it used to be. Perhaps it's now a list and 1 is the count or something?

### BGND

The backgrounds now don't go here - they go into SPRT. This chunk is just tile sets now. The structure starts off the same but there is some tile set parameters added at the end of every entry (values for two example entries listed in the comments)

```csharp
            if (data.GEN8.Major >= 2)
            {
                reader.ReadUInt32(); // 2/2
                reader.ReadUInt32(); // TileWidth = 32/64
                reader.ReadUInt32(); // TileHeight = 32/64
                reader.ReadUInt32(); // OutputBorderX = 2/2
                reader.ReadUInt32(); // OutputBorderY = 2/2
                reader.ReadUInt32(); // 32/23
                uint ItemsPerTileCount = reader.ReadUInt32(); // 1/32
                uint TileCount = reader.ReadUInt32(); // 1024/1024 = 32*32? = TileCount?
                reader.ReadUInt32(); // 0/0
                reader.ReadUInt32(); // 66666/66666
                reader.ReadUInt32(); // 0/0
                for (int i = 0; i < TileCount*ItemsPerTileCount; i++)
                    reader.ReadUInt32(); // TileId?
            }
```

### SPRT

There is some more data inserted after OriginY and before the list of textures starts. Meaning unknown.

```csharp
// ... after OriginY
            if (data.GEN8.Major >= 2)
            {
                reader.ReadInt32(); // -1
                reader.ReadUInt32(); // 1
                reader.ReadUInt32(); // 0
                reader.ReadUInt16(); // 0
                reader.ReadUInt16(); // 0x4170, seems like a pointer but it points in the middle of data for some other structure so I guess not
                reader.ReadUInt32(); // 0
            }
// ... before Textures
```

### ROOM

This is the biggest change. GM:S 2 introduced Layers, which are a replacement for the old Depth property. The Backgrounds and Tiles lists are now always empty. GameObjects has stuff, but it's not used directly, but rather referenced from Layers. Views work like they used to.

At the end of the old room entry (but before the lists) there is a pointer to the layer list. The format is specified below (note that I mostly didn't even try to decode the meaning yet, just the structure)

```csharp
        public enum LayerType
        {
            Instances = 2,
            Tiles = 4,
            Backgrounds = 1,
            Assets = 3
        }
        public class Layer
        {
            UndertaleString LayerName; // "Instances" // "Tiles_1" // "Backgrounds"
            uint LayerId; // 0 // 1 // 2
            LayerType LayerType; // 2 // 4 // 1
            uint LayerDepth; // 0 // 100 // 200
            uint Unknown4; // 0 // 0 // 0
            uint Unknown5; // 0 // 0 // 0
            uint Unknown6; // 0 // 0 // 0
            uint Unknown7; // 0 // 0 // 0
            uint Unknown8; // 1 // 1 // 1
            // one of the type-dependent classes below follows
        }

        public class LayerInstancesData
        {
            uint InstanceCount;
            uint InstanceIds[InstanceCount]; // 100000, 100001, 100002, 100003 - probably instance ids from GameObjects list in the room
        }

        public class LayerTilesData
        {
            uint Unknown9; // if I had to guess this is probably tile set id (i.e. ID into BGND)
            uint TilesX;
            uint TilesY;
            uint TileData[TilesX*TilesY]; // values unknown, but I'm guessing they are related to the big array at the end of backgrounds
        }

        public class LayerBackgroundData
        {
            uint BackgroundCount; // always 1 (or 0 if not set?) I guess as there is no way to assign multiple in the editor
            uint Background[BackgroundCount]; // probably ID in SPRT (!!!)
            uint Unknown10; // 0
            uint Unknown11; // 0
            uint Unknown12; // 0
            uint Unknown13; // 0
            int Unknown14; // -1
            uint Unknown15; // 0
            float AnimationSpeed; // 15.0
            uint Unknown17; // 0
        }

        public class LayerAssetsData
        {
            Ptr<UndertalePointerList<Tile>> LegacyTiles;
            Ptr<UndertalePointerList<SpriteEntry>> Sprites;
            UndertalePointerList<Tile> LegacyTiles;
            UndertalePointerList<SpriteEntry> Sprites;
            
            // Tile matches standard UndertaleRoom.Tile, but the BackgroundDefinition ID goes to SPRT instead of BGND

            public class SpriteEntry
            {
                UndertaleString Name;
                uint Unknown1; // 3
                uint Unknown2; // 0x1a0 / 0x360 / 0x3c0 / 0x5c0
                uint Unknown3; // 0x280 / 0x380 / 0x600 / 0x6c0
                float ScaleX; // 1.0
                float ScaleY; // 1.0
                int Unknown6; // -1
                float AnimationSpeed; // 15.0
                uint Unknown8; // 0
                uint Unknown9; // 0
                uint Unknown10; // 0
            }
        }
```

### OBJT.Events
There are two new event types (for a total of 15 now). 13 is unknown, 14 is apparently named PreCreate and doesn't seem to have subtypes. It's used in literally every GM:S2 sample.