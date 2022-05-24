Type: OnDeathSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.SpawnBarrier existingSystem2 = world2.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem2

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant18

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant20

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor3 = SingletonAccessor`1.Create()
		this._BalanceSettings = constant22

		Unity.Entities.World world3 = base.World

		ProjectM.GameDataSystem existingSystem3 = world3.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem3
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._YieldXPOnDeathEntities = constant22
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._YieldEssenceOnDeathEntities = constant22
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._PlaySequenceOnDeathEntities = constant22
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._CreateDropTableItemsOnDeathEntities = constant22
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		this._DropInventoryOnDeathEntities = constant22
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 initialCapacity, Allocator allocator)
		ulong local25 = 0
		this._CastleWallsEntities = constant22
		System.Int32 4 = 4

		..ctor()
		this._CachedTeamsChecked = constant22

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		System.Int32 104 = 104

		.Clear()

		.Clear()

		.Clear()

		.Clear()

		.Clear()

		.Clear()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CastleWallsEntities = this._CastleWallsEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CachedTeamsChecked = this._CachedTeamsChecked

		ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local27 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant39 != 0)
            goto INSN_180CDB5CA
        endif

		.WriteToDisplayClass()

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)
            goto INSN_180CDB3C2
        endif

		ProjectM.ServerGameBalanceSettings singleton = .GetSingleton()
		System.Int64 local38 = 0x38000000
		local38 += constant49

		INSN_180CDB3C2:

		System.Int32 length = local5.Length

		System.Int32 length2 = local7.Length

		System.Int32 length3 = local8.Length

		if (length3 <= 0)
            goto INSN_180CDB4CD
        endif

		[instruction error - managed method being called is null]

		Unity.Entities.Entity scrollingCombatTextEventPrefab = .ScrollingCombatTextEventPrefab

		System.Int32 length4 = local6.Length

		if (length4 <= 0)
            goto INSN_180CDB464
        endif

		.YieldXPOnDeath()

		INSN_180CDB464:

		System.Int32 length5 = .Length

		if (length5 <= 0)
            goto INSN_180CDB4A0
        endif

		.YieldEssenceOnDeath()

		INSN_180CDB4A0:

		System.Int32 length6 = .Length

		if (length6 <= 0)
            goto INSN_180CDB4CD
        endif

		.PlaySequenceOnDeath()

		INSN_180CDB4CD:

		System.Int32 length7 = local9.Length

		if (length7 <= 0)
            goto INSN_180CDB500
        endif

		System.Boolean boolean2 = local9.HasSingleton()

		if (boolean2 == False)
            goto INSN_180CDB500
        endif

		.CreateDropTableItemsOnDeath()

		INSN_180CDB500:

		System.Int32 length8 = local10.Length

		if (length8 <= 0)
            goto INSN_180CDB522
        endif

		.DropInventoryOnDeath()

		INSN_180CDB522:

		System.Int32 length9 = .Length

		if (length9 <= 0)
            goto INSN_180CDB599
        endif

		System.Boolean boolean3 = .HasSingleton()

		if (boolean3 == False)
            goto INSN_180CDB599
        endif

		[instruction error - managed method being called is null]

		.AnnounceCastleBreaches()

		.SetCastleHeathSiege()

		INSN_180CDB599:
		return
		throw new System.NullReferenceException()

		INSN_180CDB5CA:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void SetCastleHeathSiege()
		ulong local1 = 0
		System.Int32 96 = 96
		ulong local3 = 0
		ulong local4 = 0

		T singleton = .GetSingleton()

		T singleton2 = .GetSingleton()
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CastleWallsEntities = this._CastleWallsEntities

		System.Int32 length = .Length

		if (length > 0)
		    System.Int64 local11 = 0x38000000

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager, item, local1) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeart>()

		            if (boolean3 != False)
		                local11 += constant31

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                this.SetComponentData<ProjectM.CastleBuilding.CastleHeart>()
		            endif
                    
		            local4 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void AnnounceCastleBreaches(ProjectM.TeamCheckerMain teamChecker, EntityCommandBufferSafe postUpdateCommandBuffer)
		ulong local3 = 0
		System.Int32 96 = 96

		T singleton = .GetSingleton()

		..ctor(3) //(Allocator allocator)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CastleWallsEntities = this._CastleWallsEntities
		ulong local9 = 0

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = this.HasComponent<ProjectM.Team>(item) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager2, item, local3) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean3 = this.HasComponent<ProjectM.CastleBuilding.CastleHeart>()

		            if (boolean3 == False)
                        goto INSN_180CD9A3A
                    endif
		            ulong local21 = 0

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            ProjectM.CastleBuilding.CastleHeart componentData = .GetComponentData<ProjectM.CastleBuilding.CastleHeart>(local21) //(Entity entity)

		            if (boolean3 <= False)

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		                if (boolean4 != False)
		                endif
                        

		                .Clear()
		                ulong local27 = 0

		                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                ProjectM.Team componentData2 = .GetComponentData<ProjectM.Team>(local27) //(Entity entity)
		                  = componentData2.

		                teamChecker.GetAlliedUsers(local27, local3) //(Team team, NativeList`1 output)
		                ulong local31 = 0

		                System.Int32 length2 = .Length

		                if (length2 <= 0)
                            goto INSN_180CD9A0C
                        endif

		                Unity.Entities.Entity item2 = .Item
		                ulong local34 = 0

		                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                ProjectM.Network.User componentData3 = this.GetComponentData<ProjectM.Network.User>(local34) //(Entity entity)
		                  = componentData3.
		                  = componentData3.
		                  = componentData3.

		                if (componentData3 == 0)
                            goto INSN_180CD99F1
                        endif

		                Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.CastleWallBreachedEvent>()

		                INSN_180CD99F1:
		                local31 += 1

		                System.Int32 length3 = .Length
		            endif
                    
		            local9 += 1

		            System.Int32 length4 = .Length
		        endif
                

		        .Dispose()

		        INSN_180CD9A3A:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void YieldXPOnDeath(EntityCommandBufferSafe spawnCommandBuffer, ProjectM.PrefabCollectionSystem prefabCollectionSystem)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local5 = 256
		ulong local6 = 0
		ulong local7 = 0
		System.Int64 local8 = 136
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0

		ProjectM.SyncedServerDebugSettings local12 = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean local13 = local12.AllWaypointsUnlocked
		System.Boolean local14 = local12.EveryoneIsAdmin
		System.Boolean local15 = local12._Initialized
		ulong local16 = 0

		Unity.Entities.World local17 = base.World

		ProjectM.CurveCollectionSystem local18 = local17.GetExistingSystem<ProjectM.CurveCollectionSystem>()
		ulong local19 = 0

		[instruction error - managed method being called is null]
		System.Int64 local21 = 1

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local22 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache local25 = local22.m_Cache
		System.Int64 local26 = 1

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> local27 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache local30 = local27.m_Cache

		System.Int32 local32 = .Length

		if (local9 < local32)

		    Unity.Entities.Entity local33 = .Item

		    ProjectM.Dead local34 = .GetComponent<ProjectM.Dead>()
		    Unity.Entities.Entity local35 = local34.Killer

		    System.Boolean local36 = base.HasComponent<ProjectM.ControlledBy>(local35) //(Entity entity)

		    if (local36 != False)

		        System.Boolean local37 = base.HasComponent<ProjectM.Team>(local35) //(Entity entity)

		        if (local37 != False)

		            ProjectM.YieldXPOnDeath local38 = base.GetComponent<ProjectM.YieldXPOnDeath>(local33) //(Entity entity)

		            ProjectM.UnitLevel local39 = base.GetComponent<ProjectM.UnitLevel>(local33) //(Entity entity)
		            System.Int32 local40 = local39.Level
		            System.Int64 local41 = 4
		            System.UInt32 local42 = local41 - 1

		            ..ctor()
		            ulong local43 = 0

		            ProjectM.TeamChecker local44 = ProjectM.TeamChecker.Create()
		            System.Int64 local45 = 2
		            System.Int32 local46 = local44._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void YieldEssenceOnDeath(EntityCommandBufferSafe spawnCommandBuffer, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.Entity sctPrefab, System.Single modifier)
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    ProjectM.Dead component = .GetComponent<ProjectM.Dead>()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.ControlledBy>()

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.Team>()

		        if (boolean2 != False)

		            ProjectM.YieldEssenceOnDeath component2 = .GetComponent<ProjectM.YieldEssenceOnDeath>()
		            ProjectM.PrefabGUID essenceItemType = component2.EssenceItemType

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            ProjectM.ControlledBy componentData = .GetComponentData<ProjectM.ControlledBy>()

		            Unity.Entities.EntityManager entityManager4 = base.EntityManager

		            Unity.Transforms.Translation componentData2 = this.GetComponentData<Unity.Transforms.Translation>()
		              = componentData2.

		            if (componentData > 0)

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                System.Boolean boolean3 = .HasComponent<ProjectM.Network.User>()

		                if (boolean3 != False)

		                    Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                    ProjectM.Network.User componentData3 = this.GetComponentData<ProjectM.Network.User>()

		                    Unity.Entities.EntityManager entityManager7 = base.EntityManager
		                    System.Int32 local36 = essenceItemType.GuidHash

		                    System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    Unity.Entities.Entity sCTCollection = essenceItemType.SCTCollection

		                    ProjectM.SCTTypeCollection componentData4 = essenceItemType.GetComponentData<ProjectM.SCTTypeCollection>()

		                    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                    Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		                    local6 += 1

		                    System.Int32 length2 = .Length
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void PlaySequenceOnDeath(EntityCommandBufferSafe spawnCommandBuffer)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ulong local3 = 0

		Unity.Entities.Entity networkedSequencePrefab = _PrefabCollectionSystem.NetworkedSequencePrefab
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.PlaySequenceOnDeath> buffer = this.GetBuffer<ProjectM.PlaySequenceOnDeath>()
		    ulong local12 = 0

		    System.Int32 length2 = .Length

		    if (length2 > 0)

		        ProjectM.PlaySequenceOnDeath item2 = .Item
		        ProjectM.SequenceGUID local17 = item2.SequenceGuid

		        Unity.Entities.Entity entity = local6.Instantiate(networkedSequencePrefab) //(Entity e)
		        ulong local20 = 0

		        local6.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        Unity.Transforms.Translation component = local6.GetComponent<Unity.Transforms.Translation>()
		          = component.

		        local6.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]

		        Unity.Transforms.Rotation component2 = local6.GetComponent<Unity.Transforms.Rotation>()

		        local6.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		        [instruction error - managed method being called is null]
		        entity += 1

		        System.Int32 length3 = .Length
		    endif
            
		    local6 += 1

		    System.Int32 length4 = .Length
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void CreateDropTableItemsOnDeath()
		ulong local3 = 0
		ulong local6 = 0

		T singleton = .GetSingleton()
		ulong local11 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		Unity.Entities.BufferFromEntity`1<ProjectM.ItemDataDropGroupBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.ItemDataDropGroupBuffer>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.DropTableDataBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.DropTableDataBuffer>()
		  = bufferFromEntity2.
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> ItemGroupHashLookupMap = _GameDataSystem.<ItemGroupHashLookupMap>k__BackingField
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> DropTableDataHashLookupMap = _GameDataSystem.<DropTableDataHashLookupMap>k__BackingField
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _CreateDropTableItemsOnDeathEntities = this._CreateDropTableItemsOnDeathEntities

		Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		Unity.Entities.BufferFromEntity`1<ProjectM.RelicDropped> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.RelicDropped>()
		  = bufferFromEntity3.

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local42 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>CreateDropTableItemsJob_DropOnDeath_profilerMarker = this.<>CreateDropTableItemsJob_DropOnDeath_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant51 != 0)
            goto INSN_180CD9E17
        endif

		.WriteToDisplayClass()
		return
		throw new System.NullReferenceException()

		INSN_180CD9E17:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void DropInventoryOnDeath()
		ulong local3 = 0
		ulong local6 = 0
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		[instruction error - managed method being called is null]

		Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.InventoryBuffer>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.InventoryOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AttachedBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.AttachedBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.ItemRepairBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.ItemRepairBuffer>()
		  = bufferFromEntity3.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TravelBuff> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TravelBuff>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.JumpFromCliffsTravelBuff> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.JumpFromCliffsTravelBuff>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Equipment>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantEquipment> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.ServantEquipment>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserOwner> componentDataFromEntity10 = .GetComponentDataFromEntity<ProjectM.UserOwner>()
		Unity.Entities.LookupCache m_Cache10 = componentDataFromEntity10.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CanFly> componentDataFromEntity11 = .GetComponentDataFromEntity<ProjectM.CanFly>()
		Unity.Entities.LookupCache m_Cache11 = componentDataFromEntity11.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FeedableInventory> componentDataFromEntity12 = .GetComponentDataFromEntity<ProjectM.FeedableInventory>()
		Unity.Entities.LookupCache m_Cache12 = componentDataFromEntity12.m_Cache
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity deathContainerPrefab = _PrefabCollectionSystem.DeathContainerPrefab

		T singleton = .GetSingleton()
		System.Int64 local76 = 0x38000000
		local76 += constant84
		local76 += constant87
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		if (constant90 != 1)

		    if (constant90 != 2)

		        Unity.Entities.Entity playerDeathContainerAnyonePrefab = _PrefabCollectionSystem2.PlayerDeathContainerAnyonePrefab
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem

		        Unity.Entities.Entity playerDeathContainerAnyonePrefab2 = _PrefabCollectionSystem3.PlayerDeathContainerAnyonePrefab
		    else

		        Unity.Entities.Entity playerDeathContainerOnlySelfPrefab = _PrefabCollectionSystem2.PlayerDeathContainerOnlySelfPrefab
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem4 = this._PrefabCollectionSystem
		    else

		        Unity.Entities.Entity playerDeathContainerClanMembersPrefab = _PrefabCollectionSystem2.PlayerDeathContainerClanMembersPrefab
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem5 = this._PrefabCollectionSystem
		    endif
            

		    Unity.Entities.Entity playerDeathContainerClanMembersPrefab2 = _PrefabCollectionSystem5.PlayerDeathContainerClanMembersPrefab
		endif
        
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem6 = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem6._PrefabGuidToEntityMap

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Shared.Durability> componentDataFromEntity13 = .GetComponentDataFromEntity<ProjectM.Shared.Durability>()
		Unity.Entities.LookupCache m_Cache13 = componentDataFromEntity13.m_Cache
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _DropInventoryOnDeathEntities = this._DropInventoryOnDeathEntities
		System.Int64 local104 = 2
		Unity.Entities.ComponentType[] local105 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathPvPTimer>()
		local105[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local105[1] = componentType2

		[instruction error - managed method being called is null]

		Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray = .ToComponentDataArray<ProjectM.Buff>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		ulong local119 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_180CDA63B
        endif
		 += 8

		INSN_180CDA63B:
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>DropInventoryJob_profilerMarker = this.<>DropInventoryJob_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunIJob<ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (local79 != 0)
            goto INSN_180CDA706
        endif

		.WriteToDisplayClass()
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant35
		this._Query = constant36
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant46 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant46' (constant value of type System.UInt16)}, local16, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobRunWithoutJobSystemDelegate..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate2
		System.Int32 constant56 = 1
		ulong local26 = 0
		ulong local27 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("CreateDropTableItemsJob_DropOnDeath", {'constant56' (constant value of type System.UInt16)}, local26, local27) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>CreateDropTableItemsJob_DropOnDeath_profilerMarker = intPtr2
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate()
		ulong local31 = 0

		jobRunWithoutJobSystemDelegate3..ctor(local31, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobRunWithoutJobSystemDelegate jobRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DropInventoryJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobRunWithoutJobSystemDelegate4
		System.Int32 constant66 = 1
		ulong local35 = 0
		ulong local36 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("DropInventoryJob", {'constant66' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>DropInventoryJob_profilerMarker = intPtr3
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local38 = new Unity.Entities.ComponentType[0]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RelicDropped>()
		local38[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_RelicDropped_26 = constant74
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DeathEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000157B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	static System.Void Initialize$<>c__DisplayClass_CreateDropTableItemsJob_DropOnDeath_RunWithoutJobSystem_00001583$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem
	static System.Void Initialize$<>c__DisplayClass_DropInventoryJob_RunWithoutJobSystem_00001589$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


