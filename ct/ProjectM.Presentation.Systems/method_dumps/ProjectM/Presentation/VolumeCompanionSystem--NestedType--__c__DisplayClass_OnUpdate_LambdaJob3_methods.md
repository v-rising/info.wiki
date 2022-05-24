Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.VolumeCompanionSystem componentSystem)
		System.Int64 local3 = 1

		.ScheduleTimeInitialize(componentSystem, local3) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.VolumeCompanionSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


