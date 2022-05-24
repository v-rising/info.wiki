Type: PhysicsRubbleSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 6 = 6
		System.Int32 2 = 2

		..ctor(6, 2) //(Int32 initialCapacity, Allocator allocator)
		ulong local3 = 0
		System.Int32 6 = 6
		System.Int32 2 = 2

		..ctor(6, 2) //(Int32 initialCapacity, Allocator allocator)

		Unity.Core.TimeData time = base.Time
		System.Single deltaTime = time.DeltaTime

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0>(local9, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		System.Int64 local19 = 1
		ulong local20 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant32 != 0)
            goto INSN_182D61CE5
        endif

		if (local19 == 0)
            goto INSN_182D61AEB
        endif
		System.UInt32 local22 = local19 - 1

		INSN_182D61AEB:

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182D61C19
        endif

		Unity.Entities.Entity item = .Item

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.Physics.PhysicsRubble componentData = .GetComponentData<ProjectM.Physics.PhysicsRubble>()
		System.Boolean spawnedSequence = componentData.SpawnedSequence

		Unity.Entities.World world = .World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap

		[instruction error - managed method being called is null]

		Unity.Entities.Entity item2 = .Item

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence(entityManager2, item, item2, local20) //(EntityManager entityManager, Entity targetEntity, Entity sequencePrefab, Entity secondaryTargetEntity)
		local20 += 1

		System.Int32 length2 = .Length

		INSN_182D61C19:

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_182D61C9C
        endif

		Unity.Entities.Entity current = .Current

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		ulong local48 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager3, current, local48) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		INSN_182D61C9C:

		.Dispose()

		if (constant64 != 0)
            goto INSN_182D61CFC
        endif
		return

		INSN_182D61CE5:

		INSN_182D61CFC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Physics.PhysicsRubble>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Presentation.PhysicsRubbleSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Physics.PhysicsRubble>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.PhysicsRubbleSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001F7$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


