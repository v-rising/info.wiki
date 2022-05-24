Type: ProjectM.Terrain.BaseBlockLookup:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: BaseBlocks
		Type: Unity.Collections.NativeHashMap`2<System.UInt32,Unity.Entities.Entity>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D1810
		Ram Offset 0x1832d2a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x032D10D0
		Ram Offset 0x1832d22d0
		Virtual Method Slot: 4

	Method: TryGetBaseBlock:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D13A0
		Ram Offset 0x1832d25a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseBlockType
			Type: ProjectM.Terrain.TerrainBaseBlockType
			Default Value: 
		Parameter 1:
			Name: baseBlockEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetBaseBlockVariant:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1110
		Ram Offset 0x1832d2310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockTypeId
			Type: ProjectM.Terrain.BlockTypeId
			Default Value: 
		Parameter 1:
			Name: fullTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 2:
			Name: baseTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 3:
			Name: getBaseBlockVariations
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BaseBlockVariantBuffer>
			Default Value: 
		Parameter 4:
			Name: blockPrefab
			Type: ProjectM.Terrain.BlockPrefabEntity
			Default Value: 
	Method: TryGetRandomBaseBlockVariant:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D1400
		Ram Offset 0x1832d2600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockType
			Type: ProjectM.Terrain.TerrainBlockType
			Default Value: 
		Parameter 1:
			Name: fullTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 2:
			Name: baseTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 3:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 4:
			Name: getBaseBlockVariations
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BaseBlockVariantBuffer>
			Default Value: 
		Parameter 5:
			Name: blockVariant
			Type: ProjectM.Terrain.BlockPrefabEntity
			Default Value: 
	Method: TryGetRandomBaseBlockVariant:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D15A0
		Ram Offset 0x1832d27a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseBlockType
			Type: ProjectM.Terrain.TerrainBaseBlockType
			Default Value: 
		Parameter 1:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 
		Parameter 2:
			Name: getBaseBlockVariations
			Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.BaseBlockVariantBuffer>
			Default Value: 
		Parameter 3:
			Name: baseBlockVariant
			Type: ProjectM.Terrain.BaseBlockVariantBuffer
			Default Value: 