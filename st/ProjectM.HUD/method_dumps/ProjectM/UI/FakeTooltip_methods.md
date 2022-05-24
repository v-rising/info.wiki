Type: FakeTooltip


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void InitializeTooltip(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.UI.AdditionalTooltipSetting additionalTooltipSetting)
		ulong local5 = 0

		this.SetPrivateData(entityManager, gameDataSystem, prefabCollectionSystem) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		ProjectM.UI.FakeTooltip tooltipPrefab = this.TooltipPrefab

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.FakeTooltip fakeTooltip = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.FakeTooltip>(tooltipPrefab, rect) //(T prefab, RectTransform anchor)
		this._AdditionalTooltip = fakeTooltip

		UnityEngine.GameObject gameObject = .gameObject

		UnityEngine.UI.LayoutElement layoutElement = gameObject.AddComponent<UnityEngine.UI.LayoutElement>()

		layoutElement.ignoreLayout = True

		if (constant15 != 1)

		    if (constant15 != 0)

		        if (constant15 == 2)

		            UnityEngine.RectTransform rect2 = layoutElement.Rect
		            System.Int32 6 = 6

		            ProjectM.UI.RectTransformExtensions.SetPivot(rect2, 6) //(RectTransform source, PivotPresets preset)

		            UnityEngine.RectTransform rect3 = rect2.Rect
		            System.Int32 9 = 9
		        else

		            UnityEngine.RectTransform rect4 = layoutElement.Rect
		            ulong local21 = 0

		            ProjectM.UI.RectTransformExtensions.SetPivot(rect4, local21) //(RectTransform source, PivotPresets preset)

		            UnityEngine.RectTransform rect5 = rect4.Rect
		        else

		            UnityEngine.RectTransform rect6 = layoutElement.Rect
		            System.Int32 2 = 2

		            ProjectM.UI.RectTransformExtensions.SetPivot(rect6, 2) //(RectTransform source, PivotPresets preset)

		            UnityEngine.RectTransform rect7 = rect6.Rect
		        endif
                
		        ulong local29 = 0
		        ulong local30 = 0

		        ProjectM.UI.RectTransformExtensions.SetAnchor(rect7, 1, local30, local29) //(RectTransform source, AnchorPreset align, Single offsetX, Single offsetY)
		    endif
            

		    layoutElement.SetPrivateData(entityManager, gameDataSystem, prefabCollectionSystem) //(EntityManager entityManager, GameDataSystem gameDataSystem, PrefabCollectionSystem prefabCollectionSystem)
		      = layoutElement.

		    StunShared.UI.UIHelper.SetActive<LocalizedText>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void SetPrivateData(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem)
		this._EntityManager = entityManager
		this._GameDataSystem = gameDataSystem
		this._PrefabCollectionSystem = prefabCollectionSystem
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>>()

		dictionary..ctor()
		this._CachedRecipeRequirements = dictionary

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local12 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local12) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent
		endif
        

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		this._CanvasRect = component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void SetAnchor(ProjectM.UI.AnchorPreset anchorPreset)
		System.Int32 local2 = anchorPreset.value__

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.RectTransformExtensions.SetAnchor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void SetPivot(ProjectM.UI.PivotPresets pivotPresets)
		System.Int32 local2 = pivotPresets.value__

		UnityEngine.RectTransform rect = base.Rect

		ProjectM.UI.RectTransformExtensions.SetPivot()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	UnityEngine.RectTransform FindMainParent(UnityEngine.GameObject gameObject)

		UnityEngine.Transform transform = gameObject.transform

		UnityEngine.Transform parent = transform.parent
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(parent, local7) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Transform parent2 = transform.parent
		endif
        

		UnityEngine.RectTransform component = transform.GetComponent<UnityEngine.RectTransform>()
		return component
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Boolean SetTooltip(UnityEngine.Vector3 position, UnityEngine.Sprite icon, StunLocalization.LocalizationKey text, System.String type, System.String desc, System.String subText, System.Nullable`1<ProjectM.UI.ItemSetInfo> itemSetInfo, System.Nullable`1<ProjectM.UI.StatsInfo> statsInfo, System.Nullable`1<ProjectM.UI.BloodBuffInfo> bloodBuffInfo, System.Nullable`1<ProjectM.RecipeData> repairRecipeData, System.Boolean showAmount, System.Boolean showSalvageListHeader, System.Nullable`1<ProjectM.UI.BloodPotionInfo> bloodPotionInfo, System.Boolean isRelic)
		ulong local15 = 0
		ulong local17 = 0
		  = local15.
		  = local15.
		  = local15.
		  = local15.
		System.Single single = position.z

		this.SetData()
		ProjectM.UI.FakeTooltip _AdditionalTooltip = this._AdditionalTooltip

		UnityEngine.GameObject gameObject = _AdditionalTooltip.gameObject
		ulong local24 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local24) //(GameObject gameObject, Boolean isActive)
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Boolean SetTooltip(UnityEngine.Vector3 position, ProjectM.PrefabGUID entry, System.Nullable`1<Unity.Entities.Entity> localPlayer, System.Nullable`1<Unity.Entities.Entity> entity, System.String subText, System.Collections.Generic.List`1<CostData> requirements, System.Nullable`1<ProjectM.RecipeData> repairRecipeData, System.Boolean showAmount, System.Nullable`1<Unity.Entities.Entity> container, System.Nullable`1<Unity.Entities.Entity> localUser, System.Boolean showSalvageListHeader, System.Nullable`1<ProjectM.UI.BloodPotionInfo> bloodPotionInfo)
		System.Int32 local13 = entry.GuidHash
		ulong local15 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		ulong local21 = 0

		[instruction error - managed method being called is null]

		ProjectM.PrefabGUID valueOrDefault = NativeHashMapExtensions.GetValueOrDefault<ProjectM.PrefabGUID, Unity.Entities.Entity>()
		ProjectM.GameDataSystem _GameDataSystem = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem.ManagedDataRegistry

		ProjectM.ManagedBlueprintData orDefault = _GameDataSystem.GetOrDefault<ProjectM.ManagedBlueprintData>()
		ProjectM.GameDataSystem _GameDataSystem2 = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem2.ManagedDataRegistry

		ProjectM.ManagedItemData orDefault2 = _GameDataSystem2.GetOrDefault<ProjectM.ManagedItemData>()
		ProjectM.GameDataSystem _GameDataSystem3 = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem3.ManagedDataRegistry

		ProjectM.ManagedAbilityGroupData orDefault3 = _GameDataSystem3.GetOrDefault<ProjectM.ManagedAbilityGroupData>()
		ProjectM.GameDataSystem _GameDataSystem4 = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry4 = _GameDataSystem4.ManagedDataRegistry
		ulong local41 = 0

		ProjectM.ManagedPerkData orDefault4 = _GameDataSystem4.GetOrDefault<ProjectM.ManagedPerkData>()
		ProjectM.GameDataSystem _GameDataSystem5 = this._GameDataSystem

		System.Boolean boolean = _GameDataSystem4.TryGetValue(local13, local41) //(TKey key, TValue& item)

		System.Nullable`1<ProjectM.UI.DurabilityInfo> nullable = ProjectM.UI.GameplayHelper.TryGetDurability()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem
		ProjectM.GameDataSystem _GameDataSystem6 = this._GameDataSystem
		  = local13.
		  = local13.
		System.Boolean has_value = localPlayer.has_value

		System.Nullable`1<ProjectM.UI.RepairCost> nullable2 = ProjectM.UI.GameplayHelper.TryGetRepairCost()

		if ( != local15)

		    Unity.Entities.Entity value = _GameDataSystem4.Value

		    System.Boolean boolean2 = .HasComponent<ProjectM.Shared.Relic>(value) //(Entity entity)
		else
		endif
        

		System.Nullable`1<ProjectM.UI.ItemLevel> nullable3 = ProjectM.UI.GameplayHelper.TryGetItemLevel()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem3 = this._PrefabCollectionSystem
		  = nullable3.

		System.Nullable`1<ProjectM.UI.ItemSetInfo> nullable4 = ProjectM.UI.GameplayHelper.TryGetItemSet()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem4 = this._PrefabCollectionSystem
		  = nullable4.

		System.Nullable`1<ProjectM.UI.StatsInfo> nullable5 = ProjectM.UI.GameplayHelper.TryGetStatsInfo()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem5 = this._PrefabCollectionSystem

		System.Nullable`1<ProjectM.UI.UnlockInfo> nullable6 = ProjectM.UI.GameplayHelper.TryGetUnlockInfo()
		ulong local71 = 0
		  = local71.

		Unity.Entities.Entity item = .Item

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodItemSource>()

		if (boolean3 == False)
            goto INSN_181266423
        endif
		  = boolean3.

		Unity.Entities.Entity item2 = .Item

		System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.CharacterHUD>()

		if (boolean4 == False)
            goto INSN_181266423
        endif
		ulong local78 = 0

		..ctor(item2) //(T value)

		INSN_181266423:

		if (local78 == 0)
            goto INSN_18126646C
        endif
		System.Int32 32 = 32

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)
            goto INSN_18126646C
        endif

		INSN_18126646C:
		ProjectM.UI.FakeTooltip _AdditionalTooltip = this._AdditionalTooltip
		ulong local85 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(_AdditionalTooltip, local85) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_18126680F
        endif
		ulong local87 = 0

		System.Boolean boolean6 = .HasComponent<ProjectM.EquippableData>()

		if (boolean6 == False)
            goto INSN_1812667E9
        endif

		if ( == local15)
            goto INSN_1812667E9
        endif

		ProjectM.EquippableData componentData = .GetComponentData<ProjectM.EquippableData>()

		Unity.Entities.Entity value2 = localPlayer.Value

		Unity.Entities.Entity componentData2 = localPlayer.GetComponentData<ProjectM.Equipment>()
		localPlayer. = constant87
		  = componentData2.
		localPlayer. = 
		  = componentData2.
		localPlayer. = constant87
		  = componentData2.
		localPlayer. = 
		  = componentData2.
		localPlayer. = constant87
		  = componentData2.
		localPlayer. = 
		  = componentData2.
		localPlayer. = constant87
		  = componentData2.
		localPlayer. = constant87
		localPlayer.value = constant88
		  = componentData2.
		localPlayer. = constant87
		  = componentData2.
		localPlayer. = constant88
		  = componentData2.
		localPlayer. = constant87
		  = componentData2.
		localPlayer. = constant88
		  = componentData2.
		localPlayer. = constant87
		  = componentData2.
		localPlayer. = componentData2

		System.Boolean isEquipped = localPlayer.IsEquipped(local87) //(EquipmentType equipmentType)

		if (isEquipped == False)
            goto INSN_1812667E6
        endif

		ProjectM.PrefabGUID equipmentItemId = localPlayer.GetEquipmentItemId(local87) //(EquipmentType equipmentType)
		System.Int32 local99 = equipmentItemId.GuidHash

		ProjectM.NetworkedEntity equipmentEntity = localPlayer.GetEquipmentEntity(local87) //(EquipmentType equipmentType)

		if ( == local15)
            goto INSN_181266646
        endif

		Unity.Entities.Entity value3 = localPlayer.Value

		System.Boolean isEquipped2 = localPlayer.IsEquipped(value3) //(Entity itemEntity)

		if (isEquipped2 != False)
            goto INSN_1812667E6
        endif

		INSN_181266646:

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		Unity.Entities.Entity syncedEntityOrNull = localPlayer.GetSyncedEntityOrNull()
		ulong local112 = 0

		local112..ctor(syncedEntityOrNull) //(T value)
		ulong local113 = 0
		ulong local114 = 0

		System.Boolean boolean7 = local112.SetTooltip()

		INSN_1812667E6:
		ulong local117 = 0

		INSN_1812667E9:
		ProjectM.UI.FakeTooltip _AdditionalTooltip2 = this._AdditionalTooltip

		UnityEngine.GameObject gameObject = _AdditionalTooltip2.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local117) //(GameObject gameObject, Boolean isActive)

		INSN_18126680F:

		System.Boolean boolean8 = .HasComponent<ProjectM.RecipeOutputBuffer>()

		if (boolean8 == False)
            goto INSN_1812668FB
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1812668FB
        endif
		ProjectM.GameDataSystem _GameDataSystem7 = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry5 = _GameDataSystem7.ManagedDataRegistry
		ulong local128 = 0

		ProjectM.RecipeOutputBuffer item3 = _GameDataSystem7.Item
		ulong local130 = 0
		ProjectM.PrefabGUID local131 = item3.Guid

		ProjectM.ManagedItemData orDefault5 = _GameDataSystem7.GetOrDefault<ProjectM.ManagedItemData>(local131, local130) //(PrefabGUID prefabGUID, T defaultValue)
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem6 = this._PrefabCollectionSystem
		ulong local135 = 0

		ProjectM.RecipeOutputBuffer item4 = _GameDataSystem7.Item
		ProjectM.PrefabGUID local137 = item4.Guid

		ProjectM.PrefabGUID valueOrDefault2 = NativeHashMapExtensions.GetValueOrDefault<ProjectM.PrefabGUID, Unity.Entities.Entity>()

		INSN_1812668FB:
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem7 = this._PrefabCollectionSystem
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>> _CachedRecipeRequirements = this._CachedRecipeRequirements
		  = valueOrDefault2.
		  = valueOrDefault2.

		System.Collections.Generic.List`1<CostData> list = ProjectM.UI.GameplayHelper.TryGetRequirements()

		if (orDefault5 == 0)
            goto INSN_181266998
        endif

		INSN_181266998:

		if (list == 0)
            goto INSN_1812669A7
        endif
		  = list.

		INSN_1812669A7:

		if (local15 == 0)
            goto INSN_1812669B6
        endif
		  = local15.

		INSN_1812669B6:

		if (_CachedRecipeRequirements == 0)
            goto INSN_1812669C5
        endif

		INSN_1812669C5:

		if (_PrefabCollectionSystem7 == 0)
            goto INSN_1812669D4
        endif

		INSN_1812669D4:

		if (orDefault5 == 0)
            goto INSN_1812669F4
        endif

		INSN_1812669F4:

		if (list == 0)
            goto INSN_1812669FF
        endif

		INSN_1812669FF:

		if (local15 == 0)
            goto INSN_181266A0B
        endif
		  = local15.

		INSN_181266A0B:

		if (_CachedRecipeRequirements == 0)
            goto INSN_181266A16
        endif

		INSN_181266A16:

		if (_PrefabCollectionSystem7 == 0)
            goto INSN_181266A21
        endif

		INSN_181266A21:

		if (orDefault5 != 0)
            goto INSN_181266B6D
        endif

		if (list != 0)
            goto INSN_181266B26
        endif

		if (local15 != 0)
            goto INSN_181266AE2
        endif

		if (_PrefabCollectionSystem7 != 0)
            goto INSN_181266ADC
        endif

		System.Boolean boolean9 = .HasComponent<ProjectM.AbilityTooltipData>()

		if (boolean9 == False)
            goto INSN_181266BA3
        endif

		ProjectM.AbilityTooltipData componentData3 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>()

		StunLocalization.LocalizedString localizedString = .Build()

		INSN_181266ADC:

		INSN_181266AE2:

		StunLocalization.LocalizedString localizedString2 = .Build()

		INSN_181266B26:
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem8 = this._PrefabCollectionSystem

		Unity.Entities.Entity item5 = .Item
		local13 += 32

		INSN_181266B6D:

		StunLocalization.LocalizedString localizedString3 = .Build()

		INSN_181266BA3:

		if (constant51 != 0)
            goto INSN_181266DEB
        endif

		if (constant51 == 0)
            goto INSN_181266E04
        endif

		if (constant51 != 0)
            goto INSN_181266C65
        endif

		if ("" > 7)
            goto INSN_181266C46
        endif
		 += constant139

		INSN_181266C46:

		System.String string = StunLocalization.Localization.Get()

		INSN_181266C65:
		ulong local175 = 0
		ProjectM.ItemCategorySettings itemCategorySettings = this.ItemCategorySettings
		System.Collections.Generic.List`1<ProjectM.ItemCategoryData> itemCategories = itemCategorySettings.ItemCategories

		if (local15 >= )
            goto INSN_181266DE2
        endif
		System.Collections.Generic.List`1<ProjectM.ItemCategoryData> itemCategories2 = itemCategorySettings.ItemCategories
		ulong local179 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = itemCategories2._items
		T t = _items[local15]
		T t2 = _items[local15]

		if (local175 != 0)
            goto INSN_181266D84
        endif

		System.String string2 = StunLocalization.Localization.Get()

		System.String string3 = System.String.Concat("", string2) //(String str0, String str1)

		INSN_181266D84:

		System.String string4 = StunLocalization.Localization.Get()

		System.String string5 = System.String.Concat("", ", ", string4) //(String str0, String str1, String str2)
		local15 += 32
		ProjectM.ItemCategorySettings itemCategorySettings2 = this.ItemCategorySettings
		 += 1

		INSN_181266DE2:

		INSN_181266DEB:

		System.String string6 = ProjectM.UI.GameplayHelper.TryGetBlueprintTypeName()

		INSN_181266E04:

		if ("" == 0)
            goto INSN_181266E47
        endif

		System.Boolean soulBound = .SoulBound

		if (soulBound == False)
            goto INSN_181266E47
        endif
		ulong local199 = 0

		System.String string7 = StunLocalization.Localization.Get()

		INSN_181266E47:
		ProjectM.GameDataSystem _GameDataSystem8 = this._GameDataSystem

		System.Boolean boolean10 = .TryGetValue(local13, local199) //(TKey key, TValue& item)

		if (boolean10 == False)
            goto INSN_181266F4A
        endif
		System.Int32 1 = 1
		StunLocalization.LocalizedKeyValue[] local207 = new StunLocalization.LocalizedKeyValue[0]

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		ulong local210 = 0
		local207[0] = constant165
		local207[0] = local211
		local207[0] = local212
		local207[0] = local213

		System.Boolean boolean11 = .Set(local210, local207) //(LocalizationKey key, LocalizedKeyValue[] values)

		INSN_181266F4A:
		ProjectM.GameDataSystem _GameDataSystem9 = this._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry6 = _GameDataSystem9.ManagedDataRegistry

		System.Boolean boolean12 = _GameDataSystem9.TryGet<ProjectM.ManagedTechData>()

		if (boolean12 == False)
            goto INSN_181267338
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.String GetItemCategoryString(ProjectM.ItemCategory itemCategory)
		ProjectM.ItemCategorySettings itemCategorySettings = this.ItemCategorySettings
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.ItemCategoryData> itemCategories = itemCategorySettings.ItemCategories

		if (local3 < )
		    System.Collections.Generic.List`1<ProjectM.ItemCategoryData> itemCategories2 = itemCategorySettings.ItemCategories
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = itemCategories2._items
		    _items += local3
		    T local9 = _items[2]

		    if ("{il2cpp array field local8->}" != itemCategory)
		        T local10 = _items[0]
		        T local12 = _items[2]

		        if (local4 == 0)

		            System.String string = StunLocalization.Localization.Get()

		            System.String string2 = System.String.Concat("", string) //(String str0, String str1)
		        else

		            System.String string3 = StunLocalization.Localization.Get()

		            System.String string4 = System.String.Concat("", ", ", string3) //(String str0, String str1, String str2)
		        endif
                
		    endif
            
		    ProjectM.ItemCategorySettings itemCategorySettings2 = this.ItemCategorySettings
		    local3 += 1
		    local3 += 32
		endif
        
		return ""
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.String GetItemTypeString(ProjectM.ItemType itemType)

		if (itemType <= 7)
		    System.Int32 local2 = itemType.value__
		    itemType += constant2
		else
		    StunLocalization.LocalizationKey lKey_Stackable = this.LKey_Stackable
		endif
        
		System.Int64 local12 = 1

		System.String string = StunLocalization.Localization.Get()
		return string
		string += 
		 += 
		local12 += 
		 += 



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void SetData(UnityEngine.Vector3 position, System.Collections.Generic.List`1<CostData> requirements, UnityEngine.Sprite icon, StunLocalization.LocalizationKey name, System.String type, System.String description, System.String subText, System.Nullable`1<ProjectM.UI.ItemLevel> itemLevel, System.Nullable`1<ProjectM.UI.ItemSetInfo> itemSetInfo, System.Nullable`1<ProjectM.UI.StatsInfo> statsInfo, System.Nullable`1<ProjectM.UI.UnlockInfo> unlockInfo, System.Nullable`1<ProjectM.UI.DurabilityInfo> durabilityInfo, System.Nullable`1<ProjectM.UI.RepairCost> repairCost, System.Nullable`1<ProjectM.UI.BloodBuffInfo> bloodInfo, System.Boolean showAmount, System.Nullable`1<StunLocalization.LocalizationKey> VBloodName, System.Boolean showSalvageListHeader, System.Nullable`1<ProjectM.UI.BloodPotionInfo> bloodPotionInfo, System.Boolean isRelic)
		ulong local21 = 0
		ulong local23 = 0

		UnityEngine.GameObject gameObject = base.gameObject
		System.Int64 local26 = 1

		StunShared.UI.UIHelper.SetActive(gameObject, local26) //(GameObject gameObject, Boolean isActive)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		System.Single single2 = position.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean == False)

		    UnityEngine.RectTransform rect = base.Rect
		    ulong local35 = 0

		    UnityEngine.Vector2 zero2 = UnityEngine.Vector2.zero

		    rect.anchoredPosition = zero2
		else

		    UnityEngine.RectTransform rect2 = base.Rect
		    System.Single single3 = position.z

		    rect2.set_position()
		    System.Int64 local42 = 4
		    UnityEngine.Vector3[] local43 = new UnityEngine.Vector3[4]

		    UnityEngine.RectTransform rect3 = base.Rect

		    rect3.GetWorldCorners(local43) //(Vector3[] fourCornersArray)
		    System.Single single4 = position.z

		    UnityEngine.RectTransform rect4 = base.Rect

		    UnityEngine.Vector3 position = .position
		    System.Single single5 = position.z

		    System.Boolean boolean2 = UnityEngine.Vector3.op_Inequality()

		    if (boolean2 != False)

		        UnityEngine.RectTransform rect5 = base.Rect

		        rect5.set_position()
		    endif
            
		    UnityEngine.UI.Image icon = this.Icon

		    UnityEngine.GameObject gameObject2 = icon.gameObject
		    ulong local63 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(icon, local63) //(Object x, Object y)

		    StunShared.UI.UIHelper.SetActive(gameObject2, boolean3) //(GameObject gameObject, Boolean isActive)
		    UnityEngine.UI.Image icon2 = this.Icon

		    icon2.sprite = icon
		    LocalizedText name = this.Name

		    name.Set()
		    LocalizedText name2 = this.Name

		    T value = .Value

		    System.String string = StunLocalization.Localization.Get()

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		    name2.SetKeyValue()
		    LocalizedText type = this.Type

		    type.ForceSet("name") //(String text)
		    LocalizedText desc = this.Desc

		    UnityEngine.GameObject gameObject3 = desc.gameObject

		    [instruction error - managed method being called is null]
		    System.Boolean local89 = gameObject3 == 0

		    StunShared.UI.UIHelper.SetActive(gameObject3, local89) //(GameObject gameObject, Boolean isActive)

		    [instruction error - managed method being called is null]

		    if (gameObject3 != 0)
                goto INSN_1812630DA
            endif
		    LocalizedText desc2 = this.Desc

		    desc2.ForceSet()

		    INSN_1812630DA:
		    LocalizedText subText = this.SubText

		    UnityEngine.GameObject gameObject4 = subText.gameObject

		    [instruction error - managed method being called is null]
		    System.Boolean local98 = gameObject4 == 0

		    StunShared.UI.UIHelper.SetActive(gameObject4, local98) //(GameObject gameObject, Boolean isActive)

		    [instruction error - managed method being called is null]

		    if (gameObject4 != 0)
                goto INSN_181263177
            endif
		    LocalizedText subText2 = this.SubText

		    StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		    subText2.SetKeyValue()

		    INSN_181263177:
		    LocalizedText durability = this.Durability
		    ulong local109 = 0

		    UnityEngine.GameObject gameObject5 = durability.gameObject
		      = subText2.

		    StunShared.UI.UIHelper.SetActive(gameObject5, local109) //(GameObject gameObject, Boolean isActive)

		    if ( != local21)
                goto INSN_1812631C5
            endif
		    LocalizedText repair = this.Repair

		    UnityEngine.GameObject gameObject6 = repair.gameObject

		    INSN_1812631C5:
		    LocalizedText durability2 = this.Durability

		    T value2 = .Value
		      = .

		    if (constant120 == 0)
                goto INSN_1812631FA
            endif

		    INSN_1812631FA:
		    StunLocalization.LocalizationKey lKey_Durability = this.LKey_Durability
		    System.Int64 local120 = 2
		    StunLocalization.LocalizedKeyValue[] local121 = new StunLocalization.LocalizedKeyValue[2]

		    T value3 = .Value
		      = .

		    ProjectM.UI.DurabilityInfo value4 = .get_Value()
		    local121[0] = constant131
		      = value4.
		    local121[0] = local107
		      = value4.
		    local121[0] = constant131
		      = value4.
		    local121[0] = local107

		    T value5 = .Value
		      = .

		    ProjectM.UI.DurabilityInfo value6 = .get_Value()
		    local121[8] = constant137
		      = value6.
		    local121[8] = local107
		      = value6.
		    local121[8] = constant137
		      = value6.
		    local121[8] = local107

		    durability2.Set(lKey_Durability, local121) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)

		    T value7 = .Value
		      = .

		    T value8 = .Value
		      = .

		    T value9 = .Value
		      = .

		    if (local23 >= constant137)
                goto INSN_181263402
            endif

		    UnityEngine.Color yellow = UnityEngine.Color.yellow

		    INSN_181263402:

		    UnityEngine.Color red = UnityEngine.Color.red
		    LocalizedText durability3 = this.Durability

		    durability3.SetColor()
		    LocalizedText repair2 = this.Repair

		    UnityEngine.GameObject gameObject7 = repair2.gameObject

		    T value10 = .Value
		      = .

		    StunShared.UI.UIHelper.SetActive()
		    UnityEngine.GameObject repairCostParent = this.RepairCostParent
		    ulong local151 = 0

		    UnityEngine.GameObject gameObject8 = repairCostParent.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject8, local151) //(GameObject gameObject, Boolean isActive)

		    if ( == local21)
                goto INSN_181263796
            endif
		    System.Collections.Generic.List`1<ProjectM.UI.WorkstationRequirementEntry> repairCostList = this.RepairCostList
		    System.Int64 local155 = 32

		    while (local21 < )
		        ulong local156 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = repairCostList._items
		         local158 = _items[local155]

		        ProjectM.UI.RepairCost value11 = local156.Value

		        if (value11 != 0)

		            ProjectM.UI.RepairCost value12 = local156.Value

		            if ( > local21)

		                UnityEngine.GameObject gameObject9 = local158.gameObject
		                System.Int64 local164 = 1

		                StunShared.UI.UIHelper.SetActive(gameObject9, local164) //(GameObject gameObject, Boolean isActive)

		                ProjectM.UI.RepairCost value13 = gameObject9.Value
		                ulong local166 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                  = value13.
		                  = .

		                local166.set_sprite()
		                  = .

		                local166.Set()
		                  = .

		                System.String string2 = local166.ToString()

		                System.String string3 = local166.ToString()

		                System.String string4 = System.String.Concat(string2, "/", string3) //(String str0, String str1, String str2)

		                value13.ForceSet(string4) //(String text)

		                if (value13 != 0)

		                    if (value13 > 0)
		                          = .

		                        UnityEngine.Color yellow2 = UnityEngine.Color.yellow

		                        string2.SetColor()
		                          = .

		                        UnityEngine.Color yellow3 = UnityEngine.Color.yellow

		                        string2.SetColor()
		                    else
		                          = .

		                        UnityEngine.Color green = UnityEngine.Color.green

		                        string2.SetColor()
		                          = .

		                        UnityEngine.Color green2 = UnityEngine.Color.green
		                    endwhile
                            
		                    goto INSN_1812655E1
                            
		                      = .

		                    UnityEngine.Color red2 = UnityEngine.Color.red

		                    string2.SetColor()
		                      = .

		                    UnityEngine.Color red3 = UnityEngine.Color.red
		                endif
                        

		                UnityEngine.GameObject gameObject10 = local158.gameObject
		                ulong local200 = 0

		                StunShared.UI.UIHelper.SetActive(gameObject10, local200) //(GameObject gameObject, Boolean isActive)
		            endif
                    
		            local21 += 1
		            System.Collections.Generic.List`1<ProjectM.UI.WorkstationRequirementEntry> repairCostList2 = this.RepairCostList
		            local155 += 8
		            local21 += 40
		        endwhile
                
		        LocalizedText itemLevel = this.ItemLevel
		        ulong local203 = 0

		        UnityEngine.GameObject gameObject11 = itemLevel.gameObject
		          = repairCostList2.

		        StunShared.UI.UIHelper.SetActive(gameObject11, local203) //(GameObject gameObject, Boolean isActive)

		        if ( == local21)
                    goto INSN_181263AF1
                endif

		        ProjectM.UI.ItemLevel value14 = repairCostList2.Value

		        if (value14 != 0)
                    goto INSN_181263942
                endif

		        ProjectM.UI.ItemLevel value15 = repairCostList2.Value
		        LocalizedText itemLevel2 = this.ItemLevel
		        System.Int64 local209 = 1

		        if (value15 != 0)
                    goto INSN_1812638C8
                endif
		        StunLocalization.LocalizedKeyValue[] local211 = new StunLocalization.LocalizedKeyValue[1]

		        ProjectM.UI.ItemLevel value16 = repairCostList2.Value
		        System.Int32 1 = 1

		        [instruction error - managed method being called is null]

		        System.String string5 = repairCostList2.ToString("N0") //(String format)

		        StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		        local211[0] = constant200
		        local211[0] = local219
		        local211[0] = local220
		        local211[0] = local221

		        INSN_1812638C8:
		          = new [0]

		        ProjectM.UI.ItemLevel value17 = repairCostList2.Value
		        System.Int32 2 = 2

		        [instruction error - managed method being called is null]

		        System.String string6 = repairCostList2.ToString("N0") //(String format)

		        StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()

		        INSN_181263942:
		        System.Int64 local228 = 1
		        LocalizedText itemLevel3 = this.ItemLevel
		        StunLocalization.LocalizationKey itemLevel_Gear = this.ItemLevel_Gear
		        StunLocalization.LocalizedKeyValue[] local231 = new StunLocalization.LocalizedKeyValue[1]

		        ProjectM.UI.ItemLevel value18 = repairCostList2.Value

		        [instruction error - managed method being called is null]

		        System.String string7 = repairCostList2.ToString("N0") //(String format)

		        StunLocalization.LocalizedKeyValue localizedKeyValue5 = StunLocalization.LocalizedKeyValue.Create()
		        local231[0] = constant215
		        local231[0] = local240
		        local231[0] = local241
		        local231[0] = local242

		        itemLevel3.Set(itemLevel_Gear, local231) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)

		        ProjectM.UI.ItemLevel value19 = repairCostList2.Value
		        ProjectM.UI.ItemLevelRaritySettings itemLevelRaritySettings = this.ItemLevelRaritySettings
		        System.Collections.Generic.List`1<UnityEngine.Color> itemRarityColors = itemLevelRaritySettings.ItemRarityColors
		        System.Single local247 =  / 100
		        System.Int32 _size = itemRarityColors._size

		        if (itemLevel_Gear != local23)
                    goto INSN_181263AA1
                endif

		        if (_size == 1)
                    goto INSN_181263AEC
                endif

		        INSN_181263AA1:

		        if (_size != 1)
                    goto INSN_181263ADC
                endif

		        if (_size == 1)
                    goto INSN_181263AEC
                endif

		        INSN_181263ADC:

		        INSN_181263AEC:

		        INSN_181263AF1:
		        LocalizedText name3 = this.Name
		        ProjectM.UI.ItemLevelRaritySettings itemLevelRaritySettings2 = this.ItemLevelRaritySettings
		        System.Collections.Generic.List`1<UnityEngine.Color> itemRarityColors2 = itemLevelRaritySettings2.ItemRarityColors
		        ulong local252 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        UnityEngine.GameObject CachedGameObject = itemLevel3.<CachedGameObject>k__BackingField
		          = CachedGameObject.
		        ulong local254 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        itemLevel3 += itemLevel3

		        name3.SetColor()
		        LocalizedText bloodPotion = this.BloodPotion

		        UnityEngine.GameObject gameObject12 = bloodPotion.gameObject

		        StunShared.UI.UIHelper.SetActive()

		        if ( == local21)
                    goto INSN_181263CEB
                endif
		        LocalizedText bloodPotion2 = this.BloodPotion

		        T value20 = gameObject12.Value
		          = .

		        System.String string8 = StunLocalization.Localization.Get()

		        StunLocalization.LocalizedKeyValue localizedKeyValue6 = StunLocalization.LocalizedKeyValue.Create()

		        bloodPotion2.SetKeyValue()
		        LocalizedText bloodPotion3 = this.BloodPotion

		        T value21 = .Value
		          = .

		        System.String string9 = .ToString("N0") //(String format)

		        System.String string10 = System.String.Concat(string9, "%") //(String str0, String str1)

		        StunLocalization.LocalizedKeyValue localizedKeyValue7 = StunLocalization.LocalizedKeyValue.Create(string9, "quality") //(String key, String value)

		        bloodPotion3.SetKeyValue()

		        INSN_181263CEB:
		        System.Collections.Generic.List`1<ProjectM.UI.TooltipBloodBuffEntry> tooltipBloodBuffEntryList = this.TooltipBloodBuffEntryList

		        if ( > local21)
                    goto INSN_181263D08
                endif
		        ulong local288 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()

		        INSN_181263D08:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void SetTooltipPosition(UnityEngine.Vector3 position)

		UnityEngine.RectTransform rect = base.Rect
		System.Single single = position.z

		rect.set_position()
		UnityEngine.Vector3[] local6 = new UnityEngine.Vector3[4]

		UnityEngine.RectTransform rect2 = base.Rect

		rect2.GetWorldCorners(local6) //(Vector3[] fourCornersArray)
		System.Single single2 = position.z

		UnityEngine.RectTransform rect3 = base.Rect

		UnityEngine.Vector3 position = .position
		System.Single single3 = position.z

		System.Boolean boolean = UnityEngine.Vector3.op_Inequality()

		if (boolean != False)

		    UnityEngine.RectTransform rect4 = base.Rect

		    rect4.set_position()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void DisableTooltip()

		UnityEngine.GameObject gameObject = base.gameObject
		ulong local4 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.FakeTooltip
	System.Void .ctor()

		base..ctor()
		return


