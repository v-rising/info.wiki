Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Rendering.RenderBounds& renderBounds, ProjectM.Terrain.BatchedFluffUploaded& batchedFluffUploaded)

		this.Enqueue()
		Unity.Rendering.RenderBounds nonUploadedRenderBounds = this.nonUploadedRenderBounds
		renderBounds.Value = nonUploadedRenderBounds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_0& displayClass)
		this.freeIndexes = constant1
		Unity.Rendering.RenderBounds nonUploadedRenderBounds = displayClass.nonUploadedRenderBounds
		this.nonUploadedRenderBounds = nonUploadedRenderBounds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_0& displayClass)
		displayClass.freeIndexes = constant1
		Unity.Rendering.RenderBounds nonUploadedRenderBounds = this.nonUploadedRenderBounds
		displayClass.nonUploadedRenderBounds = nonUploadedRenderBounds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Rendering.RenderBounds renderBounds = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.BatchedFluffUploaded batchedFluffUploaded = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.CombinedFluffRenderingSystem componentSystem, ProjectM.Terrain.CombinedFluffRenderingSystem/<>c__DisplayClass34_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CombinedFluffRenderingSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass34_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Terrain.RunWithoutJobSystem_00000325$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.CombinedFluffRenderingSystem/ProjectM.Terrain.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


