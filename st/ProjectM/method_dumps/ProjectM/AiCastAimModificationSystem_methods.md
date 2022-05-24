Type: AiCastAimModificationSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local8 = 0
		System.Int32 104 = 104
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnCast> bufferFromEntity = .GetBufferFromEntity<ProjectM.AbilitySpawnPrefabOnCast>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		ulong local19 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>Prediction_entityQuery = this.<>Prediction_entityQuery
		ulong local28 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>Prediction_profilerMarker = this.<>Prediction_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction>()
		System.Int64 local34 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant43 != 0)
            goto INSN_184959A26
        endif

		if (local34 == 0)
            goto INSN_1849595AF
        endif
		System.UInt32 local36 = local34 - 1

		INSN_1849595AF:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]
		ulong local39 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local42 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_184959650
        endif
		 += 8

		INSN_184959650:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start>(local39, <>Prediction_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local39) //(IntPtr markerPtr)

		if (constant58 != 0)
            goto INSN_184959A31
        endif

		if (local36 == 0)
            goto INSN_1849596D6
        endif
		System.UInt32 local48 = local36 - 1
		local36 = local48
		if ( == 387) local36 = local48

		INSN_1849596D6:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		ulong local51 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local54 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_18495977D
        endif
		 += 8

		INSN_18495977D:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Start>(local51, <>Prediction_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst3) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local51) //(IntPtr markerPtr)

		if (constant73 != 0)
            goto INSN_184959A3C
        endif

		if (local36 == 0)
            goto INSN_184959806
        endif
		System.UInt32 local60 = local36 - 1
		local36 = local60
		if ( == 532) local36 = local60

		INSN_184959806:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local67 = 0

		System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled4 == False)
            goto INSN_184959883
        endif
		 += 8

		INSN_184959883:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update>()
		local36 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant89 != 0)
            goto INSN_184959A47
        endif

		if (local36 == 0)
            goto INSN_184959908
        endif
		System.UInt32 local73 = local36 - 1
		local36 = local73
		if ( == 677) local36 = local73

		INSN_184959908:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local80 = 0

		System.Boolean jobCompilerEnabled5 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled5 == False)
            goto INSN_184959988
        endif
		 += 8

		INSN_184959988:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Update>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant105 != 0)
            goto INSN_184959A52
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_184959A26:

		INSN_184959A31:

		INSN_184959A3C:

		INSN_184959A47:

		INSN_184959A52:



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.AiCastAimModificationSystem.<>GetEntityQuery_ForPrediction_From()
		this.<>Prediction_entityQuery = constant20
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant30 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Prediction", {'constant30' (constant value of type System.UInt16)}, local10, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Prediction_profilerMarker = intPtr
		System.Int64 local14 = 1
		Unity.Entities.EntityQueryDesc[] local15 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local15[0] = entityQueryDesc
		System.Int64 local18 = 1
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local19[0] = componentType
		entityQueryDesc.All = local19

		[instruction error - managed method being called is null]
		this.<>DirectionInaccuracy_Start_entityQuery = constant46
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local24 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local24, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local28 = 0
		ulong local29 = 0
		System.Int32 constant56 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DirectionInaccuracy_Start", {'constant56' (constant value of type System.UInt16)}, local28, local29) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DirectionInaccuracy_Start_profilerMarker = intPtr2
		System.Int64 local31 = 1
		Unity.Entities.EntityQueryDesc[] local32 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local32[0] = entityQueryDesc2
		System.Int64 local35 = 1
		Unity.Entities.ComponentType[] local36 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local36[0] = componentType2
		entityQueryDesc2.All = local36

		[instruction error - managed method being called is null]
		this.<>PositionInaccuracy_Start_entityQuery = constant72
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local41 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local41, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Start.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		ulong local45 = 0
		ulong local46 = 0
		System.Int32 constant82 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PositionInaccuracy_Start", {'constant82' (constant value of type System.UInt16)}, local45, local46) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PositionInaccuracy_Start_profilerMarker = intPtr3
		System.Int64 local48 = 1
		Unity.Entities.EntityQueryDesc[] local49 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local49[0] = entityQueryDesc3
		System.Int64 local52 = 1
		Unity.Entities.ComponentType[] local53 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityIsCastingState>()
		local53[0] = componentType3
		entityQueryDesc3.All = local53

		[instruction error - managed method being called is null]
		this.<>PositionInaccuracy_Update_entityQuery = constant98
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local58 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local58, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_PositionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		ulong local62 = 0
		ulong local63 = 0
		System.Int32 constant108 = 1

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("PositionInaccuracy_Update", {'constant108' (constant value of type System.UInt16)}, local62, local63) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>PositionInaccuracy_Update_profilerMarker = intPtr4
		System.Int64 local65 = 1
		Unity.Entities.EntityQueryDesc[] local66 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc4 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc4..ctor()
		local66[0] = entityQueryDesc4
		System.Int64 local69 = 1
		Unity.Entities.ComponentType[] local70 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityIsCastingState>()
		local70[0] = componentType4
		entityQueryDesc4.All = local70

		[instruction error - managed method being called is null]
		this.<>DirectionInaccuracy_Update_entityQuery = constant124
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local75 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local75, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_DirectionInaccuracy_Update.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		ulong local79 = 0
		ulong local80 = 0
		System.Int32 constant134 = 1

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DirectionInaccuracy_Update", {'constant134' (constant value of type System.UInt16)}, local79, local80) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DirectionInaccuracy_Update_profilerMarker = intPtr5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPrediction_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AiMove_Server>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityInput>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityBar_Shared>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDirectionInaccuracy_Start_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPositionInaccuracy_Start_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForPositionInaccuracy_Update_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityIsCastingState>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDirectionInaccuracy_Update_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityIsCastingState>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static System.Void Initialize$<>c__DisplayClass_Prediction_RunWithoutJobSystem_00001472$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static System.Void Initialize$<>c__DisplayClass_DirectionInaccuracy_Start_RunWithoutJobSystem_0000147B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static System.Void Initialize$<>c__DisplayClass_PositionInaccuracy_Start_RunWithoutJobSystem_00001484$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static System.Void Initialize$<>c__DisplayClass_PositionInaccuracy_Update_RunWithoutJobSystem_0000148D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem
	static System.Void Initialize$<>c__DisplayClass_DirectionInaccuracy_Update_RunWithoutJobSystem_00001496$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


