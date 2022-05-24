Type: ProjectM.Tiles.TilePivot:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetTileRotationOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x027D5B50
		Ram Offset 0x1827d6d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: GetPivotOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.float2
		File Offset 0x027D5AE0
		Ram Offset 0x1827d6ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: PositionToTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x027D5CB0
		Ram Offset 0x1827d6eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: ToSnappedTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x027D5D90
		Ram Offset 0x1827d6f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.TilePivotSettings
			Default Value: 
		Parameter 1:
			Name: unsnappedTile
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: GetPivotInCenterOfTile:
		Accessibility: Public
		Return Type: Unity.Mathematics.bool2
		File Offset 0x027D59B0
		Ram Offset 0x1827d6bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: RotatePivotInCenter:
		Accessibility: Private
		Return Type: Unity.Mathematics.bool2
		File Offset 0x027D5D70
		Ram Offset 0x1827d6f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pivotInCenter
			Type: Unity.Mathematics.bool2
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 