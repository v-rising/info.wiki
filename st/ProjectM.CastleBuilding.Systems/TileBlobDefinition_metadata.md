Type: ProjectM.Roofs.TileBlobDefinition:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: NorthEdge
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: EastEdge
		Type: System.Boolean
		Offset in Defining Type: 0x1
		Has Default: False

	Field: SouthEdge
		Type: System.Boolean
		Offset in Defining Type: 0x2
		Has Default: False

	Field: WestEdge
		Type: System.Boolean
		Offset in Defining Type: 0x3
		Has Default: False

	Field: NorthEastCorner
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Field: SouthEastCorner
		Type: System.Boolean
		Offset in Defining Type: 0x5
		Has Default: False

	Field: NorthWestCorner
		Type: System.Boolean
		Offset in Defining Type: 0x6
		Has Default: False

	Field: SouthWestCorner
		Type: System.Boolean
		Offset in Defining Type: 0x7
		Has Default: False

	Method: FromBlobType:
		Accessibility: Public
		Return Type: ProjectM.Roofs.TileBlobDefinition
		File Offset 0x04BE9870
		Ram Offset 0x184bea470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blobType
			Type: ProjectM.Roofs.TileBlobType
			Default Value: 
	Method: ToBlobType:
		Accessibility: Public
		Return Type: ProjectM.Roofs.TileBlobType
		File Offset 0x04BE9C40
		Ram Offset 0x184bea840
		Virtual Method Slot: 65535

	Method: GetRootType:
		Accessibility: Public
		Return Type: ProjectM.Roofs.TileBlobRootType
		File Offset 0x04BE98C0
		Ram Offset 0x184bea4c0
		Virtual Method Slot: 65535

	Method: TryGetBlobTypes:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04BEA020
		Ram Offset 0x184beac20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: blobType
			Type: ProjectM.Roofs.TileBlobType
			Default Value: 
		Parameter 1:
			Name: rootType
			Type: ProjectM.Roofs.TileBlobRootType
			Default Value: 
		Parameter 2:
			Name: rootRotationOffset
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
	Method: Rotate90:
		Accessibility: Public
		Return Type: ProjectM.Roofs.TileBlobDefinition
		File Offset 0x04BE9A80
		Ram Offset 0x184bea680
		Virtual Method Slot: 65535

	Method: Rotate:
		Accessibility: Public
		Return Type: ProjectM.Roofs.TileBlobDefinition
		File Offset 0x04BE9AD0
		Ram Offset 0x184bea6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: ProjectM.Terrain.OrthogonalRotation
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04BE9CC0
		Ram Offset 0x184bea8c0
		Virtual Method Slot: 3
