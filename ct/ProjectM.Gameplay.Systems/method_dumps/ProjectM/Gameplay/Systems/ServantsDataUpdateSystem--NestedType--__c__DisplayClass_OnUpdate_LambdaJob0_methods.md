Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ServantTypeData& servantData, ProjectM.Team& team)

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean == False)
		      = team.

		    System.Boolean boolean2 = .ContainsKey()

		    if (boolean2 == False)
		          = team.
		    else
		          = team.

		        ProjectM.ServantType item = .Item
		    endif
            

		    .set_Item()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/<>c__DisplayClass0_0& displayClass)
		  = displayClass.
		this.getDeadComponent = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Team,ProjectM.ServantType> teamServants = displayClass.teamServants
		this. = 
		this.teamServants = teamServants
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/<>c__DisplayClass0_0& displayClass)
		  = this.
		displayClass.getDeadComponent = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Team,ProjectM.ServantType> teamServants = this.teamServants
		displayClass. = 
		displayClass.teamServants = teamServants
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ServantTypeData servantTypeData = .For(local5) //(Int32 i)

		    ProjectM.Team team = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.ServantsDataUpdateSystem componentSystem, ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantsDataUpdateSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_00001618$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.ServantsDataUpdateSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


