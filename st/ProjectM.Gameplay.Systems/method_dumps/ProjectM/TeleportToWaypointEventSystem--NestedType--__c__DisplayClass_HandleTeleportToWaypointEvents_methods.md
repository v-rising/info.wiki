Type: <>c__DisplayClass_HandleTeleportToWaypointEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
	System.Void OriginalLambdaBody(ProjectM.TeleportEvents_ToServer/TeleportToWaypointEvent& eventData, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetValue()

		    if (boolean2 != False)
		          = this.

		        System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()
		        ProjectM.TeleportToWaypointEventSystem <>4__this = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.StartGraveyardExitWaypoint>()

		        if (isWaypointUnlocked != False)
                    goto INSN_1807179B2
                endif

		        if (boolean3 != False)
                    goto INSN_1807179F3
                endif
		    endif
            
		    return

		    INSN_1807179B2:
		    ProjectM.TeleportToWaypointEventSystem <>4__this2 = this.<>4__this
		    ulong local18 = 0

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		    Unity.Entities.Entity character = fromCharacter.Character

		    System.Boolean boolean4 = ProjectM.InventoryUtilities.HasItemOfCategory(entityManager2, local18, character, 512) //(EntityManager entityManager, NativeHashMap`2 itemDataMap, Entity target, ItemCategory itemCategory)

		    if (boolean4 == False)

		        INSN_1807179F3:
		        ProjectM.TeleportToWaypointEventSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.ChunkWaypoint>()

		        if (boolean5 != False)
                    goto INSN_180717A54
                endif
		        ulong local27 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean5 != False)
                    goto INSN_180717A4F
                endif
		        ulong local29 = 0

		        [instruction error - managed method being called is null]

		        INSN_180717A4F:

		        INSN_180717A54:
		        Unity.Entities.Entity requestPrefab = this.requestPrefab
		        ulong local31 = 0

		        Unity.Entities.Entity entity = .Instantiate(requestPrefab) //(Entity e)

		        .SetComponent<ProjectM.TeleportationRequest>(entity, local31) //(Entity e, T component)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
	System.Void ReadFromDisplayClass(ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)
		System.Boolean everyoneIsAdmin = displayClass.serverDebugSettings.EveryoneIsAdmin
		  = displayClass.
		this.networkIds = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = displayClass.getUnlockedWaypoints
		this.getUnlockedWaypoints = getUnlockedWaypoints
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getChunkWaypoint.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getChunkWaypoint = displayClass.getChunkWaypoint
		this.getChunkWaypoint = getChunkWaypoint
		ProjectM.SyncedServerDebugSettings serverDebugSettings = displayClass.serverDebugSettings
		this.getChunkWaypoint.m_Cache = m_Cache
		System.Boolean allWaypointsUnlocked = displayClass.serverDebugSettings.AllWaypointsUnlocked
		this.serverDebugSettings = serverDebugSettings
		this.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		this.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = displayClass.serverDebugSettings._Initialized
		this.serverDebugSettings._Initialized = _Initialized
		ProjectM.TeleportToWaypointEventSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookupMap = displayClass.itemLookupMap
		Unity.Entities.Entity requestPrefab = displayClass.requestPrefab
		this.requestPrefab = requestPrefab
		this.itemLookupMap = itemLookupMap
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = displayClass.entityCommandBuffer
		this.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
	System.Void WriteToDisplayClass(ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)
		System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
		  = this.
		displayClass.networkIds = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = this.getUnlockedWaypoints
		displayClass.getUnlockedWaypoints = getUnlockedWaypoints
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getChunkWaypoint.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getChunkWaypoint = this.getChunkWaypoint
		displayClass.getChunkWaypoint = getChunkWaypoint
		ProjectM.SyncedServerDebugSettings serverDebugSettings = this.serverDebugSettings
		displayClass.getChunkWaypoint.m_Cache = m_Cache
		System.Boolean allWaypointsUnlocked = this.serverDebugSettings.AllWaypointsUnlocked
		displayClass.serverDebugSettings = serverDebugSettings
		displayClass.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		displayClass.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = this.serverDebugSettings._Initialized
		displayClass.serverDebugSettings._Initialized = _Initialized
		ProjectM.TeleportToWaypointEventSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookupMap = this.itemLookupMap
		Unity.Entities.Entity requestPrefab = this.requestPrefab
		displayClass.requestPrefab = requestPrefab
		displayClass.itemLookupMap = itemLookupMap
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = this.entityCommandBuffer
		displayClass.entityCommandBuffer = entityCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.TeleportEvents_ToServer/TeleportToWaypointEvent teleportToWaypointEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(teleportToWaypointEvent, fromCharacter) //(TeleportToWaypointEvent& eventData, FromCharacter& fromCharacter)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
	System.Void ScheduleTimeInitialize(ProjectM.TeleportToWaypointEventSystem componentSystem, ProjectM.TeleportToWaypointEventSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportToWaypointEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents <>c__DisplayClass_HandleTeleportToWaypointEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.TeleportToWaypointEventSystem/ProjectM.<>c__DisplayClass_HandleTeleportToWaypointEvents>()
		return


