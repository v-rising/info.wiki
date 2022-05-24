Type: PhysicsManagerMeshData


	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void Create()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> fixedNativeList = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo>()

		fixedNativeList..ctor()
		this.sharedVirtualMeshInfoList = fixedNativeList
		MagicaCloth.FixedChunkNativeArray`1<System.UInt32> fixedChunkNativeArray = new MagicaCloth.FixedChunkNativeArray`1<System.UInt32>()

		fixedChunkNativeArray..ctor()
		this.sharedVirtualVertexInfoList = fixedChunkNativeArray
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> fixedChunkNativeArray2 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight>()

		fixedChunkNativeArray2..ctor()
		this.sharedVirtualWeightList = fixedChunkNativeArray2
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float2> fixedChunkNativeArray3 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float2>()

		fixedChunkNativeArray3..ctor()
		this.sharedVirtualUvList = fixedChunkNativeArray3
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray4 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray4..ctor()
		this.sharedVirtualTriangleList = fixedChunkNativeArray4
		MagicaCloth.FixedChunkNativeArray`1<System.UInt32> fixedChunkNativeArray5 = new MagicaCloth.FixedChunkNativeArray`1<System.UInt32>()

		fixedChunkNativeArray5..ctor()
		this.sharedVirtualVertexToTriangleInfoList = fixedChunkNativeArray5
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray6 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray6..ctor()
		this.sharedVirtualVertexToTriangleIndexList = fixedChunkNativeArray6
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> fixedNativeList2 = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo>()

		fixedNativeList2..ctor()
		this.virtualMeshInfoList = fixedNativeList2
		MagicaCloth.FixedChunkNativeArray`1<System.Int16> fixedChunkNativeArray7 = new MagicaCloth.FixedChunkNativeArray`1<System.Int16>()

		fixedChunkNativeArray7..ctor()
		this.virtualVertexMeshIndexList = fixedChunkNativeArray7
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> fixedChunkNativeArray8 = new MagicaCloth.FixedChunkNativeArray`1<System.Byte>()

		fixedChunkNativeArray8..ctor()
		this.virtualVertexUseList = fixedChunkNativeArray8
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> fixedChunkNativeArray9 = new MagicaCloth.FixedChunkNativeArray`1<System.Byte>()

		fixedChunkNativeArray9..ctor()
		this.virtualVertexFixList = fixedChunkNativeArray9
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> fixedChunkNativeArray10 = new MagicaCloth.FixedChunkNativeArray`1<System.Byte>()

		fixedChunkNativeArray10..ctor()
		this.virtualVertexFlagList = fixedChunkNativeArray10
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray11 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray11..ctor()
		this.virtualPosList = fixedChunkNativeArray11
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> fixedChunkNativeArray12 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion>()

		fixedChunkNativeArray12..ctor()
		this.virtualRotList = fixedChunkNativeArray12
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray13 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray13..ctor()
		this.virtualTransformIndexList = fixedChunkNativeArray13
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray14 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray14..ctor()
		this.virtualTriangleNormalList = fixedChunkNativeArray14
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray15 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray15..ctor()
		this.virtualTriangleTangentList = fixedChunkNativeArray15
		MagicaCloth.FixedChunkNativeArray`1<System.UInt16> fixedChunkNativeArray16 = new MagicaCloth.FixedChunkNativeArray`1<System.UInt16>()

		fixedChunkNativeArray16..ctor()
		this.virtualTriangleMeshIndexList = fixedChunkNativeArray16
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> fixedNativeList3 = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo>()

		fixedNativeList3..ctor()
		this.sharedChildMeshInfoList = fixedNativeList3
		MagicaCloth.FixedChunkNativeArray`1<System.UInt32> fixedChunkNativeArray17 = new MagicaCloth.FixedChunkNativeArray`1<System.UInt32>()

		fixedChunkNativeArray17..ctor()
		this.sharedChildVertexInfoList = fixedChunkNativeArray17
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> fixedChunkNativeArray18 = new MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight>()

		fixedChunkNativeArray18..ctor()
		this.sharedChildWeightList = fixedChunkNativeArray18
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> fixedNativeList4 = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo>()

		fixedNativeList4..ctor()
		this.sharedRenderMeshInfoList = fixedNativeList4
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray19 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray19..ctor()
		this.sharedRenderVertices = fixedChunkNativeArray19
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray20 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray20..ctor()
		this.sharedRenderNormals = fixedChunkNativeArray20
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> fixedChunkNativeArray21 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4>()

		fixedChunkNativeArray21..ctor()
		this.sharedRenderTangents = fixedChunkNativeArray21
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> fixedChunkNativeArray22 = new MagicaCloth.FixedChunkNativeArray`1<System.Byte>()

		fixedChunkNativeArray22..ctor()
		this.sharedBonesPerVertexList = fixedChunkNativeArray22
		MagicaCloth.FixedChunkNativeArray`1<System.Int32> fixedChunkNativeArray23 = new MagicaCloth.FixedChunkNativeArray`1<System.Int32>()

		fixedChunkNativeArray23..ctor()
		this.sharedBonesPerVertexStartList = fixedChunkNativeArray23
		MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> fixedChunkNativeArray24 = new MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1>()

		fixedChunkNativeArray24..ctor()
		this.sharedBoneWeightList = fixedChunkNativeArray24
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> fixedNativeList5 = new MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo>()

		fixedNativeList5..ctor()
		this.renderMeshInfoList = fixedNativeList5
		MagicaCloth.FixedChunkNativeArray`1<System.UInt32> fixedChunkNativeArray25 = new MagicaCloth.FixedChunkNativeArray`1<System.UInt32>()

		fixedChunkNativeArray25..ctor()
		this.renderVertexFlagList = fixedChunkNativeArray25
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray26 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray26..ctor()
		this.renderPosList = fixedChunkNativeArray26
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> fixedChunkNativeArray27 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3>()

		fixedChunkNativeArray27..ctor()
		this.renderNormalList = fixedChunkNativeArray27
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> fixedChunkNativeArray28 = new MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4>()

		fixedChunkNativeArray28..ctor()
		this.renderTangentList = fixedChunkNativeArray28
		MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> fixedChunkNativeArray29 = new MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1>()

		fixedChunkNativeArray29..ctor()
		this.renderBoneWeightList = fixedChunkNativeArray29



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void Dispose()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = this.sharedVirtualMeshInfoList

		if (sharedVirtualMeshInfoList != 0)

		    sharedVirtualMeshInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexInfoList = this.sharedVirtualVertexInfoList

		    sharedVirtualVertexInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedVirtualWeightList = this.sharedVirtualWeightList

		    sharedVirtualWeightList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float2> sharedVirtualUvList = this.sharedVirtualUvList

		    sharedVirtualUvList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualTriangleList = this.sharedVirtualTriangleList

		    sharedVirtualTriangleList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexToTriangleInfoList = this.sharedVirtualVertexToTriangleInfoList

		    sharedVirtualVertexToTriangleInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualVertexToTriangleIndexList = this.sharedVirtualVertexToTriangleIndexList

		    sharedVirtualVertexToTriangleIndexList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		    virtualMeshInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int16> virtualVertexMeshIndexList = this.virtualVertexMeshIndexList

		    virtualVertexMeshIndexList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = this.virtualVertexUseList

		    virtualVertexUseList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFixList = this.virtualVertexFixList

		    virtualVertexFixList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFlagList = this.virtualVertexFlagList

		    virtualVertexFlagList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList

		    virtualPosList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList

		    virtualRotList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList = this.virtualTransformIndexList

		    virtualTransformIndexList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualTriangleNormalList = this.virtualTriangleNormalList

		    virtualTriangleNormalList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualTriangleTangentList = this.virtualTriangleTangentList

		    virtualTriangleTangentList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt16> virtualTriangleMeshIndexList = this.virtualTriangleMeshIndexList

		    virtualTriangleMeshIndexList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList = this.sharedChildMeshInfoList

		    sharedChildMeshInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedChildVertexInfoList = this.sharedChildVertexInfoList

		    sharedChildVertexInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedChildWeightList = this.sharedChildWeightList

		    sharedChildWeightList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList = this.sharedRenderMeshInfoList

		    sharedRenderMeshInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderVertices = this.sharedRenderVertices

		    sharedRenderVertices.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderNormals = this.sharedRenderNormals

		    sharedRenderNormals.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> sharedRenderTangents = this.sharedRenderTangents

		    sharedRenderTangents.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> sharedBonesPerVertexList = this.sharedBonesPerVertexList

		    sharedBonesPerVertexList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedBonesPerVertexStartList = this.sharedBonesPerVertexStartList

		    sharedBonesPerVertexStartList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> sharedBoneWeightList = this.sharedBoneWeightList

		    sharedBoneWeightList.Dispose()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		    renderMeshInfoList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> renderVertexFlagList = this.renderVertexFlagList

		    renderVertexFlagList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList = this.renderPosList

		    renderPosList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList = this.renderNormalList

		    renderNormalList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList = this.renderTangentList

		    renderTangentList.Dispose()
		    MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> renderBoneWeightList = this.renderBoneWeightList

		    renderBoneWeightList.Dispose()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void AddMesh(MagicaCloth.BaseMeshDeformer bmesh)
		System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer> meshSet = this.meshSet

		System.Boolean boolean = meshSet.Add(bmesh) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveMesh(MagicaCloth.BaseMeshDeformer bmesh)
		System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer> meshSet = this.meshSet

		System.Boolean boolean = meshSet.Contains(bmesh) //(T item)

		if (boolean != False)
		    System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer> meshSet2 = this.meshSet

		    System.Boolean boolean2 = meshSet2.Remove(bmesh) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean ContainsMesh(MagicaCloth.BaseMeshDeformer bmesh)
		System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer> meshSet = this.meshSet

		System.Boolean boolean = meshSet.Contains(bmesh) //(T item)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 AddVirtualMesh(System.Int32 uid, System.Int32 vertexCount, System.Int32 weightCount, System.Int32 boneCount, System.Int32 triangleCount, System.Int32 vertexToTriangleIndexCount, UnityEngine.Transform transform)
		ulong local8 = 0

		if (uid != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedVirtualMeshIdToIndexDict = this.sharedVirtualMeshIdToIndexDict
		    throw new System.NullReferenceException()

		    if (local10 == 0)
		        MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexInfoList = this.sharedVirtualVertexInfoList

		        MagicaCloth.ChunkData chunkData = .AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float2> sharedVirtualUvList = this.sharedVirtualUvList

		        MagicaCloth.ChunkData chunkData2 = .AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexToTriangleInfoList = this.sharedVirtualVertexToTriangleInfoList

		        MagicaCloth.ChunkData chunkData3 = .AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedVirtualWeightList = this.sharedVirtualWeightList
		        vertexCount = weightCount

		        MagicaCloth.ChunkData chunkData4 = .AddChunk()

		        if ( > 0)
		            MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualTriangleList = this.sharedVirtualTriangleList

		            MagicaCloth.ChunkData chunkData5 = .AddChunk()
		        endif
                

		        if (vertexCount <= 0)
                    goto INSN_181C014C1
                endif
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualVertexToTriangleIndexList = this.sharedVirtualVertexToTriangleIndexList

		        MagicaCloth.ChunkData chunkData6 = .AddChunk()

		        INSN_181C014C1:
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = this.sharedVirtualMeshInfoList

		        System.Int32 int32 = sharedVirtualMeshInfoList.Add()
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedVirtualMeshIdToIndexDict2 = this.sharedVirtualMeshIdToIndexDict
		        throw new System.NullReferenceException()
		    else
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedVirtualMeshIdToIndexDict3 = this.sharedVirtualMeshIdToIndexDict

		        System.Int32 item = sharedVirtualMeshIdToIndexDict3.Item
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList2 = this.sharedVirtualMeshInfoList

		        T item2 = sharedVirtualMeshIdToIndexDict3.Item
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList3 = this.sharedVirtualMeshInfoList
		          = .
		          = .
		          = .
		          = .
		        item2 += 1

		        sharedVirtualMeshInfoList3.set_Item()
		    endif
            
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = this.virtualVertexUseList

		    MagicaCloth.ChunkData chunkData7 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int16> virtualVertexMeshIndexList = this.virtualVertexMeshIndexList

		    MagicaCloth.ChunkData chunkData8 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFixList = this.virtualVertexFixList

		    MagicaCloth.ChunkData chunkData9 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFlagList = this.virtualVertexFlagList

		    MagicaCloth.ChunkData chunkData10 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList

		    MagicaCloth.ChunkData chunkData11 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList

		    MagicaCloth.ChunkData chunkData12 = .AddChunk()
		    System.Boolean local52 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x80}" > local8

		    UnityEngine.Debug.Assert(local52) //(Boolean condition)
		    ulong local54 = 0

		    if ( <= 0)
                goto INSN_181C01761
            endif
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualTriangleNormalList = this.virtualTriangleNormalList

		    MagicaCloth.ChunkData chunkData13 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualTriangleTangentList = this.virtualTriangleTangentList

		    MagicaCloth.ChunkData chunkData14 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt16> virtualTriangleMeshIndexList = this.virtualTriangleMeshIndexList

		    MagicaCloth.ChunkData chunkData15 = .AddChunk()

		    INSN_181C01761:
		    MagicaCloth.MagicaPhysicsManager manager = this.manager
		    ulong local62 = 0

		    MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		    ulong local64 = 0
		    System.Int32 -1 = 4294967295

		    System.Int32 int322 = bone.AddBone(local62, -1, local64) //(Transform target, Int32 pindex, Boolean addParent)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		    System.Int32 int323 = virtualMeshInfoList.Add(local8) //(T element)
		    MagicaCloth.FixedChunkNativeArray`1<System.Int16> virtualVertexMeshIndexList2 = this.virtualVertexMeshIndexList
		    item = int323
		    System.Int32 local70 = int323 + 1

		    virtualVertexMeshIndexList2.Fill()

		    if ( <= 0)
                goto INSN_181C0182A
            endif
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt16> virtualTriangleMeshIndexList2 = this.virtualTriangleMeshIndexList

		    virtualTriangleMeshIndexList2.Fill()

		    INSN_181C0182A:
		    int323 = item
		    return int323
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsEmptySharedVirtualMesh(System.Int32 uid)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedVirtualMeshIdToIndexDict = this.sharedVirtualMeshIdToIndexDict
		throw new System.NullReferenceException()
		System.Boolean local4 = local3 == 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void SetSharedVirtualMeshData(System.Int32 virtualMeshIndex, System.UInt32[] sharedVertexInfoList, MagicaCloth.MeshData/VertexWeight[] sharedWeightList, UnityEngine.Vector2[] sharedUv, System.Int32[] sharedTriangles, System.UInt32[] vertexToTriangleInfoList, System.Int32[] vertexToTriangleIndexList)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		T item = .Item
		  = .
		  = .
		  = .
		  = .

		UnityEngine.Debug.Assert()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = this.sharedVirtualMeshInfoList

		T item2 = .Item
		  = .
		  = .
		  = .
		  = .

		if (constant26 == 1)
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexInfoList = this.sharedVirtualVertexInfoList
		      = .
		    Unity.Collections.NativeArray`1<T> nativeArray0 = sharedVirtualVertexInfoList.nativeArray0

		    MagicaCloth.NativeArrayExtension.CopyFromFast<System.UInt32, System.UInt32>()
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedVirtualWeightList = this.sharedVirtualWeightList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = sharedVirtualWeightList.nativeArray0

		    MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.MeshData/VertexWeight, MagicaCloth.MeshData/VertexWeight>()

		    if (sharedWeightList != 0)

		        if (sharedWeightList.Length != 0)
		            MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float2> sharedVirtualUvList = this.sharedVirtualUvList
		            Unity.Collections.NativeArray`1<T> nativeArray03 = sharedVirtualUvList.nativeArray0

		            MagicaCloth.NativeArrayExtension.CopyFromFast<Unity.Mathematics.float2, UnityEngine.Vector2>()
		        endif
                

		        if (sharedWeightList == 0)
                    goto INSN_181C05E9B
                endif

		        if (sharedWeightList.Length == 0)
                    goto INSN_181C05E9B
                endif
		        MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexToTriangleInfoList = this.sharedVirtualVertexToTriangleInfoList
		        Unity.Collections.NativeArray`1<T> nativeArray04 = sharedVirtualVertexToTriangleInfoList.nativeArray0

		        MagicaCloth.NativeArrayExtension.CopyFromFast<System.UInt32, System.UInt32>()

		        INSN_181C05E9B:

		        if (sharedWeightList == 0)
                    goto INSN_181C05ED6
                endif

		        if (sharedWeightList.Length == 0)
                    goto INSN_181C05ED6
                endif
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualVertexToTriangleIndexList = this.sharedVirtualVertexToTriangleIndexList
		        Unity.Collections.NativeArray`1<T> nativeArray05 = sharedVirtualVertexToTriangleIndexList.nativeArray0

		        MagicaCloth.NativeArrayExtension.CopyFromFast<System.Int32, System.Int32>()

		        INSN_181C05ED6:

		        if (sharedWeightList == 0)
                    goto INSN_181C05F11
                endif

		        if (sharedWeightList.Length == 0)
                    goto INSN_181C05F11
                endif
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualTriangleList = this.sharedVirtualTriangleList
		        Unity.Collections.NativeArray`1<T> nativeArray06 = sharedVirtualTriangleList.nativeArray0

		        MagicaCloth.NativeArrayExtension.CopyFromFast<System.Int32, System.Int32>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveVirtualMesh(System.Int32 virtualMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = this.sharedVirtualMeshInfoList

		    T item2 = .Item
		      = .
		      = .
		      = .
		      = .

		    if (local8 != 0)
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList2 = this.sharedVirtualMeshInfoList

		        sharedVirtualMeshInfoList2.set_Item()
		    else
		        MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexInfoList = this.sharedVirtualVertexInfoList

		        sharedVirtualVertexInfoList.RemoveChunk()
		        MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedVirtualWeightList = this.sharedVirtualWeightList

		        sharedVirtualWeightList.RemoveChunk()
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float2> sharedVirtualUvList = this.sharedVirtualUvList

		        sharedVirtualUvList.RemoveChunk()
		        MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexToTriangleInfoList = this.sharedVirtualVertexToTriangleInfoList

		        sharedVirtualVertexToTriangleInfoList.RemoveChunk()

		        if ( > 0)
		            MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualTriangleList = this.sharedVirtualTriangleList

		            sharedVirtualTriangleList.RemoveChunk()
		        endif
                

		        if ( <= 0)
                    goto INSN_181C04EDB
                endif
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedVirtualVertexToTriangleIndexList = this.sharedVirtualVertexToTriangleIndexList

		        sharedVirtualVertexToTriangleIndexList.RemoveChunk()

		        INSN_181C04EDB:
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList3 = this.sharedVirtualMeshInfoList

		        sharedVirtualMeshInfoList3.Remove()
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedVirtualMeshIdToIndexDict = this.sharedVirtualMeshIdToIndexDict

		        System.Boolean boolean2 = sharedVirtualMeshIdToIndexDict.Remove()
		    endif
            
		    MagicaCloth.FixedChunkNativeArray`1<System.Int16> virtualVertexMeshIndexList = this.virtualVertexMeshIndexList

		    virtualVertexMeshIndexList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = this.virtualVertexUseList

		    virtualVertexUseList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFixList = this.virtualVertexFixList

		    virtualVertexFixList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFlagList = this.virtualVertexFlagList

		    virtualVertexFlagList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList

		    virtualPosList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList

		    virtualRotList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList = this.virtualTransformIndexList

		    virtualTransformIndexList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualTriangleNormalList = this.virtualTriangleNormalList

		    virtualTriangleNormalList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualTriangleTangentList = this.virtualTriangleTangentList

		    virtualTriangleTangentList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt16> virtualTriangleMeshIndexList = this.virtualTriangleMeshIndexList

		    virtualTriangleMeshIndexList.RemoveChunk()
		    MagicaCloth.MagicaPhysicsManager manager = this.manager
		    ulong local30 = 0

		    MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		    System.Int32 -1 = 4294967295

		    System.Boolean boolean3 = bone.RemoveBone(local30, -1) //(Int32 boneIndex, Int32 pindex)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList

		    virtualMeshInfoList3.Remove(virtualMeshIndex) //(Int32 index)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean ExistsVirtualMesh(System.Int32 virtualMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo GetVirtualMeshInfo(System.Int32 virtualMeshIndex)
		  = virtualMeshIndex.

		T item = .Item
		  = .
		this. = constant8
		  = .
		this.manager = 
		  = .
		  = .
		this.sharedVirtualMeshInfoList = constant8
		this.sharedVirtualUvList = 
		this.sharedVirtualWeightList = item
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsUseVirtualMesh(System.Int32 virtualMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		T item = .Item

		if (item > 1)

		    if ( > 0)
		        System.Boolean local5 = constant10 > 0
		        return local5
		    endif
            
		    ulong local6 = 0
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsActiveVirtualMesh(System.Int32 virtualMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		T item = .Item
		return constant8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void SetVirtualMeshActive(System.Int32 virtualMeshIndex, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    if (sw == False)
		    else
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList

		    virtualMeshInfoList3.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void AddUseVirtualMesh(System.Int32 virtualMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList
		      = .
		      = .
		      = .
		      = .
		    item += 1

		    virtualMeshInfoList3.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveUseVirtualMesh(System.Int32 virtualMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    UnityEngine.Debug.Assert()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList

		    virtualMeshInfoList3.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean AddUseVirtualVertex(System.Int32 virtualMeshIndex, System.Int32 vindex, System.Boolean fix)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean == False)
		    return boolean
		endif
        
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		T item = .Item
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList
		  = .
		  = .
		  = .
		  = .
		item += 1

		virtualMeshInfoList3.set_Item()
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = this.virtualVertexUseList
		 += vindex

		System.Byte item2 = virtualVertexUseList.Item
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList2 = this.virtualVertexUseList
		System.Byte local13 = item2 + 1

		virtualVertexUseList2.set_Item()

		if (fix == False)
            goto INSN_181C00F9E
        endif
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFixList = this.virtualVertexFixList

		System.Byte item3 = virtualVertexFixList.Item
		item3 += 1

		virtualVertexFixList.set_Item()

		INSN_181C00F9E:
		System.Boolean local16 = local13 == constant28
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean RemoveUseVirtualVertex(System.Int32 virtualMeshIndex, System.Int32 vindex, System.Boolean fix)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean == False)
		    return boolean
		endif
        
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		T item = .Item
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList
		  = .
		  = .
		  = .
		  = .

		virtualMeshInfoList3.set_Item()
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = this.virtualVertexUseList
		 += vindex

		System.Byte item2 = virtualVertexUseList.Item
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList2 = this.virtualVertexUseList
		System.Byte local13 = item2 - 1

		virtualVertexUseList2.set_Item()

		if (fix == False)
            goto INSN_181C0493E
        endif
		MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFixList = this.virtualVertexFixList

		System.Byte item3 = virtualVertexFixList.Item

		virtualVertexFixList.set_Item()

		INSN_181C0493E:
		System.Boolean local16 = local13 == constant28
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void CopyToVirtualMeshWorldData(System.Int32 virtualMeshIndex, UnityEngine.Vector3[] vertices, UnityEngine.Vector3[] normals, UnityEngine.Vector3[] tangents)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		T item = .Item
		  = .
		  = .
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList = this.virtualPosList
		Unity.Collections.NativeArray`1<T> nativeArray0 = virtualPosList.nativeArray0

		MagicaCloth.NativeArrayExtension.CopyToFast<Unity.Mathematics.float3, UnityEngine.Vector3>()
		ulong local9 = 0

		if ( > 0)
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> virtualRotList = this.virtualRotList
		    System.Int32 0 = 0

		    T item2 = .Item

		    [instruction error - managed method being called is null]
		    System.Int32 0 = 0
		      = .
		    normals[1] = local15

		    [instruction error - managed method being called is null]
		    local9 += 1
		      = .
		    virtualMeshIndex. = local17
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void AddVirtualMeshBone(System.Int32 virtualMeshIndex, System.Collections.Generic.List`1<UnityEngine.Transform> boneList)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList = this.virtualTransformIndexList

		    MagicaCloth.ChunkData chunkData = .AddChunk()
		    ulong local14 = 0
		    ulong local15 = 0
		    System.Int32 32 = 32

		    while (local15 < )
		        MagicaCloth.MagicaPhysicsManager manager = this.manager
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList2 = this.virtualTransformIndexList

		        MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		        ulong local22 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = boneList._items
		         local26 = _items[]
		        System.Int32 -1 = 4294967295

		        System.Int32 int32 = bone.AddBone()

		        virtualTransformIndexList2.set_Item()
		        local14 += 1
		         += 8
		        local15 = local14
		    endwhile
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList

		    virtualMeshInfoList3.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveVirtualMeshBone(System.Int32 virtualMeshIndex)
		ulong local2 = 0
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo item = virtualMeshInfoList.Item
		    ulong local7 = 0
		    MagicaCloth.ChunkData vertexChunk = item.vertexChunk
		    MagicaCloth.ChunkData boneChunk = item.boneChunk
		    MagicaCloth.ChunkData triangleChunk = item.triangleChunk
		    System.Int32 transformIndex = item.transformIndex
		    System.Int32 transformIndex2 = item.transformIndex

		    if (transformIndex2 > 0)
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList = this.virtualTransformIndexList
		        boneChunk += local7

		        System.Int32 item2 = virtualTransformIndexList.Item
		        MagicaCloth.MagicaPhysicsManager manager = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		        System.Int32 -1 = 4294967295

		        System.Boolean boolean2 = bone.RemoveBone(item2, -1) //(Int32 boneIndex, Int32 pindex)
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList2 = this.virtualTransformIndexList
		        boneChunk += local7

		        virtualTransformIndexList2.set_Item()
		        local7 += 1
		    endif
            
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList3 = this.virtualTransformIndexList

		    virtualTransformIndexList3.RemoveChunk()

		    [instruction error - managed method being called is null]
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList

		    virtualMeshInfoList3.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void ResetFuturePredictionVirtualMeshBone(System.Int32 virtualMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		    ulong local6 = 0
		      = .

		    if (item > 0)
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList = this.virtualTransformIndexList
		         += local6

		        System.Int32 item2 = virtualTransformIndexList.Item
		        MagicaCloth.MagicaPhysicsManager manager = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		        MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList = bone.boneFlagList

		        System.Byte item3 = boneFlagList.Item
		        MagicaCloth.FixedNativeList`1<System.Byte> boneFlagList2 = bone.boneFlagList

		        boneFlagList2.set_Item(item2, item3) //(Int32 index, T value)
		        local6 += 1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void ChangeVirtualMeshUseUnityPhysics(System.Int32 virtualMeshIndex, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		    MagicaCloth.MagicaPhysicsManager manager = this.manager
		      = .
		      = .

		    MagicaCloth.PhysicsManagerBoneData bone = manager.Bone

		    bone.ChangeUnityPhysicsCount(virtualMeshIndex, sw) //(Int32 boneIndex, Boolean sw)
		    ulong local11 = 0

		    if (constant15 > 0)
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList = this.virtualTransformIndexList
		         += local11

		        System.Int32 item2 = virtualTransformIndexList.Item
		        MagicaCloth.MagicaPhysicsManager manager2 = this.manager

		        MagicaCloth.PhysicsManagerBoneData bone2 = manager2.Bone

		        bone2.ChangeUnityPhysicsCount(item2, sw) //(Int32 boneIndex, Boolean sw)
		        local11 += 1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void SetVirtualMeshFlag(System.Int32 virtualMeshIndex, System.UInt32 flag, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Boolean boolean = virtualMeshInfoList.Exists(virtualMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .

		    if (sw == False)
		    else
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList

		    virtualMeshInfoList3.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_SharedVirtualMeshCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = this.sharedVirtualMeshInfoList

		System.Int32 count = sharedVirtualMeshInfoList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_VirtualMeshCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		System.Int32 count = virtualMeshInfoList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_VirtualMeshVertexCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item
		    local2 += 1
		      = .
		    local2 += item
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList
		endwhile
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_VirtualMeshTriangleCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item
		    local2 += 1
		      = .
		    local2 += item
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList
		endwhile
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_VirtualMeshVertexUseCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item

		    if (constant9 > 1)
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		        T item2 = .Item
		          = .
		        local2 += item2
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList
		    local2 += 1
		endwhile
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_VirtualMeshUseCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		while (local4 < )

		    T item = .Item

		    if (item > 1)

		        if ( > 0)
		            System.Boolean local8 = constant12 > 0
		        else
		            ulong local9 = 0
		        endif
                
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList
		        local2 += local9
		        local3 += 1
		        local4 = local3
		    endwhile
            
		    return local2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_VirtualMeshPauseCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item

		    if (item > 1)

		        if ( > 0)

		            if (constant12 > 0)
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList2 = this.virtualMeshInfoList

		                T item2 = .Item

		                if (constant17 > 32)
		                    local2 += 1
		                endif
                        
		                MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList3 = this.virtualMeshInfoList
		                local2 += 1
		            endwhile
                    
		            return local2
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 AddSharedChildMesh(System.Int64 cuid, System.Int32 virtualMeshIndex, System.Int32 vertexCount, System.Int32 weightCount)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = this.virtualMeshInfoList

		T item = .Item
		System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> sharedChildMeshIdToSharedVirtualMeshIndexDict = this.sharedChildMeshIdToSharedVirtualMeshIndexDict
		  = .
		  = .
		  = .
		  = .
		throw new System.NullReferenceException()

		if (local8 == 0)
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedChildVertexInfoList = this.sharedChildVertexInfoList

		    MagicaCloth.ChunkData chunkData = sharedChildMeshIdToSharedVirtualMeshIndexDict.AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedChildWeightList = this.sharedChildWeightList

		    MagicaCloth.ChunkData chunkData2 = sharedChildMeshIdToSharedVirtualMeshIndexDict.AddChunk()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList = this.sharedChildMeshInfoList

		    System.Int32 int32 = sharedChildMeshInfoList.Add()
		    System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> sharedChildMeshIdToSharedVirtualMeshIndexDict2 = this.sharedChildMeshIdToSharedVirtualMeshIndexDict
		    virtualMeshIndex = int32
		    throw new System.NullReferenceException()
		else
		    System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> sharedChildMeshIdToSharedVirtualMeshIndexDict3 = this.sharedChildMeshIdToSharedVirtualMeshIndexDict

		    System.Int32 item2 = sharedChildMeshIdToSharedVirtualMeshIndexDict3.Item
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList2 = this.sharedChildMeshInfoList
		    virtualMeshIndex = item2

		    T item3 = sharedChildMeshIdToSharedVirtualMeshIndexDict3.Item
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList3 = this.sharedChildMeshInfoList
		      = .
		      = .
		    item3 += 1

		    sharedChildMeshInfoList3.set_Item()
		endif
        
		return virtualMeshIndex
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsEmptySharedChildMesh(System.Int64 cuid)
		System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> sharedChildMeshIdToSharedVirtualMeshIndexDict = this.sharedChildMeshIdToSharedVirtualMeshIndexDict
		throw new System.NullReferenceException()
		System.Boolean local4 = local3 == 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void SetSharedChildMeshData(System.Int32 sharedMeshIndex, System.UInt32[] sharedVertexInfoList, MagicaCloth.MeshData/VertexWeight[] sharedVertexWeightList)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList = this.sharedChildMeshInfoList

		T item = .Item
		  = .

		if ( == 1)
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedChildVertexInfoList = this.sharedChildVertexInfoList
		      = .
		    Unity.Collections.NativeArray`1<T> nativeArray0 = sharedChildVertexInfoList.nativeArray0

		    MagicaCloth.NativeArrayExtension.CopyFromFast<System.UInt32, System.UInt32>()
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedChildWeightList = this.sharedChildWeightList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = sharedChildWeightList.nativeArray0

		    MagicaCloth.NativeArrayExtension.CopyFromFast<MagicaCloth.MeshData/VertexWeight, MagicaCloth.MeshData/VertexWeight>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveSharedChildMesh(System.Int32 sharedChildMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList = this.sharedChildMeshInfoList

		T item = .Item
		  = .
		  = .

		if (sharedChildMeshInfoList != 0)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList2 = this.sharedChildMeshInfoList

		    sharedChildMeshInfoList2.set_Item()
		    return
		endif
        
		MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedChildVertexInfoList = this.sharedChildVertexInfoList

		sharedChildVertexInfoList.RemoveChunk()
		MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedChildWeightList = this.sharedChildWeightList

		sharedChildWeightList.RemoveChunk()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList3 = this.sharedChildMeshInfoList

		sharedChildMeshInfoList3.Remove(sharedChildMeshIndex) //(Int32 index)
		System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> sharedChildMeshIdToSharedVirtualMeshIndexDict = this.sharedChildMeshIdToSharedVirtualMeshIndexDict

		System.Boolean boolean = sharedChildMeshIdToSharedVirtualMeshIndexDict.Remove()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_SharedRenderMeshCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList = this.sharedRenderMeshInfoList

		System.Int32 count = sharedRenderMeshInfoList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_SharedChildMeshCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedChildMeshInfo> sharedChildMeshInfoList = this.sharedChildMeshInfoList

		System.Int32 count = sharedChildMeshInfoList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 AddRenderMesh(System.Int32 uid, System.Boolean isSkinning, UnityEngine.Vector3 baseScale, System.Int32 vertexCount, System.Int32 rendererBoneIndex, System.Int32 boneWeightCount)

		if (uid != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedRenderMeshIdToIndexDict = this.sharedRenderMeshIdToIndexDict
		    throw new System.NullReferenceException()

		    if (local8 == 0)
		        ulong local9 = 0

		        if (isSkinning != False)
		        endif
                
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderVertices = this.sharedRenderVertices

		        MagicaCloth.ChunkData chunkData = .AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderNormals = this.sharedRenderNormals

		        MagicaCloth.ChunkData chunkData2 = .AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> sharedRenderTangents = this.sharedRenderTangents

		        MagicaCloth.ChunkData chunkData3 = .AddChunk()

		        if (isSkinning == False)
                    goto INSN_181C00484
                endif
		        MagicaCloth.FixedChunkNativeArray`1<System.Byte> sharedBonesPerVertexList = this.sharedBonesPerVertexList

		        MagicaCloth.ChunkData chunkData4 = .AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedBonesPerVertexStartList = this.sharedBonesPerVertexStartList

		        MagicaCloth.ChunkData chunkData5 = .AddChunk()
		        MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> sharedBoneWeightList = this.sharedBoneWeightList

		        MagicaCloth.ChunkData chunkData6 = .AddChunk()

		        INSN_181C00484:
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList = this.sharedRenderMeshInfoList

		        System.Int32 int32 = sharedRenderMeshInfoList.Add()
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedRenderMeshIdToIndexDict2 = this.sharedRenderMeshIdToIndexDict
		        throw new System.NullReferenceException()
		    else
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedRenderMeshIdToIndexDict3 = this.sharedRenderMeshIdToIndexDict

		        System.Int32 item = sharedRenderMeshIdToIndexDict3.Item
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList2 = this.sharedRenderMeshInfoList

		        T item2 = .Item
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList3 = this.sharedRenderMeshInfoList
		          = .
		          = .
		          = .
		        item2 += 1

		        sharedRenderMeshInfoList3.set_Item()
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList4 = this.sharedRenderMeshInfoList

		    MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo item3 = sharedRenderMeshInfoList3.Item
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> renderVertexFlagList = this.renderVertexFlagList

		    MagicaCloth.ChunkData chunkData7 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList = this.renderPosList

		    MagicaCloth.ChunkData chunkData8 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList = this.renderNormalList

		    MagicaCloth.ChunkData chunkData9 = .AddChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList = this.renderTangentList

		    MagicaCloth.ChunkData chunkData10 = .AddChunk()

		    if (isSkinning == False)
                goto INSN_181C006B9
            endif
		    MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> renderBoneWeightList = this.renderBoneWeightList

		    MagicaCloth.ChunkData chunkData11 = .AddChunk()

		    INSN_181C006B9:
		    ulong local52 = 0

		    System.Single magnitude = baseScale.magnitude
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		    System.Int32 int322 = renderMeshInfoList.Add(local52) //(T element)
		    uid = int322
		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState renderMeshState = new MagicaCloth.PhysicsManagerMeshData/RenderMeshState()

		    renderMeshState..ctor()

		    if (renderMeshState > 1)
                goto INSN_181C00768
            endif

		    INSN_181C00768:
		    System.Boolean local59 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0xFFFFFFFFFFFFFFBC}" > 0
		    System.Int32 1 = 1

		    renderMeshState.SetFlag(1, local59) //(UInt32 flag, Boolean sw)
		    renderMeshState.RenderSharedMeshId = local42
		    renderMeshState.VertexChunkStart = local42
		    renderMeshState.BoneWeightChunkStart = local42
		    renderMeshState.BoneWeightChunkLength = local42
		    renderMeshState.RenderSharedMeshIndex = item
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict
		    throw new System.NullReferenceException()
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> renderVertexFlagList2 = this.renderVertexFlagList
		    System.Int32 local64 = uid + 1

		    renderVertexFlagList2.Fill()
		    return uid
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void UpdateMeshState(System.Int32 renderMeshIndex)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		MagicaCloth.PhysicsManagerMeshData/RenderMeshState item = renderMeshStateDict.Item
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList = this.sharedRenderMeshInfoList
		System.Int32 renderSharedMeshIndex = item.RenderSharedMeshIndex

		T item2 = .Item
		System.Int32 2 = 2

		item.SetFlag(2, renderSharedMeshIndex) //(UInt32 flag, Boolean sw)
		System.Int32 4 = 4

		item.SetFlag(4, renderSharedMeshIndex) //(UInt32 flag, Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void AddRenderMeshBone(System.Int32 renderMeshIndex, UnityEngine.Transform rendererTransform)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item
		MagicaCloth.MagicaPhysicsManager manager = this.manager
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		ulong local16 = 0
		System.Int32 -1 = 4294967295

		System.Int32 int32 = bone.AddBone(rendererTransform, -1, local16) //(Transform target, Int32 pindex, Boolean addParent)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		renderMeshInfoList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsEmptySharedRenderMesh(System.Int32 uid)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedRenderMeshIdToIndexDict = this.sharedRenderMeshIdToIndexDict
		throw new System.NullReferenceException()
		System.Boolean local4 = local3 == 0
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void SetRenderSharedMeshData(System.Int32 renderMeshIndex, System.Boolean isSkinning, UnityEngine.Vector3[] sharedVertices, UnityEngine.Vector3[] sharedNormals, UnityEngine.Vector4[] sharedTangents, Unity.Collections.NativeArray`1<System.Byte> sharedBonesPerVertex, Unity.Collections.NativeArray`1<UnityEngine.BoneWeight1> sharedBoneWeights)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item

		UnityEngine.Debug.Assert()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList = this.sharedRenderMeshInfoList

		T item2 = .Item
		  = .
		  = .
		  = .

		if (constant33 == 1)
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderVertices = this.sharedRenderVertices
		    Unity.Collections.NativeArray`1<T> nativeArray0 = sharedRenderVertices.nativeArray0

		    MagicaCloth.NativeArrayExtension.CopyFromFast<Unity.Mathematics.float3, UnityEngine.Vector3>()

		    if (sharedVertices != 0)

		        if (sharedVertices.Length != 0)
		            MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderNormals = this.sharedRenderNormals
		            Unity.Collections.NativeArray`1<T> nativeArray02 = sharedRenderNormals.nativeArray0

		            MagicaCloth.NativeArrayExtension.CopyFromFast<Unity.Mathematics.float3, UnityEngine.Vector3>()
		        else
		        endif
                

		        if (sharedVertices == 0)
                    goto INSN_181C05925
                endif

		        if (sharedVertices.Length == 0)
                    goto INSN_181C05925
                endif
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> sharedRenderTangents = this.sharedRenderTangents
		        Unity.Collections.NativeArray`1<T> nativeArray03 = sharedRenderTangents.nativeArray0

		        MagicaCloth.NativeArrayExtension.CopyFromFast<Unity.Mathematics.float4, UnityEngine.Vector4>()

		        INSN_181C05925:

		        if (isSkinning == False)
                    goto INSN_181C05A4B
                endif

		        if (isSkinning <= False)
                    goto INSN_181C05A4B
                endif
		        System.Int32[] local23 = new System.Int32[isSkinning]
		        ulong local24 = 0
		        local24 += 1
		        local23[0] = local24
		        local24 += 1
		        local24 += Int32[]
		    endwhile
            
		    goto INSN_181C05AC8
            
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> sharedBonesPerVertexList = this.sharedBonesPerVertexList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = sharedBonesPerVertexList.nativeArray0

		    System.Byte[] byteArray = .ToArray()

		    MagicaCloth.NativeArrayExtension.CopyFromFast<System.Byte, System.Byte>()
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedBonesPerVertexStartList = this.sharedBonesPerVertexStartList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = sharedBonesPerVertexStartList.nativeArray0

		    MagicaCloth.NativeArrayExtension.CopyFromFast<System.Int32, System.Int32>()
		    MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> sharedBoneWeightList = this.sharedBoneWeightList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = sharedBoneWeightList.nativeArray0

		    UnityEngine.BoneWeight1[] boneWeight1Array = .ToArray()

		    MagicaCloth.NativeArrayExtension.CopyFromFast<UnityEngine.BoneWeight1, UnityEngine.BoneWeight1>()

		    INSN_181C05A4B:
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList2 = this.sharedRenderMeshInfoList

		    sharedRenderMeshInfoList2.set_Item()
		endif
        
		return

		INSN_181C05AC8:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveRenderMesh(System.Int32 renderMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		System.Boolean boolean = renderMeshInfoList.Exists(renderMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo item = renderMeshInfoList.Item
		    MagicaCloth.ChunkData boneWeightsChunk = item.boneWeightsChunk
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList = this.sharedRenderMeshInfoList

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo item2 = renderMeshInfoList.Item
		    Unity.Mathematics.int4 childMeshVertexStartIndex = item2.childMeshVertexStartIndex
		    Unity.Mathematics.int4 childMeshWeightStartIndex = item2.childMeshWeightStartIndex
		    Unity.Mathematics.int4 virtualMeshVertexStartIndex = item2.virtualMeshVertexStartIndex

		    if (local13 != 0)
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList2 = this.sharedRenderMeshInfoList

		        sharedRenderMeshInfoList2.set_Item()
		    else
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderVertices = this.sharedRenderVertices

		        sharedRenderVertices.RemoveChunk()
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderNormals = this.sharedRenderNormals

		        sharedRenderNormals.RemoveChunk()
		        MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> sharedRenderTangents = this.sharedRenderTangents

		        sharedRenderTangents.RemoveChunk()

		        if ( > 0)
		            MagicaCloth.FixedChunkNativeArray`1<System.Byte> sharedBonesPerVertexList = this.sharedBonesPerVertexList

		            sharedBonesPerVertexList.RemoveChunk()
		            MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedBonesPerVertexStartList = this.sharedBonesPerVertexStartList

		            sharedBonesPerVertexStartList.RemoveChunk()
		        endif
                

		        if ( <= 0)
                    goto INSN_181C04084
                endif
		        MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> sharedBoneWeightList = this.sharedBoneWeightList

		        sharedBoneWeightList.RemoveChunk()

		        INSN_181C04084:
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList3 = this.sharedRenderMeshInfoList

		        sharedRenderMeshInfoList3.Remove()
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> sharedRenderMeshIdToIndexDict = this.sharedRenderMeshIdToIndexDict

		        System.Boolean boolean2 = sharedRenderMeshIdToIndexDict.Remove()
		    endif
            
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> renderVertexFlagList = this.renderVertexFlagList

		    renderVertexFlagList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList = this.renderPosList

		    renderPosList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList = this.renderNormalList

		    renderNormalList.RemoveChunk()
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList = this.renderTangentList

		    renderTangentList.RemoveChunk()

		    if (boolean2 <= False)
                goto INSN_181C04176
            endif
		    MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> renderBoneWeightList = this.renderBoneWeightList

		    renderBoneWeightList.RemoveChunk(boneWeightsChunk) //(ChunkData chunk)

		    INSN_181C04176:
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		    System.Boolean boolean3 = renderMeshStateDict.Remove(renderMeshIndex) //(TKey key)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = this.renderMeshInfoList

		    renderMeshInfoList3.Remove(renderMeshIndex) //(Int32 index)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveRenderMeshBone(System.Int32 renderMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item
		MagicaCloth.MagicaPhysicsManager manager = this.manager
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		MagicaCloth.PhysicsManagerBoneData bone = manager.Bone
		System.Int32 -1 = 4294967295

		System.Boolean boolean = bone.RemoveBone()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		renderMeshInfoList2.set_Item()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void ChangeRenderMeshUseUnityPhysics(System.Int32 renderMeshIndex, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item
		MagicaCloth.MagicaPhysicsManager manager = this.manager

		MagicaCloth.PhysicsManagerBoneData bone = manager.Bone

		bone.ChangeUnityPhysicsCount()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsUseRenderMesh(System.Int32 renderMeshIndex)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		MagicaCloth.PhysicsManagerMeshData/RenderMeshState item = renderMeshStateDict.Item
		System.Int32 1 = 1

		System.Boolean isFlag = item.IsFlag(1) //(UInt32 flag)
		return isFlag
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsActiveRenderMesh(System.Int32 renderMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item
		return constant8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void SetRenderMeshFlag(System.Int32 renderMeshIndex, System.UInt32 flag, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		System.Boolean boolean = renderMeshInfoList.Exists(renderMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (sw == False)
		    else
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = this.renderMeshInfoList

		    renderMeshInfoList3.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Boolean IsRenderMeshFlag(System.Int32 renderMeshIndex, System.UInt32 flag)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		System.Boolean boolean = renderMeshInfoList.Exists(renderMeshIndex) //(Int32 index)

		if (boolean == False)
		    return boolean
		endif
        
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		T item = .Item
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void SetRenderMeshActive(System.Int32 renderMeshIndex, System.Boolean sw)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		System.Boolean boolean = renderMeshInfoList.Exists(renderMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    if (sw == False)
		    else
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = this.renderMeshInfoList

		    renderMeshInfoList3.set_Item()
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState item2 = renderMeshStateDict.Item

		    if (local7 > 1)
                goto INSN_181C05409
            endif

		    INSN_181C05409:
		    System.Boolean local12 =  > 0
		    System.Int32 1 = 1

		    item2.SetFlag(1, local12) //(UInt32 flag, Boolean sw)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict2 = this.renderMeshStateDict

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState item3 = renderMeshStateDict2.Item
		    ulong local17 = 0

		    item3.SetFlag(256, local17) //(UInt32 flag, Boolean sw)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void AddUseRenderMesh(System.Int32 renderMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		System.Boolean boolean = renderMeshInfoList.Exists(renderMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		    T item = .Item
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = this.renderMeshInfoList
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		     += 1

		    renderMeshInfoList3.set_Item()
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState item2 = renderMeshStateDict.Item

		    if ( <= 1)
		    else
		        System.Boolean local11 =  > 0
		    endif
            
		    System.Int32 1 = 1

		    item2.SetFlag(1, local11) //(UInt32 flag, Boolean sw)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void RemoveUseRenderMesh(System.Int32 renderMeshIndex)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		System.Boolean boolean = renderMeshInfoList.Exists(renderMeshIndex) //(Int32 index)

		if (boolean != False)
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    UnityEngine.Debug.Assert()
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = this.renderMeshInfoList

		    renderMeshInfoList3.set_Item()
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState item2 = renderMeshStateDict.Item

		    if ( <= 1)
		    else
		        System.Boolean local19 =  > 0
		    endif
            
		    System.Int32 1 = 1

		    item2.SetFlag(1, local19) //(UInt32 flag, Boolean sw)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void LinkRenderMesh(System.Int32 renderMeshIndex, System.Int32 childMeshVertexStart, System.Int32 childMeshWeightStart, System.Int32 virtualMeshVertexStart, System.Int32 sharedVirtualMeshVertexStart)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item
		renderMeshIndex = childMeshVertexStart
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean = .AddLinkMesh()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		renderMeshInfoList2.set_Item()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		MagicaCloth.PhysicsManagerMeshData/RenderMeshState item2 = renderMeshStateDict.Item

		if ( <= 1)
		else
		    System.Boolean local17 =  > 0
		endif
        
		System.Int32 1 = 1

		item2.SetFlag(1, local17) //(UInt32 flag, Boolean sw)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict2 = this.renderMeshStateDict

		MagicaCloth.PhysicsManagerMeshData/RenderMeshState item3 = renderMeshStateDict2.Item
		ulong local22 = 0

		item3.SetFlag(256, local22) //(UInt32 flag, Boolean sw)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void UnlinkRenderMesh(System.Int32 renderMeshIndex, System.Int32 childMeshVertexStart, System.Int32 childMeshWeightStart, System.Int32 virtualMeshVertexStart, System.Int32 sharedVirtualMeshVertexStart)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item
		renderMeshIndex = childMeshVertexStart
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		System.Boolean boolean = .RemoveLinkMesh()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		renderMeshInfoList2.set_Item()
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict
		throw new System.NullReferenceException()

		if (local15 != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict2 = this.renderMeshStateDict

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState item2 = renderMeshStateDict2.Item

		    if ( <= 1)
		    else
		        System.Boolean local19 =  > 0
		    endif
            
		    System.Int32 1 = 1

		    item2.SetFlag(1, local19) //(UInt32 flag, Boolean sw)
		    System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict3 = this.renderMeshStateDict

		    MagicaCloth.PhysicsManagerMeshData/RenderMeshState item3 = renderMeshStateDict3.Item
		    ulong local24 = 0

		    item3.SetFlag(256, local24) //(UInt32 flag, Boolean sw)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void CopyToRenderMeshLocalPositionData(System.Int32 renderMeshIndex, UnityEngine.Mesh mesh, System.Int32 bufferIndex)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		MagicaCloth.PhysicsManagerMeshData/RenderMeshState item = renderMeshStateDict.Item
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList = this.renderPosList

		Unity.Collections.NativeArray`1<T> nativeArray = .ToJobArray()

		mesh.SetVertices<Unity.Mathematics.float3>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void CopyToRenderMeshLocalNormalTangentData(System.Int32 renderMeshIndex, UnityEngine.Mesh mesh, System.Int32 bufferIndex, System.Boolean normal, System.Boolean tangent)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		MagicaCloth.PhysicsManagerMeshData/RenderMeshState item = renderMeshStateDict.Item
		System.Int32 2 = 2

		System.Boolean isFlag = item.IsFlag(2) //(UInt32 flag)

		if ( != isFlag)
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList = this.renderNormalList

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToJobArray()

		    mesh.SetNormals<Unity.Mathematics.float3>()
		endif
        
		System.Int32 4 = 4

		System.Boolean isFlag2 = item.IsFlag(4) //(UInt32 flag)

		if ( == isFlag2)
            goto INSN_181C01E33
        endif
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList = this.renderTangentList

		Unity.Collections.NativeArray`1<T> nativeArray2 = .ToJobArray()

		mesh.SetTangents<Unity.Mathematics.float4>()

		INSN_181C01E33:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void CopyToRenderMeshBoneWeightData(System.Int32 renderMeshIndex, UnityEngine.Mesh mesh, UnityEngine.Mesh sharedMesh, System.Int32 bufferIndex)
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict
		ulong local6 = 0

		MagicaCloth.PhysicsManagerMeshData/RenderMeshState item = renderMeshStateDict.Item

		..ctor()
		MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> renderBoneWeightList = this.renderBoneWeightList

		Unity.Collections.NativeArray`1<T> nativeArray = .ToJobArray()

		MagicaCloth.NativeArrayExtension.CopyToFast<UnityEngine.BoneWeight1>()

		Unity.Collections.NativeArray`1<System.Byte> bonesPerVertex = .GetBonesPerVertex()

		mesh.SetBoneWeights()
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void CopyToRenderMeshWorldData(System.Int32 renderMeshIndex, UnityEngine.Transform target, UnityEngine.Vector3[] vertices, UnityEngine.Vector3[] normals, UnityEngine.Vector3[] tangents)
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		T item = .Item
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList = this.renderPosList
		  = .
		Unity.Collections.NativeArray`1<T> nativeArray0 = renderPosList.nativeArray0
		  = .

		MagicaCloth.NativeArrayExtension.CopyToFast<Unity.Mathematics.float3, UnityEngine.Vector3>()
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList = this.renderNormalList
		Unity.Collections.NativeArray`1<T> nativeArray02 = renderNormalList.nativeArray0

		MagicaCloth.NativeArrayExtension.CopyToFast<Unity.Mathematics.float3, UnityEngine.Vector3>()
		UnityEngine.Vector4[] local12 = new UnityEngine.Vector4[renderMeshIndex]
		MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList = this.renderTangentList
		Unity.Collections.NativeArray`1<T> nativeArray03 = renderTangentList.nativeArray0

		MagicaCloth.NativeArrayExtension.CopyToFast<Unity.Mathematics.float4, UnityEngine.Vector4>()
		ulong local15 = 0

		if ( > 0)
		    System.Int32 0 = 0
		    UnityEngine.Vector3 local16 = vertices[renderMeshIndex]

		    UnityEngine.Vector3 vector3 = .TransformPoint()
		    System.Single single = vector3.z
		    renderMeshIndex. = single

		    UnityEngine.Vector3 vector32 = .InverseTransformDirection()
		    System.Single single2 = vector32.z
		    renderMeshIndex. = single2
		    System.Int32 2 = 2
		     += 2

		    UnityEngine.Vector3 vector33 = UnityEngine.Vector4.op_Implicit()
		    System.Single single3 = vector33.z

		    UnityEngine.Vector3 vector34 = .InverseTransformDirection()
		    local15 += 1
		    System.Single single4 = vector34.z
		    renderMeshIndex. = single4
		endwhile
        
		goto INSN_181C02245
        
		return

		INSN_181C02245:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_RenderMeshCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList

		System.Int32 count = renderMeshInfoList.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_RenderMeshVertexCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item
		    local2 += 1
		      = .
		    local2 += item
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList
		endwhile
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_RenderMeshUseCount()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> renderMeshStateDict = this.renderMeshStateDict

		System.Collections.Generic.Dictionary`2/ValueCollection<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> values = renderMeshStateDict.Values

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TKey,TValue> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Int32 1 = 1

		    System.Boolean isFlag = local2.IsFlag(1) //(UInt32 flag)
		    System.Boolean local11 = isFlag != False
		    local3 += local11
		endif
        

		.Dispose()

		if (local12 != 0)
            goto INSN_181C068E0
        endif
		return local3
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181C068E0:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_RenderMeshVertexUseCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item

		    if (constant9 > 1)
		        MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		        T item2 = .Item
		          = .
		        local2 += item2
		    endif
            
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = this.renderMeshInfoList
		    local2 += 1
		endwhile
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Int32 get_RenderMeshPauseCount()
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = this.renderMeshInfoList
		ulong local2 = 0

		while (local2 < )

		    T item = .Item

		    if (item > 1)

		        if (constant11 > 0)
		            MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = this.renderMeshInfoList

		            T item2 = .Item

		            if (constant16 > 32)
		                local2 += 1
		            endif
                    
		            MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = this.renderMeshInfoList
		            local2 += 1
		        endwhile
                
		        return local2
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void FinishMesh(System.Int32 bufferIndex)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer> meshSet = this.meshSet

		System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local3 != 0)

		        System.DateTime dateTime = local3.System.IConvertible.ToDateTime()
		    endif
            

		    .Dispose()

		    if (local10 != 0)
                goto INSN_181C034BE
            endif
		    return

		    INSN_181C034BE:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.PhysicsManagerMeshData
	System.Void .ctor()
		System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer> hashSet = new System.Collections.Generic.HashSet`1<MagicaCloth.BaseMeshDeformer>()

		hashSet..ctor()
		this.meshSet = hashSet
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary..ctor()
		this.sharedVirtualMeshIdToIndexDict = dictionary
		System.Collections.Generic.Dictionary`2<System.Int64,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int64,System.Int32>()

		dictionary2..ctor()
		this.sharedChildMeshIdToSharedVirtualMeshIndexDict = dictionary2
		System.Collections.Generic.Dictionary`2<System.Int32,System.Int32> dictionary3 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>()

		dictionary3..ctor()
		this.sharedRenderMeshIdToIndexDict = dictionary3
		System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState> dictionary4 = new System.Collections.Generic.Dictionary`2<System.Int32,MagicaCloth.PhysicsManagerMeshData/RenderMeshState>()

		dictionary4..ctor()
		this.renderMeshStateDict = dictionary4

		base..ctor()
		return


