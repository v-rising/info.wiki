Type: MagicaCloth.TriangleWorker:
	Base Class: 
		MagicaCloth.PhysicsManagerWorker

	Interfaces:

	Nested Types:
		MagicaCloth.TriangleWorker/TriangleRotationData
		MagicaCloth.TriangleWorker/GroupData
		MagicaCloth.TriangleWorker/TriangleRotationJob

	Field: triangleDataList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.TriangleWorker/TriangleRotationData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: triangleIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.TriangleWorker/GroupData>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8CD30
		Ram Offset 0x181a8d930
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8D140
		Ram Offset 0x181a8dd40
		Virtual Method Slot: 7

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A8CB00
		Ram Offset 0x181a8d700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: dataArray
			Type: MagicaCloth.TriangleWorker/TriangleRotationData[]
			Default Value: 
		Parameter 2:
			Name: indexArray
			Type: System.Int32[]
			Default Value: 
	Method: RemoveGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8D1D0
		Ram Offset 0x181a8ddd0
		Virtual Method Slot: 6

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: Warmup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 8

	Method: PreUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x00666370
		Ram Offset 0x180666f70
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x01A8CE30
		Ram Offset 0x181a8da30
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
