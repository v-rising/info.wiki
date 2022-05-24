Type: <>c__DisplayClass_DrawMapZones_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Terrain.MapZoneData& chunkMapZoneData, Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZonePolygonVertexElement>& polygonData)

		Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		if (entity > 1)
		    System.Void* local7 = nativeArray.m_Buffer

		    if (entity > 0)
		        ulong local8 = 0
		        System.Int32 local9 = entity.Index
		          = polygonData.

		        UnityEngine.Color yellow = UnityEngine.Color.yellow

		        UnityEngine.Debug.DrawLine()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Terrain.MapZonePolygonVertexElement> runtime_polygonData = runtimes.runtime_polygonData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.MapZoneData mapZoneData = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.MapZoneDebugSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(MapZoneDebugSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0/ProjectM.Terrain.RunWithoutJobSystem_00000F79$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0 <>c__DisplayClass_DrawMapZones_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.MapZoneDebugSystem/ProjectM.Terrain.<>c__DisplayClass_DrawMapZones_LambdaJob0>()
		return


