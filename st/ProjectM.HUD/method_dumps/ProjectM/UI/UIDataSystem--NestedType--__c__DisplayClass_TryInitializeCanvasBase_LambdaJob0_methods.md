Type: <>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.UICanvasBase canvas)

		.<TryInitializeCanvasBase>b__13_0(entity, canvas) //(Entity entity, UICanvasBase canvas)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.UICanvasBase uICanvasBase = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.UIDataSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(UIDataSystem componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0 <>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.UIDataSystem/ProjectM.UI.<>c__DisplayClass_TryInitializeCanvasBase_LambdaJob0>()
		return


