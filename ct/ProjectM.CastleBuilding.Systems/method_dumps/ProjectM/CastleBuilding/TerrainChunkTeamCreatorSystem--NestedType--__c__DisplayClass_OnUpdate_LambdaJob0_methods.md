Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Terrain.TerrainChunkLoadedEvent& loadedEvent)
		ulong local2 = 0

		if ( != 2)
		    Unity.Entities.Entity chunkEntity = loadedEvent.ChunkEntity

		    System.Boolean boolean = this.HasComponent(chunkEntity) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item = this.Item
		        ulong local7 = 0
		        System.Int32 2 = 2

		        this..ctor(local7, 2) //(Int32 capacity, Allocator allocator)
		        ulong local8 = 0

		        System.Int32 length = this.Length

		        if (length > 0)

		            ProjectM.Terrain.ControllableAreaIdBuffer item2 = this.Item

		            if (item2 != 253)

		                System.Boolean boolean2 = this.Contains(item2) //(T item)

		                if (boolean2 == False)

		                    System.Boolean boolean3 = this.Add(item2) //(T item)
		                    ulong local13 = 0
		                      = loadedEvent.

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                    Unity.Entities.Entity castleTeamPrefab = this.castleTeamPrefab
		                      = boolean3.

		                    Unity.Entities.Entity entity = .Instantiate(castleTeamPrefab) //(Entity e)
		                    Unity.Entities.Entity castleTeamPrefab2 = this.castleTeamPrefab

		                    System.Boolean boolean4 = .HasComponent(castleTeamPrefab2) //(Entity entity)

		                    if (boolean4 != False)

		                        .SetComponent<ProjectM.CastleBuilding.CastleAreaConnection>()
		                    else

		                        UnityEngine.Debug.LogError("CastleTeamPrefab does not have the required CastleAreaConnection component!") //(Object message)
		                    endif
                            

		                    if (this.debugLog == local8)
                                goto INSN_1823051C4
                            endif

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    System.String string = System.String.Format("Create team for chunks castle areas - castleArea: {0},{1} - {2}", local22, local24, local25) //(String format, Object arg0, Object arg1, Object arg2)

		                    UnityEngine.Debug.Log(string) //(Object message)
		                endif
                        
		                local8 += 1

		                System.Int32 length2 = this.Length
		            endif
                    

		            this.Dispose()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.Entity castleTeamPrefab = displayClass.castleTeamPrefab
		  = displayClass.
		this.castleTeamPrefab = castleTeamPrefab
		System.Boolean debugLog = displayClass.debugLog
		this.controllableAreaIdFromEntity = constant1
		this.debugLog = debugLog
		this. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.Entity castleTeamPrefab = this.castleTeamPrefab
		  = this.
		displayClass.castleTeamPrefab = castleTeamPrefab
		System.Boolean debugLog = this.debugLog
		displayClass.controllableAreaIdFromEntity = constant1
		displayClass.debugLog = debugLog
		displayClass. = 
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Terrain.TerrainChunkLoadedEvent terrainChunkLoadedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem componentSystem, ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TerrainChunkTeamCreatorSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleAreaConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleAreaConnection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CastleAreaConnection_0 = constant10
		this._ComponentDataFromEntity_CastleAreaConnection_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.CastleBuilding.RunWithoutJobSystem_000000BC$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CastleBuilding.TerrainChunkTeamCreatorSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


