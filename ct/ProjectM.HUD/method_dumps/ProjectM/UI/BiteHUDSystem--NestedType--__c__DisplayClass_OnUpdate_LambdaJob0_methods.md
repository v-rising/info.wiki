Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.AbilityHelpers.TryGetAbilityGroupStateEntity()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.AbilityStateBuffer>()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (length > 0)
		            ulong local9 = 0

		            T item2 = .Item
		              = .

		            System.Boolean boolean3 = .TryGetSyncedEntity()

		            if (boolean3 != False)

		                System.Boolean boolean4 = .HasComponent()

		                if (boolean4 != False)

		                    ProjectM.AbilityCooldownState item3 = .Item

		                    System.Single currentCooldown = .GetCurrentCooldown()
		                    this.cooldownTime = currentCooldown

		                    if (currentCooldown > local9)
		                        this.inOnCooldown = True
		                    endif
                            
		                    local4 += 1

		                    System.Int32 length2 = .Length
		                endif
                        
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BiteHUDSystem/<>c__DisplayClass12_0& displayClass)
		ProjectM.PrefabGUID feedPrefabGuid = displayClass.feedPrefabGuid
		this.feedPrefabGuid = feedPrefabGuid
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		System.Single cooldownTime = displayClass.cooldownTime
		this.cooldownTime = cooldownTime
		System.Boolean inOnCooldown = displayClass.inOnCooldown
		this.inOnCooldown = inOnCooldown
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BiteHUDSystem/<>c__DisplayClass12_0& displayClass)
		ProjectM.PrefabGUID feedPrefabGuid = this.feedPrefabGuid
		displayClass.feedPrefabGuid = feedPrefabGuid
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		System.Single cooldownTime = this.cooldownTime
		displayClass.cooldownTime = cooldownTime
		System.Boolean inOnCooldown = this.inOnCooldown
		displayClass.inOnCooldown = inOnCooldown
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BiteHUDSystem componentSystem, ProjectM.UI.BiteHUDSystem/<>c__DisplayClass12_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityStateBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AbilityStateBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AbilityStateBuffer_0 = constant12
		this. = 

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityCooldownState> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityCooldownState>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityCooldownState_1 = constant14
		this._ComponentDataFromEntity_AbilityCooldownState_1.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_000002EA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.BiteHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


