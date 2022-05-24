Type: MagicaCloth.VirtualMeshWorker:
	Base Class: 
		MagicaCloth.PhysicsManagerWorker

	Interfaces:

	Nested Types:
		MagicaCloth.VirtualMeshWorker/ReadMeshPositionJob
		MagicaCloth.VirtualMeshWorker/CalcMeshTriangleNormalTangentJob
		MagicaCloth.VirtualMeshWorker/CalcVertexNormalTangentFromTriangleJob
		MagicaCloth.VirtualMeshWorker/CalcMeshTriangleNormalTangentForEachMeshJob

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

	Method: RemoveGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

		Parameter 0:
			Name: group
			Type: System.Int32
			Default Value: 
	Method: IsPerformMeshProcessForEachParticle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03BFD620
		Ram Offset 0x183bfe820
		Virtual Method Slot: 65535

	Method: Warmup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

	Method: PreUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03BFE1E0
		Ram Offset 0x183bff3e0
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03BFD6B0
		Ram Offset 0x183bfe8b0
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535
