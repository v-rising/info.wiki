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
		File Offset 0x01C01AD0
		Ram Offset 0x181c026d0
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C022C0
		Ram Offset 0x181c02ec0
		Virtual Method Slot: 6

	Method: AddMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFF3C0
		Ram Offset 0x181bfffc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bmesh
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: RemoveMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C02F50
		Ram Offset 0x181c03b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bmesh
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: ContainsMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C00ED0
		Ram Offset 0x181c01ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bmesh
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: AddVirtualMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C00640
		Ram Offset 0x181c01240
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
		File Offset 0x01C02B00
		Ram Offset 0x181c03700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uid
			Type: System.Int32
			Default Value: 
	Method: SetSharedVirtualMeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C05020
		Ram Offset 0x181c05c20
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
		File Offset 0x01C03FE0
		Ram Offset 0x181c04be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ExistsVirtualMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C02740
		Ram Offset 0x181c03340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: GetVirtualMeshInfo:
		Accessibility: Public
		Return Type: MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo
		File Offset 0x01C028D0
		Ram Offset 0x181c034d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: IsUseVirtualMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C02C80
		Ram Offset 0x181c03880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: IsActiveVirtualMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C029D0
		Ram Offset 0x181c035d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: SetVirtualMeshActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C05340
		Ram Offset 0x181c05f40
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
		File Offset 0x01C000F0
		Ram Offset 0x181c00cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveUseVirtualMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C03A00
		Ram Offset 0x181c04600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: AddUseVirtualVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C001F0
		Ram Offset 0x181c00df0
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
		File Offset 0x01C03B90
		Ram Offset 0x181c04790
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
		File Offset 0x01C016B0
		Ram Offset 0x181c022b0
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
		File Offset 0x01C003B0
		Ram Offset 0x181c00fb0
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
		File Offset 0x01C03D50
		Ram Offset 0x181c04950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ResetFuturePredictionVirtualMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C044B0
		Ram Offset 0x181c050b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: virtualMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ChangeVirtualMeshUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C00D50
		Ram Offset 0x181c01950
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
		File Offset 0x01C05450
		Ram Offset 0x181c06050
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
		File Offset 0x01C05F50
		Ram Offset 0x181c06b50
		Virtual Method Slot: 65535

	Method: get_VirtualMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05FA0
		Ram Offset 0x181c06ba0
		Virtual Method Slot: 65535

	Method: get_VirtualMeshVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C06260
		Ram Offset 0x181c06e60
		Virtual Method Slot: 65535

	Method: get_VirtualMeshTriangleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C060E0
		Ram Offset 0x181c06ce0
		Virtual Method Slot: 65535

	Method: get_VirtualMeshVertexUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C06310
		Ram Offset 0x181c06f10
		Virtual Method Slot: 65535

	Method: get_VirtualMeshUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C06190
		Ram Offset 0x181c06d90
		Virtual Method Slot: 65535

	Method: get_VirtualMeshPauseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05FF0
		Ram Offset 0x181c06bf0
		Virtual Method Slot: 65535

	Method: AddSharedChildMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01BFFC50
		Ram Offset 0x181c00850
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
		File Offset 0x01C02A40
		Ram Offset 0x181c03640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cuid
			Type: System.Int64
			Default Value: 
	Method: SetSharedChildMeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C04EE0
		Ram Offset 0x181c05ae0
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
		File Offset 0x01C035E0
		Ram Offset 0x181c041e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sharedChildMeshIndex
			Type: System.Int32
			Default Value: 
	Method: get_SharedRenderMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05F00
		Ram Offset 0x181c06b00
		Virtual Method Slot: 65535

	Method: get_SharedChildMeshCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05EB0
		Ram Offset 0x181c06ab0
		Virtual Method Slot: 65535

	Method: AddRenderMesh:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01BFF5F0
		Ram Offset 0x181c001f0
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
		File Offset 0x01C057D0
		Ram Offset 0x181c063d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: AddRenderMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BFF420
		Ram Offset 0x181c00020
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
		File Offset 0x01C02AA0
		Ram Offset 0x181c036a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uid
			Type: System.Int32
			Default Value: 
	Method: SetRenderSharedMeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C04A30
		Ram Offset 0x181c05630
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
		File Offset 0x01C03190
		Ram Offset 0x181c03d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveRenderMeshBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C02FD0
		Ram Offset 0x181c03bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: ChangeRenderMeshUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C00C80
		Ram Offset 0x181c01880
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
		File Offset 0x01C02C10
		Ram Offset 0x181c03810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: IsActiveRenderMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C02960
		Ram Offset 0x181c03560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: SetRenderMeshFlag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C04890
		Ram Offset 0x181c05490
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
		File Offset 0x01C02B60
		Ram Offset 0x181c03760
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
		File Offset 0x01C04670
		Ram Offset 0x181c05270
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
		File Offset 0x01BFFF00
		Ram Offset 0x181c00b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveUseRenderMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C03780
		Ram Offset 0x181c04380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderMeshIndex
			Type: System.Int32
			Default Value: 
	Method: LinkRenderMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C02D20
		Ram Offset 0x181c03920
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
		File Offset 0x01C05570
		Ram Offset 0x181c06170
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
		File Offset 0x01C01250
		Ram Offset 0x181c01e50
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
		File Offset 0x01C010C0
		Ram Offset 0x181c01cc0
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
		File Offset 0x01C00F30
		Ram Offset 0x181c01b30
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
		File Offset 0x01C01340
		Ram Offset 0x181c01f40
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
		File Offset 0x01C05A30
		Ram Offset 0x181c06630
		Virtual Method Slot: 65535

	Method: get_RenderMeshVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05D00
		Ram Offset 0x181c06900
		Virtual Method Slot: 65535

	Method: get_RenderMeshUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05B80
		Ram Offset 0x181c06780
		Virtual Method Slot: 65535

	Method: get_RenderMeshVertexUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05DC0
		Ram Offset 0x181c069c0
		Virtual Method Slot: 65535

	Method: get_RenderMeshPauseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C05A80
		Ram Offset 0x181c06680
		Virtual Method Slot: 65535

	Method: FinishMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C027A0
		Ram Offset 0x181c033a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C058B0
		Ram Offset 0x181c064b0
		Virtual Method Slot: 65535
