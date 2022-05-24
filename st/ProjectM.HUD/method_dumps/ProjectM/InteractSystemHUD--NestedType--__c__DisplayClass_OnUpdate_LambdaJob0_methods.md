Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ChunkWaypoint& waypoint)

		System.Boolean isAllies = this.IsAllies()

		if (isAllies == False)
		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.ChunkWaypoint> getWaypoint = this.getWaypoint
		    Unity.Entities.LookupCache m_Cache = this.getWaypoint.m_Cache
		    Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = this.getUnlockedWaypoints
		      = this.
		    Unity.Entities.Entity localUser = this.localUser

		    System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		    if (isWaypointUnlocked == False)
                goto INSN_180804FF0
            endif
		endif
        

		.Add()

		INSN_180804FF0:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.InteractSystemHUD/<>c__DisplayClass6_0& displayClass)
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		this. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = displayClass.getUnlockedWaypoints
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		  = displayClass.
		this.localCharacter = localCharacter
		Unity.Entities.Entity localUser = displayClass.localUser
		this.getUnlockedWaypoints = getUnlockedWaypoints
		this.localUser = localUser
		System.Boolean everyoneIsAdmin = displayClass.serverDebugSettings.EveryoneIsAdmin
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
		Unity.Collections.NativeList`1<Unity.Entities.Entity> alliedWaypointList = displayClass.alliedWaypointList
		this.alliedWaypointList = alliedWaypointList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.InteractSystemHUD/<>c__DisplayClass6_0& displayClass)
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		displayClass. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedWaypointElement> getUnlockedWaypoints = this.getUnlockedWaypoints
		Unity.Entities.Entity localCharacter = this.localCharacter
		  = this.
		displayClass.localCharacter = localCharacter
		Unity.Entities.Entity localUser = this.localUser
		displayClass.getUnlockedWaypoints = getUnlockedWaypoints
		displayClass.localUser = localUser
		System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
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
		Unity.Collections.NativeList`1<Unity.Entities.Entity> alliedWaypointList = this.alliedWaypointList
		displayClass.alliedWaypointList = alliedWaypointList
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ChunkWaypoint chunkWaypoint = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.InteractSystemHUD componentSystem, ProjectM.InteractSystemHUD/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InteractSystemHUD componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.InteractSystemHUD/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


