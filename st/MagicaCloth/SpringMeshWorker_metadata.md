Type: MagicaCloth.SpringMeshWorker:
	Base Class: 
		MagicaCloth.PhysicsManagerWorker

	Interfaces:

	Nested Types:
		MagicaCloth.SpringMeshWorker/SpringData
		MagicaCloth.SpringMeshWorker/SpringJob

	Field: springMap
		Type: MagicaCloth.ExNativeMultiHashMap`2<System.Int32,MagicaCloth.SpringMeshWorker/SpringData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: springVertexList
		Type: MagicaCloth.FixedNativeListWithCount`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: groupIndexDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<System.Int32>>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8AE30
		Ram Offset 0x181a8ba30
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8B310
		Ram Offset 0x181a8bf10
		Virtual Method Slot: 7

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8AC70
		Ram Offset 0x181a8b870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vertexIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: particleIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: RemoveGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8B380
		Ram Offset 0x181a8bf80
		Virtual Method Slot: 6

		Parameter 0:
			Name: group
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
		File Offset 0x01A8AF10
		Ram Offset 0x181a8bb10
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8B590
		Ram Offset 0x181a8c190
		Virtual Method Slot: 65535
