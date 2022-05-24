Type: MagicaCloth.RenderMeshWorker:
	Base Class: 
		MagicaCloth.PhysicsManagerWorker

	Interfaces:

	Nested Types:
		MagicaCloth.RenderMeshWorker/CalcVertexUseFlagJob
		MagicaCloth.RenderMeshWorker/CollectLocalPositionNormalTangentForEachMeshJob
		MagicaCloth.RenderMeshWorker/CollectLocalPositionNormalTangentForEachVertexJob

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
		File Offset 0x03613E70
		Ram Offset 0x183615070
		Virtual Method Slot: 65535

	Method: Warmup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036147A0
		Ram Offset 0x1836159a0
		Virtual Method Slot: 8

	Method: PreUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x01A2C5C0
		Ram Offset 0x181a2d7c0
		Virtual Method Slot: 9

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: PostUpdate:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03613F00
		Ram Offset 0x183615100
		Virtual Method Slot: 10

		Parameter 0:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: CollectionVertex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03612BF0
		Ram Offset 0x183613df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: r_minfo
			Type: MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
			Default Value: 
		Parameter 1:
			Name: sharedChildVertexInfoList
			Type: Unity.Collections.NativeArray`1<System.UInt32>
			Default Value: 
		Parameter 2:
			Name: sharedChildVertexWeightList
			Type: Unity.Collections.NativeArray`1<MagicaCloth.MeshData/VertexWeight>
			Default Value: 
		Parameter 3:
			Name: virtualPosList
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float3>
			Default Value: 
		Parameter 4:
			Name: virtualRotList
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion>
			Default Value: 
		Parameter 5:
			Name: tpos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: trot
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 7:
			Name: tscl
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 8:
			Name: itrot
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 9:
			Name: scaleRatio
			Type: System.Single
			Default Value: 
		Parameter 10:
			Name: scaleDirection
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 11:
			Name: calcNormal
			Type: System.Boolean
			Default Value: 
		Parameter 12:
			Name: calcTangent
			Type: System.Boolean
			Default Value: 
		Parameter 13:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 14:
			Name: i
			Type: System.Int32
			Default Value: 
		Parameter 15:
			Name: flag
			Type: System.UInt32
			Default Value: 
		Parameter 16:
			Name: renderPosList
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float3>
			Default Value: 
		Parameter 17:
			Name: renderNormalList
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float3>
			Default Value: 
		Parameter 18:
			Name: renderTangentList
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float4>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
