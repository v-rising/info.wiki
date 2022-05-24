Type: <>c__DisplayClass_AbortMissionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.AbortMissionEvent& abortMissionEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    if (this.buildingFloorTerritoryDisabled == local5)
		        ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this = this.<>4__this
		        ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked

		        System.Boolean boolean2 = <>4__this.ValidateThroneAndServants()

		        if (boolean2 == False)
                    goto INSN_181BF0531
                endif
		    endif
            
		    ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this2 = this.<>4__this
		    ulong local13 = 0

		    Unity.Entities.EntityManager entityManager = <>4__this2.EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.ActiveServantMission>(entityManager, local13, local4) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean3 == False)
                goto INSN_181BF0531
            endif
		    ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this3.EntityManager
		    System.Boolean skipProgressionCheck = this.skipProgressionCheck
		    Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> mapZoneDatas = this.mapZoneDatas

		    System.Boolean boolean4 = ProjectM.Shared.Systems.ServantMissionActionSystem.TryGetMissionIdForMapZone()

		    if (boolean4 == False)
                goto INSN_181BF0531
            endif

		    [instruction error - managed method being called is null]

		    if (boolean4 != False)
                goto INSN_181BF0531
            endif

		    System.Int32 length = .Length

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_181BF053F
            endif
		endif
        
		return

		INSN_181BF053F:
		Unity.Collections.NativeList`1<Unity.Entities.Entity> servantList = this.servantList

		ProjectM.ServantHelper/ActiveMissionExtensions.GetValidServants()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_181BF05D9
        endif

		Unity.Entities.Entity item2 = .Item
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer

		System.Boolean boolean5 = ProjectM.BuffUtility.TryRemoveBuff()
		local5 += 1

		System.Int32 length3 = .Length

		INSN_181BF05D9:

		.RemoveAt()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.ServantMissionActionSystem/<>c__DisplayClass14_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		System.Boolean buildingFloorTerritoryDisabled = displayClass.buildingFloorTerritoryDisabled
		this.buildingFloorTerritoryDisabled = buildingFloorTerritoryDisabled
		ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this = displayClass.<>4__this
		this.networkIdToEntityMap = networkIdToEntityMap
		this.<>4__this = <>4__this
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		System.Boolean skipProgressionCheck = displayClass.skipProgressionCheck
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		this.skipProgressionCheck = skipProgressionCheck
		this.teamChecker = teamChecker
		System.Int64 local8 = 2
		Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> mapZoneDatas = displayClass.mapZoneDatas
		this.teamChecker._TeamsChecked = _TeamsChecked
		this.mapZoneDatas = mapZoneDatas
		Unity.Collections.NativeList`1<Unity.Entities.Entity> servantList = displayClass.servantList
		this.servantList = servantList
		this.getBuffComponentFuncs = servantList
		this.getBuffComponentFuncs = _TeamsChecked
		this.getBuffComponentFuncs = servantList
		this.getBuffComponentFuncs = _TeamsChecked
		this.getBuffComponentFuncs = servantList
		this.getBuffComponentFuncs = _TeamsChecked
		this.getBuffComponentFuncs = servantList
		this.getBuffComponentFuncs = _TeamsChecked
		this.getBuffComponentFuncs = servantList
		this.getBuffComponentFuncs = _TeamsChecked
		this.getBuffComponentFuncs = servantList
		this.getBuffComponentFuncs = _TeamsChecked
		this.getBuffComponentFuncs = servantList
		  = displayClass.
		this.getBuffComponentFuncs = _TeamsChecked
		  = displayClass.
		this.getBuffComponentFuncs = servantList
		this.getBuffComponentFuncs = local8
		EntityCommandBufferSafe postUpdateCommandBuffer = displayClass.postUpdateCommandBuffer
		this.postUpdateCommandBuffer = postUpdateCommandBuffer
		ProjectM.ServantMissionSettingsSingleton missionSettings = displayClass.missionSettings
		this.missionSettings = missionSettings
		  = displayClass.
		this. = _TeamsChecked
		this. = missionSettings
		this. = constant3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.ServantMissionActionSystem/<>c__DisplayClass14_0& displayClass)
		System.Boolean buildingFloorTerritoryDisabled = this.buildingFloorTerritoryDisabled
		displayClass.buildingFloorTerritoryDisabled = buildingFloorTerritoryDisabled
		displayClass.networkIdToEntityMap = constant1
		ProjectM.Shared.Systems.ServantMissionActionSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		System.Boolean skipProgressionCheck = this.skipProgressionCheck
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		displayClass.skipProgressionCheck = skipProgressionCheck
		displayClass.teamChecker = teamChecker
		System.Int64 local7 = 2
		Unity.Collections.NativeArray`1<ProjectM.Terrain.MapZoneData> mapZoneDatas = this.mapZoneDatas
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		displayClass.mapZoneDatas = mapZoneDatas
		Unity.Collections.NativeList`1<Unity.Entities.Entity> servantList = this.servantList
		displayClass.servantList = servantList
		displayClass.getBuffComponentFuncs = servantList
		displayClass.getBuffComponentFuncs = _TeamsChecked
		displayClass.getBuffComponentFuncs = servantList
		displayClass.getBuffComponentFuncs = _TeamsChecked
		displayClass.getBuffComponentFuncs = servantList
		displayClass.getBuffComponentFuncs = _TeamsChecked
		displayClass.getBuffComponentFuncs = servantList
		displayClass.getBuffComponentFuncs = _TeamsChecked
		displayClass.getBuffComponentFuncs = servantList
		displayClass.getBuffComponentFuncs = _TeamsChecked
		displayClass.getBuffComponentFuncs = servantList
		displayClass.getBuffComponentFuncs = _TeamsChecked
		displayClass.getBuffComponentFuncs = servantList
		  = this.
		displayClass.getBuffComponentFuncs = _TeamsChecked
		  = this.
		displayClass.getBuffComponentFuncs = servantList
		displayClass.getBuffComponentFuncs = local7
		EntityCommandBufferSafe postUpdateCommandBuffer = this.postUpdateCommandBuffer
		displayClass.postUpdateCommandBuffer = postUpdateCommandBuffer
		ProjectM.ServantMissionSettingsSingleton missionSettings = this.missionSettings
		displayClass.missionSettings = missionSettings
		  = this.
		displayClass. = _TeamsChecked
		displayClass. = missionSettings
		displayClass. = constant4
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.AbortMissionEvent abortMissionEvent = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.ServantMissionActionSystem componentSystem, ProjectM.Shared.Systems.ServantMissionActionSystem/<>c__DisplayClass14_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantMissionActionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass14_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob <>c__DisplayClass_AbortMissionJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Shared.Systems.ServantMissionActionSystem/ProjectM.Shared.Systems.<>c__DisplayClass_AbortMissionJob>()
		return


