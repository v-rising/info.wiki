Type: <>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Terrain.MapZoneData& chunkMapZoneData, Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.MapZonePolygonVertexElement>& polygonData)
		ulong local4 = 0

		if (constant5 == local4)

		    Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		    System.Single single = this.worldPos.y

		    System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		    if (isInPolygon != False)
		        ProjectM.PrefabGUID servantMissionAsset = chunkMapZoneData.ServantMissionAsset
		          = chunkMapZoneData.
		        this.resultMapZoneData = constant17
		        this.result = entity
		          = chunkMapZoneData.
		        this. = single
		          = chunkMapZoneData.
		        this. = constant17
		        System.Single single2 = chunkMapZoneData.Color.b
		        this. = single
		        this.resultMapZoneData.Color.b = single2
		        this.resultMapZoneData.ServantMissionAsset = servantMissionAsset
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.MapZoneAnnouncementSystem/<>c__DisplayClass15_0& displayClass)
		Unity.Mathematics.float2 worldPos = displayClass.worldPos
		System.Single single = displayClass.worldPos.y
		this.worldPos = worldPos
		ProjectM.Terrain.MapZoneData resultMapZoneData = displayClass.resultMapZoneData
		this.found = constant1
		System.Int32 count = displayClass.count
		this.resultMapZoneData = resultMapZoneData
		this.count = count
		  = displayClass.
		Unity.Entities.Entity result = displayClass.result
		this.worldPos.y = single
		  = displayClass.
		this.result = result
		ProjectM.PrefabGUID servantMissionAsset = displayClass.resultMapZoneData.ServantMissionAsset
		this. = single
		  = displayClass.
		this. = resultMapZoneData
		System.Single single2 = displayClass.resultMapZoneData.Color.b
		this. = single
		this.resultMapZoneData.Color.b = single2
		this.resultMapZoneData.ServantMissionAsset = servantMissionAsset
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.MapZoneAnnouncementSystem/<>c__DisplayClass15_0& displayClass)
		Unity.Mathematics.float2 worldPos = this.worldPos
		System.Single single = this.worldPos.y
		displayClass.worldPos = worldPos
		ProjectM.Terrain.MapZoneData resultMapZoneData = this.resultMapZoneData
		displayClass.found = constant1
		System.Int32 count = this.count
		displayClass.resultMapZoneData = resultMapZoneData
		displayClass.count = count
		  = this.
		Unity.Entities.Entity result = this.result
		displayClass.worldPos.y = single
		  = this.
		displayClass.result = result
		ProjectM.PrefabGUID servantMissionAsset = this.resultMapZoneData.ServantMissionAsset
		displayClass. = single
		  = this.
		displayClass. = resultMapZoneData
		System.Single single2 = this.resultMapZoneData.Color.b
		displayClass. = single
		displayClass.resultMapZoneData.Color.b = single2
		displayClass.resultMapZoneData.ServantMissionAsset = servantMissionAsset
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Terrain.MapZonePolygonVertexElement> runtime_polygonData = runtimes.runtime_polygonData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_18080AC00
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.Terrain.MapZoneData mapZoneData = .For(local5) //(Int32 i)

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		local5 += 1

		INSN_18080AC00:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.MapZoneAnnouncementSystem componentSystem, ProjectM.UI.MapZoneAnnouncementSystem/<>c__DisplayClass15_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MapZoneAnnouncementSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass15_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_00000ED5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0 <>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MapZoneAnnouncementSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZoneDataForWorldPos_LambdaJob0>()
		return


