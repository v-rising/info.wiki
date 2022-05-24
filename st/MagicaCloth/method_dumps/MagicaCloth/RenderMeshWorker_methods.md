Type: RenderMeshWorker


	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	System.Void Create()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	System.Void Release()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	System.Void RemoveGroup(System.Int32 group)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	System.Boolean IsPerformMeshProcessForEachParticle()
		MagicaCloth.MagicaPhysicsManager Manager = this.<Manager>k__BackingField

		MagicaCloth.PhysicsManagerMeshData mesh = Manager.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = mesh.renderMeshInfoList

		System.Int32 count = renderMeshInfoList.Count
		MagicaCloth.MagicaPhysicsManager Manager2 = this.<Manager>k__BackingField
		ulong local7 = 0

		System.Int32 jobWorkerMaximumCount = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobWorkerMaximumCount
		System.Boolean local9 = count < local7
		return local9
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	System.Void Warmup()
		MagicaCloth.MagicaPhysicsManager Manager = this.<Manager>k__BackingField

		MagicaCloth.PhysicsManagerMeshData mesh = Manager.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = mesh.renderMeshInfoList

		System.Int32 count = renderMeshInfoList.Count

		if (count != 0)
		    MagicaCloth.MagicaPhysicsManager Manager2 = this.<Manager>k__BackingField
		    ulong local7 = 0

		    MagicaCloth.PhysicsManagerCompute compute = Manager2.Compute
		    System.Int64 local11 = 0x1000000
		    MagicaCloth.MagicaPhysicsManager Manager3 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh2 = Manager3.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = mesh2.renderMeshInfoList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = renderMeshInfoList2.nativeArray0
		    MagicaCloth.MagicaPhysicsManager Manager4 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh3 = Manager4.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedRenderMeshInfo> sharedRenderMeshInfoList = mesh3.sharedRenderMeshInfoList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = sharedRenderMeshInfoList.nativeArray0
		    MagicaCloth.MagicaPhysicsManager Manager5 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh4 = Manager5.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = mesh4.virtualVertexUseList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = virtualVertexUseList.nativeArray0
		    MagicaCloth.MagicaPhysicsManager Manager6 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh5 = Manager6.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFixList = mesh5.virtualVertexFixList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = virtualVertexFixList.nativeArray0
		    MagicaCloth.MagicaPhysicsManager Manager7 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh6 = Manager7.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedChildVertexInfoList = mesh6.sharedChildVertexInfoList
		    MagicaCloth.MagicaPhysicsManager Manager8 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh7 = Manager8.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedChildWeightList = mesh7.sharedChildWeightList
		    MagicaCloth.MagicaPhysicsManager Manager9 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh8 = Manager9.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderVertices = mesh8.sharedRenderVertices
		    MagicaCloth.MagicaPhysicsManager Manager10 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh9 = Manager10.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> sharedRenderNormals = mesh9.sharedRenderNormals
		    MagicaCloth.MagicaPhysicsManager Manager11 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh10 = Manager11.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> sharedRenderTangents = mesh10.sharedRenderTangents
		    MagicaCloth.MagicaPhysicsManager Manager12 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh11 = Manager12.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> sharedBonesPerVertexList = mesh11.sharedBonesPerVertexList
		    MagicaCloth.MagicaPhysicsManager Manager13 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh12 = Manager13.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> sharedBonesPerVertexStartList = mesh12.sharedBonesPerVertexStartList
		    MagicaCloth.MagicaPhysicsManager Manager14 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh13 = Manager14.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> sharedBoneWeightList = mesh13.sharedBoneWeightList
		    MagicaCloth.MagicaPhysicsManager Manager15 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh14 = Manager15.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList = mesh14.renderPosList
		    MagicaCloth.MagicaPhysicsManager Manager16 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh15 = Manager16.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList = mesh15.renderNormalList
		    MagicaCloth.MagicaPhysicsManager Manager17 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh16 = Manager17.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList = mesh16.renderTangentList
		    MagicaCloth.MagicaPhysicsManager Manager18 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh17 = Manager18.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<UnityEngine.BoneWeight1> renderBoneWeightList = mesh17.renderBoneWeightList
		    MagicaCloth.MagicaPhysicsManager Manager19 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh18 = Manager19.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> renderVertexFlagList = mesh18.renderVertexFlagList
		    MagicaCloth.MagicaPhysicsManager Manager20 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerCompute compute2 = Manager20.Compute
		    MagicaCloth.MagicaPhysicsManager Manager21 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerMeshData mesh19 = Manager21.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = mesh19.renderMeshInfoList
		    MagicaCloth.MagicaPhysicsManager Manager22 = this.<Manager>k__BackingField

		    MagicaCloth.PhysicsManagerCompute compute3 = Manager22.Compute
		    Unity.Jobs.JobHandle jobHandle = compute3.jobHandle
		    System.Int64 local109 = 2
		    Manager22. = jobHandle
		    Manager22. = 
		    Manager22. = jobHandle
		    Manager22. = 
		    Manager22. = jobHandle
		    Manager22. = 
		    Manager22. = jobHandle
		    Manager22. = 

		    if (compute3 == 0)
		        System.UInt32 local110 = local109 + 1
		        Manager22. = jobHandle
		        Manager22.m_CachedPtr = local11

		        Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.RenderMeshWorker/CalcVertexUseFlagJob>()
		        compute2.jobHandle = constant84
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	Unity.Jobs.JobHandle PreUpdate(Unity.Jobs.JobHandle jobHandle)
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	Unity.Jobs.JobHandle PostUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.

		MagicaCloth.PhysicsManagerMeshData mesh = .Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList = mesh.renderMeshInfoList

		System.Int32 count = renderMeshInfoList.Count

		if (count != 0)
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh2 = .Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList2 = mesh2.renderMeshInfoList

		    System.Int32 count2 = renderMeshInfoList2.Count
		      = jobHandle.
		    ulong local10 = 0

		    System.Int32 jobWorkerMaximumCount = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobWorkerMaximumCount
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh3 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList3 = mesh3.renderMeshInfoList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = renderMeshInfoList3.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone = il2cppMethodInfo.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = bone.bonePosList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = bonePosList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone2 = il2cppMethodInfo.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = bone2.boneRotList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = boneRotList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone3 = il2cppMethodInfo.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = bone3.boneSclList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = boneSclList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh4 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedChildVertexInfoList = mesh4.sharedChildVertexInfoList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh5 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedChildWeightList = mesh5.sharedChildWeightList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh6 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList = mesh6.virtualPosList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh7 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> virtualRotList = mesh7.virtualRotList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh8 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> renderVertexFlagList = mesh8.renderVertexFlagList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh9 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList = mesh9.renderPosList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh10 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList = mesh10.renderNormalList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh11 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList = mesh11.renderTangentList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh12 = il2cppMethodInfo.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList4 = mesh12.renderMeshInfoList
		    System.Int32 nativeLength = renderMeshInfoList4.nativeLength
		    il2cppMethodInfo. = constant70
		    il2cppMethodInfo. = 
		    il2cppMethodInfo. = constant70
		    il2cppMethodInfo. = 
		    il2cppMethodInfo. = constant70
		    il2cppMethodInfo. = 
		    il2cppMethodInfo. = constant70
		    il2cppMethodInfo. = constant70
		    il2cppMethodInfo. = 
		    il2cppMethodInfo. = constant70
		    il2cppMethodInfo. = 
		    il2cppMethodInfo. = constant70

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.RenderMeshWorker/CollectLocalPositionNormalTangentForEachMeshJob>()

		    MagicaCloth.PhysicsManagerMeshData mesh13 = nativeLength.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo> renderMeshInfoList5 = mesh13.renderMeshInfoList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = renderMeshInfoList5.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone4 = nativeLength.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList2 = bone4.bonePosList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = bonePosList2.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone5 = nativeLength.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList2 = bone5.boneRotList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = boneRotList2.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone6 = nativeLength.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList2 = bone6.boneSclList
		    Unity.Collections.NativeArray`1<T> nativeArray08 = boneSclList2.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh14 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedChildVertexInfoList2 = mesh14.sharedChildVertexInfoList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh15 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedChildWeightList2 = mesh15.sharedChildWeightList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh16 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList2 = mesh16.virtualPosList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh17 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> virtualRotList2 = mesh17.virtualRotList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh18 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> renderVertexFlagList2 = mesh18.renderVertexFlagList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh19 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList2 = mesh19.renderPosList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh20 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderNormalList2 = mesh20.renderNormalList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh21 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float4> renderTangentList2 = mesh21.renderTangentList
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh22 = nativeLength.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> renderPosList3 = mesh22.renderPosList
		    nativeLength.m_value = constant114
		    nativeLength. = 
		    nativeLength. = constant114
		    nativeLength. = 
		    nativeLength. = constant114
		    nativeLength. = 
		    nativeLength. = constant114
		    nativeLength. = constant114
		    nativeLength. = 
		    nativeLength. = constant114
		    nativeLength. = 
		    nativeLength. = constant114

		    Unity.Jobs.JobHandle jobHandle2 = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.RenderMeshWorker/CollectLocalPositionNormalTangentForEachVertexJob>()
		    il2cppMethodInfo. = constant119
		endif
        
		this. = constant120
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	static System.Void CollectionVertex(MagicaCloth.PhysicsManagerMeshData/RenderMeshInfo& r_minfo, Unity.Collections.NativeArray`1<System.UInt32>& sharedChildVertexInfoList, Unity.Collections.NativeArray`1<MagicaCloth.MeshData/VertexWeight>& sharedChildVertexWeightList, Unity.Collections.NativeArray`1<Unity.Mathematics.float3>& virtualPosList, Unity.Collections.NativeArray`1<Unity.Mathematics.quaternion>& virtualRotList, Unity.Mathematics.float3& tpos, Unity.Mathematics.quaternion& trot, Unity.Mathematics.float3& tscl, Unity.Mathematics.quaternion& itrot, System.Single scaleRatio, Unity.Mathematics.float3& scaleDirection, System.Boolean calcNormal, System.Boolean calcTangent, System.Int32 vindex, System.Int32 i, System.UInt32 flag, Unity.Collections.NativeArray`1<Unity.Mathematics.float3>& renderPosList, Unity.Collections.NativeArray`1<Unity.Mathematics.float3>& renderNormalList, Unity.Collections.NativeArray`1<Unity.Mathematics.float4>& renderTangentList)
		System.Int64 local20 = 0x10000
		ulong local21 = 0
		ulong local24 = 0
		ulong local25 = 0
		System.Int64 local26 = 0x10000000

		if (constant2 > local26)

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( != local20)
		        local24 += local24

		        System.Int32 int32 = MagicaCloth.DataUtility.Unpack4_28Hi(local20) //(UInt32 pack)

		        System.Int32 int322 = MagicaCloth.DataUtility.Unpack4_28Low(local20) //(UInt32 pack)

		        if ( == 0)

		            if ( == 0)

		                if (int32 > 0)
		                    int32 += int322
		                    System.Int64 local39 = int32 * 44
		                    //UNKNOWN CLASS OFFSET READ HERE
		                    int32 += local24
		                    //UNKNOWN CLASS OFFSET READ HERE
		                    int322 += local24
		                    //UNKNOWN CLASS OFFSET READ HERE
		                    int322 += int322
		                    //UNKNOWN CLASS OFFSET READ HERE

		                    [instruction error - managed method being called is null]
		                    //UNKNOWN CLASS OFFSET READ HERE
		                      =  * .

		                    [instruction error - managed method being called is null]
		                    //UNKNOWN CLASS OFFSET READ HERE
		                    local39 += 44

		                    if (int32 == 0)
		                    endif
                            
		                      = local24.

		                    [instruction error - managed method being called is null]
		                      = int322.
		                      = int32.
		                else

		                    if (int32 > 0)
		                        int32 += int322
		                        System.Int64 local45 = int32 * 44
		                        //UNKNOWN CLASS OFFSET READ HERE
		                        //UNKNOWN CLASS OFFSET READ HERE
		                        //UNKNOWN CLASS OFFSET READ HERE
		                        //UNKNOWN CLASS OFFSET READ HERE
		                        int32 += local24
		                        int322 += local24
		                        int322 += int322
		                        //UNKNOWN CLASS OFFSET READ HERE
		                        //UNKNOWN CLASS OFFSET READ HERE

		                        [instruction error - managed method being called is null]
		                        //UNKNOWN CLASS OFFSET READ HERE
		                          =  * .

		                        [instruction error - managed method being called is null]
		                        //UNKNOWN CLASS OFFSET READ HERE

		                        [instruction error - managed method being called is null]
		                        //UNKNOWN CLASS OFFSET READ HERE
		                          = local21 * .

		                        [instruction error - managed method being called is null]
		                        local45 += 44
		                        //UNKNOWN CLASS OFFSET READ HERE

		                        if (int32 == 0)
		                        endif
                                
		                          = local24.

		                        [instruction error - managed method being called is null]
		                          = int322.
		                          = int32.

		                        [instruction error - managed method being called is null]
		                          = int322.
		                          =  * .
		                    else

		                        if (int32 > 0)
		                            int32 += int322
		                            System.Int64 local55 = int32 * 44
		                            //UNKNOWN CLASS OFFSET READ HERE
		                            //UNKNOWN CLASS OFFSET READ HERE
		                            //UNKNOWN CLASS OFFSET READ HERE
		                            //UNKNOWN CLASS OFFSET READ HERE
		                            int32 += local24
		                            int322 += local24
		                            int322 += int322
		                            //UNKNOWN CLASS OFFSET READ HERE
		                            //UNKNOWN CLASS OFFSET READ HERE

		                            [instruction error - managed method being called is null]
		                            //UNKNOWN CLASS OFFSET READ HERE
		                              =  * .

		                            [instruction error - managed method being called is null]
		                            //UNKNOWN CLASS OFFSET READ HERE

		                            [instruction error - managed method being called is null]
		                            //UNKNOWN CLASS OFFSET READ HERE
		                              = local21 * .

		                            [instruction error - managed method being called is null]
		                            //UNKNOWN CLASS OFFSET READ HERE

		                            [instruction error - managed method being called is null]
		                            //UNKNOWN CLASS OFFSET READ HERE
		                              =  * .

		                            [instruction error - managed method being called is null]
		                            local55 += 44
		                            //UNKNOWN CLASS OFFSET READ HERE

		                            if (int32 == 0)
		                            endif
                                    
		                              = int322.

		                            [instruction error - managed method being called is null]
		                              = int322.
		                              = int322.

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]
		                              = int322.
		                              = int322.
		                              = local21 * .
		                              =  * .
		                        endif
                                
		                        local25 += 1
		                    endif
                            
		                    local20 += local20
		                    local25 += 1

		                    if (local25 <= 0)
                                goto INSN_181A84136
                            endif

		                    if ( != 0)
                                goto INSN_181A840AC
                            endif

		                    if ( == 0)
                                goto INSN_181A84136
                            endif
		                    return

		                    INSN_181A840AC:
		                    sharedChildVertexWeightList += sharedChildVertexWeightList

		                    INSN_181A84136:
		                    return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.RenderMeshWorker
	System.Void .ctor()

		this.Create()
		return


