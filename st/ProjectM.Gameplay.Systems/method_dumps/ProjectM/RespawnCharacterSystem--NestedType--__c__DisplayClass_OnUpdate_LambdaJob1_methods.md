Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.RespawnCharacter& respawnCharacter, ProjectM.Dead& dead)
		ulong local4 = 0
		ulong local5 = 0

		if (respawnCharacter.IsRespawning == local4)

		    if (respawnCharacter.IsReadyToRespawn != local4)
                goto INSN_1806491D8
            endif

		    if (local4 != 0)
		        ProjectM.RespawnCharacterSystem <>4__this = this.<>4__this
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this._PrefabCollectionSystem
		        ProjectM.PrefabGUID vampirePvPRespawnBuffPrefabGUID = _PrefabCollectionSystem.VampirePvPRespawnBuffPrefabGUID
		        Unity.Entities.EntityManager entityManager = this.entityManager

		        System.Boolean boolean = ProjectM.BuffUtility.TryGetBuff(entityManager, entity, vampirePvPRespawnBuffPrefabGUID, local5) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid, Entity& buff)

		        if (boolean != False)
		            Unity.Entities.EntityManager entityManager2 = this.entityManager

		            System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.DeathPvPTimer>(entityManager2, local5, local5) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean2 != False)
		                Unity.Entities.EntityManager entityManager3 = this.entityManager

		                System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Buff>(entityManager3, local5, local5) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean3 != False)
		                    ProjectM.RespawnCharacterSystem <>4__this2 = this.<>4__this
		                    SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> _ServerSettings = <>4__this2._ServerSettings

		                    ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = ProjectM.ServerGameBalanceSettings.Get()
		                    System.Int64 local24 = 0x38000000
		                    local24 += TryGetComponentData
		                      = local5 * .

		                    if (serverGameBalanceSettings > 1)

		                        if (serverGameBalanceSettings > 1)
		                            local24 += TryGetComponentData
		                              =  * .

		                            while (TryGetComponentData == 0)
		                            endwhile
                                    
		                            goto INSN_180648FB0
                                    
		                        endif
                                

		                        while (TryGetComponentData > 0)
		                            ProjectM.PrefabGUID fadeToBlackPrefabGuid = this.fadeToBlackPrefabGuid

		                            Unity.Entities.Entity item = .Item

		                            System.Boolean boolean4 = .HasComponent<ProjectM.FadeToBlack_Manual>()

		                            if (boolean4 != False)
                                        goto INSN_180649128
                                    endif

		                            Unity.Entities.Entity entity = .Instantiate(item) //(Entity e)

		                            ProjectM.ControlledBy item2 = .Item

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            .SetComponent<ProjectM.RespawnCharacter>()

		                            System.Boolean boolean5 = .HasComponent(item) //(Entity entity)

		                            if (boolean5 == False)
                                        goto INSN_180649122
                                    endif

		                            T item3 = .Item

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            .SetComponent<ProjectM.RespawnCharacter>()

		                            INSN_180649122:

		                            INSN_180649128:

		                            T item4 = .Item

		                            .SetComponent<ProjectM.FadeToBlack_Manual>()

		                            .SetComponent<ProjectM.RespawnCharacter>()
		                        endif
                                
		                    endif
                            
		                    return

		                    INSN_1806491D8:

		                    System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		                    if (boolean6 == False)
                                goto INSN_1806491A1
                            endif

		                    System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		                    if (boolean7 == False)
                                goto INSN_1806491A1
                            endif

		                    ProjectM.ControlledBy item5 = .Item

		                    T item6 = .Item

		                    System.Boolean boolean8 = .HasComponent()

		                    if (boolean8 == False)
                                goto INSN_1806491A1
                            endif
		                    ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		                    ProjectM.PrefabGUID characterPrefabGuid = this.characterPrefabGuid
		                    System.Nullable`1<Unity.Mathematics.float3> customSpawnLocation = this.customSpawnLocation

		                    Unity.Entities.Entity entity2 = serverBootstrapSystem.RespawnCharacter()

		                    .SetComponent<ProjectM.RespawnCharacter>()
		                    respawnCharacter.IsRespawning = True
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.RespawnCharacterSystem/<>c__DisplayClass7_0& displayClass)
		System.Double worldElapsedTime = displayClass.worldElapsedTime
		this.worldElapsedTime = worldElapsedTime
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = displayClass.serverBootstrapSystem
		this.serverBootstrapSystem = serverBootstrapSystem
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.spawnCommandBuffer = spawnCommandBuffer
		this.entityManager = entityManager
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		ProjectM.PrefabGUID characterPrefabGuid = displayClass.characterPrefabGuid
		this.characterPrefabGuid = characterPrefabGuid
		this.prefabLookupMap = prefabLookupMap
		this.<>4__this = constant3
		System.Nullable`1<Unity.Mathematics.float3> customSpawnLocation = displayClass.customSpawnLocation
		this.customSpawnLocation = customSpawnLocation
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		ProjectM.PrefabGUID fadeToBlackPrefabGuid = displayClass.fadeToBlackPrefabGuid
		this.fadeToBlackPrefabGuid = fadeToBlackPrefabGuid
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.RespawnCharacterSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.worldElapsedTime = constant1
		ProjectM.ServerBootstrapSystem serverBootstrapSystem = this.serverBootstrapSystem
		displayClass.serverBootstrapSystem = serverBootstrapSystem
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		Unity.Entities.EntityManager entityManager = this.entityManager
		ProjectM.RespawnCharacterSystem <>4__this = this.<>4__this
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		displayClass.entityManager = entityManager
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		ProjectM.PrefabGUID characterPrefabGuid = this.characterPrefabGuid
		displayClass.characterPrefabGuid = characterPrefabGuid
		displayClass.prefabLookupMap = prefabLookupMap
		displayClass.<>4__this = <>4__this
		System.Nullable`1<Unity.Mathematics.float3> customSpawnLocation = this.customSpawnLocation
		displayClass.customSpawnLocation = customSpawnLocation
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		ProjectM.PrefabGUID fadeToBlackPrefabGuid = this.fadeToBlackPrefabGuid
		displayClass.fadeToBlackPrefabGuid = fadeToBlackPrefabGuid
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.RespawnCharacter respawnCharacter = .For(local5) //(Int32 i)

		    ProjectM.Dead dead = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.RespawnCharacterSystem componentSystem, ProjectM.RespawnCharacterSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(RespawnCharacterSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_ControlledBy_0 = constant15
		this._ComponentDataFromEntity_ControlledBy_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Team_1 = constant19
		this._ComponentDataFromEntity_Team_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_User_2 = constant23
		this._ComponentDataFromEntity_User_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FadeToBlack_Manual> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.FadeToBlack_Manual>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_FadeToBlack_Manual_3 = constant25
		this._ComponentDataFromEntity_FadeToBlack_Manual_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.RespawnCharacterSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


