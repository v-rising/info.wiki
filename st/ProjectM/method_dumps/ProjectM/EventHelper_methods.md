Type: EventHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Boolean TryMoveToInventory(Unity.Entities.EntityManager entityManager, ProjectM.Network.NetworkId fromInventory, System.Int32 fromIndex, ProjectM.Network.NetworkId toInventory, System.Int32 toIndex)

		if (fromInventory == toInventory)

		    if (fromIndex == constant4)
		    else
		        ulong local6 = 0

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.MoveItemBetweenInventoriesEvent>()
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Boolean TryMoveToInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity fromEntity, System.Int32 fromIndex, Unity.Entities.Entity toEntity, System.Int32 toIndex)

		[instruction error - managed method being called is null]

		if ( != 0)

		    if (fromIndex != constant5)
		    endif
            

		    System.Boolean boolean = .HasComponent<ProjectM.Network.NetworkId>(fromEntity) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent<ProjectM.Network.NetworkId>(toEntity) //(Entity entity)

		        if (boolean2 != False)

		            ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(fromEntity) //(Entity entity)

		            ProjectM.Network.NetworkId componentData2 = .GetComponentData<ProjectM.Network.NetworkId>(toEntity) //(Entity entity)
		            System.Int32 local10 = componentData2.Index
		            System.Int32 local11 = componentData.Index
		            System.Int32 local12 = componentData.Index
		            System.Int32 local13 = componentData2.Index

		            if (local12 == local13)

		                if (fromIndex == constant5)
		                    ulong local14 = 0
		                    return local14
		                endif
                        
		                ulong local15 = 0

		                Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.MoveItemBetweenInventoriesEvent>()
		                return True
		            endif
                    
		            ulong local19 = 0
		            return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryDropInventoryItem(Unity.Entities.EntityManager entityManager, ProjectM.Network.NetworkId inventory, System.Int32 slotIndex)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DropInventoryItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryDropInventoryItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventory, System.Int32 slotIndex)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DropInventoryItemEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryTakeItem(Unity.Entities.EntityManager entityManager, System.Int32 index, Unity.Entities.Entity fromEntity, Unity.Entities.Entity toEntity)
		ulong local4 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, fromEntity, local4) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, toEntity, local4) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.MoveItemBetweenInventoriesEvent>(entityManager, local4) //(EntityManager entityManager, T eventData)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void SortAllItems(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.SortAllItemsEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryMoveAllItems(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity fromEntity, Unity.Entities.Entity toEntity)
		ulong local3 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, fromEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, toEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.MoveAllItemsBetweenInventoriesEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySmartMergeItems(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity fromEntity, Unity.Entities.Entity toEntity)
		ulong local3 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, fromEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, toEntity, local3) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.SmartMergeItemsBetweenInventoriesEvent>(entityManager, local3) //(EntityManager entityManager, T eventData)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySplitItem(Unity.Entities.EntityManager entityManager, System.Int32 index, Unity.Entities.Entity targetInventory)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.SplitItemEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryRepairItem(Unity.Entities.EntityManager entityManager, System.Int32 index, Unity.Entities.Entity target, Unity.Entities.Entity inventory, ProjectM.PrefabGUID itemType)
		ulong local5 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, target, local5) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>(entityManager, inventory, local5) //(EntityManager entityManager, Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.RepairItemEvent>(entityManager, local5) //(EntityManager entityManager, T eventData)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryRepairEquippedItem(Unity.Entities.EntityManager entityManager, ProjectM.EquipmentType equipmentType)
		System.Int32 local2 = equipmentType.value__

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.RepairEquippedItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryDiscoverReserach(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DiscoverResearchEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryUnlockResearch(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID researchId, Unity.Entities.Entity target, System.Int32 amount)
		System.Int32 local4 = researchId.GuidHash

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UnlockResearchEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryShareRefinement(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ShareRefinementEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryShareUnitspawnerRecipes(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ShareUnitspawnerRecipesEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryInsertOrClaimBlood(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID entryId, Unity.Entities.Entity target)
		System.Int32 local3 = entryId.GuidHash

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.TryInsertBloodEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryCraftItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID recipeId, Unity.Entities.Entity target, System.Int32 amount)
		System.Int32 local4 = recipeId.GuidHash

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StartCraftItemEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryCharacterCraftItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID recipeId, System.Int32 amount)
		System.Int32 local3 = recipeId.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StartCharacterCraftItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryStopCraftItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID recipeId, Unity.Entities.Entity target)
		System.Int32 local3 = recipeId.GuidHash

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopCraftItemEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryInteractWithPrisoner(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.EventHelper/PrisonInteraction charm, System.Object prefabGUID_PrisonInteractBuff)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryStopCharacterCraftItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID recipeId)
		System.Int32 local2 = recipeId.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopCharacterCraftItemEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryToggleRefining(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ToggleRefiningEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryInteractWithPrisoner(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.EventHelper/PrisonInteraction interaction, ProjectM.PrefabGUID buff)
		System.Int32 local4 = interaction.value__

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.InteractWithPrisonerEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryToggleSalvage(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ToggleSalvageEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendOnMission(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, Unity.Entities.Entity servant1, Unity.Entities.Entity servant2, Unity.Entities.Entity servant3, ProjectM.Terrain.MapZoneId mapZoneId, System.Int32 missionDataID)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)
		    ulong local8 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        ProjectM.Network.NetworkId componentData = servant1.GetComponentData<ProjectM.Network.NetworkId>(servant1) //(Entity entity)
		    else
		        ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty
		    endif
            
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (empty == 0)
                goto INSN_1848F0AA5
            endif

		    ProjectM.Network.NetworkId componentData2 = servant2.GetComponentData<ProjectM.Network.NetworkId>(servant2) //(Entity entity)

		    INSN_1848F0AA5:
		    ProjectM.Network.NetworkId empty2 = ProjectM.Network.NetworkId.Empty
		    ulong local16 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (empty2 == 0)
                goto INSN_1848F0B0D
            endif

		    ProjectM.Network.NetworkId componentData3 = servant1.GetComponentData<ProjectM.Network.NetworkId>(servant1) //(Entity entity)

		    INSN_1848F0B0D:
		    ProjectM.Network.NetworkId empty3 = ProjectM.Network.NetworkId.Empty
		      = empty3.

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.SendOnMissionEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryRestoreStation(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.RestorStationEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryClaimAchievement(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID achievement)
		System.Int32 local2 = achievement.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClaimAchievementEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryClaimVBlood(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID source)
		System.Int32 local2 = source.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClaimVBloodEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryEnterShapeshift(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID shapeshift, System.Boolean exitOnSameForm)
		System.Int32 local3 = shapeshift.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.EnterShapeshiftEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryUseDefaultAction(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID action, System.Boolean exitOnSameForm)
		System.Int32 local3 = action.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UseDefaultActionEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryUseEmote(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID action, System.Boolean exitOnSameForm)
		System.Int32 local3 = action.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UseEmoteEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendInsertEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ServantCoffinActionEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendTerminateEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ServantCoffinActionEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendFinishConvertEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ServantCoffinActionEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendReviveEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ServantCoffinActionEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendWakeUpEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ServantCoffinActionEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendSummonServantEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ServantCoffinActionEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendChangeServantNameEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, System.String name)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		      = fixedString64.
		    System.Byte byte0014 = fixedString64.bytes.offset0032.byte0014
		    System.Byte byte00142 = fixedString64.bytes.offset0016.byte0014

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ChangeServantNameEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendUpgradeEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean != False)

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.UpgradePylonEvent>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendClaimEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(target) //(Entity entity)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClaimPylonEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendDestroyPylonEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target)

		ProjectM.Network.NetworkId componentData = .GetComponentData<ProjectM.Network.NetworkId>(target) //(Entity entity)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.DestroyPylonEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryActivateVBloodAbility(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID ability, System.Boolean primary)
		System.Int32 local3 = ability.GuidHash

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ActivateVBloodAbilityEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendVivoxConnectEvent(Unity.Entities.EntityManager entityManager)
		ulong local1 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.VivoxClientEvent>(entityManager, local1) //(EntityManager entityManager, T eventData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TrySendVivoxJoinChannelEvent(Unity.Entities.EntityManager entityManager)

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.VivoxClientEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Boolean TryUseItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID itemId, System.Int32 itemIndex, Unity.Entities.Entity syncedEntity, Unity.Entities.EntityQuery getItemDatasQuery, System.Nullable`1<ProjectM.EquipmentType> equippedItem, ProjectM.UISoundMapping soundMapping)
		. = 18446744073709551614
		System.Int32 local7 = itemId.GuidHash
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.ItemData> nativeArray2 = .ToComponentDataArray<ProjectM.ItemData>()

		if (local9 < )
		    System.Int32 0 = 0
		     += 0

		    [instruction error - managed method being called is null]

		    if (local14 != 0)

		        System.Boolean boolean = .HasComponent<ProjectM.Consumable>()

		        if (boolean == False)

		            System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		            if (boolean2 == False)
                        goto INSN_1848F1A57
                    endif

		            if ( == 0)

		                System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		                if (boolean3 != False)
		                    System.Boolean local20 = local8 == 2
		                endif
                        

		                ProjectM.InventoryUtilities_Events.SendTryEquipItem()

		                ProjectM.Audio.UIAudio.Play()
		            else
		                ulong local23 = 0

		                ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		                ProjectM.InterfaceSettings interface = clientSettings.Interface

		                if (interface.ToggleEquipMode != False)

		                    ProjectM.EquipmentType value = .Value
		                    System.Int32 local28 = value.value__

		                    ProjectM.InventoryUtilities_Events.SendTryUnequipItem()

		                    ProjectM.Audio.UIAudio.Play()
		                endif
                        
		                local9 += 1
		            else

		                ProjectM.InventoryUtilities_Events.SendTryUseItem()

		                ProjectM.Audio.UIAudio.Play()
		                local9 += 1
		            else
		                local9 += 1
		            endwhile
                    
		            goto INSN_1848F1A6A
                    
		        else
		            local9 += 1
		        endif
                
		        throw new System.MissingMethodException()

		        if (local9 != 0)
                    goto INSN_1848F1B24
                endif

		        if (local9 == 0)
                    goto INSN_1848F1AB9
                endif
		        System.Int32 -1 = 4294967295

		        if (-1 != 261)
                    goto INSN_1848F1AB0
                endif

		        INSN_1848F1AB0:

		        if (-1 != 259)
                    goto INSN_1848F1AB9
                endif

		        INSN_1848F1AB9:
		        throw new System.MissingMethodException()

		        if (constant55 != 0)
                    goto INSN_1848F1B2F
                endif

		        if (local9 == 0)
                    goto INSN_1848F1AF8
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 261)
                    goto INSN_1848F1AF8
                endif

		        INSN_1848F1AF8:
		        ulong local41 = 0
		        return local41
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1848F1B24:

		        INSN_1848F1B2F:



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Boolean TryUseServantItem(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID itemId, System.Int32 itemIndex, Unity.Entities.Entity syncedEntity, Unity.Entities.EntityQuery getItemDatasQuery, System.Nullable`1<ProjectM.EquipmentType> equippedItem, ProjectM.UISoundMapping soundMapping)
		. = 18446744073709551614
		System.Int32 local7 = itemId.GuidHash
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.ItemData> nativeArray2 = .ToComponentDataArray<ProjectM.ItemData>()

		if (local9 < )
		    System.Int32 0 = 0
		     += 0

		    [instruction error - managed method being called is null]

		    if (local14 != 0)

		        System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		        if (boolean != False)

		            if ( == 0)

		                ProjectM.InventoryUtilities_Events.SendTryEquipServantItem()

		                ProjectM.Audio.UIAudio.Play()
		            else

		                ProjectM.EquipmentType value = .Value
		                System.Int32 local23 = value.value__

		                ProjectM.InventoryUtilities_Events.SendTryUnequipServantItem()

		                ProjectM.Audio.UIAudio.Play()
		            endif
                    
		            local9 += 1
		        else
		            local9 += 1
		        endwhile
                
		        goto INSN_1848F1D55
                
		    else
		        local9 += 1
		    endif
            
		    throw new System.MissingMethodException()

		    if (local9 != 0)
                goto INSN_1848F1E07
            endif

		    if (local9 == 0)
                goto INSN_1848F1DA4
            endif
		    System.Int32 -1 = 4294967295

		    if (-1 != 175)
                goto INSN_1848F1D9B
            endif

		    INSN_1848F1D9B:

		    if (-1 != 173)
                goto INSN_1848F1DA4
            endif

		    INSN_1848F1DA4:
		    throw new System.MissingMethodException()

		    if (constant36 != 0)
                goto INSN_1848F1E12
            endif

		    if (local9 == 0)
                goto INSN_1848F1DE3
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 175)
                goto INSN_1848F1DE3
            endif

		    INSN_1848F1DE3:
		    ulong local31 = 0
		    return local31

		    INSN_1848F1E07:

		    INSN_1848F1E12:



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryTrackVBloodUnit(Unity.Entities.EntityManager entityManager, ProjectM.PrefabGUID entryId, Unity.Entities.Entity target)
		System.Int32 local3 = entryId.GuidHash

		if (constant1 == 0)
		endif
        

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Network.NetworkId>()

		if (boolean == False)
            goto INSN_1848F1591
        endif

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StartTrackVBloodUnitEvent>()

		INSN_1848F1591:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EventHelper
	static System.Void TryStopTrackVBloodUnit(Unity.Entities.EntityManager entityManager)
		ulong local1 = 0

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.StopTrackVBloodUnitEvent>(entityManager, local1) //(EntityManager entityManager, T eventData)
		return


