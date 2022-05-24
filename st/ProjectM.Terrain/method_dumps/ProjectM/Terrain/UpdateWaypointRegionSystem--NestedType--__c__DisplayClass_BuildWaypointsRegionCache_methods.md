Type: <>c__DisplayClass_BuildWaypointsRegionCache


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, System.Int32 entityInQueryIndex, ProjectM.Terrain.WaypointRegionPolygon& polygon)
		System.Single single = polygon.PolygonBounds.Max.z
		  = polygon.
		System.Int64 local5 = entityInQueryIndex * 44
		 += local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	System.Void ReadFromDisplayClass(ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_1& displayClass)
		this.mapRegionCache = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	System.Void WriteToDisplayClass(ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_1& displayClass)
		displayClass.mapRegionCache = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		[instruction error - managed method being called is null]

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = 0

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    System.Int32 int32 = .For(local5) //(Int32 i)

		    ProjectM.Terrain.WaypointRegionPolygon waypointRegionPolygon = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.UpdateWaypointRegionSystem componentSystem, ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_1& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache/ProjectM.Terrain.RunWithoutJobSystem_000001BF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache <>c__DisplayClass_BuildWaypointsRegionCache = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_BuildWaypointsRegionCache>()
		return


