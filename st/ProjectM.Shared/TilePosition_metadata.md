Type: ProjectM.TilePosition:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		System.IEquatable`1<ProjectM.TilePosition>

	Field: Tile
		Type: Unity.Mathematics.int2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TileRotation
		Type: ProjectM.Tiles.TileRotation
		Offset in Defining Type: 0x8
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FD9C60
		Ram Offset 0x180fda860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FD9690
		Ram Offset 0x180fda290
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.TilePosition
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00FD9BC0
		Ram Offset 0x180fda7c0
		Virtual Method Slot: 3

	Method: GetTilePosition:
		Accessibility: Public
		Return Type: ProjectM.TilePosition
		File Offset 0x00FD96E0
		Ram Offset 0x180fda2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 
		Parameter 1:
			Name: pivotSettings
			Type: ProjectM.TilePivotSettings
			Default Value: 
	Method: GetTileRotation:
		Accessibility: Public
		Return Type: ProjectM.Tiles.TileRotation
		File Offset 0x00FD99E0
		Ram Offset 0x180fda5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 