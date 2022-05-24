Type: <>c__DisplayClass10_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenuMapper/<>c__DisplayClass10_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SalvagestationSubMenuMapper/<>c__DisplayClass10_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.SalvagestationSubMenu menu)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local6 = 0
		ulong local7 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = <>4__this.HasComponent<ProjectM.UI.SalvagestationSubMenuMapper/SalvagestationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.SalvagestationSubMenuMapper <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.UI.SalvagestationSubMenuMapper/SalvagestationTarget componentData = <>4__this2.GetComponentData<ProjectM.UI.SalvagestationSubMenuMapper/SalvagestationTarget>(menuEntity) //(Entity entity)
		endif
        
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this3 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas = <>4__this3._BonusDatas

		_BonusDatas.Clear()
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this4 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas = <>4__this4._InputDatas

		_InputDatas.Clear()
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this5 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas = <>4__this5._OutputDatas

		_OutputDatas.Clear()
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this6 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this6.EntityManager

		System.Boolean boolean2 = <>4__this6.HasComponent<ProjectM.Salvagestation>(local6) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181B44BD2
        endif
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this7 = this.<>4__this

		Unity.Entities.EntityManager entityManager4 = <>4__this7.EntityManager

		System.Boolean boolean3 = <>4__this7.HasComponent<ProjectM.CastleWorkstation>(local6) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181B44BD2
        endif
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this8 = this.<>4__this
		ulong local31 = 0

		Unity.Entities.EntityManager entityManager5 = <>4__this8.EntityManager

		ProjectM.Salvagestation componentData2 = <>4__this8.GetComponentData<ProjectM.Salvagestation>(local31) //(Entity entity)
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this9 = this.<>4__this
		ulong local38 = 0

		Unity.Entities.EntityManager entityManager6 = <>4__this9.EntityManager

		ProjectM.CastleWorkstation componentData3 = .GetComponentData<ProjectM.CastleWorkstation>(local38) //(Entity entity)
		ProjectM.WorkstationLevel workstationLevel = componentData3.WorkstationLevel
		UnityEngine.UI.Button toggleButton_Active = menu.ToggleButton_Active
		ulong local43 = 0

		UnityEngine.GameObject gameObject = toggleButton_Active.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local43) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Button toggleButton_Inactive = menu.ToggleButton_Inactive

		UnityEngine.GameObject gameObject2 = toggleButton_Inactive.gameObject
		System.Boolean local49 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0xFFFFFFFFFFFFFF98}" == local4

		StunShared.UI.UIHelper.SetActive(gameObject2, local49) //(GameObject gameObject, Boolean isActive)

		System.Boolean boolean4 = gameObject2.TryGetSyncedEntity()

		if (boolean4 == False)
            goto INSN_181B4455A
        endif
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this10 = this.<>4__this
		ulong local54 = 0

		Unity.Entities.EntityManager entityManager7 = <>4__this10.EntityManager
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this11 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas2 = <>4__this11._InputDatas
		ProjectM.GameDataSystem _GameDataSystem = <>4__this11._GameDataSystem

		ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager7, local54, _GameDataSystem, _InputDatas2) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)

		INSN_181B4455A:

		System.Boolean boolean5 = entityManager7.TryGetSyncedEntity(local54) //(Entity& entity)

		if (boolean5 == False)
            goto INSN_181B445A8
        endif
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this12 = this.<>4__this
		ulong local62 = 0

		Unity.Entities.EntityManager entityManager8 = <>4__this12.EntityManager
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this13 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas2 = <>4__this13._OutputDatas
		ProjectM.GameDataSystem _GameDataSystem2 = <>4__this13._GameDataSystem

		ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager8, local62, _GameDataSystem2, _OutputDatas2) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)

		INSN_181B445A8:
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this14 = this.<>4__this

		Unity.Entities.EntityManager entityManager9 = <>4__this14.EntityManager

		System.Boolean boolean6 = <>4__this14.HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local6) //(Entity entity)
		System.Int64 local72 = 1

		if (boolean6 == False)
            goto INSN_181B4467A
        endif
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this15 = this.<>4__this
		ulong local74 = 0

		Unity.Entities.EntityManager entityManager10 = <>4__this15.EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData4 = <>4__this15.GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(local74) //(Entity entity)
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this16 = this.<>4__this
		  = componentData4.

		Unity.Entities.EntityManager entityManager11 = <>4__this16.EntityManager

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean7 == False)
            goto INSN_181B4467A
        endif

		System.Boolean isProcessing = entityManager11.IsProcessing

		INSN_181B4467A:
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this17 = this.<>4__this
		ulong local84 = 0

		Unity.Entities.EntityManager entityManager12 = <>4__this17.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = .GetBuffer<ProjectM.StationBonusBuffer>(local84) //(Entity entity)
		ProjectM.UI.CastleFloorsLocalizationKeys castleFloorsLocalizationKeys = menu.CastleFloorsLocalizationKeys
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this18 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem3 = <>4__this18._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = _GameDataSystem3.ManagedDataRegistry
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this19 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas2 = <>4__this19._BonusDatas

		ProjectM.StationMenuHelper.FillBonusData()

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this20 = this.<>4__this

		Unity.Entities.EntityManager entityManager13 = <>4__this20.EntityManager

		ProjectM.StationServants componentData5 = <>4__this20.GetComponentData<ProjectM.StationServants>(local6) //(Entity entity)

		[instruction error - managed method being called is null]

		if (componentData5 != 0)
            goto INSN_181B44A66
        endif
		ProjectM.UI.CraftingProgress refinementProgress = menu.RefinementProgress

		UnityEngine.GameObject gameObject3 = refinementProgress.gameObject
		System.Int64 local109 = 1

		StunShared.UI.UIHelper.SetActive(gameObject3, local109) //(GameObject gameObject, Boolean isActive)
		LocalizedText stationStatusText = menu.StationStatusText

		UnityEngine.GameObject gameObject4 = stationStatusText.gameObject
		ulong local113 = 0
		ulong local114 = 0

		StunShared.UI.UIHelper.SetActive(gameObject4, local114) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this21 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem4 = <>4__this21._GameDataSystem
		ulong local117 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry2 = _GameDataSystem4.ManagedDataRegistry

		System.Boolean boolean8 = .TryGet<ProjectM.ManagedItemData>(local117, local113) //(PrefabGUID prefabGUID, T& component)

		if (boolean8 == False)
            goto INSN_181B44BD2
        endif
		System.Int64 local120 = 1
		LocalizedText action = refinementProgress.Action
		StunLocalization.LocalizationKey lKey_Salvage = menu.LKey_Salvage
		StunLocalization.LocalizedKeyValue[] local123 = new StunLocalization.LocalizedKeyValue[1]
		StunLocalization.LocalizedKeyValue local124 = local123[0]

		System.String string = StunLocalization.Localization.Get()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local123[0] = constant105
		local123[0] = local131
		local123[0] = local132
		local123[0] = local133

		action.Set(lKey_Salvage, local123) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)

		Unity.Entities.Entity item = .Item
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this22 = this.<>4__this
		ulong local137 = 0

		Unity.Entities.EntityManager entityManager14 = <>4__this22.EntityManager

		ProjectM.Shared.Salvageable componentData6 = <>4__this22.GetComponentData<ProjectM.Shared.Salvageable>(local137) //(Entity entity)
		System.Single salvageTimer = componentData6.SalvageTimer
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this23 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem5 = <>4__this23._GameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = _GameDataSystem5.<StationBonusLookupMap>k__BackingField
		ulong local144 = 0

		System.Single progressSpeedMultiplier = .GetProgressSpeedMultiplier(local137, StationBonusLookupMap, local72) //(DynamicBuffer`1 bonuses, NativeHashMap`2 stationBonusLookupMap, Boolean hasBloodSource)
		ProjectM.UI.LocalizationTimeKeys timeKeys = refinementProgress.TimeKeys

		StunLocalization.LocalizedString localizedString = .BuildTimeString()
		LocalizedText timer = refinementProgress.Timer

		timer.Set()
		UnityEngine.UI.Image progress = refinementProgress.Progress

		progress.set_fillAmount()

		INSN_181B44A66:
		ProjectM.UI.CraftingProgress refinementProgress2 = menu.RefinementProgress
		UnityEngine.UI.Image progress2 = refinementProgress2.Progress
		ulong local156 = 0

		progress2.fillAmount = local156
		ProjectM.UI.CraftingProgress refinementProgress3 = menu.RefinementProgress

		UnityEngine.GameObject gameObject5 = refinementProgress3.gameObject
		ulong local161 = 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local161) //(GameObject gameObject, Boolean isActive)
		LocalizedText stationStatusText2 = menu.StationStatusText

		UnityEngine.GameObject gameObject6 = stationStatusText2.gameObject
		System.Int64 local166 = 1

		StunShared.UI.UIHelper.SetActive(gameObject6, local166) //(GameObject gameObject, Boolean isActive)
		LocalizedText stationStatusText3 = menu.StationStatusText

		if (stationStatusText2 == 0)
            goto INSN_181B44B87
        endif

		if (stationStatusText2 == 0)
            goto INSN_181B44B75
        endif

		if (stationStatusText2 == 0)
            goto INSN_181B44B63
        endif

		if (stationStatusText2 == 0)
            goto INSN_181B44B51
        endif

		if (local166 == 1)
            goto INSN_181B44B16
        endif

		INSN_181B44B16:
		StunLocalization.LocalizationKey lKey_StatusNoValidInput = menu.LKey_StatusNoValidInput

		stationStatusText3.Set(lKey_StatusNoValidInput) //(LocalizationKey localizationKey)
		LocalizedText stationStatusText4 = menu.StationStatusText

		INSN_181B44B51:

		INSN_181B44B63:

		INSN_181B44B75:

		INSN_181B44B87:
		StunLocalization.LocalizationKey lKey_StatusNoInput = menu.LKey_StatusNoInput

		stationStatusText4.Set(lKey_StatusNoInput) //(LocalizationKey localizationKey)
		LocalizedText stationStatusText5 = menu.StationStatusText
		UnityEngine.Color statusTextNormalColor = menu.StatusTextNormalColor

		stationStatusText5.SetColor(statusTextNormalColor) //(Color color)

		INSN_181B44BD2:
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this24 = this.<>4__this

		Unity.Entities.EntityManager entityManager15 = <>4__this24.EntityManager

		System.Boolean boolean9 = <>4__this24.HasComponent<ProjectM.CharacterHUD>(local6) //(Entity entity)
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this25 = this.<>4__this

		if (boolean9 != False)
            goto INSN_181B44E1F
        endif

		Unity.Entities.EntityManager entityManager16 = <>4__this25.EntityManager

		System.Boolean boolean10 = <>4__this25.HasComponent<ProjectM.BlueprintData>(local6) //(Entity entity)

		if (boolean10 == False)
            goto INSN_181B44EB6
        endif
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this26 = this.<>4__this
		ulong local190 = 0

		Unity.Entities.EntityManager entityManager17 = <>4__this26.EntityManager

		ProjectM.BlueprintData componentData7 = <>4__this26.GetComponentData<ProjectM.BlueprintData>(local190) //(Entity entity)
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this27 = this.<>4__this
		ProjectM.GameDataSystem _GameDataSystem6 = <>4__this27._GameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry3 = _GameDataSystem6.ManagedDataRegistry

		System.Boolean boolean11 = .TryGet<ProjectM.ManagedBlueprintData>(local6, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean11 == False)
            goto INSN_181B44E14
        endif
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this28 = this.<>4__this
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = <>4__this28._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap

		System.Boolean boolean12 = _PrefabCollectionSystem.TryGetValue(local6, local4) //(TKey key, TValue& item)

		if (boolean12 == False)
            goto INSN_181B44E14
        endif
		LocalizedText stationName = menu.StationName
		  = local4.

		stationName.Set()
		LocalizedText stationDescription = menu.StationDescription

		UnityEngine.GameObject gameObject7 = stationDescription.gameObject
		System.Int64 local211 = 1

		StunShared.UI.UIHelper.SetActive(gameObject7, local211) //(GameObject gameObject, Boolean isActive)
		LocalizedText stationDescription2 = menu.StationDescription
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this29 = this.<>4__this

		Unity.Entities.EntityManager entityManager18 = <>4__this29.EntityManager
		System.Int32 32 = 32

		System.Boolean boolean13 = <>4__this29.TryGetValue()
		  = boolean13.

		stationDescription2.Set()

		INSN_181B44E14:

		INSN_181B44E1F:
		ulong local218 = 0

		Unity.Entities.EntityManager entityManager19 = stationDescription2.EntityManager

		ProjectM.CharacterHUD componentData8 = stationDescription2.GetComponentData<ProjectM.CharacterHUD>(local218) //(Entity entity)
		System.Byte byte0058 = componentData8.Name.bytes.byte0058
		LocalizedText stationName2 = menu.StationName

		stationName2.Set()
		LocalizedText stationDescription3 = menu.StationDescription

		UnityEngine.GameObject gameObject8 = stationDescription3.gameObject
		ulong local229 = 0

		StunShared.UI.UIHelper.SetActive(gameObject8, local229) //(GameObject gameObject, Boolean isActive)

		INSN_181B44EB6:
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this30 = this.<>4__this
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> bonusesSelectionGroup = menu.BonusesSelectionGroup
		ulong local232 = 0
		System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data> _BonusDatas3 = <>4__this30._BonusDatas

		bonusesSelectionGroup.Refresh(_BonusDatas3, local232) //(List`1 entries, Boolean selectOnMouseDown)
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this31 = this.<>4__this
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inputInventorySelectionGroup = menu.InputInventorySelectionGroup
		ulong local236 = 0
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas3 = <>4__this31._InputDatas

		inputInventorySelectionGroup.Refresh(_InputDatas3, local236) //(List`1 entries, Boolean selectOnMouseDown)
		ProjectM.UI.SalvagestationSubMenuMapper <>4__this32 = this.<>4__this
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> outputInventorySelectionGroup = menu.OutputInventorySelectionGroup
		ulong local240 = 0
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _OutputDatas3 = <>4__this32._OutputDatas

		outputInventorySelectionGroup.Refresh(_OutputDatas3, local240) //(List`1 entries, Boolean selectOnMouseDown)
		return
		throw new System.IndexOutOfRangeException()


