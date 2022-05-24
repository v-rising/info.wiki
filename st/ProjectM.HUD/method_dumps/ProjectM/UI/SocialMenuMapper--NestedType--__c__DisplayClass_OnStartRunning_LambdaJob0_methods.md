Type: <>c__DisplayClass_OnStartRunning_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.SocialMenu menu)

		.<OnStartRunning>b__9_0(entity, menu) //(Entity entity, SocialMenu menu)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.SocialMenu socialMenu = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.SocialMenuMapper componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(SocialMenuMapper componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0 <>c__DisplayClass_OnStartRunning_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.SocialMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>()
		return


