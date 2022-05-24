Type: UIAudioSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem
	System.Void OnCreate()
		ulong local1 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = orCreateSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEvent>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Audio.StudioEventDestroyOnCompletion>()
		local7[1] = componentType2

		Unity.Entities.EntityArchetype entityArchetype = .CreateArchetype(local7) //(ComponentType[] types)
		this._Archetype = entityArchetype
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		System.Boolean isInitialized = StudioManager.IsInitialized

		if (isInitialized != False)
		    Unity.Entities.EntityArchetype _Archetype = this._Archetype
		    ulong local8 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		    ulong local12 = 0

		    .ScheduleTimeInitialize(this, local8) //(UIAudioSystem componentSystem, <>c__DisplayClass4_0& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>(local12, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local12) //(IntPtr markerPtr)

		    if (constant18 != 0)
                goto INSN_184785200
            endif

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    .DestroyEntity(local8) //(EntityQuery entityQuery)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_184785200:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.UISoundEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant28
		this._Query = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant35 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant35' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Audio.UISoundEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


