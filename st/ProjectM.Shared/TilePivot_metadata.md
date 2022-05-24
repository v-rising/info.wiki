Type: ProjectM.Tiles.TilePivot:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetTileRotationOffset:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x00FD93A0
		Ram Offset 0x180fd9fa0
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
		File Offset 0x00FD9330
		Ram Offset 0x180fd9f30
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
		File Offset 0x00FD9500
		Ram Offset 0x180fda100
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
		File Offset 0x00FD95E0
		Ram Offset 0x180fda1e0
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
		File Offset 0x00FD9200
		Ram Offset 0x180fd9e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: RotatePivotInCenter:
		Accessibility: Private
		Return Type: Unity.Mathematics.bool2
		File Offset 0x00FD95C0
		Ram Offset 0x180fda1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pivotInCenter
			Type: Unity.Mathematics.bool2
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 