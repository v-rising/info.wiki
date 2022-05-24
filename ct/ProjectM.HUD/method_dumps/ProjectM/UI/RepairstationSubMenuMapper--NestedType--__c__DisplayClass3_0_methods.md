Type: <>c__DisplayClass3_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenuMapper/<>c__DisplayClass3_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.RepairstationSubMenuMapper/<>c__DisplayClass3_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.RepairstationSubMenu menu)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.RepairstationSubMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.RepairstationSubMenuMapper/WorkstationTarget>(menuEntity) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.RepairstationSubMenuMapper <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.UI.RepairstationSubMenuMapper/WorkstationTarget componentData = .GetComponentData<ProjectM.UI.RepairstationSubMenuMapper/WorkstationTarget>(menuEntity) //(Entity entity)
		endif
        
		ProjectM.UI.RepairstationSubMenuMapper <>4__this3 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data> _RequirementDatas = <>4__this3._RequirementDatas

		_RequirementDatas.Clear()
		ProjectM.UI.RepairstationSubMenuMapper <>4__this4 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas = <>4__this4._InputDatas

		_InputDatas.Clear()
		ProjectM.UI.RepairstationSubMenuMapper <>4__this5 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this5.EntityManager

		System.Boolean boolean2 = .Exists(local3) //(Entity entity)

		if (boolean2 == False)
            goto INSN_182827BAA
        endif
		ProjectM.UI.RepairstationSubMenuMapper <>4__this6 = this.<>4__this

		Unity.Entities.EntityManager entityManager4 = <>4__this6.EntityManager

		System.Boolean boolean3 = .HasComponent<ProjectM.InventoryOwner>(local3) //(Entity entity)

		if (boolean3 == False)
            goto INSN_182827BAA
        endif
		ProjectM.UI.RepairstationSubMenuMapper <>4__this7 = this.<>4__this

		Unity.Entities.EntityManager entityManager5 = <>4__this7.EntityManager

		System.Boolean boolean4 = ProjectM.InventoryUtilities.TryGetInventory()
		ProjectM.UI.RepairstationSubMenuMapper <>4__this8 = this.<>4__this

		Unity.Entities.EntityManager entityManager6 = <>4__this8.EntityManager

		System.Boolean boolean5 = .HasComponent<ProjectM.Repairstation>(local3) //(Entity entity)

		if (boolean5 == False)
            goto INSN_182827A62
        endif
		ProjectM.UI.RepairstationSubMenuMapper <>4__this9 = this.<>4__this

		Unity.Entities.EntityManager entityManager7 = <>4__this9.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RepairRequirementBuffer> buffer = <>4__this9.GetBuffer<ProjectM.RepairRequirementBuffer>()
		ProjectM.UI.RepairstationSubMenuMapper <>4__this10 = this.<>4__this

		System.Boolean boolean6 = <>4__this10.RequirementsFulfilled()
		ulong local44 = 0

		System.Int32 length = <>4__this10.Length

		if (length <= 0)
            goto INSN_182827A62
        endif

		ProjectM.RepairRequirementBuffer item = <>4__this10.Item
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = gameDataSystem.<ItemHashLookupMap>k__BackingField
		ProjectM.PrefabGUID local49 = item.ItemGuid

		System.Boolean boolean7 = <>4__this10.TryGetValue()
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem2.ManagedDataRegistry
		ProjectM.PrefabGUID local54 = item.ItemGuid

		System.Boolean boolean8 = .TryGet<ProjectM.ManagedItemData>(local54, local3) //(PrefabGUID prefabGUID, T& component)

		System.Int32 int32 = ProjectM.InventoryUtilities.ItemCount()
		ProjectM.UI.RepairstationSubMenuMapper <>4__this11 = this.<>4__this
		System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data> _RequirementDatas2 = <>4__this11._RequirementDatas
		ulong local60 = 0
		  = local3.
		  = local3.

		_RequirementDatas2.Add(local3) //(T item)
		local44 += 1

		System.Int32 length2 = _RequirementDatas2.Length

		INSN_182827A62:
		ProjectM.UI.RepairstationSubMenuMapper <>4__this12 = this.<>4__this

		Unity.Entities.EntityManager entityManager8 = <>4__this12.EntityManager
		ProjectM.UI.RepairstationSubMenuMapper <>4__this13 = this.<>4__this
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas2 = <>4__this13._InputDatas
		ProjectM.GameDataSystem gameDataSystem3 = this.gameDataSystem

		ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager8, local3, gameDataSystem3, _InputDatas2) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)
		ProjectM.UI.RepairstationSubMenuMapper <>4__this14 = this.<>4__this

		Unity.Entities.EntityManager entityManager9 = <>4__this14.EntityManager

		System.Boolean boolean9 = .HasComponent<ProjectM.RepairstationData>(local3) //(Entity entity)

		if (boolean9 == False)
            goto INSN_182827BAA
        endif
		ProjectM.UI.RepairstationSubMenuMapper <>4__this15 = this.<>4__this

		Unity.Entities.EntityManager entityManager10 = <>4__this15.EntityManager

		ProjectM.RepairstationData componentData2 = .GetComponentData<ProjectM.RepairstationData>(local3) //(Entity entity)
		ProjectM.GameDataSystem gameDataSystem4 = this.gameDataSystem
		ProjectM.PrefabGUID local78 = componentData2.Guid

		ProjectM.ManagedDataRegistry managedDataRegistry2 = gameDataSystem4.ManagedDataRegistry
		System.Int32 local81 = local78.GuidHash

		System.Boolean boolean10 = .TryGet<ProjectM.ManagedRepairStationData>()

		if (boolean10 == False)
            goto INSN_182827BAA
        endif
		UnityEngine.UI.Image infoImage = menu.InfoImage
		  = local3.

		infoImage.sprite = local3
		ulong local85 = 0

		StunShared.UI.UIHelper.SetNativeSize(infoImage) //(Image image)
		LocalizedText infoText = menu.InfoText
		  = local3.

		infoText.Set(local85) //(LocalizationKey localizationKey)

		INSN_182827BAA:
		ProjectM.UI.RepairstationSubMenuMapper <>4__this16 = this.<>4__this
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data> requirementsGridSelectionGroup = menu.RequirementsGridSelectionGroup
		ulong local90 = 0
		System.Collections.Generic.List`1<ProjectM.UI.RequirementEntry/Data> _RequirementDatas3 = <>4__this16._RequirementDatas

		requirementsGridSelectionGroup.Refresh(_RequirementDatas3, local90) //(List`1 entries, Boolean selectOnMouseDown)
		ProjectM.UI.RepairstationSubMenuMapper <>4__this17 = this.<>4__this
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> itemGridSelectionGroup = menu.ItemGridSelectionGroup
		ulong local94 = 0
		System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _InputDatas3 = <>4__this17._InputDatas

		itemGridSelectionGroup.Refresh(_InputDatas3, local94) //(List`1 entries, Boolean selectOnMouseDown)

		ProjectM.SyncedServerDebugSettings syncedServerDebugSettings = ProjectM.SyncedServerDebugSettings.Get()
		System.Boolean _Initialized = syncedServerDebugSettings._Initialized
		UnityEngine.UI.Button restoreButton = menu.RestoreButton

		restoreButton.interactable = True
		ProjectM.UI.RepairstationSubMenuMapper <>4__this18 = this.<>4__this

		Unity.Entities.EntityManager entityManager11 = <>4__this18.EntityManager

		System.Boolean boolean11 = .HasComponent<ProjectM.BlueprintData>(local3) //(Entity entity)

		if (boolean11 == False)
            goto INSN_182827D33
        endif
		ProjectM.UI.RepairstationSubMenuMapper <>4__this19 = this.<>4__this

		Unity.Entities.EntityManager entityManager12 = <>4__this19.EntityManager

		ProjectM.BlueprintData componentData3 = <>4__this19.GetComponentData<ProjectM.BlueprintData>()
		ProjectM.GameDataSystem gameDataSystem5 = this.gameDataSystem
		ulong local113 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry3 = gameDataSystem5.ManagedDataRegistry

		System.Boolean boolean12 = .TryGet<ProjectM.ManagedBlueprintData>(local113, local3) //(PrefabGUID prefabGUID, T& component)

		if (boolean12 == False)
            goto INSN_182827D33
        endif
		LocalizedText workstationName = menu.WorkstationName
		  = boolean12.

		workstationName.Set(local113) //(LocalizationKey localizationKey)

		INSN_182827D33:
		return
		throw new System.NullReferenceException()


