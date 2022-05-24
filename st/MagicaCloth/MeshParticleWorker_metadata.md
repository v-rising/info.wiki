Type: MagicaCloth.MeshParticleWorker:
	Base Class: 
		MagicaCloth.PhysicsManagerWorker

	Interfaces:

	Nested Types:
		MagicaCloth.MeshParticleWorker/CreateData
		MagicaCloth.MeshParticleWorker/VertexToParticleJob
		MagicaCloth.MeshParticleWorker/ParticleToVertexJob

	Field: vertexToParticleMap
		Type: MagicaCloth.ExNativeMultiHashMap`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: vertexToParticleList
		Type: MagicaCloth.FixedNativeListWithCount`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: groupCreateDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<MagicaCloth.MeshParticleWorker/CreateData>>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02206DD0
		Ram Offset 0x1822079d0
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02207800
		Ram Offset 0x182208400
		Virtual Method Slot: 7

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02206C50
		Ram Offset 0x182207850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: group
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: pindex
			Type: System.Int32
			Default Value: 
	Method: RemoveGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02207870
		Ram Offset 0x182208470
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
		File Offset 0x02207420
		Ram Offset 0x182208020
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x02206EB0
		Ram Offset 0x182207ab0
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02207A80
		Ram Offset 0x182208680
		Virtual Method Slot: 65535
