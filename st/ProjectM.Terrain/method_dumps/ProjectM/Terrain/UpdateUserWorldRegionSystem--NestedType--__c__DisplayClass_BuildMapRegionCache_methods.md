Type: <>c__DisplayClass_BuildMapRegionCache


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, System.Int32 entityInQueryIndex, ProjectM.Terrain.WorldRegionPolygon& polygon)
		System.Single single = polygon.PolygonBounds.Max.z
		this.mapRegionCache = constant1
		this._lambdaParameterValueProviders = 0
		this. = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	System.Void ReadFromDisplayClass(ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_1& displayClass)
		this.mapRegionCache = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	System.Void WriteToDisplayClass(ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_1& displayClass)
		displayClass.mapRegionCache = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = 0

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_18108D9F5
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		System.Int32 int32 = .For(local5) //(Int32 i)

		ProjectM.Terrain.WorldRegionPolygon worldRegionPolygon = .For(local5) //(Int32 i)

		this.OriginalLambdaBody()
		local5 += 1

		INSN_18108D9F5:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.UpdateUserWorldRegionSystem componentSystem, ProjectM.Terrain.UpdateUserWorldRegionSystem/<>c__DisplayClass7_1& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache/ProjectM.Terrain.RunWithoutJobSystem_000001F3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache <>c__DisplayClass_BuildMapRegionCache = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.UpdateUserWorldRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildMapRegionCache>()
		return


