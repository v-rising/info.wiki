Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.SpellTarget& interactTarget, ProjectM.EntityOwner& entityOwner)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    ProjectM.ControlledBy item = .Item

		    System.Boolean boolean2 = this.HasComponent()

		    if (boolean2 != False)
		        Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = this.getWaypoint
		        Unity.Entities.LookupCache m_Cache = this.getWaypoint.m_Cache
		          = this.

		        System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		        if (isWaypointUnlocked == False)

		            Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		            [instruction error - managed method being called is null]
		            System.Int32 m_InternalCapacity = item2.m_InternalCapacity

		            System.Int32 int32 = .Add()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.UnlockWaypointSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = displayClass.getUnlockedWaypoints
		System.Boolean everyoneIsAdmin = displayClass.serverDebugSettings.EveryoneIsAdmin
		  = displayClass.
		this.getUnlockedWaypoints = getUnlockedWaypoints
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getWaypoint.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = displayClass.getWaypoint
		this.getWaypoint = getWaypoint
		ProjectM.SyncedServerDebugSettings serverDebugSettings = displayClass.serverDebugSettings
		this.getWaypoint.m_Cache = m_Cache
		System.Boolean allWaypointsUnlocked = displayClass.serverDebugSettings.AllWaypointsUnlocked
		this.serverDebugSettings = serverDebugSettings
		this.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		this.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = displayClass.serverDebugSettings._Initialized
		this.serverDebugSettings._Initialized = _Initialized
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.UnlockWaypointSystem/<>c__DisplayClass3_0& displayClass)
		System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
		  = this.
		displayClass.getUnlockedWaypoints = constant1
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getWaypoint.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = this.getWaypoint
		displayClass.getWaypoint = getWaypoint
		ProjectM.SyncedServerDebugSettings serverDebugSettings = this.serverDebugSettings
		displayClass.getWaypoint.m_Cache = m_Cache
		System.Boolean allWaypointsUnlocked = this.serverDebugSettings.AllWaypointsUnlocked
		displayClass.serverDebugSettings = serverDebugSettings
		displayClass.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		displayClass.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = this.serverDebugSettings._Initialized
		displayClass.serverDebugSettings._Initialized = _Initialized
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.SpellTarget spellTarget = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.UnlockWaypointSystem componentSystem, ProjectM.Gameplay.Systems.UnlockWaypointSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnlockWaypointSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ControlledBy_0 = constant10
		this._ComponentDataFromEntity_ControlledBy_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000016D1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.UnlockWaypointSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


