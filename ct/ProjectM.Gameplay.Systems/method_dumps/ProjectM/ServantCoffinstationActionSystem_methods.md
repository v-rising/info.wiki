Type: ServantCoffinstationActionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.GameDataSystem existingSystem2 = world2.GetExistingSystem<ProjectM.GameDataSystem>()
		this._GameDataSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Network.NetworkIdSystem existingSystem3 = world3.GetExistingSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = existingSystem3

		Unity.Entities.World world4 = base.World

		ProjectM.PrefabCollectionSystem existingSystem4 = world4.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem4

		Unity.Entities.World world5 = base.World

		ProjectM.CurveCollectionSystem orCreateSystem = world5.GetOrCreateSystem<ProjectM.CurveCollectionSystem>()
		this._CurveCollection = orCreateSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServantPerkCollectionAccessor = constant30

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._ServerTimeAccessor = constant34
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.ServantCoffinActionEvent>()
		local22[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local22[1] = componentType2

		[instruction error - managed method being called is null]
		this._EventQuery = constant43

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 112 = 112

		base.CompleteDependency()

		System.Boolean boolean = .HasSingleton()

		if (boolean != False)

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 != False)

		        T singleton = .GetSingleton()
		        ProjectM.Network.NetworkIdSystem _NetworkIdSystem = this._NetworkIdSystem

		        Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdMapAsync = .GetNetworkIdMapAsync()

		        .Complete()

		        ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		        System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		        System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		        System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		        ulong local20 = 0
		        System.Int32 32 = 32
		        System.Int32 3 = 3

		        ..ctor(32, 3) //(Int32 capacity, Allocator allocator)

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		        System.Int32 112 = 112

		        .ScheduleTimeInitialize()

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        ulong local27 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		        System.Int64 local33 = 1
		        ulong local34 = 0

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant52 != 0)
                    goto INSN_18249B085
                endif

		        if (local33 == 0)
                    goto INSN_18249ADAE
                endif
		        System.UInt32 local36 = local33 - 1

		        INSN_18249ADAE:

		        [instruction error - managed method being called is null]
		        ulong local38 = 0

		        [instruction error - managed method being called is null]
		        System.Int64 local39 = 4

		        ..ctor(local39, local38) //(Int32 initialCapacity, Allocator allocator)

		        ProjectM.TeamCheckerMain teamCheckerMain = ProjectM.TeamCheckerMain.Create()
		        Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamCheckerMain._TeamsChecked

		        Unity.Collections.NativeArray`1<ProjectM.Network.ServantCoffinActionEvent> nativeArray = .ToComponentDataArray<ProjectM.Network.ServantCoffinActionEvent>()

		        Unity.Collections.NativeArray`1<ProjectM.Network.FromCharacter> nativeArray2 = .ToComponentDataArray<ProjectM.Network.FromCharacter>()

		        while (local34 < )
		            local34 += local34
		            System.Int32 0 = 0

		            .HandleEvent()
		            local34 += 1
		        endwhile
                

		        Unity.Entities.EntityManager entityManager = .EntityManager

		        .DestroyEntity(local20) //(EntityQuery entityQuery)

		        .Dispose()
		        local36 += 1
		        throw new System.MissingMethodException()

		        if (constant83 != 0)
                    goto INSN_18249B090
                endif

		        if (local36 == 0)
                    goto INSN_18249B001
                endif
		        System.UInt32 local60 = local36 - 1

		        if ( != 605)
                    goto INSN_18249B001
                endif

		        INSN_18249B001:
		        throw new System.MissingMethodException()

		        if (constant89 != 0)
                    goto INSN_18249B09B
                endif

		        if (local36 == 0)
                    goto INSN_18249B03B
                endif
		        System.UInt32 local62 = local36 - 1

		        if ( != 605)
                    goto INSN_18249B03B
                endif

		        INSN_18249B03B:

		        .Dispose()

		        if (constant95 != 0)
                    goto INSN_18249B0A6
                endif
		    endif
            
		    return

		    INSN_18249B085:

		    INSN_18249B090:

		    INSN_18249B09B:

		    INSN_18249B0A6:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void HandleEvent(ProjectM.Network.ServantCoffinActionEvent actionEvent, ProjectM.Network.FromCharacter fromCharacter, Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> ownerToConvertionTargetMap, EntityCommandBufferSafe commandBuffer, ProjectM.TeamCheckerMain& teamChecker, System.Boolean buildingTerritoryDisabled, System.Double serverTime)
		ulong local9 = 0
		System.Int32 120 = 120
		ProjectM.Network.ServantCoffinAction action = actionEvent.Action

		System.Boolean boolean = networkIdToEntityMap.TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = ProjectM.ClientEventValidation.CouldReasonablyInteractWith()

		    if (boolean2 != False)
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager2, local9, local17) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean3 != False)

		            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		            ulong local23 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (syncedEntityOrNull == 0)
		                ulong local25 = 0

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                ProjectM.Pylonstation componentData = this.GetComponentData<ProjectM.Pylonstation>(local25) //(Entity entity)
		                ulong local28 = 0

		                [instruction error - managed method being called is null]
		                ProjectM.PrefabGUID local30 = componentData.CurrentRecipeGuid

		                [instruction error - managed method being called is null]

		                if (componentData != 0)

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantCoffinstation>()

		                    if (boolean4 != False)
		                        ProjectM.Network.ServantCoffinAction action2 = actionEvent.Action

		                        if (action2 <= 6)
		                            entityManager4 += constant30

		                            this.Insert()

		                            this.WakeUp()

		                            this.Terminate()

		                            this.Revive()

		                            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                            this.SetComponentData<ProjectM.ServantCoffinstation>()
		                            ulong local41 = 0

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            if (entityManager5 == 0)
		                                ulong local43 = 0

		                                Unity.Entities.EntityManager entityManager6 = base.EntityManager

		                                Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local43) //(Entity entity)
		                                  = componentData2.

		                                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                                System.Boolean boolean5 = this.AddComponentData<ProjectM.ServantSpawnHandler>(local9, local9) //(Entity entity, T componentData)

		                                Unity.Entities.EntityManager entityManager8 = base.EntityManager
		                                ulong local51 = 0

		                                System.Boolean boolean6 = this.AddComponentData<ProjectM.NewUnitTag>()

		                                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                                this.SetComponentData<Unity.Transforms.Translation>()

		                                Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                                System.Boolean boolean7 = this.HasComponent<ProjectM.LastTranslation>(local9) //(Entity entity)

		                                if (boolean7 != False)

		                                    Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                                    this.SetComponentData<ProjectM.LastTranslation>()
		                                endif
                                        
		                            endif
                                    
		                            return
		                            networkIdToEntityMap += local9
		                             += actionEvent



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void Insert(ProjectM.ServantCoffinstation& station, ProjectM.Network.FromCharacter& fromCharacter, Unity.Entities.Entity targetWorkstation, EntityCommandBufferSafe commandBuffer, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> ownerToConvertionTargetMap)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0
		System.Int32 96 = 96
		ulong local9 = 0

		if (constant26 == local9)
		    Unity.Entities.Entity character = fromCharacter.Character

		    System.Boolean boolean = .TryGetValue(character, local6) //(TKey key, TValue& item)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        ProjectM.ServantConvertable componentData = .GetComponentData<ProjectM.ServantConvertable>(local6) //(Entity entity)
		        ProjectM.PrefabGUID local15 = componentData.ConvertToUnit

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.BloodConsumeSource componentData2 = .GetComponentData<ProjectM.BloodConsumeSource>()
		        System.Boolean canBeConsumed = componentData2.CanBeConsumed

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.PrefabGUID componentData3 = .GetComponentData<ProjectM.PrefabGUID>(local6) //(Entity entity)
		        station.ConvertFromUnit = componentData3
		        station.ConvertToUnit = local15
		        station.BloodQuality = constant36

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Hybrid.HybridModelSeed>(entityManager4, local6, local6) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean2 != False)
		            station.ServantSeed = local6
		        endif
                

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager
		        Unity.Entities.Entity character2 = fromCharacter.Character

		        System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventory(entityManager5, character2, local7) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		        if (boolean3 == False)
                    goto INSN_18249A447
                endif
		        ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		        ProjectM.PrefabGUID convertToUnit = station.ConvertToUnit

		        System.Boolean boolean4 = .TryGetValue(convertToUnit, local6) //(TKey key, TValue& item)

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        System.Boolean boolean5 = .HasComponent<ProjectM.ServantConvertRequirement>(local6) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_18249A447
                endif

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> buffer = .GetBuffer<ProjectM.ServantConvertRequirement>()

		        ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		        System.Boolean allWaypointsUnlocked = syncedServerDebugSettings.AllWaypointsUnlocked
		        System.Boolean everyoneIsAdmin = syncedServerDebugSettings.EveryoneIsAdmin
		        System.Boolean _Initialized = syncedServerDebugSettings._Initialized

		        if (_Initialized != False)
                    goto INSN_18249A1B8
                endif

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_18249A0D7
                endif

		        ProjectM.ServantConvertRequirement item = .Item

		        ProjectM.ServantConvertRequirement item2 = .Item
		        ProjectM.PrefabGUID local50 = item2.Item
		        ProjectM.PrefabGUID local51 = item.Item

		        System.Boolean boolean6 = ProjectM.InventoryUtilities.HasItemInInventory()
		        local6 += 1

		        System.Int32 length2 = .Length

		        if (local6 == 0)
                    goto INSN_18249A447
                endif

		        INSN_18249A0D7:

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_18249A1B8
                endif

		        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		        ProjectM.ServantConvertRequirement item3 = .Item

		        ProjectM.ServantConvertRequirement item4 = .Item
		        ProjectM.PrefabGUID local59 = item4.Item
		        ProjectM.PrefabGUID local60 = item3.Item

		        System.Boolean boolean7 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> buffer2 = .GetBuffer<ProjectM.ServantConvertRequirement>()
		        local6 += 1

		        System.Int32 length4 = .Length

		        INSN_18249A1B8:

		        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		        System.Boolean boolean8 = .HasComponent<ProjectM.ServantEquipment>()

		        if (boolean8 == False)
                    goto INSN_18249A3FB
                endif

		        ..ctor(2) //(Allocator allocator)

		        ProjectM.ServantEquipment component = .GetComponent<ProjectM.ServantEquipment>()
		        ProjectM.NetworkedEntity weaponSlotEntity = component.WeaponSlotEntity
		        ProjectM.NetworkedEntity grimoireSlotEntity = component.GrimoireSlotEntity
		        ProjectM.NetworkedEntity armorFootgearSlotEntity = component.ArmorFootgearSlotEntity
		        ProjectM.NetworkedEntity armorLegsSlotEntity = component.ArmorLegsSlotEntity
		        ProjectM.NetworkedEntity armorGlovesSlotEntity = component.ArmorGlovesSlotEntity

		        .GetAllEquipmentEntities(local7) //(NativeList`1 equipment)

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean9 = .MoveNext()

		        if (boolean9 == False)
                    goto INSN_18249A321
                endif

		        Unity.Entities.Entity current = .Current

		        Unity.Entities.EntityManager entityManager11 = base.EntityManager
		        ulong local84 = 0

		        ProjectM.Shared.DestroyUtility.DestroyWithReason(entityManager11, current, local84, 20) //(EntityManager entityManager, Entity entity, DestroyReason reason, DestroyDebugReason debugReason)

		        INSN_18249A321:
		        local6 += 1

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_18249A529
                endif

		        if (local6 == 0)
                    goto INSN_18249A38E
                endif
		        System.Int32 -1 = 4294967295

		        INSN_18249A38E:

		        Unity.Entities.EntityManager entityManager12 = .EntityManager

		        System.Boolean boolean10 = .RemoveComponent<ProjectM.ServantEquipment>()

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_18249A534
                endif

		        INSN_18249A3FB:

		        Unity.Entities.EntityManager entityManager13 = .EntityManager

		        System.Boolean boolean11 = ProjectM.InventoryUtilities.TryGetInventory()

		        if (boolean11 == False)
                    goto INSN_18249A447
                endif

		        SLSNativeArrayExtensions.Clear<ProjectM.InventoryBuffer>(local7) //(NativeArray`1 source)

		        INSN_18249A447:

		        Unity.Entities.EntityManager entityManager14 = .EntityManager

		        .SetComponentData<ProjectM.ServantCoffinstation>()
		        ulong local97 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(local7, local6, local97) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_18249A529:

		    INSN_18249A534:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void Revive(ProjectM.ServantCoffinstation& station, ProjectM.Network.FromCharacter& fromCharacter, Unity.Entities.Entity targetWorkstation)
		ulong local4 = 0
		ulong local5 = 0

		if (constant11 == 8)
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		    ProjectM.PrefabGUID convertToUnit = station.ConvertToUnit

		    System.Boolean boolean = .TryGetValue(convertToUnit, local5) //(TKey key, TValue& item)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantData>(entityManager, local5, local4) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean2 != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            System.Boolean boolean3 = .HasComponent<ProjectM.ServantConvertRequirement>(local5) //(Entity entity)

		            if (boolean3 == False)
                        goto INSN_18249B4F5
                    endif
		        endif
                

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> buffer = this.GetBuffer<ProjectM.ServantConvertRequirement>()

		        ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get(this) //(ComponentSystemBase systemBase)

		        if (constant27 == 0)
                    goto INSN_18249B27A
                endif
		        ulong local23 = 0

		        INSN_18249B27A:

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_18249B36D
                endif
		        ulong local25 = 0

		        ProjectM.ServantConvertRequirement item = .Item

		        if (item <= 1)
                    goto INSN_18249B2E4
                endif
		          = local23 * .

		        INSN_18249B2E4:

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		          = targetWorkstation.

		        ProjectM.ServantConvertRequirement item2 = .Item
		        ProjectM.PrefabGUID local31 = item.Item
		        ProjectM.PrefabGUID local32 = item2.Item

		        System.Boolean boolean4 = ProjectM.InventoryUtilities.HasItemInInventory()
		        local5 += 1

		        System.Int32 length2 = .Length

		        if (local25 == 0)
                    goto INSN_18249B4DD
                endif
		        ulong local35 = 0

		        INSN_18249B36D:

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_18249B458
                endif

		        ProjectM.ServantConvertRequirement item3 = .Item

		        if (item3 <= 1)
                    goto INSN_18249B3C4
                endif
		          = local23 * .

		        INSN_18249B3C4:

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager
		          = targetWorkstation.

		        ProjectM.ServantConvertRequirement item4 = .Item
		        ProjectM.PrefabGUID local41 = item3.Item
		        ProjectM.PrefabGUID local43 = item4.Item

		        System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.ServantConvertRequirement> buffer2 = this.GetBuffer<ProjectM.ServantConvertRequirement>()
		        local35 += 1

		        System.Int32 length4 = .Length
		        ulong local50 = 0

		        INSN_18249B458:
		        local25. = local50

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager
		          = local25.
		          = local25.
		          = local25.
		          = local25.
		          = local25.
		          = local25.

		        .SetComponentData<ProjectM.ServantCoffinstation>(targetWorkstation, local5) //(Entity entity, T componentData)

		        INSN_18249B4DD:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void WakeUp(ProjectM.ServantCoffinstation& station, ProjectM.Network.FromCharacter& fromCharacter, Unity.Entities.Entity targetWorkstation, System.Double serverTime)
		ulong local5 = 0
		ulong local6 = 0

		if (constant11 == 5)
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>(local7) //(Entity entity)
		    ulong local10 = 0
		      = componentData.

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Team componentData2 = this.GetComponentData<ProjectM.Team>(local10) //(Entity entity)
		      = componentData2.

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity character = fromCharacter.Character

		    System.Boolean boolean = this.HasComponent<ProjectM.CustomizationFeatures>(character) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		        Unity.Entities.Entity character2 = fromCharacter.Character

		        ProjectM.CustomizationFeatures componentData3 = this.GetComponentData<ProjectM.CustomizationFeatures>(character2) //(Entity entity)
		        station.ServantEyeColorIndex = componentData3
		    endif
            
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		    ProjectM.CurveCollectionSystem _CurveCollection = this._CurveCollection

		    [instruction error - managed method being called is null]

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    ProjectM.PrefabGUID convertFromUnit = station.ConvertFromUnit

		    Unity.Entities.Entity item = .Item
		    ProjectM.PrefabGUID convertToUnit = station.ConvertToUnit

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager
		    System.Int32 local32 = convertToUnit.GuidHash
		    System.Byte servantEyeColorIndex = station.ServantEyeColorIndex
		    System.Byte servantSeed = station.ServantSeed

		    Unity.Entities.Entity entity = ProjectM.ServantCoffinstationActionSystem.SpawnUnit()
		    station.ConvertionProgress = local6

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager
		      = station.

		    this.SetComponentData<ProjectM.ServantCoffinstation>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void Terminate(ProjectM.ServantCoffinstation& station, ProjectM.Network.FromCharacter& fromCharacter, Unity.Entities.Entity targetWorkstation)
		ulong local4 = 0
		ulong local5 = 0

		if (local4 > 1)

		    if (constant10 == 3)

		        station.Reset()

		        Unity.Entities.EntityManager entityManager = base.EntityManager
		          = station.

		        .SetComponentData<ProjectM.ServantCoffinstation>()
		    else
		        Unity.Entities.Entity _Entity = station.ConnectedServant._Entity

		        System.Boolean boolean = base.HasComponent<ProjectM.PrefabGUID>(_Entity) //(Entity entity)

		        if (boolean != False)

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager
		            ulong local18 = 0

		            ProjectM.Shared.DestroyUtility.DestroyWithReason(entityManager2, _Entity, local18, 20) //(EntityManager entityManager, Entity entity, DestroyReason reason, DestroyDebugReason debugReason)
		        endif
                
		        ulong local19 = 0
		        station.ConnectedServant = local19
		        station.ConnectedServant._Entity.Version = local19

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer = this.GetBuffer<ProjectM.InventoryBuffer>()

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_18249BF06
                endif

		        T item = .Item
		        ulong local26 = 0

		        [instruction error - managed method being called is null]
		        System.Int32 local28 = _Entity.Index

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_18249BEE9
                endif

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager
		        ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		        System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer2 = this.GetBuffer<ProjectM.InventoryBuffer>()

		        INSN_18249BEE9:
		        local5 += 1

		        System.Int32 length2 = .Length

		        INSN_18249BF06:

		        .Clear()

		        station.Reset()

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager
		          = station.

		        .SetComponentData<ProjectM.ServantCoffinstation>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void FinishConvert(ProjectM.ServantCoffinstation& station, Unity.Entities.Entity targetWorkstation)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Single convertionProgress = station.ConvertionProgress
		  = station.
		System.Byte byte0010 = station.ServantName.bytes.offset0016.byte0010
		System.Byte byte00102 = station.ServantName.bytes.offset0032.byte0010
		System.Byte byte0058 = station.ServantName.bytes.byte0058
		System.Double recuperateEndTime = station.RecuperateEndTime

		.SetComponentData<ProjectM.ServantCoffinstation>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void Summon(ProjectM.ServantCoffinstation& station, Unity.Entities.Entity targetWorkstation)
		Unity.Entities.Entity _Entity = station.ConnectedServant._Entity
		ulong local4 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( == 0)
		    ulong local6 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>(local6) //(Entity entity)
		      = componentData.

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = this.AddComponentData<ProjectM.ServantSpawnHandler>()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    System.Boolean boolean2 = this.AddComponentData<ProjectM.NewUnitTag>()

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    this.SetComponentData<Unity.Transforms.Translation>()

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean3 = this.HasComponent<ProjectM.LastTranslation>(_Entity) //(Entity entity)

		    if (boolean3 != False)

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        this.SetComponentData<ProjectM.LastTranslation>()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Boolean HasFueledCastleHeartConnection(Unity.Entities.Entity coffinEntity)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager, coffinEntity, local2) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull == 0)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Pylonstation componentData = .GetComponentData<ProjectM.Pylonstation>()
		        ulong local13 = 0

		        [instruction error - managed method being called is null]
		        ProjectM.PrefabGUID local16 = componentData.CurrentRecipeGuid

		        [instruction error - managed method being called is null]
		        return componentData
		    endif
            
		    ulong local17 = 0
		    return local17



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	static Unity.Entities.Entity SpawnUnit(Unity.Entities.Entity stationEntity, Unity.Entities.Entity fromUnit, ProjectM.PrefabGUID prefabGuid, Unity.Mathematics.float3 position, ProjectM.Team team, Unity.Entities.EntityManager entityManager, Unity.Entities.Entity servantPerkCollectionEntity, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap, System.Boolean mapToStation, ProjectM.CurveCollection& curveCollection, ProjectM.ServantPower servantPower, System.Boolean usingServantColors, System.Byte hybridModelSeed, System.Byte playerEyeColorIndex, Unity.Entities.Entity followerTarget)
		System.Int32 local15 = prefabGuid.GuidHash
		ulong local16 = 0

		Unity.Entities.Entity item = .Item

		Unity.Entities.Entity entity = .Instantiate(item) //(Entity srcEntity)
		ulong local21 = 0

		[instruction error - managed method being called is null]
		ulong local22 = 0

		[instruction error - managed method being called is null]

		if (entity == 0)

		    entity.SetComponentData<ProjectM.Hybrid.HybridModelSeed>(entity, local22) //(Entity entity, T componentData)

		    entity.SetComponentData<ProjectM.NPCServantColorIndex>(entity, local22) //(Entity entity, T componentData)

		    System.Boolean boolean = entity.AddComponentData<ProjectM.ServantSpawnHandler>()
		    ulong local24 = 0

		    System.Boolean boolean2 = entity.AddComponentData<ProjectM.NewUnitTag>()

		    ProjectM.ServantCoffinstation componentData = entity.GetComponentData<ProjectM.ServantCoffinstation>(entity) //(Entity entity)
		    System.Single single = position.z

		    entity.SetComponentData<Unity.Transforms.Translation>()

		    System.Boolean boolean3 = entity.HasComponent<ProjectM.LastTranslation>(item) //(Entity entity)

		    if (boolean3 != False)
		        System.Single single2 = position.z

		        entity.SetComponentData<ProjectM.LastTranslation>()
		    endif
            

		    System.Boolean boolean4 = entity.HasComponent<ProjectM.Team>(item) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_18249B849
            endif
		      = boolean4.

		    entity.SetComponentData<ProjectM.Team>()

		    INSN_18249B849:

		    System.Boolean boolean5 = entity.HasComponent<ProjectM.ServantPower>(item) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_18249B945
            endif
		      = entity.

		    if ( != local16)
                goto INSN_18249B920
            endif
		    ulong local34 = 0

		    Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		    System.UInt32 local36 = random.state

		    ProjectM.ServantConversionHelper.GetRandomizedConvertedStats()
		    System.Single local37 =  / 100

		    INSN_18249B920:

		    local34.SetComponentData<ProjectM.ServantPower>()

		    INSN_18249B945:
		    ulong local38 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local37 == 0)
                goto INSN_18249BA17
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> buffer = .GetBuffer<ProjectM.PerksBuffer>()

		    System.Int32 length = .Length

		    if (length != 0)
                goto INSN_18249BA17
            endif

		    System.Boolean boolean6 = ProjectM.ServantHelper.TryFindFactionPerk()

		    if (boolean6 == False)
                goto INSN_18249B9E5
            endif

		    System.Int32 int32 = .Add()

		    INSN_18249B9E5:

		    System.Boolean boolean7 = ProjectM.ServantHelper.TryFindBloodTypePerk()

		    if (boolean7 == False)
                goto INSN_18249BA17
            endif

		    System.Int32 int322 = .Add(item) //(T elem)

		    INSN_18249BA17:
		else
		    ulong local47 = 0

		    [instruction error - managed method being called is null]
		endif
        
		return entity



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.FollowerBuffer>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ServantCoffinstationActionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.FollowerBuffer>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantCoffinstationActionSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000DCE$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


