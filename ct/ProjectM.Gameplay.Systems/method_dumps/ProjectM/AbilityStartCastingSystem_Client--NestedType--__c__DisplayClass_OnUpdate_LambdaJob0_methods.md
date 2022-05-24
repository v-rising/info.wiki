Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity character, ProjectM.AbilityBar_Client& abilityBarClient, ProjectM.AbilityBar_Shared& abilityBarShared, Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>& abilityGroups, ProjectM.EntityInput& entityInput, ProjectM.UnitStats& unitStats)

		System.Boolean boolean = this.HasComponent<ProjectM.Dead>(character) //(Entity entity)

		if (boolean == False)

		    ProjectM.AbilityStartCastingSystem_Client.UpdateInterrupt()

		    ProjectM.AbilityStartCastingSystem_Client.UpdateCast()

		    ProjectM.AbilityStartCastingSystem_Client.UpdateStartCast()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AbilityStartCastingSystem_Client/<>c__DisplayClass26_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AbilityStartCastingSystem_Client/<>c__DisplayClass26_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.AbilityBar_Shared> runtime_abilityBarShared = runtimes.runtime_abilityBarShared
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.EntityInput> runtime_entityInput = runtimes.runtime_entityInput
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.AbilityBar_Client abilityBar_Client = .For(local6) //(Int32 i)

		    ProjectM.AbilityBar_Shared abilityBar_Shared = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.EntityInput entityInput = .For(local6) //(Int32 i)

		    ProjectM.UnitStats unitStats = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AbilityStartCastingSystem_Client componentSystem, ProjectM.AbilityStartCastingSystem_Client/<>c__DisplayClass26_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityStartCastingSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass26_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000285$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityStartCastingSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


