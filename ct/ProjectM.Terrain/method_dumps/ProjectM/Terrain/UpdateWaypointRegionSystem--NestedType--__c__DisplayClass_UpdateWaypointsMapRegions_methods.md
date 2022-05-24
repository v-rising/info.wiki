Type: <>c__DisplayClass_UpdateWaypointsMapRegions


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, Unity.Transforms.Translation& translation)
		ulong local4 = 0
		ulong local5 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local4)
		    ulong local6 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		      = translation.

		    System.Boolean boolean = .Contains()

		    if (boolean != False)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float2> dynamicBuffer = .Reinterpret<Unity.Mathematics.float2>()

		        Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()
		          = translation.

		        System.Boolean isInPolygon = ProjectM.Terrain.PolygonUtilities.IsInPolygon()

		        if (isInPolygon != False)
                    goto INSN_1828CA2BD
                endif
		    endif
            
		    local5 += 1
		    local6 += 44

		    INSN_1828CA2BD:
		    ulong local17 = 0

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_1828CA461
            endif

		    T item2 = .Item

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_1828CA43E
            endif

		    T item3 = local21.Item

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 == False)
                goto INSN_1828CA459
            endif
		      = this.

		    System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		    if (isWaypointUnlocked != False)
                goto INSN_1828CA43A
            endif

		    Unity.Entities.DynamicBuffer`1<T> item4 = entity.Item

		    [instruction error - managed method being called is null]
		    System.Int32 m_InternalCapacity = item4.m_InternalCapacity

		    System.Int32 int32 = .Add()

		    INSN_1828CA43A:

		    INSN_1828CA43E:
		    local17 += 1

		    System.Int32 length2 = .Length

		    INSN_1828CA459:

		    INSN_1828CA461:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	System.Void ReadFromDisplayClass(ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_0& displayClass)
		Unity.Collections.NativeArray`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointRegionCache> mapRegions = displayClass.mapRegions
		System.Boolean everyoneIsAdmin = displayClass.serverDebugSettings.EveryoneIsAdmin
		Unity.Entities.LookupCache m_Cache = displayClass.getWaypoint.m_Cache
		this.mapRegions = mapRegions
		Unity.Collections.NativeList`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointInPolygonCache> waypointToPolygon = displayClass.waypointToPolygon
		this.waypointToPolygon = waypointToPolygon
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = displayClass.getWaypoint
		this.getWaypoint = getWaypoint
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = displayClass.getUnlockedWaypoints
		this.getWaypoint.m_Cache = m_Cache
		  = displayClass.
		this.getUnlockedWaypoints = getUnlockedWaypoints
		this. = m_Cache
		System.Boolean allWaypointsUnlocked = displayClass.serverDebugSettings.AllWaypointsUnlocked
		ProjectM.SyncedServerDebugSettings serverDebugSettings = displayClass.serverDebugSettings
		this.serverDebugSettings = serverDebugSettings
		this.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		this.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = displayClass.serverDebugSettings._Initialized
		this.serverDebugSettings._Initialized = _Initialized
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	System.Void WriteToDisplayClass(ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_0& displayClass)
		System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
		Unity.Entities.LookupCache m_Cache = this.getWaypoint.m_Cache
		displayClass.mapRegions = constant1
		Unity.Collections.NativeList`1<ProjectM.Terrain.UpdateWaypointRegionSystem/WaypointInPolygonCache> waypointToPolygon = this.waypointToPolygon
		displayClass.waypointToPolygon = waypointToPolygon
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = this.getWaypoint
		displayClass.getWaypoint = getWaypoint
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = this.getUnlockedWaypoints
		displayClass.getWaypoint.m_Cache = m_Cache
		  = this.
		displayClass.getUnlockedWaypoints = getUnlockedWaypoints
		displayClass. = m_Cache
		System.Boolean allWaypointsUnlocked = this.serverDebugSettings.AllWaypointsUnlocked
		ProjectM.SyncedServerDebugSettings serverDebugSettings = this.serverDebugSettings
		displayClass.serverDebugSettings = serverDebugSettings
		displayClass.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		displayClass.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = this.serverDebugSettings._Initialized
		displayClass.serverDebugSettings._Initialized = _Initialized
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	System.Void ScheduleTimeInitialize(ProjectM.Terrain.UpdateWaypointRegionSystem componentSystem, ProjectM.Terrain.UpdateWaypointRegionSystem/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateWaypointRegionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.WorldRegionPolygonVertex> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.WorldRegionPolygonVertex>()
		  = bufferFromEntity.
		this._BufferFromEntity_WorldRegionPolygonVertex_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions/ProjectM.Terrain.RunWithoutJobSystem_000001CE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions <>c__DisplayClass_UpdateWaypointsMapRegions = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Terrain.UpdateWaypointRegionSystem/ProjectM.Terrain.<>c__DisplayClass_UpdateWaypointsMapRegions>()
		return


