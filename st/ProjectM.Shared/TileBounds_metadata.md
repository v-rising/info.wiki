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
		File Offset 0x01C802C0
		Ram Offset 0x181c80ec0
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
		File Offset 0x01C80350
		Ram Offset 0x181c80f50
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