Type: <>c__DisplayClass_TryGetMapZone_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Terrain.MapZoneData& chunkMapZoneData)

		if (constant1 == 0)
		      = chunkMapZoneData.
		      = chunkMapZoneData.
		      = chunkMapZoneData.
		    ProjectM.PrefabGUID servantMissionAsset = chunkMapZoneData.ServantMissionAsset

		    ProjectM.Terrain.MapZoneId zoneId = .ZoneId
		    System.Byte zoneIndex = this.inputZoneId.ZoneIndex
		    System.Byte zoneIndex2 = zoneId.ZoneIndex

		    [instruction error - managed method being called is null]

		    if (zoneIndex2 != constant8)
		        ProjectM.PrefabGUID servantMissionAsset2 = chunkMapZoneData.ServantMissionAsset
		          = chunkMapZoneData.
		        this.foundChunkMapZoneData = constant9
		        this.result = entity
		          = chunkMapZoneData.
		        this. = 
		          = chunkMapZoneData.
		        this. = constant9
		        System.Single single = chunkMapZoneData.Color.b
		        this. = 
		        this.foundChunkMapZoneData.Color.b = single
		        this.foundChunkMapZoneData.ServantMissionAsset = servantMissionAsset2
		    endif
            
		    return
		    ulong local12 = 0
		      = this.

		    [instruction error - managed method being called is null]

		    if (local12 != 0)
                goto INSN_1805CB08F
            endif
		      = this.

		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem.UpdateOperation()

		    if ( != 0)
                goto INSN_1805CB070
            endif
		    ulong local17 = 0
		    ulong local18 = 0

		    System.Boolean boolean = ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryFindNextToCheck()

		    if (boolean == False)
                goto INSN_1805CB088
            endif

		    if (local18 == -1)
                goto INSN_1805CB03D
            endif

		    T item = .Item

		    Unity.Mathematics.int2 int2 = ProjectM.UI.AnalyzeBloodFountainPlacementSystem.BufferIndexToBlock()

		    Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		    Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()

		    UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		    [instruction error - managed method being called is null]
		    ulong local33 = 0
		      = this.
		    local17 += 1

		    System.Int64 workingSet = System.Environment.WorkingSet
		    ulong local37 = 0

		    ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()

		    ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult(local33, local37) //(Operation& operation, JobData& jobData)
		    local33.m_value = constant38
		    System.Boolean has_value = result.UserTeam.has_value
		    local33. = has_value
		      = result.
		    local33. = constant38
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		    local33. = tileModelsToCreate
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		    local33. = tileModelsToMove
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		    local33. = tileModelsToBlock
		    Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		    local33. = blockReasonsPerBlockedTileModel
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		    local33. = tileModelsToDestroy
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		    local33. = tileModelsToAttach
		    Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		    local33. = tileModelsToDetach

		    System.Int32 length = local33.Length

		    if (length == 0)
                goto INSN_1805CAF5B
            endif

		    il2cppMethodInfo.set_Item()

		    INSN_1805CAF5B:

		    il2cppMethodInfo.set_Item()
		    length += int2

		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()
		    length += int2

		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()
		    length += int2

		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()
		    length += int2

		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()

		    il2cppMethodInfo.Dispose()

		    INSN_1805CB03D:

		    INSN_1805CB070:
		    return

		    INSN_1805CB088:
		    chunkMapZoneData. = 1

		    INSN_1805CB08F:

		    il2cppMethodInfo.RemoveComponent<ProjectM.UI.AnalyzeBloodFountainPlacement>()

		    il2cppMethodInfo.RemoveComponent<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass7_0& displayClass)
		  = displayClass.
		this.found = constant1
		System.Byte zoneIndex = displayClass.inputZoneId.ZoneIndex
		ProjectM.Terrain.MapZoneData foundChunkMapZoneData = displayClass.foundChunkMapZoneData
		this.inputZoneId.ZoneIndex = zoneIndex
		Unity.Entities.Entity result = displayClass.result
		this.foundChunkMapZoneData = foundChunkMapZoneData
		this.result = result
		  = displayClass.
		ProjectM.PrefabGUID servantMissionAsset = displayClass.foundChunkMapZoneData.ServantMissionAsset
		this. = 
		  = displayClass.
		this. = foundChunkMapZoneData
		System.Single single = displayClass.foundChunkMapZoneData.Color.b
		this. = 
		this.foundChunkMapZoneData.Color.b = single
		this.foundChunkMapZoneData.ServantMissionAsset = servantMissionAsset
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass7_0& displayClass)
		  = this.
		displayClass.found = constant1
		System.Byte zoneIndex = this.inputZoneId.ZoneIndex
		ProjectM.Terrain.MapZoneData foundChunkMapZoneData = this.foundChunkMapZoneData
		displayClass.inputZoneId.ZoneIndex = zoneIndex
		Unity.Entities.Entity result = this.result
		displayClass.foundChunkMapZoneData = foundChunkMapZoneData
		displayClass.result = result
		  = this.
		ProjectM.PrefabGUID servantMissionAsset = this.foundChunkMapZoneData.ServantMissionAsset
		displayClass. = 
		  = this.
		displayClass. = foundChunkMapZoneData
		System.Single single = this.foundChunkMapZoneData.Color.b
		displayClass. = 
		displayClass.foundChunkMapZoneData.Color.b = single
		displayClass.foundChunkMapZoneData.ServantMissionAsset = servantMissionAsset
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Terrain.MapZoneData mapZoneData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.AnnouncementHUDSystem componentSystem, ProjectM.UI.AnnouncementHUDSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnnouncementHUDSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_000002D5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0 <>c__DisplayClass_TryGetMapZone_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.AnnouncementHUDSystem/ProjectM.UI.<>c__DisplayClass_TryGetMapZone_LambdaJob0>()
		return


