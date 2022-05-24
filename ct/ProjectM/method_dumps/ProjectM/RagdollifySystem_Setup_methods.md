Type: RagdollifySystem_Setup


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		ulong local6 = 0

		System.Single time = UnityEngine.Time.time

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant15 == 0)

		    .WriteToDisplayClass()

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .RemoveComponent<ProjectM.RagdollCreateData>()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	System.Void OnDestroy()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local5 = 0

		.ScheduleTimeInitialize(this) //(RagdollifySystem_Setup componentSystem)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnDestroy_LambdaJob0_entityQuery = this.<>OnDestroy_LambdaJob0_entityQuery
		ulong local9 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnDestroy_LambdaJob0_profilerMarker = this.<>OnDestroy_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0>(local5, <>OnDestroy_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local5) //(IntPtr markerPtr)

		if (constant13 != 0)
            goto INSN_1828FDE1A
        endif
		return

		INSN_1828FDE1A:



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	static Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> CloneCollider(Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> collider)

		Unity.Physics.Collider value = .Value

		System.Int32 memorySize = value.MemorySize
		System.Int32 16 = 16
		System.Int32 2 = 2

		System.Void* void* = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.Malloc(memorySize, 16, 2) //(Int64 size, Int32 alignment, Allocator allocator)

		System.Void* unsafePtr = .GetUnsafePtr()

		Unity.Physics.Collider value2 = .Value

		System.Int32 memorySize2 = value2.MemorySize

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.MemCpy(void*, unsafePtr, memorySize2) //(Void* destination, Void* source, Int64 size)

		Unity.Physics.Collider value3 = .Value

		System.Int32 memorySize3 = value3.MemorySize

		Unity.Entities.BlobAssetReference`1<T> blobAssetReference = Unity.Entities.BlobAssetReference`1.Create(void*, memorySize3) //(Void* ptr, Int32 length)
		System.Int32 2 = 2

		Unity.Collections.LowLevel.Unsafe.UnsafeUtility.Free(void*, 2) //(Void* memory, Allocator allocator)
		return blobAssetReference



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	System.Void <OnDestroy>b__2_0(Unity.Entities.DynamicBuffer`1<ProjectM.RagdollBoneEntityElement>& boneEntityBuffer)
		ulong local2 = 0

		LambdaForEachDescriptionConstructionMethods.ThrowCodeGenInvalidMethodCalledException()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.RagdollDriver>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RagdollCreateData>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		ulong local12 = 0
		ulong local13 = 0
		System.Int32 constant34 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant33
		this._Query = constant35

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant34' (constant value of type System.UInt16)}, local12, local13) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local15 = 1
		Unity.Entities.EntityQueryDesc[] local16 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local16[0] = entityQueryDesc2
		System.Int64 local19 = 1
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RagdollBoneEntityElement>()
		local20[0] = componentType4
		entityQueryDesc2.All = local20

		[instruction error - managed method being called is null]
		this.<>OnDestroy_LambdaJob0_entityQuery = constant55
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local25 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local25, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.RagdollifySystem_Setup/ProjectM.<>c__DisplayClass_OnDestroy_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local29 = 0
		ulong local30 = 0
		System.Int32 constant65 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnDestroy_LambdaJob0", {'constant65' (constant value of type System.UInt16)}, local29, local30) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnDestroy_LambdaJob0_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.RagdollDriver>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RagdollCreateData>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnDestroy_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RagdollBoneEntityElement>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollifySystem_Setup
	static System.Void Initialize$<>c__DisplayClass_OnDestroy_LambdaJob0_RunWithoutJobSystem_000016D0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


