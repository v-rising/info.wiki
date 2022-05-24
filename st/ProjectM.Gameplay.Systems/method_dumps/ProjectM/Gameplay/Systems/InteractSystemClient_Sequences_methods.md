Type: InteractSystemClient_Sequences


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Interactable' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'InteractableActive' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._GetActiveInteractableQuery = constant22

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PostUpdateBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._DestroyBarrierSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	System.Void OnDestroy()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (nativeArray > 0)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    .RemoveComponent<ProjectM.InteractableActive>()
		endif
        

		this.TagActiveInteractables()

		..ctor()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)
            goto INSN_1810A3EC0
        endif
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		.AddRange()

		INSN_1810A3EC0:

		if ( <= local2)
            goto INSN_1810A3FA9
        endif

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1810A3F35
        endif

		Unity.Entities.Entity item = .Item

		[instruction error - managed method being called is null]

		if (item != 0)
            goto INSN_1810A3F97
        endif
		local2 += 1

		System.Int32 length2 = .Length

		INSN_1810A3F35:

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.InteractableWasActive>()

		if (boolean != False)
            goto INSN_1810A3F97
        endif

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = .AddComponent<ProjectM.InteractableWasActive>()

		INSN_1810A3F97:
		local2 += 1
		local2 += 8

		INSN_1810A3FA9:
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.PostUpdateBarrier _DestroyBarrierSystem = this._DestroyBarrierSystem

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local33 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SetupActiveInteractableSequences_entityQuery = this.<>SetupActiveInteractableSequences_entityQuery
		Unity.Profiling.ProfilerMarker <>SetupActiveInteractableSequences_profilerMarker = this.<>SetupActiveInteractableSequences_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>SetupActiveInteractableSequences_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)
		System.Int64 local41 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local33) //(IntPtr markerPtr)

		if (constant53 != 0)
            goto INSN_1810A41F9
        endif

		if (local41 == 0)
            goto INSN_1810A40C0
        endif
		System.UInt32 local43 = local41 - 1

		INSN_1810A40C0:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local46 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local46) //(IntPtr markerPtr)

		if (constant64 != 0)
            goto INSN_1810A4204
        endif

		.WriteToDisplayClass()
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()

		INSN_1810A41F9:

		INSN_1810A4204:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	System.Void TagActiveInteractables()
		ulong local2 = 0
		System.Int32 80 = 80
		ulong local4 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Interactable> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Interactable>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>TagActiveInteractables_entityQuery = this.<>TagActiveInteractables_entityQuery
		ulong local15 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>TagActiveInteractables_profilerMarker = this.<>TagActiveInteractables_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant30 != 0)
            goto INSN_1810A4483
        endif

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1810A445F
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		.AddComponent<ProjectM.InteractableActive>()

		INSN_1810A445F:

		.Dispose()
		return

		INSN_1810A4483:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InteractableActive>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.InteractableSequence>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant32 = 1
		this.<>SetupActiveInteractableSequences_entityQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetupActiveInteractableSequences", {'constant32' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetupActiveInteractableSequences_profilerMarker = intPtr
		System.Int64 local14 = 1
		Unity.Entities.EntityQueryDesc[] local15 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local15[0] = entityQueryDesc2
		System.Int64 local18 = 2
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InteractableWasActive>()
		local19[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.InteractableSequence>()
		local19[1] = componentType4
		entityQueryDesc2.All = local19

		[instruction error - managed method being called is null]
		ulong local23 = 0
		ulong local24 = 0
		System.Int32 constant56 = 1
		this.<>RemoveActiveInteractableSequences_entityQuery = constant55

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveActiveInteractableSequences", {'constant56' (constant value of type System.UInt16)}, local23, local24) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveActiveInteractableSequences_profilerMarker = intPtr2
		System.Int64 local26 = 1
		Unity.Entities.EntityQueryDesc[] local27 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local27[0] = entityQueryDesc3
		System.Int64 local30 = 1
		Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local31[0] = componentType5
		entityQueryDesc3.All = local31

		[instruction error - managed method being called is null]
		this.<>TagActiveInteractables_entityQuery = constant76
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local36 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local36, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.InteractSystemClient_Sequences/ProjectM.Gameplay.Systems.<>c__DisplayClass_TagActiveInteractables.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local40 = 0
		ulong local41 = 0
		System.Int32 constant86 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TagActiveInteractables", {'constant86' (constant value of type System.UInt16)}, local40, local41) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TagActiveInteractables_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetupActiveInteractableSequences_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InteractableActive>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.InteractableSequence>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveActiveInteractableSequences_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InteractableWasActive>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.InteractableSequence>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTagActiveInteractables_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.InteractSystemClient_Sequences
	static System.Void Initialize$<>c__DisplayClass_TagActiveInteractables_RunWithoutJobSystem_000014C8$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


