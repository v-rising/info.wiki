Type: <>c__DisplayClass_HasSpawnPoints_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PrefabGUID& prefabGUID, ProjectM.MapIconData& mapIconData, ProjectM.SpawnLocationSelector& spawnLocationSelector)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.MapIconTargetEntity>(entityManager, entity, local5) //(EntityManager entityManager, Entity entity, T& component)

		if (this.localPlayerExists != local6)

		    System.Boolean boolean2 = .TryGetSyncedEntity(local6) //(Entity& entity)

		    if (boolean2 != False)
		        Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
                    goto INSN_181A0276E
                endif
		    endif
            

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager2, local6, local5) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean3 == False)
                goto INSN_181A02711
            endif

		    INSN_181A02711:

		    if (boolean3 > True)
                goto INSN_181A02787
            endif

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    System.Boolean boolean4 = ProjectM.UI.MapMenuMapper.MapIconTargetIsInUserRespawnPointOwnerBuffer()

		    if (boolean4 == False)
                goto INSN_181A0276E
            endif

		    INSN_181A0276E:
		    return

		    INSN_181A02787:

		    if (entityManager3 != 3)
                goto INSN_181A0276E
            endif

		    Unity.Entities.EntityManager entityManager4 = .EntityManager
		    System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
		    ProjectM.SyncedServerDebugSettings serverDebugSettings = this.serverDebugSettings
		    System.Boolean allWaypointsUnlocked = this.serverDebugSettings.AllWaypointsUnlocked
		    System.Boolean _Initialized = this.serverDebugSettings._Initialized

		    System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		    if (isWaypointUnlocked == False)
                goto INSN_181A0276E
            endif
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.DeathMenuMapper/<>c__DisplayClass20_0& displayClass)
		this.<>4__this = constant1
		System.Boolean localPlayerExists = displayClass.localPlayerExists
		ProjectM.SyncedServerDebugSettings serverDebugSettings = displayClass.serverDebugSettings
		this.localPlayerExists = localPlayerExists
		Unity.Entities.Entity localPlayerEntity = displayClass.localPlayerEntity
		System.Boolean allWaypointsUnlocked = displayClass.serverDebugSettings.AllWaypointsUnlocked
		this.localPlayerEntity = localPlayerEntity
		Unity.Entities.Entity localUserEntity = displayClass.localUserEntity
		this.serverDebugSettings = serverDebugSettings
		this.localUserEntity = localUserEntity
		System.Boolean everyoneIsAdmin = displayClass.serverDebugSettings.EveryoneIsAdmin
		this.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		this.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = displayClass.serverDebugSettings._Initialized
		this.serverDebugSettings._Initialized = _Initialized
		System.Int32 spawnCount = displayClass.spawnCount
		this.spawnCount = spawnCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.DeathMenuMapper/<>c__DisplayClass20_0& displayClass)
		displayClass.<>4__this = constant1
		System.Boolean localPlayerExists = this.localPlayerExists
		ProjectM.SyncedServerDebugSettings serverDebugSettings = this.serverDebugSettings
		displayClass.localPlayerExists = localPlayerExists
		Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity
		System.Boolean allWaypointsUnlocked = this.serverDebugSettings.AllWaypointsUnlocked
		displayClass.localPlayerEntity = localPlayerEntity
		Unity.Entities.Entity localUserEntity = this.localUserEntity
		displayClass.serverDebugSettings = serverDebugSettings
		displayClass.localUserEntity = localUserEntity
		System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
		displayClass.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		displayClass.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		System.Boolean _Initialized = this.serverDebugSettings._Initialized
		displayClass.serverDebugSettings._Initialized = _Initialized
		System.Int32 spawnCount = this.spawnCount
		displayClass.spawnCount = spawnCount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.MapIconData> runtime_mapIconData = runtimes.runtime_mapIconData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    ProjectM.MapIconData mapIconData = .For(local5) //(Int32 i)

		    ProjectM.SpawnLocationSelector spawnLocationSelector = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.DeathMenuMapper componentSystem, ProjectM.UI.DeathMenuMapper/<>c__DisplayClass20_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DeathMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass20_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0 <>c__DisplayClass_HasSpawnPoints_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0>()
		return


