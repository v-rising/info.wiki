Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpawnCharacter& spawnData)
		ulong local3 = 0
		ulong local4 = 0

		if (spawnData.HasSpawned == local4)
		    Unity.Entities.Entity coffinEntity = spawnData.CoffinEntity
		    ulong local7 = 0
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean = .HasComponent(coffinEntity) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(coffinEntity) //(Entity entity)

		        if (boolean2 != False)

		            T item = .Item
		              = .
		        else

		            Unity.Entities.EntityManager entityManager = .EntityManager

		            System.Boolean boolean3 = .HasComponent<ProjectM.RespawnPointOwnerBuffer>()

		            if (boolean3 != False)
		                ulong local15 = 0

		                Unity.Entities.EntityManager entityManager2 = .EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer> buffer = .GetBuffer<ProjectM.RespawnPointOwnerBuffer>(local15) //(Entity entity)

		                System.Int32 length = .Length
		                System.Int32 spawnLocationIndex = spawnData.SpawnLocationIndex

		                System.Int32 length2 = .Length
		                if (spawnLocationIndex >= length2) spawnLocationIndex = length2

		                ProjectM.RespawnPointOwnerBuffer respawnPointOwnerBuffer = .ElementAt(spawnLocationIndex) //(Int32 index)
		                  = respawnPointOwnerBuffer.

		                System.Boolean boolean4 = .HasComponent(coffinEntity) //(Entity entity)

		                if (boolean4 != False)

		                    T item2 = .Item
		                      = .
		                else

		                    if (spawnData.UseCustomSpawnLocation == False)

		                        System.Int32 length3 = .Length

		                        if (length3 != 0)

		                            System.Int32 length4 = .Length
		                            Unity.Mathematics.Random random = this.random
		                            System.UInt32 local27 = random.state
		                            System.Int32 local28 = length4 * random
		                            this.random = local27

		                            System.Boolean boolean5 = .HasComponent()

		                            if (boolean5 != False)

		                                T item3 = .Item
		                                  = .
		                                  = .
		                                  = .
		                                  = .
		                                  = .
		                                  = .
		                                  = .

		                                if (item3 != 0)

		                                    System.Int32 value = .Value

		                                    System.Int32 length5 = .Length

		                                    if (value < length5)

		                                        System.Int32 value2 = .Value
		                                        local28 = value2
		                                    else
		                                    endif
                                            

		                                    ..ctor(local28) //(T value)

		                                    .set_Item()
		                                endif
                                        

		                                T item4 = .Item
		                                  = .
		                                  = .

		                                System.Boolean boolean6 = .HasComponent()

		                                if (boolean6 == False)
                                            goto INSN_181B0757B
                                        endif

		                                INSN_181B0757B:
		                            else
		                                  = spawnData.

		                                System.String string = System.String.Format()

		                                UnityEngine.Debug.LogWarning(string) //(Object message)
		                            endif
                                    
		                            System.Single single = spawnData.CustomSpawnLocation.z
		                        endif
                                
		                    endif
                            
		                endif
                        

		                System.Single height = ProjectM.Physics.Raycasting.GetHeight()

		                if (height <= -50)
                            goto INSN_181B076D6
                        endif

		                if (spawnData.FirstTimeSpawn != False)
                            goto INSN_181B076D6
                        endif

		                INSN_181B076D6:

		                ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		                System.Boolean boolean7 = .HasComponent(local7) //(Entity entity)

		                if (boolean7 == False)
                            goto INSN_181B07805
                        endif

		                if (this.isQuickStartup != False)
                            goto INSN_181B07805
                        endif

		                ProjectM.NetherSpawnPosition item5 = .Item
		                ProjectM.PrefabGUID local48 = item5.NetherSpawnCoffinPrefab

		                System.Boolean boolean8 = .TryGetValue()

		                if (boolean8 == False)
                            goto INSN_181B07805
                        endif

		                Unity.Entities.Entity entity = .Instantiate()

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                .SetComponent<ProjectM.Network.User>()

		                T item6 = .Item

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                .SetComponent<ProjectM.Network.User>()

		                INSN_181B07805:

		                System.Boolean boolean9 = .HasComponent()

		                if (boolean9 == False)
                            goto INSN_181B078D4
                        endif

		                T item7 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                INSN_181B078D4:
		                System.Object[] local59 = new System.Object[8]

		                [instruction error - managed method being called is null]

		                if (local59 == 0)
                            goto INSN_181B07943
                        endif

		                if (local59 == 0)
                            goto INSN_181B08292
                        endif

		                INSN_181B07943:
		                local59[0] = local59

		                [instruction error - managed method being called is null]

		                if (local62 == 0)
                            goto INSN_181B0799A
                        endif

		                if (local62 == 0)
                            goto INSN_181B082B2
                        endif

		                INSN_181B0799A:
		                local59[1] = local62

		                if (local63 == 0)
                            goto INSN_181B079ED
                        endif

		                if (local63 == 0)
                            goto INSN_181B082D2
                        endif

		                INSN_181B079ED:
		                local59[2] = local63

		                if (local63 == 0)
                            goto INSN_181B07A48
                        endif

		                if (local63 == 0)
                            goto INSN_181B082F2
                        endif

		                INSN_181B07A48:
		                local59[3] = local63

		                if (local64 == 0)
                            goto INSN_181B07A98
                        endif

		                if (local64 == 0)
                            goto INSN_181B08312
                        endif

		                INSN_181B07A98:
		                local59[4] = local64
		                  = spawnData.

		                if (local65 == 0)
                            goto INSN_181B07AE9
                        endif

		                if (local65 == 0)
                            goto INSN_181B08332
                        endif

		                INSN_181B07AE9:
		                local59[5] = local65

		                if (local66 == False)
                            goto INSN_181B07B3E
                        endif

		                if (local66 == False)
                            goto INSN_181B08352
                        endif

		                INSN_181B07B3E:
		                local59[6] = local66

		                if (local67 == 0)
                            goto INSN_181B07B8C
                        endif

		                if (local67 == 0)
                            goto INSN_181B08372
                        endif

		                INSN_181B07B8C:
		                local59[7] = local67

		                System.String string2 = System.String.Format("Spawned character at chunk '{0},{1}' for user {2} (Character: {3}) entity '{4},{5}' hasCastleSpawn: {6} netherSpawnPositionEntity: {7}", local59) //(String format, Object[] args)

		                UnityEngine.Debug.Log(string2) //(Object message)
		                Unity.Entities.Entity previousCharacter = spawnData.PreviousCharacter

		                if (spawnData.FirstTimeSpawn != False)
                            goto INSN_181B07DDB
                        endif
		                ulong local72 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (string2 != 0)
                            goto INSN_181B07DDB
                        endif

		                T item8 = .Item
		                  = .

		                [instruction error - managed method being called is null]

		                .SetComponent<ProjectM.Health>()

		                System.Boolean boolean10 = .HasComponent(previousCharacter) //(Entity entity)

		                if (boolean10 == False)
                            goto INSN_181B07CD6
                        endif

		                .RemoveComponent<ProjectM.Dead>(previousCharacter) //(Entity e)

		                INSN_181B07CD6:

		                Unity.Entities.Entity entity2 = .CreateEntity()

		                .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		                .AddComponent<ProjectM.SpawnCharacter>()

		                System.Boolean boolean11 = .HasComponent(previousCharacter) //(Entity entity)

		                if (boolean11 == False)
                            goto INSN_181B07D8D
                        endif

		                T item9 = .Item
		                  = .
		                  = .

		                .set_Item(previousCharacter, previousCharacter) //(Entity entity, T value)

		                INSN_181B07D8D:

		                System.Boolean boolean12 = .HasComponent(previousCharacter) //(Entity entity)

		                if (boolean12 == False)
                            goto INSN_181B07F46
                        endif

		                T item10 = .Item

		                INSN_181B07DDB:
		                Unity.Entities.Entity characterPrefab = spawnData.CharacterPrefab

		                Unity.Entities.Entity entity3 = .Instantiate(characterPrefab) //(Entity e)

		                T item11 = .Item
		                ulong local91 = 0
		                  = .

		                .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		                .SetComponent<ProjectM.PlayerCharacter>(entity3, local91) //(Entity e, T component)

		                .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		                .SetComponent<ProjectM.PlayerCharacter>()
		                Unity.Entities.Entity characterPrefab2 = spawnData.CharacterPrefab

		                System.Boolean boolean13 = .HasComponent(characterPrefab2) //(Entity entity)

		                if (boolean13 == False)
                            goto INSN_181B07F46
                        endif

		                [instruction error - managed method being called is null]
		                ulong local97 = 0
		                  = boolean13.

		                .AssertEntitySpawnedWithinECB(entity3) //(Entity entity)

		                .SetComponent<ProjectM.PlayerCharacter>(entity3, local97) //(Entity e, T component)

		                INSN_181B07F46:

		                .SetComponent<Unity.Transforms.Translation>()

		                .SetComponent<ProjectM.LastTranslation>(entity3, local7) //(Entity e, T component)

		                T item12 = .Item
		                  = .

		                .SetComponent<ProjectM.Height>()

		                .AddComponent<ProjectM.SpawnCharacter>()

		                System.Boolean boolean14 = .HasComponent()

		                if (boolean14 == False)
                            goto INSN_181B0821E
                        endif

		                T item13 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                [instruction error - managed method being called is null]
		                  = .

		                .SetComponent<ProjectM.Network.User>()

		                [instruction error - managed method being called is null]
		                  = .

		                INSN_181B0821E:
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.SpawnCharacterSystem/<>c__DisplayClass13_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> netherSpawnPositions = displayClass.netherSpawnPositions
		Unity.Mathematics.Random random = displayClass.random
		Unity.Physics.Broadphase broadphase = displayClass.collisionWorld.Broadphase
		this.random = random
		this.netherSpawnPositions = netherSpawnPositions
		Unity.Physics.CollisionWorld collisionWorld = displayClass.collisionWorld
		this.collisionWorld = collisionWorld
		  = displayClass.
		this.collisionWorld.Broadphase = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		  = displayClass.
		this. = collisionWorld
		  = displayClass.
		this. = broadphase
		this. = collisionWorld
		  = displayClass.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant2
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant2
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant2
		  = random.
		System.Boolean isQuickStartup = displayClass.isQuickStartup
		il2cppMethodInfo. = collisionWorld
		this.isQuickStartup = isQuickStartup
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		System.Int32 serverFrame = displayClass.serverFrame
		this.serverFrame = serverFrame
		System.Double serverTime = displayClass.serverTime
		this.prefabMap = prefabMap
		this.serverTime = serverTime
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		il2cppMethodInfo. = constant2
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.SpawnCharacterSystem/<>c__DisplayClass13_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> netherSpawnPositions = this.netherSpawnPositions
		Unity.Mathematics.Random random = this.random
		Unity.Physics.Broadphase broadphase = this.collisionWorld.Broadphase
		displayClass.random = random
		displayClass.netherSpawnPositions = netherSpawnPositions
		Unity.Physics.CollisionWorld collisionWorld = this.collisionWorld
		displayClass.collisionWorld = collisionWorld
		  = this.
		displayClass.collisionWorld.Broadphase = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		  = this.
		displayClass. = collisionWorld
		  = this.
		displayClass. = broadphase
		displayClass. = collisionWorld
		  = this.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant2
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant2
		  = random.
		il2cppMethodInfo. = collisionWorld
		  = random.
		il2cppMethodInfo. = constant2
		  = random.
		System.Boolean isQuickStartup = this.isQuickStartup
		il2cppMethodInfo. = collisionWorld
		displayClass.isQuickStartup = isQuickStartup
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		System.Int32 serverFrame = this.serverFrame
		displayClass.serverFrame = serverFrame
		System.Double serverTime = this.serverTime
		displayClass.prefabMap = prefabMap
		displayClass.serverTime = serverTime
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		il2cppMethodInfo. = constant2
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpawnCharacter spawnCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.SpawnCharacterSystem componentSystem, ProjectM.Gameplay.Systems.SpawnCharacterSystem/<>c__DisplayClass13_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnCharacterSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant21
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.NetherSpawnPosition> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.NetherSpawnPosition>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_NetherSpawnPosition_1 = constant24
		this._ComponentDataFromEntity_NetherSpawnPosition_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_User_2 = constant28
		this._ComponentDataFromEntity_User_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Rotation_3 = constant32
		this._ComponentDataFromEntity_Rotation_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Team_4 = constant36
		this._ComponentDataFromEntity_Team_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_5 = constant40
		this._ComponentDataFromEntity_PlayerCharacter_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Health_6 = constant44
		this._ComponentDataFromEntity_Health_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_Dead_7 = constant47
		this._ComponentDataFromEntity_Dead_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RespawnCharacter> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.RespawnCharacter>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_RespawnCharacter_8 = constant48
		this._ComponentDataFromEntity_RespawnCharacter_8.m_Cache = m_Cache9

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Height> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.Height>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache
		this._ComponentDataFromEntity_Height_9 = constant53
		this._ComponentDataFromEntity_Height_9.m_Cache = m_Cache10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.SpawnCharacterSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


