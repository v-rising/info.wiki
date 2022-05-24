Type: SpawnPhysicsObjectOnDeathSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		ulong local7 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._RequiredPrefabs = local7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	System.Void OnUpdate()

		this.SpawnPhysicsObjectsOnDeath()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	System.Void SpawnPhysicsObjectsOnDeath()
		ulong local2 = 0
		System.Int32 112 = 112
		ulong local4 = 0
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 112 = 112

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SpawnPhysicsObjectsOnDeath_LambdaJob0_entityQuery = this.<>SpawnPhysicsObjectsOnDeath_LambdaJob0_entityQuery
		ulong local16 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>SpawnPhysicsObjectsOnDeath_LambdaJob0_profilerMarker = this.<>SpawnPhysicsObjectsOnDeath_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant24 != 0)
            goto INSN_181E2E199
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnPhysicsObjectOnDeath>()

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		ulong local27 = 0

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		.RemoveComponent(<>SpawnPhysicsObjectsOnDeath_LambdaJob0_entityQuery, local27) //(EntityQuery entityQuery, ComponentTypes types)
		return
		throw new System.NullReferenceException()

		INSN_181E2E199:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	System.Void ConvertOnDemand()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnPhysicsObjectOnDeath>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>SpawnPhysicsObjectsOnDeath_LambdaJob0_entityQuery = constant32
		this._Query = constant33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant43 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnPhysicsObjectsOnDeath_LambdaJob0", {'constant43' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnPhysicsObjectsOnDeath_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnPhysicsObjectsOnDeath_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpawnPhysicsObjectOnDeath>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem
	static System.Void Initialize$<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0_RunWithoutJobSystem_000010A0$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


