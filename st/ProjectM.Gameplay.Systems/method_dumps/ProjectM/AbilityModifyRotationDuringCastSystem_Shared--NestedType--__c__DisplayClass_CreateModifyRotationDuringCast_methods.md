Type: <>c__DisplayClass_CreateModifyRotationDuringCast


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)
		    Unity.Entities.Entity ability = castStartedEvent.Ability

		    System.Boolean boolean2 = .HasComponent(ability) //(Entity entity)

		    if (boolean2 != False)

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        ulong local8 = 0

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        System.Boolean boolean3 = .Exists(local8) //(Entity entity)

		        if (boolean3 != False)

		            ProjectM.Shared.DestroyUtility.Destroy()
		        endif
                

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        Unity.Entities.Entity entity = .CreateEntity()

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        .AddComponent<ProjectM.Age>(entity) //(Entity e)
		        Unity.Entities.Entity ability2 = castStartedEvent.Ability

		        System.Boolean boolean4 = .HasComponent(ability2) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_1806A31F2
                endif

		        T item3 = .Item

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_1806A31F2:

		        .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        .SetComponent<ProjectM.ModifyRotationDuringCast>()
		    endif
            
		    return
		endif
        
		System.Object[] local29 = new System.Object[4]

		if (local29 == 0)
            goto INSN_1806A333B
        endif

		if (local29 == 0)
            goto INSN_1806A34A0
        endif

		INSN_1806A333B:
		local29[0] = local29
		  = castStartedEvent.

		if (local29 == 0)
            goto INSN_1806A3391
        endif

		if (local29 == 0)
            goto INSN_1806A34C0
        endif

		INSN_1806A3391:
		local29[1] = local29
		Unity.Entities.Entity abilityGroup = castStartedEvent.AbilityGroup

		if (abilityGroup == 0)
            goto INSN_1806A33E7
        endif

		if (abilityGroup == 0)
            goto INSN_1806A34E0
        endif

		INSN_1806A33E7:
		local29[2] = abilityGroup
		System.Int32 version = castStartedEvent.AbilityGroup.Version

		if (version == 0)
            goto INSN_1806A3439
        endif

		if (version == 0)
            goto INSN_1806A3500
        endif

		INSN_1806A3439:
		local29[3] = version

		System.String string = System.String.Format("CreateModifyRotationDuringCast Owner: {0}:{1} does not have an AbilityBar. Entity: {2}:{3}", local29) //(String format, Object[] args)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_1806A34A0:

		INSN_1806A34C0:

		INSN_1806A34E0:

		INSN_1806A3500:



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast
	System.Void ReadFromDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast
	System.Void WriteToDisplayClass(ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityCastStartedEvent) //(AbilityCastStartedEvent& castStartedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast
	System.Void ScheduleTimeInitialize(ProjectM.AbilityModifyRotationDuringCastSystem_Shared componentSystem, ProjectM.AbilityModifyRotationDuringCastSystem_Shared/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityModifyRotationDuringCastSystem_Shared componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant14
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ModifyRotationDuringCast> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ModifyRotationDuringCast>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ModifyRotationDuringCast_1 = constant18
		this._ComponentDataFromEntity_ModifyRotationDuringCast_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityTarget> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.AbilityTarget>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_AbilityTarget_2 = constant20
		this._ComponentDataFromEntity_AbilityTarget_2.m_Cache = m_Cache3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast <>c__DisplayClass_CreateModifyRotationDuringCast = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityModifyRotationDuringCastSystem_Shared/ProjectM.<>c__DisplayClass_CreateModifyRotationDuringCast>()
		return


