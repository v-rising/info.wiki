Type: <>c__DisplayClass_OnStartRunning_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.JournalMenu menu)

		.<OnStartRunning>b__18_1(entity, menu) //(Entity entity, JournalMenu menu)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.JournalMenu journalMenu = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.JournalMenuMapper componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(JournalMenuMapper componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1 <>c__DisplayClass_OnStartRunning_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.JournalMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob1>()
		return


