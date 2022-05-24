Type: <>c__DisplayClass_OnUpdate_LambdaJob6


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void OriginalLambdaBody(ProjectM.BloodBuffScript_Brute_HealthRegenBonus& healthRegenerationIncrease, ProjectM.EntityOwner& entityOwner)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .

		    if (boolean == False)
		    endif
            

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Blood> getBlood = displayClass.getBlood
		Unity.Entities.LookupCache m_Cache = displayClass.getBlood.m_Cache
		this.getBlood = getBlood
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> increasedHealthRegenOwners = displayClass.increasedHealthRegenOwners
		this. = m_Cache
		this.increasedHealthRegenOwners = increasedHealthRegenOwners
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)
		  = this.
		displayClass.getBlood = constant1
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Single> increasedHealthRegenOwners = this.increasedHealthRegenOwners
		displayClass.getBlood.m_Cache = 
		displayClass.increasedHealthRegenOwners = increasedHealthRegenOwners
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.BloodBuffScript_Brute_HealthRegenBonus bloodBuffScript_Brute_HealthRegenBonus = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001340$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6 <>c__DisplayClass_OnUpdate_LambdaJob6 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob6>()
		return


