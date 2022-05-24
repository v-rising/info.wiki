Type: ProjectM.Roofs.TileBlob:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: MaxRootBlobCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 15

	Static Field: MaxBlobCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 255

	Method: TryGetBlobType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02CA7360
		Ram Offset 0x182ca8560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: definition
			Type: ProjectM.Roofs.TileBlobDefinition
			Default Value: 
		Parameter 1:
			Name: rootType
			Type: ProjectM.Roofs.TileBlobRootType
			Default Value: 
		Parameter 2:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
	Method: GetStandardBlobType:
		Accessibility: Public
		Return Type: ProjectM.Roofs.TileBlobType
		File Offset 0x02CA7210
		Ram Offset 0x182ca8410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rootType
			Type: ProjectM.Roofs.TileBlobRootType
			Default Value: 
	Method: TryGetBlobType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02CA73F0
		Ram Offset 0x182ca85f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blobTileType
			Type: ProjectM.Roofs.TileBlobType
			Default Value: 
		Parameter 1:
			Name: rootType
			Type: ProjectM.Roofs.TileBlobRootType
			Default Value: 
		Parameter 2:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
	Method: TileTypeToDefinition:
		Accessibility: Public
		Return Type: ProjectM.Roofs.TileBlobDefinition
		File Offset 0x02CA5A10
		Ram Offset 0x182ca6c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileType
			Type: ProjectM.Roofs.TileBlobType
			Default Value: 