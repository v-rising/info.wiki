Type: ProjectM.Terrain.BlockTypeExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: RotateClockwise:
		Accessibility: Public
		Return Type: ProjectM.Terrain.TerrainBlockType
		File Offset 0x032D3960
		Ram Offset 0x1832d4b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockType
			Type: ProjectM.Terrain.TerrainBlockType
			Default Value: 
		Parameter 1:
			Name: blockTypeCount
			Type: System.UInt16
			Default Value: 
	Method: BlockTypeToCorners:
		Accessibility: Public
		Return Type: ProjectM.Terrain.BlockCorners
		File Offset 0x032D3950
		Ram Offset 0x1832d4b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockType
			Type: ProjectM.Terrain.TerrainBlockType
			Default Value: 
		Parameter 1:
			Name: blockTypeCount
			Type: System.UInt16
			Default Value: 
	Method: BlockTypeToCorners:
		Accessibility: Private
		Return Type: ProjectM.Terrain.BlockCorners
		File Offset 0x032D38D0
		Ram Offset 0x1832d4ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blockType
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: blockTypeCount
			Type: System.UInt16
			Default Value: 
	Method: TryGetBaseBlockType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D39C0
		Ram Offset 0x1832d4bc0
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
			Name: baseType
			Type: ProjectM.Terrain.TerrainBaseBlockType
			Default Value: 
		Parameter 4:
			Name: levelDiff
			Type: System.Int32
			Default Value: 
	Method: TryGetBlockType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x032D3C40
		Ram Offset 0x1832d4e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: baseBlockType
			Type: ProjectM.Terrain.TerrainBaseBlockType
			Default Value: 
		Parameter 1:
			Name: levelDiff
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: fullTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 3:
			Name: baseTileTypeLookup
			Type: ProjectM.Terrain.TileTypeLookup
			Default Value: 
		Parameter 4:
			Name: blockType
			Type: ProjectM.Terrain.TerrainBlockType
			Default Value: 
	Method: <BlockTypeToCorners>g__GetDigit|2_0:
		Accessibility: Assembly
		Return Type: System.UInt16
		File Offset 0x032D3E60
		Ram Offset 0x1832d5060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
		Parameter 1:
			Name: numberBase
			Type: System.UInt16
			Default Value: 