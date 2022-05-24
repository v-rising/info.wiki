Type: <>c__DisplayClass_SetupMapIconPositions


	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions
	System.Void OriginalLambdaBody(Unity.Entities.Entity userEntity, Unity.Transforms.Translation& translation, ProjectM.MapIconPosition& mapIconEntity)

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		System.Single single = float3.z
		translation. = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.MapIconPosition mapIconPosition = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions
	System.Void ScheduleTimeInitialize(ProjectM.DeserializeMapIconSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(DeserializeMapIconSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions/ProjectM.RunWithoutJobSystem_00000865$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions <>c__DisplayClass_SetupMapIconPositions = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DeserializeMapIconSystem/ProjectM.<>c__DisplayClass_SetupMapIconPositions>()
		return


