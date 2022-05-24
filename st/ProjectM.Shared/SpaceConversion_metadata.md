Type: ProjectM.Tiles.SpaceConversion:
	Base Class: 
		System.Object

	Interfaces:

	Method: WorldTileToIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD3170
		Ram Offset 0x180bd3d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: WorldTileToIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD3150
		Ram Offset 0x180bd3d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: WorldToIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD3200
		Ram Offset 0x180bd3e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
	Method: WorldToIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD3180
		Ram Offset 0x180bd3d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: ChunkTileToIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD29C0
		Ram Offset 0x180bd35c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: ChunkTileToIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD29A0
		Ram Offset 0x180bd35a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: WorldIndexToTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD30B0
		Ram Offset 0x180bd3cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: WorldIndexToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD30E0
		Ram Offset 0x180bd3ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ChunkIndexToTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD2970
		Ram Offset 0x180bd3570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: WorldToTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD33F0
		Ram Offset 0x180bd3ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
	Method: WorldToTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD3380
		Ram Offset 0x180bd3f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: WorldToTile:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD3440
		Ram Offset 0x180bd4040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: WorldToPivotedTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD32D0
		Ram Offset 0x180bd3ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 3:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: WorldToPivotedTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD3270
		Ram Offset 0x180bd3e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: WorldToTileUnsnapped:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD3330
		Ram Offset 0x180bd3f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: WorldToTileUnsnapped:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00BD3370
		Ram Offset 0x180bd3f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: LocalToTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD2B30
		Ram Offset 0x180bd3730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
	Method: LocalToTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD2B70
		Ram Offset 0x180bd3770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: LocalToTile:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BD2AC0
		Ram Offset 0x180bd36c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: LocalToPivotedTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD29D0
		Ram Offset 0x180bd35d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 3:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: LocalToPivotedTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00BD2A20
		Ram Offset 0x180bd3620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: LocalToTileUnsnapped:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2A90
		Ram Offset 0x180bd3690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: LocalToTileUnsnapped:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00BD2A80
		Ram Offset 0x180bd3680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: TileToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2FB0
		Ram Offset 0x180bd3bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: TileToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD3070
		Ram Offset 0x180bd3c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: TileToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2FF0
		Ram Offset 0x180bd3bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: TileToWorld:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00BD3030
		Ram Offset 0x180bd3c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: TileToWorld:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00BD3050
		Ram Offset 0x180bd3c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: PivotedTileToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2D90
		Ram Offset 0x180bd3990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 3:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: PivotedTileToWorld:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2E50
		Ram Offset 0x180bd3a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: TileToLocal:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2F70
		Ram Offset 0x180bd3b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: TileToLocal:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2F40
		Ram Offset 0x180bd3b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: TileToLocal:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2F10
		Ram Offset 0x180bd3b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: TileToLocal:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00BD2F00
		Ram Offset 0x180bd3b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: TileToLocal:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00BD2FA0
		Ram Offset 0x180bd3ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: PivotedTileToLocal:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2C60
		Ram Offset 0x180bd3860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 3:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: PivotedTileToLocal:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2D00
		Ram Offset 0x180bd3900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: PivotedTileToLocal:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x00BD2BD0
		Ram Offset 0x180bd37d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 