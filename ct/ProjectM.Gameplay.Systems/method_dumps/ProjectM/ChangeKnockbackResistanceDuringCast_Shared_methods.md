Type: ChangeKnockbackResistanceDuringCast_Shared


	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem existingSystem = world.GetExistingSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.IntModificationBuffer>()
		  = bufferFromEntity.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>CreateChangeKnockbackResistanceDuringCast_entityQuery = this.<>CreateChangeKnockbackResistanceDuringCast_entityQuery
		ulong local21 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CreateChangeKnockbackResistanceDuringCast_profilerMarker = this.<>CreateChangeKnockbackResistanceDuringCast_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast>()
		System.Int64 local27 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant28 != 0)
            goto INSN_1829452B2
        endif

		if (local27 == 0)
            goto INSN_182945193
        endif
		System.UInt32 local29 = local27 - 1

		INSN_182945193:

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager = .EntityManager

		[instruction error - managed method being called is null]
		ulong local34 = 0

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local37 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_182945220
        endif
		 += 8

		INSN_182945220:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast>(local34, <>CreateChangeKnockbackResistanceDuringCast_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst2) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local34) //(IntPtr markerPtr)

		if (constant43 != 0)
            goto INSN_1829452BD
        endif

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()

		INSN_1829452B2:

		INSN_1829452BD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	static System.Void DisableModification(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity abilityEntity, Unity.Entities.Entity characterEntity)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.ChangeKnockbackResistanceDuringCast>(abilityEntity) //(Entity entity)

		if (boolean != False)

		    ProjectM.ChangeKnockbackResistanceDuringCast componentData = .GetComponentData<ProjectM.ChangeKnockbackResistanceDuringCast>(abilityEntity) //(Entity entity)

		    if (componentData != 0)

		        System.Boolean boolean2 = .HasComponent<ProjectM.Buffable>(characterEntity) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.Buffable componentData2 = .GetComponentData<ProjectM.Buffable>()

		            Unity.Entities.DynamicBuffer`1<ProjectM.IntModificationBuffer> buffer = .GetBuffer<ProjectM.IntModificationBuffer>()
		            System.Int32 local11 = componentData.KnockbackResistanceIndex

		            System.Boolean boolean3 = .RemoveModification()

		            .SetComponentData<ProjectM.Buffable>()
		        endif
                
		        ulong local14 = 0

		        .SetComponentData<ProjectM.ChangeKnockbackResistanceDuringCast>(abilityEntity, componentData) //(Entity entity, T componentData)
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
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
		this.<>CreateChangeKnockbackResistanceDuringCast_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateChangeKnockbackResistanceDuringCast", {'constant39' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateChangeKnockbackResistanceDuringCast_profilerMarker = intPtr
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
		this.<>RemoveChangeKnockbackResistanceDuringCast_entityQuery = constant58
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ChangeKnockbackResistanceDuringCast_Shared/ProjectM.<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		ulong local33 = 0
		ulong local34 = 0
		System.Int32 constant68 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("RemoveChangeKnockbackResistanceDuringCast", {'constant68' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>RemoveChangeKnockbackResistanceDuringCast_profilerMarker = intPtr2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForCreateChangeKnockbackResistanceDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForRemoveChangeKnockbackResistanceDuringCast_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	static System.Void Initialize$<>c__DisplayClass_CreateChangeKnockbackResistanceDuringCast_RunWithoutJobSystem_00000298$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ChangeKnockbackResistanceDuringCast_Shared
	static System.Void Initialize$<>c__DisplayClass_RemoveChangeKnockbackResistanceDuringCast_RunWithoutJobSystem_000002A1$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


