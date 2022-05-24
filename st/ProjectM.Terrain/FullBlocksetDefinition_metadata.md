Type: ProjectM.Terrain.FullBlocksetDefinition:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Nested Types:
		ProjectM.Terrain.FullBlocksetDefinition/BaseBlock
		ProjectM.Terrain.FullBlocksetDefinition/BaseBlockVariant
		ProjectM.Terrain.FullBlocksetDefinition/Block
		ProjectM.Terrain.FullBlocksetDefinition/ResultArchetypeVariant
		ProjectM.Terrain.FullBlocksetDefinition/CalculateArchetypeVariationsJob
		ProjectM.Terrain.FullBlocksetDefinition/MergeArchetypeVariationsJob
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileType
		ProjectM.Terrain.FullBlocksetDefinition/Job_PersistantBlockPrefab
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlocksetTileWithLevel
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlockCaseArchetype
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetypeWithRotation
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData
		ProjectM.Terrain.FullBlocksetDefinition/Job_BlockArchetype
		ProjectM.Terrain.FullBlocksetDefinition/<>c__DisplayClass15_0

	Field: GridSize
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: DefaultBlockType
		Type: System.UInt16
		Offset in Defining Type: 0x14
		Has Default: False

	Field: BaseBlocks
		Type: System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.Terrain.FullBlocksetDefinition/BaseBlock>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BaseTileTypeLookup
		Type: ProjectM.Terrain.TileTypeLookup
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FullTileTypeLookup
		Type: ProjectM.Terrain.TileTypeLookup
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DisposeCollectionsWithBlockset
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: BlockSet
		Type: ProjectM.Terrain.BlockSetData
		Offset in Defining Type: 0x68
		Has Default: False

	Method: GetBlockVariants:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01812DB0
		Ram Offset 0x1818139b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockType
			Type: ProjectM.Terrain.TerrainBlockType
			Default Value: 
		Parameter 1:
			Name: baseBlock
			Type: ProjectM.Terrain.FullBlocksetDefinition/BaseBlock
			Default Value: 
	Method: TryGetBaseBlock:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01812E80
		Ram Offset 0x181813a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseBlockType
			Type: ProjectM.Terrain.TerrainBaseBlockType
			Default Value: 
		Parameter 1:
			Name: baseBlock
			Type: ProjectM.Terrain.FullBlocksetDefinition/BaseBlock
			Default Value: 
	Method: GetBlockPrefab:
		Accessibility: Public
		Return Type: ProjectM.Terrain.FullBlocksetDefinition/Block
		File Offset 0x01812AB0
		Ram Offset 0x1818136b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockTypeId
			Type: ProjectM.Terrain.BlockTypeId
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01812230
		Ram Offset 0x181812e30
		Virtual Method Slot: 4

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Terrain.FullBlocksetDefinition
		File Offset 0x01812160
		Ram Offset 0x181812d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockSet
			Type: ProjectM.Terrain.BlockSetData
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.Terrain.FullBlocksetDefinition
		File Offset 0x01811E70
		Ram Offset 0x181812a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockSet
			Type: ProjectM.Terrain.BlockSetData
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
			Name: disposeCollectionsWithBlockset
			Type: System.Boolean
			Default Value: 
	Method: BuildBlocksetArchetypes:
		Accessibility: Private
		Return Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData, ProjectM.Terrain.FullBlocksetDefinition/ResultArchetypeVariant>
		File Offset 0x01811790
		Ram Offset 0x181812390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 1:
			Name: blockSet
			Type: ProjectM.Terrain.BlockSetData
			Default Value: 
	Method: GenerateBlocks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01812260
		Ram Offset 0x181812e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockSet
			Type: ProjectM.Terrain.BlockSetData
			Default Value: 
		Parameter 1:
			Name: baseBlocks
			Type: System.Collections.Generic.Dictionary`2<System.UInt32, ProjectM.Terrain.FullBlocksetDefinition/BaseBlock>
			Default Value: 
		Parameter 2:
			Name: archetypesWithVariants
			Type: Unity.Collections.NativeMultiHashMap`2<ProjectM.Terrain.FullBlocksetDefinition/Job_BlockTypeData, ProjectM.Terrain.FullBlocksetDefinition/ResultArchetypeVariant>
			Default Value: 
		Parameter 3:
			Name: fullTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 4:
			Name: baseTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
	Method: ArchetypeToBlockType:
		Accessibility: Private
		Return Type: ProjectM.Terrain.TerrainBlockType
		File Offset 0x018116D0
		Ram Offset 0x1818122d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cornerValueToTypeIndex
			Type: Unity.Collections.FixedList32`1<System.UInt16>
			Default Value: 
		Parameter 1:
			Name: cornerValueArchetype
			Type: ProjectM.Terrain.BlockCorners
			Default Value: 
		Parameter 2:
			Name: fullTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
