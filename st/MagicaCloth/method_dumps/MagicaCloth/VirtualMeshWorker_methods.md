Type: VirtualMeshWorker


	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	System.Void Create()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	System.Void Release()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	System.Void RemoveGroup(System.Int32 group)



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	System.Boolean IsPerformMeshProcessForEachParticle()
		MagicaCloth.MagicaPhysicsManager Manager = this.<Manager>k__BackingField

		MagicaCloth.PhysicsManagerMeshData mesh = Manager.Mesh
		MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = mesh.virtualMeshInfoList

		System.Int32 count = virtualMeshInfoList.Count
		MagicaCloth.MagicaPhysicsManager Manager2 = this.<Manager>k__BackingField
		MagicaCloth.UpdateTimeManager updateTime = Manager2.updateTime

		System.Int32 workerMaximumCount = updateTime.WorkerMaximumCount
		System.Boolean local10 = count < updateTime
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	System.Void Warmup()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	Unity.Jobs.JobHandle PreUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.

		MagicaCloth.PhysicsManagerMeshData mesh = .Mesh

		System.Int32 virtualMeshUseCount = mesh.VirtualMeshUseCount

		if (virtualMeshUseCount != 0)
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh2 = mesh.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> virtualMeshInfoList = mesh2.virtualMeshInfoList
		    Unity.Collections.NativeArray`1<T> nativeArray0 = virtualMeshInfoList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh3 = mesh.Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/SharedVirtualMeshInfo> sharedVirtualMeshInfoList = mesh3.sharedVirtualMeshInfoList
		    Unity.Collections.NativeArray`1<T> nativeArray02 = sharedVirtualMeshInfoList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh4 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Int16> virtualVertexMeshIndexList = mesh4.virtualVertexMeshIndexList
		    Unity.Collections.NativeArray`1<T> nativeArray03 = virtualVertexMeshIndexList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh5 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexUseList = mesh5.virtualVertexUseList
		    Unity.Collections.NativeArray`1<T> nativeArray04 = virtualVertexUseList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh6 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Int32> virtualTransformIndexList = mesh6.virtualTransformIndexList
		    Unity.Collections.NativeArray`1<T> nativeArray05 = virtualTransformIndexList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh7 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.UInt32> sharedVirtualVertexInfoList = mesh7.sharedVirtualVertexInfoList
		    Unity.Collections.NativeArray`1<T> nativeArray06 = sharedVirtualVertexInfoList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh8 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<MagicaCloth.MeshData/VertexWeight> sharedVirtualWeightList = mesh8.sharedVirtualWeightList
		    Unity.Collections.NativeArray`1<T> nativeArray07 = sharedVirtualWeightList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone = mesh.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> bonePosList = bone.bonePosList
		    Unity.Collections.NativeArray`1<T> nativeArray08 = bonePosList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone2 = mesh.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.quaternion> boneRotList = bone2.boneRotList
		    Unity.Collections.NativeArray`1<T> nativeArray09 = boneRotList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerBoneData bone3 = mesh.Bone
		    MagicaCloth.FixedNativeList`1<Unity.Mathematics.float3> boneSclList = bone3.boneSclList
		    Unity.Collections.NativeArray`1<T> nativeArray010 = boneSclList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh9 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList = mesh9.virtualPosList
		    Unity.Collections.NativeArray`1<T> nativeArray011 = virtualPosList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh10 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.quaternion> virtualRotList = mesh10.virtualRotList
		    Unity.Collections.NativeArray`1<T> nativeArray012 = virtualRotList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh11 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<System.Byte> virtualVertexFlagList = mesh11.virtualVertexFlagList
		    Unity.Collections.NativeArray`1<T> nativeArray013 = virtualVertexFlagList.nativeArray0
		      = jobHandle.

		    MagicaCloth.PhysicsManagerMeshData mesh12 = mesh.Mesh
		    MagicaCloth.FixedChunkNativeArray`1<Unity.Mathematics.float3> virtualPosList2 = mesh12.virtualPosList

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<MagicaCloth.VirtualMeshWorker/ReadMeshPositionJob>()
		    this. = constant69
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	Unity.Jobs.JobHandle PostUpdate(Unity.Jobs.JobHandle jobHandle)
		  = jobHandle.
		ulong local2 = 0

		MagicaCloth.PhysicsManagerMeshData local3 = .Mesh
		ulong local4 = 0

		System.Int32 local5 = local3.VirtualMeshUseCount

		if (local5 != 0)
		      = jobHandle.
		    ulong local6 = 0

		    MagicaCloth.PhysicsManagerMeshData local7 = .Mesh
		    MagicaCloth.FixedNativeList`1<MagicaCloth.PhysicsManagerMeshData/VirtualMeshInfo> local8 = local7.virtualMeshInfoList

		    System.Int32 local9 = local8.Count
		      = jobHandle.



	Generated Pseudocode:

	Declaring Type: MagicaCloth.VirtualMeshWorker
	System.Void .ctor()

		base..ctor()
		return


