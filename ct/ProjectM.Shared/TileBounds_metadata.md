Type: ProjectM.TileBounds:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Value
		Type: ProjectM.BoundsMinMax
		Offset in Defining Type: 0x0
		Has Default: False

	Method: LocalToWorldBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x037094B0
		Ram Offset 0x18370a6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tilePosition
			Type: ProjectM.TilePosition
			Default Value: 
		Parameter 1:
			Name: localBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
	Method: LocalToWorldBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x03709540
		Ram Offset 0x18370a740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tile
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: tileRotation
			Type: ProjectM.Tiles.TileRotation
			Default Value: 
		Parameter 2:
			Name: localBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 