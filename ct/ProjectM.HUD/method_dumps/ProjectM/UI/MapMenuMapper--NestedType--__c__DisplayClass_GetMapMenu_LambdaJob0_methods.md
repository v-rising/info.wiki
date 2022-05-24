Type: <>c__DisplayClass_GetMapMenu_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.MapMenu menu)
		this.returnValue = menu



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass42_0& displayClass)
		this.returnValue = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass42_0& displayClass)
		displayClass.returnValue = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.MapMenu mapMenu = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.MapMenuMapper componentSystem, ProjectM.UI.MapMenuMapper/<>c__DisplayClass42_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MapMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass42_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0 <>c__DisplayClass_GetMapMenu_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_GetMapMenu_LambdaJob0>()
		return


