Type: ProjectM.Tiles.BakedBoundsBlob:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Bounds
		Type: Unity.Entities.BlobArray`1<ProjectM.BoundsMinMax>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LayersLocation
		Type: ProjectM.Tiles.TileModelLayerArrayInfo
		Offset in Defining Type: 0x8
		Has Default: False

	Method: GetLayerStartAndCountWithinBounds:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479ACC0
		Ram Offset 0x18479b8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: layer
			Type: ProjectM.Tiles.TileModelLayerEnum
			Default Value: 
		Parameter 1:
			Name: boundsInChunkSpace
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 2:
			Name: start
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: count
			Type: System.Int32
			Default Value: 