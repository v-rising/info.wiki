Type: <>c__DisplayClass11_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationSubMenuMapper/<>c__DisplayClass11_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RefinementstationSubMenuMapper/<>c__DisplayClass11_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.RefinementstationSubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.RefinementstationSubMenuMapper/RefinementstationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.RefinementstationSubMenuMapper <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.UI.RefinementstationSubMenuMapper/RefinementstationTarget componentData = .GetComponentData<ProjectM.UI.RefinementstationSubMenuMapper/RefinementstationTarget>(menuEntity) //(Entity entity)
		endif
        
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this3 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas = <>4__this3._BonusDatas

		_BonusDatas.Clear()
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this4 = this.<>4__this
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> _RecipesDatas = <>4__this4._RecipesDatas

		_RecipesDatas.Clear()
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this5 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas = <>4__this5._InputDatas

		_InputDatas.Clear()
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this6 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas = <>4__this6._OutputDatas

		_OutputDatas.Clear()
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this7 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this7.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.Refinementstation>(local6) //(Entity entity)

		if (boolean2 == False)
            goto INSN_182820129
        endif
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this8 = this.<>4__this

		Unity.Entities.EntityManager entityManager4 = <>4__this8.EntityManager

		System.Boolean boolean3 = .HasComponent<ProjectM.CastleWorkstation>(local6) //(Entity entity)

		if (boolean3 == False)
            goto INSN_182820129
        endif
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this9 = this.<>4__this

		Unity.Entities.EntityManager entityManager5 = <>4__this9.EntityManager

		ProjectM.Refinementstation componentData2 = .GetComponentData<ProjectM.Refinementstation>()
		Unity.Entities.Entity _Entity = componentData2.OutputInventoryEntity._Entity
		System.Single progress = componentData2.Progress
		ProjectM.SequenceGUID activeSequenceGuid = componentData2.ActiveSequenceGuid
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this10 = this.<>4__this

		Unity.Entities.EntityManager entityManager6 = <>4__this10.EntityManager

		ProjectM.CastleWorkstation componentData3 = .GetComponentData<ProjectM.CastleWorkstation>()
		ProjectM.WorkstationLevel workstationLevel = componentData3.WorkstationLevel
		UnityEngine.UI.Button toggleButton_Active = menu.ToggleButton_Active

		UnityEngine.GameObject gameObject = toggleButton_Active.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local4) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Button toggleButton_Inactive = menu.ToggleButton_Inactive

		UnityEngine.GameObject gameObject2 = toggleButton_Inactive.gameObject
		System.Boolean local52 =  == local3

		StunShared.UI.UIHelper.SetActive(gameObject2, local52) //(GameObject gameObject, Boolean isActive)

		System.Boolean boolean4 = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean4 == False)
            goto INSN_18281F70D
        endif
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this11 = this.<>4__this

		Unity.Entities.EntityManager entityManager7 = <>4__this11.EntityManager
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this12 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas2 = <>4__this12._InputDatas
		ProjectM.GameDataSystem _GameDataSystem = <>4__this12._GameDataSystem

		ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager7, local3, _GameDataSystem, _InputDatas2) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)

		INSN_18281F70D:

		System.Boolean boolean5 = .TryGetSyncedEntity(local3) //(Entity& entity)

		if (boolean5 == False)
            goto INSN_18281F767
        endif
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this13 = this.<>4__this

		Unity.Entities.EntityManager entityManager8 = <>4__this13.EntityManager
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this14 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas2 = <>4__this14._OutputDatas
		ProjectM.GameDataSystem _GameDataSystem2 = <>4__this14._GameDataSystem

		ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager8, local3, _GameDataSystem2, _OutputDatas2) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)

		INSN_18281F767:
		ulong local70 = 0
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this15 = this.<>4__this

		Unity.Entities.EntityManager entityManager9 = <>4__this15.EntityManager

		System.Boolean boolean6 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local6) //(Entity entity)

		if (boolean6 == False)
            goto INSN_18281F847
        endif
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this16 = this.<>4__this

		Unity.Entities.EntityManager entityManager10 = <>4__this16.EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData4 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData4.
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this17 = this.<>4__this

		Unity.Entities.EntityManager entityManager11 = <>4__this17.EntityManager

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean7 == False)
            goto INSN_18281F847
        endif

		System.Boolean isProcessing = .IsProcessing
		System.Int64 local85 = 1

		INSN_18281F847:
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this18 = this.<>4__this

		Unity.Entities.EntityManager entityManager12 = <>4__this18.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = .GetBuffer<ProjectM.StationBonusBuffer>()
		ProjectM.UI.CastleFloorsLocalizationKeys castleFloorsLocalizationKeys = menu.CastleFloorsLocalizationKeys
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this19 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem3 = <>4__this19._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = _GameDataSystem3.<StationBonusLookupMap>k__BackingField

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem3.ManagedDataRegistry
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this20 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas2 = <>4__this20._BonusDatas

		ProjectM.StationMenuHelper.FillBonusData()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this21 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem4 = <>4__this21._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap2 = _GameDataSystem4.<StationBonusLookupMap>k__BackingField

		System.Single resourceRequirementsMultiplier = .GetResourceRequirementsMultiplier()
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this22 = this.<>4__this

		Unity.Entities.EntityManager entityManager13 = <>4__this22.EntityManager

		ProjectM.StationServants componentData5 = .GetComponentData<ProjectM.StationServants>(local6) //(Entity entity)
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this23 = this.<>4__this

		Unity.Entities.EntityManager entityManager14 = <>4__this23.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer2 = .GetBuffer<ProjectM.RefinementstationRecipesBuffer>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_18281FCF1
        endif

		ProjectM.RefinementstationRecipesBuffer item = .Item
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this24 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem5 = <>4__this24._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = _GameDataSystem5.<RecipeHashLookupMap>k__BackingField
		ProjectM.PrefabGUID local122 = item.RecipeGuid

		System.Boolean boolean8 = .TryGetValue(local122, local6) //(TKey key, TValue& item)

		if (boolean8 == False)
            goto INSN_18281FCD1
        endif

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_18281FB47
        endif

		ProjectM.RecipeOutputBuffer item3 = .Item
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this25 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem6 = <>4__this25._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem6.ManagedDataRegistry
		ProjectM.PrefabGUID local132 = item3.Guid

		System.Boolean boolean9 = .TryGet<ProjectM.ManagedItemData>(local132, local3) //(PrefabGUID prefabGUID, T& component)
		local3 += 1

		System.Int32 length3 = .Length

		INSN_18281FB47:
		System.Collections.Generic.List`1<ProjectM.PrefabGUID> storedRecipes = menu.StoredRecipes

		System.Boolean boolean10 = storedRecipes.Contains(local6) //(T item)
		System.Boolean local137 = boolean10 == False

		Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this26 = this.<>4__this
		System.Collections.Generic.List`1<RefinementstationRecipeEntry/Data> _RecipesDatas2 = <>4__this26._RecipesDatas
		ulong local141 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this27 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem7 = <>4__this27._GameDataSystem

		_RecipesDatas2.Add(local141) //(T item)

		INSN_18281FCD1:
		local3 += 1

		System.Int32 length4 = .Length

		INSN_18281FCF1:

		[instruction error - managed method being called is null]

		if (length4 != 0)
            goto INSN_18282039C
        endif

		if ( != 0)
            goto INSN_18282039C
        endif
		ProjectM.UI.CraftingProgress refinementProgress = menu.RefinementProgress

		UnityEngine.GameObject gameObject3 = refinementProgress.gameObject
		System.Int64 local153 = 1

		StunShared.UI.UIHelper.SetActive(gameObject3, local153) //(GameObject gameObject, Boolean isActive)
		LocalizedText stationStatusText = menu.StationStatusText

		UnityEngine.GameObject gameObject4 = stationStatusText.gameObject
		ulong local158 = 0

		StunShared.UI.UIHelper.SetActive(gameObject4, local158) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this28 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem8 = <>4__this28._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap2 = _GameDataSystem8.<RecipeHashLookupMap>k__BackingField

		System.Boolean boolean11 = .TryGetValue(local4, local6) //(TKey key, TValue& item)

		if (boolean11 == False)
            goto INSN_182820129
        endif

		Unity.Entities.DynamicBuffer`1<T> item5 = .Item

		System.Int32 length5 = .Length
		ulong local166 = 0
		ulong local167 = 0

		if (length5 <= 0)
            goto INSN_18281FEC6
        endif
		UnityEngine.UI.Image[] icons = refinementProgress.Icons
		UnityEngine.UI.Image image = icons[local167]

		ProjectM.RecipeOutputBuffer item6 = .Item
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this29 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem9 = <>4__this29._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem9.ManagedDataRegistry
		ProjectM.PrefabGUID local175 = item6.Guid

		System.Boolean boolean12 = .TryGet<ProjectM.ManagedItemData>(local175, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean12 != False)
            goto INSN_18281FF24
        endif

		UnityEngine.GameObject gameObject5 = image.gameObject
		ulong local180 = 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local180) //(GameObject gameObject, Boolean isActive)
		local167 += 1

		INSN_18281FEC6:
		UnityEngine.UI.Image[] icons2 = refinementProgress.Icons
		System.Int32 length6 = icons2.Length

		if (length5 >= length6)
            goto INSN_18281FFB5
        endif
		length6 = length5
		UnityEngine.UI.Image image2 = icons2[length6]

		UnityEngine.GameObject gameObject6 = image2.gameObject
		ulong local187 = 0

		StunShared.UI.UIHelper.SetActive(gameObject6, local187) //(GameObject gameObject, Boolean isActive)
		length5 += 1

		INSN_18281FF24:
		  = local3.

		image.sprite = local187

		UnityEngine.GameObject gameObject7 = image.gameObject
		System.Int64 local192 = 1

		StunShared.UI.UIHelper.SetActive(gameObject7, local192) //(GameObject gameObject, Boolean isActive)

		if ( != 0)
            goto INSN_18281FEB3
        endif
		LocalizedText action = refinementProgress.Action
		  = local3.

		action.Set()

		INSN_18281FFB5:
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this30 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem10 = <>4__this30._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap3 = _GameDataSystem10.<StationBonusLookupMap>k__BackingField
		ulong local201 = 0

		System.Single progressSpeedMultiplier = .GetProgressSpeedMultiplier()
		ProjectM.UI.LocalizationTimeKeys timeKeys = refinementProgress.TimeKeys

		StunLocalization.LocalizedString localizedString = .BuildTimeString()
		LocalizedText timer = refinementProgress.Timer
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		timer.Set()
		UnityEngine.UI.Image progress2 = refinementProgress.Progress

		progress2.fillAmount = progress

		INSN_182820129:
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this31 = this.<>4__this

		Unity.Entities.EntityManager entityManager15 = <>4__this31.EntityManager

		System.Boolean boolean13 = .HasComponent<ProjectM.CharacterHUD>(local6) //(Entity entity)
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this32 = this.<>4__this

		if (boolean13 != False)
            goto INSN_1828205A6
        endif

		Unity.Entities.EntityManager entityManager16 = <>4__this32.EntityManager

		System.Boolean boolean14 = .HasComponent<ProjectM.BlueprintData>(local6) //(Entity entity)

		if (boolean14 == False)
            goto INSN_18282069E
        endif
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this33 = this.<>4__this

		Unity.Entities.EntityManager entityManager17 = <>4__this33.EntityManager

		ProjectM.BlueprintData componentData6 = .GetComponentData<ProjectM.BlueprintData>()
		ProjectM.SequenceGUID invalidPlaceSequence = componentData6.InvalidPlaceSequence
		ProjectM.SequenceGUID dismantledSequence = componentData6.DismantledSequence
		System.Boolean requiresSuccessfullPathfinding = componentData6.RequiresSuccessfullPathfinding
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this34 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem11 = <>4__this34._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry4 = _GameDataSystem11.ManagedDataRegistry

		System.Boolean boolean15 = .TryGet<ProjectM.ManagedBlueprintData>()

		if (boolean15 == False)
            goto INSN_182820588
        endif
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this35 = this.<>4__this
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this35._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean16 = .TryGetValue()

		if (boolean16 == False)
            goto INSN_182820588
        endif
		LocalizedText stationName = menu.StationName
		  = local3.

		stationName.Set()
		LocalizedText stationDescription = menu.StationDescription

		UnityEngine.GameObject gameObject8 = stationDescription.gameObject
		System.Int64 local242 = 1

		StunShared.UI.UIHelper.SetActive(gameObject8, local242) //(GameObject gameObject, Boolean isActive)
		LocalizedText stationDescription2 = menu.StationDescription
		System.Int32 32 = 32
		ProjectM.UI.RefinementstationSubMenuMapper <>4__this36 = this.<>4__this

		Unity.Entities.EntityManager entityManager18 = <>4__this36.EntityManager

		StunLocalization.LocalizedString localizedString2 = .Build()
		ProjectM.AssetGuid _LocalizationGUID2 = localizedString2._LocalizationGUID

		stationDescription2.Set()

		INSN_18282039C:
		ProjectM.UI.CraftingProgress refinementProgress2 = menu.RefinementProgress
		UnityEngine.UI.Image progress3 = refinementProgress2.Progress
		ulong local254 = 0

		progress3.fillAmount = local254
		ProjectM.UI.CraftingProgress refinementProgress3 = menu.RefinementProgress


