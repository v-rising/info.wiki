Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.StartGameLoadMenuView menu)

		System.Boolean boolean = .TryGetInitResult()

		if (boolean != False)
		    menu.<PlatformInitState>k__BackingField = local3
		    menu.<WaitingForPlatformInit>k__BackingField = False
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.StartGameLoadMenuViewMapper/<>c__DisplayClass4_0& displayClass)
		this.steamPlatformSystem = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.StartGameLoadMenuViewMapper/<>c__DisplayClass4_0& displayClass)
		displayClass.steamPlatformSystem = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.StartGameLoadMenuView startGameLoadMenuView = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.StartGameLoadMenuViewMapper componentSystem, ProjectM.UI.StartGameLoadMenuViewMapper/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(StartGameLoadMenuViewMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.StartGameLoadMenuViewMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


