Type: ServantHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper
	static System.Boolean TryGetMissionSetting(Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting>& missionList, System.Int32 missionDataID, ProjectM.ServantMissionSetting& mission)

		System.Int32 length = .Length
		ulong local5 = 0
		mission.RaidStability = local5
		mission.MissionLength = local5
		mission.LootFactor = local5
		return local5

		T item = .Item
		  = .
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper
	static System.Single GetMissionSuccessChanceForServant(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, ProjectM.ServantMissionSettingsSingleton& servantMissionSettings, ProjectM.PrefabGUID selectedMission, Unity.Entities.Entity currentServant, Unity.Entities.Entity[] allAssignedServants, System.Single missionStability, System.Int32& partyPower, System.Single& perkLootBonus)
		. = 18446744073709551614
		System.Int32 local9 = selectedMission.GuidHash
		ulong local10 = 0
		ulong local11 = 0

		Unity.Entities.Entity item = prefabLookupMap.Item

		Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> buffer = .GetBuffer<ProjectM.PerksBuffer>()

		ProjectM.ServantPower componentData = .GetComponentData<ProjectM.ServantPower>()
		System.Single gearProfficiency = componentData.GearProfficiency

		System.Single totalPower = .GetTotalPower()
		System.Int32 0x1000000 = 2

		..ctor(0x1000000) //(Allocator allocator)

		if (constant32 != 0)
		    ulong local19 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (constant28 == 0)

		        Unity.Entities.DynamicBuffer`1<ProjectM.PerksBuffer> buffer2 = .GetBuffer<ProjectM.PerksBuffer>()

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)

		            ProjectM.PerksBuffer current = .Current

		            Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 != False)

		                ProjectM.PerksBuffer current2 = .Current
		                ProjectM.PrefabGUID local32 = current2.Perk

		                [instruction error - managed method being called is null]

		                if (current2 != 0)

		                    System.Boolean boolean3 = Unity.Collections.NativeArrayExtensions.Contains<ProjectM.PrefabGUID, ProjectM.PrefabGUID>()

		                    if (boolean3 == False)

		                        .Add()

		                        Unity.Entities.Entity item2 = prefabLookupMap.Item

		                        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.PerkData>()

		                        if (boolean4 != False)
		                            local11 += local10
		                        endif
                                
		                        local11 += 1

		                        .Dispose()

		                        if (constant73 != 0)
                                    goto INSN_184800AB4
                                endif

		                        if (local11 != 0)
		                            System.Int32 -1 = 4294967295

		                            if ( == 286)
		                            endif
                                    
		                            local11 += 1

		                            .Dispose()

		                            if (constant82 != 0)
                                        goto INSN_184800ABF
                                    endif

		                            if (local11 == 0)
                                        goto INSN_18480096F
                                    endif
		                            System.Int32 -1 = 4294967295

		                            INSN_18480096F:

		                            [instruction error - managed method being called is null]

		                            if (-1 == 0)
                                        goto INSN_18480099A
                                    endif
		                        endif
                                
		                        local11 += 1
		                    endif
                            

		                    .Dispose()

		                    ProjectM.MissionData componentData2 = .GetComponentData<ProjectM.MissionData>()
		                     -= local11
		                    ulong local42 = 0

		                    if ( >= local42)
                                goto INSN_184800A79
                            endif
		                    System.Single local43 =  / 100
		                    ulong local45 = 0

		                    System.Single single = System.Math.Max(local45, 1) //(Single val1, Single val2)

		                    System.Single single2 = System.Math.Min(1, single) //(Single val1, Single val2)

		                    INSN_184800A79:
		                    return constant107
		                    throw new System.IndexOutOfRangeException()

		                    INSN_184800AB4:

		                    INSN_184800ABF:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper
	static System.Boolean TryFindFactionPerk(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity perkCollectionEntity, Unity.Entities.Entity unitEntity, ProjectM.PrefabGUID& perk)
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		ProjectM.FactionReference componentData = .GetComponentData<ProjectM.FactionReference>()
		  = componentData.

		[instruction error - managed method being called is null]
		ProjectM.ModifiablePrefabGUID local11 = componentData.FactionGuid

		Unity.Entities.Entity item = prefabLookupMap.Item

		ProjectM.Faction componentData2 = .GetComponentData<ProjectM.Faction>(item) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantFactionPerkElement> buffer = .GetBuffer<ProjectM.ServantFactionPerkElement>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.ServantFactionPerkElement current = .Current

		    ProjectM.FactionBlobAsset value = .Value

		    if (current == value.Membership)
		        local8 += 1
		    else
		        local8 += 1
		    endif
            

		    .Dispose()

		    if (constant36 != 0)
                goto INSN_184800F49
            endif

		    if (local8 == 0)
                goto INSN_184800F2C
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 143)
                goto INSN_184800F2C
            endif
		    return local7

		    INSN_184800F2C:
		    ulong local25 = 0
		    return local25

		    INSN_184800F49:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper
	static System.Boolean TryFindBloodTypePerk(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity perkCollectionEntity, Unity.Entities.Entity unitEntity, ProjectM.PrefabGUID& perk)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		ProjectM.BloodConsumeSource componentData = .GetComponentData<ProjectM.BloodConsumeSource>()

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantBloodTypePerkElement> buffer = .GetBuffer<ProjectM.ServantBloodTypePerkElement>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.ServantBloodTypePerkElement current = .Current
		    ProjectM.PrefabGUID local17 = current.BloodType

		    [instruction error - managed method being called is null]

		    if (current != 0)
		        perk.GuidHash = current
		        local7 += 1
		    else
		        local7 += 1
		    endif
            

		    .Dispose()

		    if (constant29 != 0)
                goto INSN_184800CD4
            endif

		    if (local7 == 0)
                goto INSN_184800CC0
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 106)
                goto INSN_184800CC0
            endif
		    return local6

		    INSN_184800CC0:
		    ulong local21 = 0
		    return local21

		    INSN_184800CD4:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper
	static System.Void GetAllServants(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity throneEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> servantCoffinList, System.Boolean buildingFloorTerritoryDisabled, ProjectM.TeamCheckerMain& teamChecker, Unity.Collections.NativeList`1<Unity.Entities.Entity> result)
		ulong local6 = 0
		System.Int32 120 = 120
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 120 = 120

		.Clear()

		if (buildingFloorTerritoryDisabled == False)

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager, throneEntity, local6) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean == False)
                goto INSN_184800407
            endif

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    ulong local14 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull != 0)
                goto INSN_184800407
            endif

		    System.Int32 length = servantCoffinList.Length

		    if (length <= 0)
                goto INSN_184800407
            endif

		    Unity.Entities.Entity item = servantCoffinList.Item

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(entityManager, item, local8) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()
		        ulong local21 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull2 == 0)

		            [instruction error - managed method being called is null]

		            if (syncedEntityOrNull2 == 0)

		                System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantCoffinstation>()

		                if (boolean3 != False)

		                    Unity.Entities.Entity syncedEntityOrNull3 = entityManager.GetSyncedEntityOrNull()
		                    ulong local27 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (syncedEntityOrNull3 == 0)

		                        Unity.Entities.Entity syncedEntityOrNull4 = syncedEntityOrNull3.GetSyncedEntityOrNull()

		                        syncedEntityOrNull3.Add()
		                    endif
                            
		                    local9 += 1

		                    System.Int32 length2 = servantCoffinList.Length
		                else

		                    System.Int32 length3 = servantCoffinList.Length

		                    if (length3 > 0)

		                        Unity.Entities.Entity item2 = servantCoffinList.Item

		                        System.Boolean isAllies = .IsAllies(throneEntity, item2) //(Entity selfEntity, Entity targetEntity)

		                        if (isAllies != False)

		                            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantCoffinstation>()

		                            if (boolean4 != False)

		                                Unity.Entities.Entity syncedEntityOrNull5 = entityManager.GetSyncedEntityOrNull()
		                                ulong local39 = 0

		                                [instruction error - managed method being called is null]

		                                [instruction error - managed method being called is null]

		                                if (syncedEntityOrNull5 == 0)

		                                    syncedEntityOrNull5.Add()
		                                endif
                                        
		                                local9 += 1

		                                System.Int32 length4 = servantCoffinList.Length
		                            endif
                                    
		                            return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantHelper
	static System.Void AddRandomizedLootFromMission(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, Unity.Mathematics.Random random, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemMap, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMapping, ProjectM.PrefabGUID selectedMission, ProjectM.ServantMissionSettingsSingleton& servantMissionSettings, ProjectM.ServantMissionSetting servantMissionSetting, Unity.Entities.Entity servant, System.Single perkLootBonus, ProjectM.ServerGameBalanceSettings serverGameBalanceSettings)
		System.UInt32 local11 = random.state
		ulong local13 = 0

		Unity.Entities.Entity item = .Item

		Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>()
		System.Int64 local16 = 0x5E8
		System.Int64 local18 = 0x38000000
		local18 += local16
		  = local16.

		System.Int32 length = local16.Length

		if (length > 0)

		    T item2 = local16.Item

		    System.Boolean boolean = local16.TryGetValue()

		    if (boolean != False)

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.DropTableData>()

		        if (boolean2 != False)

		            System.Boolean boolean3 = local16.HasComponent<ProjectM.DropTableDataBuffer>()

		            if (boolean3 != False)

		                Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> buffer2 = local16.GetBuffer<ProjectM.DropTableDataBuffer>()
		                System.Int32 2 = 2
		                  = buffer2.

		                local16..ctor(2) //(Allocator allocator)
		                  =  * .
		                  =  * .
		                  =  * .
		                  =  * .
		                  =  * .
		                  =  * .

		                local16..ctor(local11) //(T value)

		                ProjectM.DropUtils.DoDrop()

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    T item3 = .Item

		                    if (constant50 > 1)

		                        System.Int32 int32 = UnityEngine.Mathf.CeilToInt()
		                    endif
                            

		                    System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryAddItem()
		                    local13 += 1

		                    System.Int32 length3 = .Length
		                endif
                        

		                .Dispose()
		            endif
                    
		            return
		            throw new System.NullReferenceException()


