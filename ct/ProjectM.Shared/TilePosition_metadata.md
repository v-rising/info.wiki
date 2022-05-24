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
		File Offset 0x027D6410
		Ram Offset 0x1827d7610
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
		File Offset 0x027D5E40
		Ram Offset 0x1827d7040
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: ProjectM.TilePosition
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x027D6370
		Ram Offset 0x1827d7570
		Virtual Method Slot: 3

	Method: GetTilePosition:
		Accessibility: Public
		Return Type: ProjectM.TilePosition
		File Offset 0x027D5E90
		Ram Offset 0x1827d7090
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
		File Offset 0x027D6190
		Ram Offset 0x1827d7390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localToWorld
			Type: Unity.Transforms.LocalToWorld
			Default Value: 