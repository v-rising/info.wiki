Type: AbilityDisableHeightCorrectionSystem_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem existingSystem = world.GetExistingSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local6 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity.
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>DisableHeightCorrectionDuringCast_Start_entityQuery = this.<>DisableHeightCorrectionDuringCast_Start_entityQuery
		ulong local23 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DisableHeightCorrectionDuringCast_Start_profilerMarker = this.<>DisableHeightCorrectionDuringCast_Start_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start>()
		System.Int64 local29 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant30 != 0)
            goto INSN_182BE95A2
        endif

		if (local29 == 0)
            goto INSN_182BE9460
        endif
		System.UInt32 local31 = local29 - 1

		INSN_182BE9460:

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]
		ulong local36 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local39 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182BE94E7
        endif
		 += 8

		INSN_182BE94E7:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop>(local36, <>DisableHeightCorrectionDuringCast_Start_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local36) //(IntPtr markerPtr)

		if (constant45 != 0)
            goto INSN_182BE95AD
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_182BE95A2:

		INSN_182BE95AD:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	static System.Void DisableModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity abilityEntity, Unity.Entities.Entity characterEntity)

		System.Boolean boolean = .HasComponent<ProjectM.DisableHeightCorrectionDuringCast>(abilityEntity) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.DisableHeightCorrectionDuringCastModificationData>(abilityEntity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.DisableHeightCorrectionDuringCastModificationData componentData = .GetComponentData<ProjectM.DisableHeightCorrectionDuringCastModificationData>(abilityEntity) //(Entity entity)
		        ProjectM.ModificationId local7 = componentData.DisableHeightCorrectionId

		        if (componentData != 0)

		            System.Boolean boolean3 = .HasComponent<ProjectM.Height>(characterEntity) //(Entity entity)

		            if (boolean3 != False)

		                ProjectM.Height componentData2 = .GetComponentData<ProjectM.Height>(characterEntity) //(Entity entity)

		                Unity.Entities.DynamicBuffer`1<ProjectM.BoolModificationBuffer> buffer = .GetBuffer<ProjectM.BoolModificationBuffer>(characterEntity) //(Entity entity)
		                System.Int32 local13 = local7.Id

		                System.Boolean boolean4 = .RemoveModification()

		                .SetComponentData<ProjectM.Height>()
		            endif
                    
		            ulong local15 = 0

		            .SetComponentData<ProjectM.DisableHeightCorrectionDuringCastModificationData>(abilityEntity, local15) //(Entity entity, T componentData)
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastStartedEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>DisableHeightCorrectionDuringCast_Start_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DisableHeightCorrectionDuringCast_Start", {'constant39' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DisableHeightCorrectionDuringCast_Start_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24

		[instruction error - managed method being called is null]
		this.<>DisableHeightCorrectionDuringCast_Stop_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.AbilityDisableHeightCorrectionSystem_Shared/ProjectM.<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant68 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DisableHeightCorrectionDuringCast_Stop", {'constant68' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DisableHeightCorrectionDuringCast_Stop_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDisableHeightCorrectionDuringCast_Start_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForDisableHeightCorrectionDuringCast_Stop_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastEndedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_DisableHeightCorrectionDuringCast_Start_RunWithoutJobSystem_000001DB$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityDisableHeightCorrectionSystem_Shared
	static System.Void Initialize$<>c__DisplayClass_DisableHeightCorrectionDuringCast_Stop_RunWithoutJobSystem_000001E4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


