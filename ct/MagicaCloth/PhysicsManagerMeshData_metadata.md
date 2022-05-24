Type: MagicaCloth.PhysicsManagerMeshData:
	Base Class: 
		MagicaCloth.PhysicsManagerAccess

	Interfaces:

	Nested Types:
		MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo
		MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
		MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo
		MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo
		MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo
		MagicaCloth.PhysicsManagerMeshData/RenderMeshState

	Static Field: RenderVertexFlag_Use
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 65536

	Static Field: RenderStateFlag_DelayedCalculated
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 256

	Static Field: RenderStateFlag_ExistTangent
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: RenderStateFlag_ExistNormal
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Static Field: RenderStateFlag_Use
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: MeshFlag_MeshLink
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 268435456

	Static Field: MeshFlag_UpdateUseVertexBack
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 33554432

	Static Field: MeshFlag_UpdateUseVertexFront
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16777216

	Static Field: MeshFlag_ExistWeights
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 262144

	Static Field: MeshFlag_ExistTangents
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 131072

	Static Field: MeshFlag_ExistNormals
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 65536

	Static Field: Meshflag_Pause
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 32

	Static Field: Meshflag_CalcTangent
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 16

	Static Field: Meshflag_CalcNormal
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 8

	Static Field: MeshFlag_Skinning
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: MeshFlag_Active
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: MaxRenderMeshLinkCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 4

	Static Field: VirtualVertexFlag_Use
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: meshSet
		Type: System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: sharedVirtualMeshInfoList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: sharedVirtualMeshIdToIndexDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: sharedVirtualUvList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float2>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: sharedVirtualVertexInfoList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.UInt32>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: sharedVirtualWeightList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: sharedVirtualTriangleList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: sharedVirtualVertexToTriangleInfoList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.UInt32>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: sharedVirtualVertexToTriangleIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: virtualMeshInfoList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: virtualVertexMeshIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int16>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: virtualVertexUseList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Byte>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: virtualVertexFixList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Byte>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: virtualVertexFlagList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Byte>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: virtualPosList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: virtualRotList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: virtualTransformIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: virtualTriangleNormalList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: virtualTriangleTangentList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: virtualTriangleMeshIndexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.UInt16>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: sharedChildMeshInfoList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: sharedChildMeshIdToSharedVirtualMeshIndexDict
		Type: System.Collections.Generic.Dictionary`2<System.Int64,System.Int32>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: sharedChildVertexInfoList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.UInt32>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: sharedChildWeightList
		Type: MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: sharedRenderMeshInfoList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: sharedRenderMeshIdToIndexDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: sharedRenderVertices
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: sharedRenderNormals
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: sharedRenderTangents
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4>
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: sharedBonesPerVertexList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Byte>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: sharedBonesPerVertexStartList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.Int32>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: sharedBoneWeightList
		Type: MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: renderMeshInfoList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo>
		Offset in Defining Type: 0x118
		Has Default: False

	Field: renderMeshStateDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState>
		Offset in Defining Type: 0x120
		Has Default: False

	Field: renderVertexFlagList
		Type: MagicaCloth.FixedChunkNativeArray`1<System.UInt32>
		Offset in Defining Type: 0x128
		Has Default: False

	Field: renderPosList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x130
		Has Default: False

	Field: renderNormalList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>
		Offset in Defining Type: 0x138
		Has Default: False

	Field: renderTangentList
		Type: MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: renderBoneWeightList
		Type: MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1>
		Offset in Defining Type: 0x148
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CF730
		Ram Offset 0x1836d0930
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CFF20
		Ram Offset 0x1836d1120
		Virtual Method Slot: 6

	Method: AddMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CD020
		Ram Offset 0x1836ce220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bmesh
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: RemoveMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D0BB0
		Ram Offset 0x1836d1db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bmesh
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: ContainsMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036CEB30
		Ram Offset 0x1836cfd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bmesh
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: AddVirtualMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036CE2A0
		Ram Offset 0x1836cf4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uid
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vertexCount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: weightCount
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: boneCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: triangleCount
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: vertexToTriangleIndexCount
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsEmptySharedVirtualMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D0760
		Ram Offset 0x1836d1960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uid
			Type: System.Int32
			Default Value: 
	Method: SetSharedVirtualMeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D2C80
		Ram Offset 0x1836d3e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sharedVertexInfoList
			Type: System.UInt32[]
			Default Value: 
		Parameter 2:
			Name: sharedWeightList
			Type: MagicaCloth.MeshData/VertexWeight[]
			Default Value: 
		Parameter 3:
			Name: sharedUv
			Type: UnityEngine.Vector2[]
			Default Value: 
		Parameter 4:
			Name: sharedTriangles
			Type: System.Int32[]
			Default Value: 
		Parameter 5:
			Name: vertexToTriangleInfoList
			Type: System.UInt32[]
			Default Value: 
		Parameter 6:
			Name: vertexToTriangleIndexList
			Type: System.Int32[]
			Default Value: 
	Method: RemoveVirtualMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D1C40
		Ram Offset 0x1836d2e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ExistsVirtualMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D03A0
		Ram Offset 0x1836d15a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: GetVirtualMeshInfo:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
		File Offset 0x036D0530
		Ram Offset 0x1836d1730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: IsUseVirtualMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D08E0
		Ram Offset 0x1836d1ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: IsActiveVirtualMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D0630
		Ram Offset 0x1836d1830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: SetVirtualMeshActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D2FA0
		Ram Offset 0x1836d41a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: AddUseVirtualMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CDD50
		Ram Offset 0x1836cef50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveUseVirtualMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D1660
		Ram Offset 0x1836d2860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: AddUseVirtualVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036CDE50
		Ram Offset 0x1836cf050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: fix
			Type: System.Boolean
			Default Value: 
	Method: RemoveUseVirtualVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D17F0
		Ram Offset 0x1836d29f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: fix
			Type: System.Boolean
			Default Value: 
	Method: CopyToVirtualMeshWorldData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CF310
		Ram Offset 0x1836d0510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: vertices
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 2:
			Name: normals
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 3:
			Name: tangents
			Type: UnityEngine.Vector3[]
			Default Value: 
	Method: AddVirtualMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CE010
		Ram Offset 0x1836cf210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: boneList
			Type: System.Collections.Generic.List`1<UnityEngine.Transform>
			Default Value: 
	Method: RemoveVirtualMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D19B0
		Ram Offset 0x1836d2bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionVirtualMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D2110
		Ram Offset 0x1836d3310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ChangeVirtualMeshUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CE9B0
		Ram Offset 0x1836cfbb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: SetVirtualMeshFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D30B0
		Ram Offset 0x1836d42b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: get_SharedVirtualMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3BB0
		Ram Offset 0x1836d4db0
		Virtual Method Slot: 65535

	Method: get_VirtualMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3C00
		Ram Offset 0x1836d4e00
		Virtual Method Slot: 65535

	Method: get_VirtualMeshVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3EC0
		Ram Offset 0x1836d50c0
		Virtual Method Slot: 65535

	Method: get_VirtualMeshTriangleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3D40
		Ram Offset 0x1836d4f40
		Virtual Method Slot: 65535

	Method: get_VirtualMeshVertexUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3F70
		Ram Offset 0x1836d5170
		Virtual Method Slot: 65535

	Method: get_VirtualMeshUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3DF0
		Ram Offset 0x1836d4ff0
		Virtual Method Slot: 65535

	Method: get_VirtualMeshPauseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3C50
		Ram Offset 0x1836d4e50
		Virtual Method Slot: 65535

	Method: AddSharedChildMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036CD8B0
		Ram Offset 0x1836ceab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cuid
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: vertexCount
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: weightCount
			Type: System.Int32
			Default Value: 
	Method: IsEmptySharedChildMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D06A0
		Ram Offset 0x1836d18a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cuid
			Type: System.Int64
			Default Value: 
	Method: SetSharedChildMeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D2B40
		Ram Offset 0x1836d3d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sharedMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sharedVertexInfoList
			Type: System.UInt32[]
			Default Value: 
		Parameter 2:
			Name: sharedVertexWeightList
			Type: MagicaCloth.MeshData/VertexWeight[]
			Default Value: 
	Method: RemoveSharedChildMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D1240
		Ram Offset 0x1836d2440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sharedChildMeshIndex
			Type: System.Int32
			Default Value: 
	Method: get_SharedRenderMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3B60
		Ram Offset 0x1836d4d60
		Virtual Method Slot: 65535

	Method: get_SharedChildMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3B10
		Ram Offset 0x1836d4d10
		Virtual Method Slot: 65535

	Method: AddRenderMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036CD250
		Ram Offset 0x1836ce450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uid
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: isSkinning
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: baseScale
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 3:
			Name: vertexCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: rendererBoneIndex
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: boneWeightCount
			Type: System.Int32
			Default Value: 
	Method: UpdateMeshState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D3430
		Ram Offset 0x1836d4630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: AddRenderMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CD080
		Ram Offset 0x1836ce280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: rendererTransform
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsEmptySharedRenderMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D0700
		Ram Offset 0x1836d1900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uid
			Type: System.Int32
			Default Value: 
	Method: SetRenderSharedMeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D2690
		Ram Offset 0x1836d3890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: isSkinning
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: sharedVertices
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 3:
			Name: sharedNormals
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 4:
			Name: sharedTangents
			Type: UnityEngine.Vector4[]
			Default Value: 
		Parameter 5:
			Name: sharedBonesPerVertex
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 6:
			Name: sharedBoneWeights
			Type: Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1>
			Default Value: 
	Method: RemoveRenderMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D0DF0
		Ram Offset 0x1836d1ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveRenderMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D0C30
		Ram Offset 0x1836d1e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ChangeRenderMeshUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CE8E0
		Ram Offset 0x1836cfae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsUseRenderMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D0870
		Ram Offset 0x1836d1a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: IsActiveRenderMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D05C0
		Ram Offset 0x1836d17c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: SetRenderMeshFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D24F0
		Ram Offset 0x1836d36f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsRenderMeshFlag:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036D07C0
		Ram Offset 0x1836d19c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: flag
			Type: System.UInt32
			Default Value: 
	Method: SetRenderMeshActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D22D0
		Ram Offset 0x1836d34d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: AddUseRenderMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CDB60
		Ram Offset 0x1836ced60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveUseRenderMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D13E0
		Ram Offset 0x1836d25e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: LinkRenderMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D0980
		Ram Offset 0x1836d1b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: childMeshVertexStart
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: childMeshWeightStart
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: virtualMeshVertexStart
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: sharedVirtualMeshVertexStart
			Type: System.Int32
			Default Value: 
	Method: UnlinkRenderMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D31D0
		Ram Offset 0x1836d43d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: childMeshVertexStart
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: childMeshWeightStart
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: virtualMeshVertexStart
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: sharedVirtualMeshVertexStart
			Type: System.Int32
			Default Value: 
	Method: CopyToRenderMeshLocalPositionData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CEEB0
		Ram Offset 0x1836d00b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: mesh
			Type: UnityEngine.Mesh
			Default Value: 
		Parameter 2:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: CopyToRenderMeshLocalNormalTangentData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CED20
		Ram Offset 0x1836cff20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: mesh
			Type: UnityEngine.Mesh
			Default Value: 
		Parameter 2:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: normal
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: tangent
			Type: System.Boolean
			Default Value: 
	Method: CopyToRenderMeshBoneWeightData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CEB90
		Ram Offset 0x1836cfd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: mesh
			Type: UnityEngine.Mesh
			Default Value: 
		Parameter 2:
			Name: sharedMesh
			Type: UnityEngine.Mesh
			Default Value: 
		Parameter 3:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: CopyToRenderMeshWorldData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CEFA0
		Ram Offset 0x1836d01a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: target
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: vertices
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 3:
			Name: normals
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 4:
			Name: tangents
			Type: UnityEngine.Vector3[]
			Default Value: 
	Method: get_RenderMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3690
		Ram Offset 0x1836d4890
		Virtual Method Slot: 65535

	Method: get_RenderMeshVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3960
		Ram Offset 0x1836d4b60
		Virtual Method Slot: 65535

	Method: get_RenderMeshUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D37E0
		Ram Offset 0x1836d49e0
		Virtual Method Slot: 65535

	Method: get_RenderMeshVertexUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D3A20
		Ram Offset 0x1836d4c20
		Virtual Method Slot: 65535

	Method: get_RenderMeshPauseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x036D36E0
		Ram Offset 0x1836d48e0
		Virtual Method Slot: 65535

	Method: FinishMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D0400
		Ram Offset 0x1836d1600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036D3510
		Ram Offset 0x1836d4710
		Virtual Method Slot: 65535
