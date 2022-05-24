Type: <>c__DisplayClass_GetLocalTeam


	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	System.Void OriginalLambdaBody(ProjectM.Controller& controller)

		System.Boolean boolean = controller.TryGetSyncedEntity()

		if (boolean != False)

		    System.Boolean boolean2 = this.HasComponent()

		    if (boolean2 != False)

		        T item = .Item
		          = .
		        this.localTeam = constant11
		        this. = item
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	System.Void ReadFromDisplayClass(ProjectM.AssignTeamColorSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		  = displayClass.
		this.teamComponents = constant1
		ProjectM.Team localTeam = displayClass.localTeam
		this. = 
		this.localTeam = localTeam
		this. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	System.Void WriteToDisplayClass(ProjectM.AssignTeamColorSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		  = this.
		displayClass.teamComponents = constant1
		ProjectM.Team localTeam = this.localTeam
		displayClass. = 
		displayClass.localTeam = localTeam
		displayClass. = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Controller controller = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	System.Void ScheduleTimeInitialize(ProjectM.AssignTeamColorSystem componentSystem, ProjectM.AssignTeamColorSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AssignTeamColorSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam/ProjectM.RunWithoutJobSystem_000000FE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam <>c__DisplayClass_GetLocalTeam = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AssignTeamColorSystem/ProjectM.<>c__DisplayClass_GetLocalTeam>()
		return


