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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 7

	Method: RemoveGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

		Parameter 0:
			Name: group
			Type: System.Int32
			Default Value: 
	Method: IsPerformMeshProcessForEachParticle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0208A770
		Ram Offset 0x18208b370
		Virtual Method Slot: 65535

	Method: Warmup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 8

	Method: PreUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x0208B330
		Ram Offset 0x18208bf30
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x0208A800
		Ram Offset 0x18208b400
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535
