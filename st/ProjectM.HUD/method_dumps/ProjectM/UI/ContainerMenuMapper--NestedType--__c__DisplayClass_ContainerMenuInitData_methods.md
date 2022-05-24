Type: <>c__DisplayClass_ContainerMenuInitData


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.ContainerMenu/InitData& initData)

		.<OnStartRunning>b__21_0(entity, initData) //(Entity entity, InitData& initData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.ContainerMenu/InitData initData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData
	System.Void ScheduleTimeInitialize(ProjectM.UI.ContainerMenuMapper componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(ContainerMenuMapper componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData <>c__DisplayClass_ContainerMenuInitData = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInitData>()
		return


