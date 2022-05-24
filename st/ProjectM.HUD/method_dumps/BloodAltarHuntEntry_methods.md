Type: BloodAltarHuntEntry


	Generated Pseudocode:

	Declaring Type: BloodAltarHuntEntry
	static System.Void RefreshData(BloodAltarHuntEntry entry, BloodAltarHuntEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data> parent, ProjectM.GameDataSystem gameDataSystem)
		ulong local6 = 0
		StunLocalization.LocalizationKey name = data.Name
		entry.UpdatedData = constant7
		System.Int32 level = data.Level
		entry.UpdatedData.Name = name
		entry.UpdatedData.Level = level
		LocalizedText name2 = entry.Name

		name2.Set(local6) //(LocalizationKey localizationKey)
		LocalizedText level2 = entry.Level

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		level2.SetKeyValue()
		UnityEngine.GameObject highlighted = entry.Highlighted
		System.Boolean local24 = localizedKeyValue == 3

		StunShared.UI.UIHelper.SetActive(highlighted, local24) //(GameObject gameObject, Boolean isActive)
		UnityEngine.GameObject tracking = entry.Tracking
		System.Boolean local28 = localizedKeyValue == 1

		StunShared.UI.UIHelper.SetActive(tracking, local28) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image selected = entry.Selected
		entry.EntryId = localizedKeyValue

		UnityEngine.GameObject gameObject = selected.gameObject
		System.Int64 local34 = 1

		if (selected == 0)
		endif
        
		System.Boolean local37 = local34 != 0

		StunShared.UI.UIHelper.SetActive(gameObject, local37) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image background = entry.Background

		if (local34 == 0)
            goto INSN_18072FDE0
        endif

		if (local34 == 0)
            goto INSN_18072FDD7
        endif

		if (local34 == 0)
            goto INSN_18072FDCE
        endif

		if (gameObject == 1)
            goto INSN_18072FDC5
        endif

		INSN_18072FDC5:

		INSN_18072FDCE:

		INSN_18072FDD7:

		INSN_18072FDE0:
		UnityEngine.Sprite sprite_Tracked = entry.Sprite_Tracked

		background.sprite = sprite_Tracked
		UnityEngine.GameObject claimable = entry.Claimable
		System.Boolean local49 = local34 == 3
		ulong local50 = 0

		StunShared.UI.UIHelper.SetActive(claimable, local49) //(GameObject gameObject, Boolean isActive)

		if (claimable == 0)
            goto INSN_18072FE8B
        endif
		ulong local51 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = claimable.ManagedDataRegistry

		System.Boolean boolean = claimable.TryGet<VBloodPortraitData>(local51, local50) //(PrefabGUID prefabGUID, T& component)

		if (boolean == False)
            goto INSN_18072FE8B
        endif
		UnityEngine.UI.Image icon = entry.Icon
		  = local51.

		icon.sprite = local51

		INSN_18072FE8B:
		UnityEngine.UI.Image icon2 = entry.Icon
		System.Boolean local59 = boolean != True

		if (boolean == True)
            goto INSN_18072FEBC
        endif

		UnityEngine.Color black = UnityEngine.Color.black

		INSN_18072FEBC:
		ulong local62 = 0

		UnityEngine.Color white = UnityEngine.Color.white

		icon2.color = local62
		UnityEngine.GameObject hunted = entry.Hunted

		hunted.SetActive(local59) //(Boolean value)
		UnityEngine.GameObject parent_Known = entry.Parent_Known
		System.Boolean local67 = icon2 == 0

		StunShared.UI.UIHelper.SetActive(parent_Known, local67) //(GameObject gameObject, Boolean isActive)
		UnityEngine.GameObject parent_Unknown = entry.Parent_Unknown

		StunShared.UI.UIHelper.SetActive()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: BloodAltarHuntEntry
	static UnityEngine.Sprite GetBackgroundSprite(BloodAltarHuntEntry entry, HuntStatus huntStatus)

		if (huntStatus != 1)
		    UnityEngine.Sprite sprite_Normal = entry.Sprite_Normal
		    return sprite_Normal
		endif
        
		UnityEngine.Sprite sprite_Unlocked = entry.Sprite_Unlocked
		return sprite_Unlocked
		UnityEngine.Sprite sprite_Claimable = entry.Sprite_Claimable
		return sprite_Claimable
		UnityEngine.Sprite sprite_Shareable = entry.Sprite_Shareable
		return sprite_Shareable
		UnityEngine.Sprite sprite_Tracked = entry.Sprite_Tracked
		return sprite_Tracked
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: BloodAltarHuntEntry
	static System.Boolean ShouldHighlight(BloodAltarHuntEntry entry, HuntStatus huntStatus)
		System.Boolean local2 = huntStatus == 3
		return local2



	Generated Pseudocode:

	Declaring Type: BloodAltarHuntEntry
	System.Void .ctor()

		base..ctor()
		return


