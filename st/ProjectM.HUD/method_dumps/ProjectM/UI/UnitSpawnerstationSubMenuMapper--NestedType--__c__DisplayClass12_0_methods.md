Type: <>c__DisplayClass12_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper/<>c__DisplayClass12_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnitSpawnerstationSubMenuMapper/<>c__DisplayClass12_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.UnitSpawnerstationSubMenu menu)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 112 = 112
		System.Int32 96 = 96
		ulong local10 = 0
		ulong local11 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.UnitSpawnerstationSubMenuMapper/UnitSpawnerstationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.UI.UnitSpawnerstationSubMenuMapper/UnitSpawnerstationTarget componentData = .GetComponentData<ProjectM.UI.UnitSpawnerstationSubMenuMapper/UnitSpawnerstationTarget>(menuEntity) //(Entity entity)
		endif
        
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this3 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas = <>4__this3._BonusDatas

		_BonusDatas.Clear()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this4 = this.<>4__this
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> _RecipesDatas = <>4__this4._RecipesDatas

		_RecipesDatas.Clear()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this5 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas = <>4__this5._InputDatas

		_InputDatas.Clear()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this6 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas = <>4__this6._OutputDatas

		_OutputDatas.Clear()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this7 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this7.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.UnitSpawnerstation>(local10) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1804ACC74
        endif
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this8 = this.<>4__this

		Unity.Entities.EntityManager entityManager4 = <>4__this8.EntityManager

		System.Boolean boolean3 = .HasComponent<ProjectM.CastleWorkstation>(local10) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1804ACC74
        endif
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this9 = this.<>4__this

		Unity.Entities.EntityManager entityManager5 = <>4__this9.EntityManager

		ProjectM.UnitSpawnerstation componentData2 = <>4__this9.GetComponentData<ProjectM.UnitSpawnerstation>()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this10 = this.<>4__this
		  = componentData2.

		Unity.Entities.EntityManager entityManager6 = <>4__this10.EntityManager

		ProjectM.CastleWorkstation componentData3 = <>4__this10.GetComponentData<ProjectM.CastleWorkstation>()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this11 = this.<>4__this
		ProjectM.WorkstationLevel workstationLevel = componentData3.WorkstationLevel

		Unity.Entities.EntityManager entityManager7 = <>4__this11.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> buffer = .GetBuffer<ProjectM.InventoryBuffer>()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this12 = this.<>4__this

		Unity.Entities.EntityManager entityManager8 = <>4__this12.EntityManager
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this13 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas2 = <>4__this13._InputDatas
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem

		ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager8, local10, gameDataSystem, _InputDatas2) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this14 = this.<>4__this

		Unity.Entities.EntityManager entityManager9 = <>4__this14.EntityManager
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this15 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas2 = <>4__this15._OutputDatas
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ItemGridSelectionEntry.CreateSpawnedUnitsSlotDatas(entityManager9, local10, gameDataSystem2, _OutputDatas2) //(EntityManager entityManager, Entity station, GameDataSystem gameDataSystem, List`1 output)
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this16 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas3 = <>4__this16._OutputDatas
		System.Int32 _size = _OutputDatas3._size

		if ( <= _size)
            goto INSN_1804AC21C
        endif
		 -= _size

		if ( <= 0)
            goto INSN_1804AC21C
        endif
		System.Int32 112 = 112
		ulong local67 = 0
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this17 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas4 = <>4__this17._OutputDatas

		_OutputDatas4.Add(local67) //(T item)
		local4 += 1
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this18 = this.<>4__this

		INSN_1804AC21C:
		ulong local71 = 0

		Unity.Entities.EntityManager entityManager10 = <>4__this18.EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local10) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1804AC2EA
        endif
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this19 = this.<>4__this

		Unity.Entities.EntityManager entityManager11 = <>4__this19.EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData4 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this20 = this.<>4__this
		  = componentData4.
		ulong local80 = 0

		Unity.Entities.EntityManager entityManager12 = <>4__this20.EntityManager

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>(entityManager12, local80, local10) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean5 == False)
            goto INSN_1804AC2EA
        endif

		System.Boolean isProcessing = entityManager12.IsProcessing
		System.Int64 local85 = 1

		INSN_1804AC2EA:
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this21 = this.<>4__this

		Unity.Entities.EntityManager entityManager13 = <>4__this21.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer2 = .GetBuffer<ProjectM.StationBonusBuffer>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1804AC61C
        endif

		ProjectM.StationBonusBuffer item = .Item
		ProjectM.GameDataSystem gameDataSystem3 = this.gameDataSystem
		ProjectM.PrefabGUID local94 = item.StationBonusGuid

		System.Boolean boolean6 = gameDataSystem3.TryGetValue()

		if (boolean6 == False)
            goto INSN_1804AC600
        endif
		ProjectM.GameDataSystem gameDataSystem4 = this.gameDataSystem
		ulong local97 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem4.ManagedDataRegistry

		System.Boolean boolean7 = .TryGet<ProjectM.ManagedStationBonusData>(local97, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean7 == False)
            goto INSN_1804AC600
        endif

		if ( == 0)
            goto INSN_1804AC419
        endif

		if ( == 0)
            goto INSN_1804AC40F
        endif

		if ( == 0)
            goto INSN_1804AC405
        endif

		if (constant126 != 1)
            goto INSN_1804AC421
        endif

		INSN_1804AC405:

		INSN_1804AC40F:

		INSN_1804AC419:

		INSN_1804AC421:

		ProjectM.UI.GameplayHelper.TryGetCastleFloorName()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this22 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas2 = <>4__this22._BonusDatas
		System.Int32 127 = 127
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.

		_BonusDatas2.Add(local4) //(T item)

		INSN_1804AC600:
		local4 += 1

		System.Int32 length2 = _BonusDatas2.Length

		INSN_1804AC61C:

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this23 = this.<>4__this

		Unity.Entities.EntityManager entityManager14 = <>4__this23.EntityManager

		ProjectM.StationServants componentData5 = .GetComponentData<ProjectM.StationServants>(local10) //(Entity entity)
		ProjectM.GameDataSystem gameDataSystem5 = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = gameDataSystem5.<StationBonusLookupMap>k__BackingField

		System.Single resourceRequirementsMultiplier = .GetResourceRequirementsMultiplier(local10, StationBonusLookupMap, local85) //(DynamicBuffer`1 bonuses, NativeHashMap`2 stationBonusLookupMap, Boolean hasBloodSource)
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this24 = this.<>4__this

		Unity.Entities.EntityManager entityManager15 = <>4__this24.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer3 = .GetBuffer<ProjectM.RefinementstationRecipesBuffer>()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_1804AC8F8
        endif

		ProjectM.RefinementstationRecipesBuffer item2 = .Item
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this25 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem = <>4__this25._GameDataSystem
		ProjectM.PrefabGUID local125 = item2.RecipeGuid

		System.Boolean boolean8 = <>4__this25.TryGetValue()

		if (boolean8 == False)
            goto INSN_1804AC8DC
        endif

		Unity.Entities.DynamicBuffer`1<T> item3 = .Item

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_1804AC7FE
        endif

		ProjectM.RecipeOutputBuffer item4 = .Item
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this26 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem2 = <>4__this26._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem2.ManagedDataRegistry
		ProjectM.PrefabGUID local134 = item4.Guid

		System.Boolean boolean9 = .TryGet<ProjectM.ManagedItemData>()
		local4 += 1

		System.Int32 length5 = .Length

		INSN_1804AC7FE:

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this27 = this.<>4__this
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> _RecipesDatas2 = <>4__this27._RecipesDatas

		[instruction error - managed method being called is null]

		_RecipesDatas2.Add()

		INSN_1804AC8DC:
		local4 += 1

		System.Int32 length6 = _RecipesDatas2.Length

		INSN_1804AC8F8:

		[instruction error - managed method being called is null]

		if (length6 != 0)
            goto INSN_1804ACF07
        endif
		ProjectM.UI.CraftingProgress refinementProgress = menu.RefinementProgress

		UnityEngine.GameObject gameObject = refinementProgress.gameObject
		ulong local148 = 0
		System.Int64 local149 = 1

		StunShared.UI.UIHelper.SetActive(gameObject, local149) //(GameObject gameObject, Boolean isActive)
		ProjectM.GameDataSystem gameDataSystem6 = this.gameDataSystem

		System.Boolean boolean10 = gameObject.TryGetValue(local149, local148) //(TKey key, TValue& item)

		if (boolean10 == False)
            goto INSN_1804ACC71
        endif

		Unity.Entities.DynamicBuffer`1<T> item6 = .Item

		System.Int32 length7 = .Length
		ulong local155 = 0

		if (length7 <= 0)
            goto INSN_1804ACAF6
        endif
		UnityEngine.UI.Image[] icons = refinementProgress.Icons
		UnityEngine.UI.Image image = icons[local155]

		ProjectM.RecipeOutputBuffer item7 = .Item
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this28 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem3 = <>4__this28._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem3.ManagedDataRegistry
		ProjectM.PrefabGUID local164 = item7.Guid

		System.Boolean boolean11 = .TryGet<ProjectM.ManagedItemData>()

		if (boolean11 != False)
            goto INSN_1804ACA6C
        endif

		UnityEngine.GameObject gameObject2 = image.gameObject
		ulong local169 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local169) //(GameObject gameObject, Boolean isActive)

		INSN_1804ACA6C:
		  = local169.

		image.sprite = local169

		UnityEngine.GameObject gameObject3 = image.gameObject
		System.Int64 local174 = 1

		StunShared.UI.UIHelper.SetActive(gameObject3, local174) //(GameObject gameObject, Boolean isActive)
		LocalizedText action = refinementProgress.Action
		  = gameObject3.

		action.Set()
		local155 += 1
		ulong local178 = 0

		INSN_1804ACAF6:
		UnityEngine.UI.Image[] icons2 = refinementProgress.Icons
		System.Int32 length8 = icons2.Length

		if (length7 >= length8)
            goto INSN_1804ACB50
        endif
		length8 = length7
		UnityEngine.UI.Image image2 = icons2[length8]

		UnityEngine.GameObject gameObject4 = image2.gameObject
		ulong local185 = 0

		StunShared.UI.UIHelper.SetActive(gameObject4, local185) //(GameObject gameObject, Boolean isActive)
		length7 += 1

		INSN_1804ACB50:
		ProjectM.GameDataSystem gameDataSystem7 = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap2 = gameDataSystem7.<StationBonusLookupMap>k__BackingField

		System.Single progressSpeedMultiplier = .GetProgressSpeedMultiplier(local185, StationBonusLookupMap2, local85) //(DynamicBuffer`1 bonuses, NativeHashMap`2 stationBonusLookupMap, Boolean hasBloodSource)
		ProjectM.UI.LocalizationTimeKeys timeKeys = refinementProgress.TimeKeys

		StunLocalization.LocalizedString localizedString = .BuildTimeString()
		LocalizedText timer = refinementProgress.Timer

		timer.Set()
		UnityEngine.UI.Image progress = refinementProgress.Progress

		progress.set_fillAmount()

		INSN_1804ACC71:

		INSN_1804ACC74:
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this29 = this.<>4__this

		Unity.Entities.EntityManager entityManager16 = <>4__this29.EntityManager

		System.Boolean boolean12 = .HasComponent<ProjectM.CharacterHUD>(local10) //(Entity entity)
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this30 = this.<>4__this

		if (boolean12 != False)
            goto INSN_1804ACF63
        endif

		Unity.Entities.EntityManager entityManager17 = <>4__this30.EntityManager

		System.Boolean boolean13 = .HasComponent<ProjectM.BlueprintData>(local10) //(Entity entity)

		if (boolean13 == False)
            goto INSN_1804ACFFF
        endif
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this31 = this.<>4__this

		Unity.Entities.EntityManager entityManager18 = <>4__this31.EntityManager

		ProjectM.BlueprintData componentData6 = <>4__this31.GetComponentData<ProjectM.BlueprintData>()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this32 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem4 = <>4__this32._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry4 = _GameDataSystem4.ManagedDataRegistry

		System.Boolean boolean14 = .TryGet<ProjectM.ManagedBlueprintData>(local178, local10) //(PrefabGUID prefabGUID, T& component)

		if (boolean14 == False)
            goto INSN_1804ACF58
        endif
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this33 = this.<>4__this
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this33._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean15 = _PrefabCollectionSystem.TryGetValue(local178, local10) //(TKey key, TValue& item)

		if (boolean15 == False)
            goto INSN_1804ACF58
        endif
		  = local155.
		  = boolean15.

		_PrefabCollectionSystem.Set()
		ProjectM.UI.UnitSpawnerstationSubMenuMapper <>4__this34 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas3 = <>4__this34._BonusDatas
		  = local155.

		UnityEngine.GameObject gameObject5 = _PrefabCollectionSystem.gameObject
		System.Int64 local227 = 1

		StunShared.UI.UIHelper.SetActive(gameObject5, local227) //(GameObject gameObject, Boolean isActive)
		  = local155.


