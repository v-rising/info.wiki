Type: <>c__DisplayClass_UpdateCharges


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	System.Void OriginalLambdaBody(ProjectM.AbilityChargesState& chargesState, ProjectM.AbilityChargesData& chargesData, ProjectM.EntityOwner& entityOwner)
		System.Int32 maxCharges = chargesData.MaxCharges

		if (constant4 < maxCharges)
		    System.Single chargeTime = chargesState.ChargeTime
		    ulong local6 = 0
		    chargesState.ChargeTime = chargeTime
		    chargesState.ChargeTime = 0

		    if (constant5 < chargesData.MaxCharges)

		        if (constant6 == 0)
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            [instruction error - managed method being called is null]
		        endif
                
		        System.Single local9 =  * chargesData.ChargeUpTime
		        chargesState.ChargeTime = local9
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	System.Void ReadFromDisplayClass(ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)
		this.deltaTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	System.Void WriteToDisplayClass(ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)
		displayClass.deltaTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityChargesState abilityChargesState = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityChargesData abilityChargesData = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCooldownSystems componentSystem, ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCooldownSystems componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_0 = constant10
		this._ComponentDataFromEntity_AbilityBar_Shared_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges/ProjectM.RunWithoutJobSystem_000001B6$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges <>c__DisplayClass_UpdateCharges = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateCharges>()
		return


