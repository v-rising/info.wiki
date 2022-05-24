Type: <>c__DisplayClass_UpdateGlobalCooldown


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	System.Void OriginalLambdaBody(ProjectM.AbilityBar_Shared& abilityBar)
		System.Single globalCooldown = abilityBar.GlobalCooldown
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (globalCooldown <= local5)
		        abilityBar.GlobalCooldown = local5
		        return
		    endif
            
		    abilityBar.GlobalCooldown = globalCooldown
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	System.Void ReadFromDisplayClass(ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)
		this.deltaTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	System.Void WriteToDisplayClass(ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)
		displayClass.deltaTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityBar_Shared abilityBar_Shared = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityBar_Shared) //(AbilityBar_Shared& abilityBar)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCooldownSystems componentSystem, ProjectM.AbilityCooldownSystems/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCooldownSystems componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown/ProjectM.RunWithoutJobSystem_000001BF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown <>c__DisplayClass_UpdateGlobalCooldown = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCooldownSystems/ProjectM.<>c__DisplayClass_UpdateGlobalCooldown>()
		return


