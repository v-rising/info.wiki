Type: UnlockResearchSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockResearchSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem existingSystem = world.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.PrefabCollectionSystem existingSystem3 = world3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.ProgressionDependencySystem existingSystem4 = world4.GetExistingSystem<ProjectM.ProgressionDependencySystem>()
		this._ProgressionDependencySystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.SpawnBarrier existingSystem5 = world5.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._InitializeSystem = existingSystem5
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.UnlockResearchEvent>()
		local16[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local16[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant35

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockResearchSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ProjectM.SpawnBarrier _InitializeSystem = this._InitializeSystem

		[instruction error - managed method being called is null]
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.UnlockResearchEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.UnlockResearchEvent>()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		while (local2 < )
		    local2 += local2
		    System.Int32 0 = 0

		    this.HandleEvent()
		    local2 += 1
		endwhile
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		local2 += 1
		throw new System.MissingMethodException()

		if (constant38 != 0)
            goto INSN_181DCA8F0
        endif

		if (local2 == 0)
            goto INSN_181DCA8B5
        endif
		System.Int32 -1 = 4294967295

		if ( != 178)
            goto INSN_181DCA8B5
        endif

		INSN_181DCA8B5:
		throw new System.MissingMethodException()

		if (constant45 != 0)
            goto INSN_181DCA8FB
        endif
		return

		INSN_181DCA8F0:

		INSN_181DCA8FB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockResearchSystem
	System.Void HandleEvent(ProjectM.Network.UnlockResearchEvent unlockResearchEvent, ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, EntityCommandBufferSafe commandBuffer)
		ulong local6 = 0

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings2 = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		System.Boolean boolean = networkIdToEntityMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.ProgressionMapper>()

		    if (boolean2 != False)
		        ulong local18 = 0

		        System.Boolean boolean3 = entityManager.TryGetSyncedEntity()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager2, local6, local18) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory()

		                if (isInteractingWithInventory != False)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		                    ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		                    ProjectM.PrefabGUID researchGUID = unlockResearchEvent.ResearchGUID

		                    System.Boolean boolean5 = ProjectM.ProgressionUtility.HasUnlockedProgression(entityManager4, _GameDataSystem, local6, researchGUID) //(EntityManager entityManager, GameDataSystem gameDataSystem, Entity progressionEntity, PrefabGUID progression)
		                    ulong local34 = 0
		                    ulong local35 = 0

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.ResearchBuffer> buffer = .GetBuffer<ProjectM.ResearchBuffer>()

		                    System.Int32 length = .Length

		                    if (length > 0)
		                        ProjectM.PrefabGUID researchGUID2 = unlockResearchEvent.ResearchGUID

		                        ProjectM.ResearchBuffer item = .Item
		                        System.Int32 local43 = researchGUID2.GuidHash
		                        ProjectM.PrefabGUID local44 = item.ResearchGuid

		                        [instruction error - managed method being called is null]

		                        if (item == 0)
		                            local34 += 1

		                            System.Int32 length2 = local44.Length
		                        else
		                        endif
                                
		                    endif
                            

		                    if (local35 != local34)
                                goto INSN_181DCA27C
                            endif
		                    ProjectM.PrefabGUID researchGUID3 = unlockResearchEvent.ResearchGUID

		                    Unity.Entities.Entity item2 = .Item

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.TechItemRequirementBuffer> buffer2 = .GetBuffer<ProjectM.TechItemRequirementBuffer>()

		                    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()

		                    if (local34 != 0)
                                goto INSN_181DC9FD6
                            endif

		                    if (constant58 <= 0)
                                goto INSN_181DC9FC7
                            endif
		                    ulong local55 = 0

		                    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                    System.Boolean boolean6 = ProjectM.InventoryUtilities.HasItemInInventory2()

		                    if (boolean6 == False)
                                goto INSN_181DCA25C
                            endif
		                    local34 += 1
		                    ulong local60 = 0

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		                    if ( <= local60)
                                goto INSN_181DC9FA4
                            endif

		                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                    ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		                    INSN_181DC9FA4:

		                    if ( != local60)
                                goto INSN_181DC9F20
                            endif

		                    INSN_181DC9FC7:

		                    INSN_181DC9FD6:

		                    if (local35 != 0)
                                goto INSN_181DCA25C
                            endif

		                    Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                    Unity.Entities.DynamicBuffer`1<ProjectM.ResearchBuffer> buffer3 = .GetBuffer<ProjectM.ResearchBuffer>()
		                    ulong local72 = 0

		                    System.Int32 length3 = .Length

		                    if (length3 <= 0)
                                goto INSN_181DCA09D
                            endif
		                      = .

		                    ProjectM.ResearchBuffer item3 = .Item
		                    ulong local75 = 0
		                    ProjectM.PrefabGUID local76 = item3.ResearchGuid

		                    [instruction error - managed method being called is null]

		                    if (item3 != 0)
                                goto INSN_181DCA081
                            endif
		                    local72 += 1

		                    System.Int32 length4 = local76.Length

		                    INSN_181DCA081:

		                    local76.set_Item(local72, local75) //(Int32 index, T value)

		                    INSN_181DCA09D:

		                    if (local60 != 0)
                                goto INSN_181DCA25C
                            endif

		                    ProjectM.ProgressionUtility/UpdateUnlockedJobData updateUnlockedJobData = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		                    System.Int64 local81 = 5
		                    Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap = updateUnlockedJobData.ProgressionDependencyMap
		                    local76. = constant78
		                    local76. = progressionDependencyMap
		                    local76. = constant78
		                    local76. = progressionDependencyMap
		                    local76. = constant78
		                    local76. = progressionDependencyMap
		                    local76. = constant78
		                    local76. = progressionDependencyMap

		                    if (local60 != 0)
                                goto INSN_181DCA0D0
                            endif
		                    local76.GuidHash = constant78
		                    local76. = progressionDependencyMap
		                    local76. = constant78

		                    Unity.Entities.EntityManager entityManager11 = base.EntityManager
		                      = local81.
		                    this. = constant81
		                      = local81.
		                    this. = progressionDependencyMap
		                      = local81.
		                    this. = constant81
		                      = local81.
		                    this. = progressionDependencyMap
		                      = local81.
		                    this. = constant81
		                      = local81.
		                    this. = progressionDependencyMap
		                      = local81.
		                    this. = constant81
		                    this. = progressionDependencyMap

		                    if (local60 != 0)
                                goto INSN_181DCA180
                            endif
		                      = .
		                      = local81.
		                    this. = constant82
		                      = local81.
		                    this.m_StatePtr = progressionDependencyMap
		                    this._GameDataSystem = constant82

		                    ProjectM.UnlockResearchSystem.UnlockProgression()

		                    this.PlayUnlockedSequence()

		                    INSN_181DCA25C:
		                endif
                        
		                return

		                INSN_181DCA27C:

		                ProjectM.ProgressionUtility/UpdateUnlockedJobData updateUnlockedJobData2 = ProjectM.ProgressionUtility/UpdateUnlockedJobData.Create()
		                System.Int64 local93 = 5
		                Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> progressionDependencyMap2 = updateUnlockedJobData2.ProgressionDependencyMap
		                networkIdToEntityMap. = constant88
		                networkIdToEntityMap. = progressionDependencyMap2
		                networkIdToEntityMap. = constant88
		                networkIdToEntityMap. = progressionDependencyMap2
		                networkIdToEntityMap. = constant88
		                networkIdToEntityMap. = progressionDependencyMap2
		                networkIdToEntityMap. = constant88
		                networkIdToEntityMap. = progressionDependencyMap2

		                if (local60 != 0)
                            goto INSN_181DCA2B0
                        endif
		                networkIdToEntityMap.m_HashMapData = constant88
		                networkIdToEntityMap. = progressionDependencyMap2
		                networkIdToEntityMap. = constant88

		                Unity.Entities.EntityManager entityManager12 = base.EntityManager
		                  = local93.
		                this. = constant92
		                  = local93.
		                this. = progressionDependencyMap2
		                  = local93.
		                this. = constant92
		                  = local93.
		                this. = progressionDependencyMap2
		                  = local93.
		                this. = constant92
		                  = local93.
		                this. = progressionDependencyMap2
		                  = local93.
		                this. = constant92
		                this. = progressionDependencyMap2

		                if (local60 != 0)
                            goto INSN_181DCA360
                        endif
		                  = local93.
		                this. = constant93
		                  = local93.
		                this.m_StatePtr = progressionDependencyMap2
		                this._GameDataSystem = constant93

		                ProjectM.UnlockResearchSystem.UnlockProgression()
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockResearchSystem
	System.Void PlayUnlockedSequence(EntityCommandBufferSafe commandBuffer, ProjectM.Network.FromCharacter fromCharacter, Unity.Entities.Entity targetResearchStation)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem.NetworkedSequencePrefab

		Unity.Entities.Entity entity = commandBuffer.Instantiate(networkedSequencePrefab) //(Entity e)
		ulong local9 = 0

		[instruction error - managed method being called is null]
		ulong local11 = 0
		  = local9.

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.ResearchStation componentData = this.GetComponentData<ProjectM.ResearchStation>(local11) //(Entity entity)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local16 = 0

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Translation componentData2 = this.GetComponentData<Unity.Transforms.Translation>(local16) //(Entity entity)
		  = componentData2.

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		ulong local20 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Transforms.Rotation componentData3 = this.GetComponentData<Unity.Transforms.Rotation>(local20) //(Entity entity)

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockResearchSystem
	static System.Void UnlockProgression(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.ProgressionUtility/UpdateUnlockedJobData progressionJobData, ProjectM.PrefabGUID researchGuid, Unity.Entities.Entity user, EntityCommandBufferSafe commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping, Unity.Entities.Entity progressionEntity, System.Boolean logOnDuplicate)
		System.Int32 local9 = researchGuid.GuidHash
		ulong local10 = 0
		ulong local11 = 0

		System.Boolean boolean = ProjectM.ProgressionUtility.HasUnlockedProgression()

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedProgressionElement> buffer = .GetBuffer<ProjectM.UnlockedProgressionElement>()

		    System.Int32 int32 = .Add(local9) //(T elem)

		    ProjectM.Network.User componentData = .GetComponentData<ProjectM.Network.User>()
		      = componentData.
		      = componentData.

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnlockProgressionServerEvent>()

		    ProjectM.ProgressionUtility.UpdateUnlockedBuffers()

		    System.Boolean boolean2 = .TryGetValue(local9, local11) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_181DCAF65
            endif

		    Unity.Entities.Entity entity2 = local11.CreateEntity()

		    local11.AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		    [instruction error - managed method being called is null]
		else

		    System.String string = System.String.Format("User: {0}:{1} tried to unlock research: {2} although it was already unlocked!", boolean, boolean, boolean) //(String format, Object arg0, Object arg1, Object arg2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockResearchSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnlockResearchSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


