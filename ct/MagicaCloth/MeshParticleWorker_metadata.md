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
		File Offset 0x03D50580
		Ram Offset 0x183d51780
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D50FB0
		Ram Offset 0x183d521b0
		Virtual Method Slot: 7

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D50400
		Ram Offset 0x183d51600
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
		File Offset 0x03D51020
		Ram Offset 0x183d52220
		Virtual Method Slot: 6

		Parameter 0:
			Name: group
			Type: System.Int32
			Default Value: 
	Method: Warmup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

	Method: PreUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03D50BD0
		Ram Offset 0x183d51dd0
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03D50660
		Ram Offset 0x183d51860
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03D51230
		Ram Offset 0x183d52430
		Virtual Method Slot: 65535
