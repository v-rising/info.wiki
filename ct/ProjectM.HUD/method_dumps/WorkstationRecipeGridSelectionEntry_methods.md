Type: WorkstationRecipeGridSelectionEntry


	Generated Pseudocode:

	Declaring Type: WorkstationRecipeGridSelectionEntry
	static System.Void RefreshData(WorkstationRecipeGridSelectionEntry entry, WorkstationRecipeGridSelectionEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data> parent)
		System.Single rarityValue = data.RarityValue
		System.Single timeLeft = data.TimeLeft
		  = data.
		System.Boolean isActive = data.IsActive
		ProjectM.UI.ItemLevelRaritySettings itemLevelRaritySettings = entry.ItemLevelRaritySettings
		System.Collections.Generic.List`1<UnityEngine.Color> itemRarityColors = itemLevelRaritySettings.ItemRarityColors
		ulong local11 = 0
		  = rarityValue * .
		System.Single rarityValue2 = data.RarityValue
		UnityEngine.UI.Image itemIcon = entry.ItemIcon
		System.Single timeLeft2 = data.TimeLeft
		  = data.
		System.Boolean isActive2 = data.IsActive

		StunShared.UI.UIHelper.SetSprite()
		UnityEngine.UI.Image iconRarityBackground = entry.IconRarityBackground
		ulong local19 = 0

		iconRarityBackground.enabled = local19
		UnityEngine.UI.Image upgradeIcon = entry.UpgradeIcon

		UnityEngine.GameObject gameObject = upgradeIcon.gameObject
		System.Single rarityValue3 = data.RarityValue
		  = data.
		System.Single timeLeft3 = data.TimeLeft
		System.Boolean isActive3 = data.IsActive

		StunShared.UI.UIHelper.SetActive(gameObject, rarityValue3) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image itemIcon2 = entry.ItemIcon

		UnityEngine.GameObject gameObject2 = itemIcon2.gameObject
		System.Single rarityValue4 = data.RarityValue
		  = data.
		System.Single timeLeft4 = data.TimeLeft
		System.Boolean local34 = rarityValue4 == 0
		System.Boolean isActive4 = data.IsActive

		StunShared.UI.UIHelper.SetActive(gameObject2, local34) //(GameObject gameObject, Boolean isActive)
		LocalizedText timeRemainingText = entry.TimeRemainingText

		UnityEngine.GameObject gameObject3 = timeRemainingText.gameObject
		System.Single rarityValue5 = data.RarityValue
		System.Single timeLeft5 = data.TimeLeft
		  = data.
		System.Int64 local44 = 1
		System.Single rarityValue6 = data.RarityValue
		System.Single timeLeft6 = data.TimeLeft
		  = data.
		System.Boolean isActive5 = data.IsActive
		System.Boolean local49 = local44 != 0

		StunShared.UI.UIHelper.SetActive(gameObject3, local49) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image progressBackground = entry.ProgressBackground
		ulong local52 = 0

		UnityEngine.GameObject gameObject4 = progressBackground.gameObject
		  = data.
		System.Single progress = data.Progress
		System.Single timeLeft7 = data.TimeLeft
		System.Boolean isActive6 = data.IsActive

		StunShared.UI.UIHelper.SetActive(gameObject4, local52) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image progressImage = entry.ProgressImage
		System.Single rarityValue7 = data.RarityValue
		System.Single timeLeft8 = data.TimeLeft
		  = data.
		System.Boolean isActive7 = data.IsActive
		  = data.

		progressImage.set_fillAmount()
		System.Single rarityValue8 = data.RarityValue
		  = data.
		System.Single timeLeft9 = data.TimeLeft
		System.Boolean isActive8 = data.IsActive
		entry.Requirements = local52
		ulong local72 = 0
		System.Single rarityValue9 = data.RarityValue
		System.Single timeLeft10 = data.TimeLeft
		  = data.
		System.Single rarityValue10 = data.RarityValue
		System.Single timeLeft11 = data.TimeLeft
		  = data.
		entry.IsUnlocked = gameObject4
		System.Single rarityValue11 = data.RarityValue
		System.Single timeLeft12 = data.TimeLeft
		  = data.

		if (data.IsActive == local72)
		    System.Single timeLeft13 = data.TimeLeft
		    LocalizedText timeRemainingText2 = entry.TimeRemainingText

		    timeRemainingText2.Set(local52) //(LocalizationKey localizationKey)
		    System.Single rarityValue12 = data.RarityValue
		      = data.

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		    [instruction error - managed method being called is null]
		else
		    System.Boolean isActive9 = data.IsActive
		    ProjectM.UI.LocalizationTimeKeys timeKeys = entry.TimeKeys
		    LocalizedText timeRemainingText3 = entry.TimeRemainingText

		    StunLocalization.LocalizedString localizedString = .BuildTimeString()
		endif
        
		ProjectM.AssetGuid _LocalizationGUID = localizedString._LocalizationGUID

		timeRemainingText3.Set()
		LocalizedText itemNameText = entry.ItemNameText
		  = data.
		System.Single timeLeft14 = data.TimeLeft

		itemNameText.Set()
		  = data.
		entry.EntryId = local110

		while (local72 < local110.Length)
		      = data.
		    ulong local111 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		      = data.
		    local72 += 1
		    local72 += 40
		endwhile
        
		goto INSN_181A666F8
        
		ulong local112 = 0

		INSN_181A666F8:
		UnityEngine.UI.Button buttonComponent = entry.ButtonComponent

		if (local112 != 0)
            goto INSN_181A6672E
        endif

		if (data.IsActive != local72)
            goto INSN_181A6672E
        endif

		if (local110 <= 0)
            goto INSN_181A66734
        endif

		INSN_181A6672E:
		System.Int64 local116 = 1

		INSN_181A66734:
		System.Boolean local117 = local116 != 0

		buttonComponent.interactable = local117
		UnityEngine.UI.Button buttonComponent2 = entry.ButtonComponent
		LocalizedText itemNameText2 = entry.ItemNameText

		System.Boolean isInteractable = buttonComponent2.IsInteractable()
		ulong local122 = 0

		if (isInteractable == False)
            goto INSN_181A66780
        endif

		UnityEngine.Color white = UnityEngine.Color.white

		INSN_181A66780:

		[instruction error - managed method being called is null]

		itemNameText2.SetColor(local122) //(Color color)
		UnityEngine.UI.Image itemIcon3 = entry.ItemIcon
		ulong local126 = 0

		UnityEngine.Color white2 = UnityEngine.Color.white

		itemIcon3.color = local126

		if (white2 != 0)
            goto INSN_181A668DB
        endif
		LocalizedText itemNameText3 = entry.ItemNameText

		UnityEngine.Color color = itemIcon3.GetColor()

		UnityEngine.Color32 color32 = UnityEngine.Color32.op_Implicit()
		LocalizedText itemNameText4 = entry.ItemNameText

		UnityEngine.Color color2 = UnityEngine.Color32.op_Implicit()

		itemNameText4.SetColor()
		UnityEngine.UI.Image itemIcon4 = entry.ItemIcon

		UnityEngine.Color color3 = UnityEngine.Color32.op_Implicit()

		itemIcon4.set_color()
		UnityEngine.UI.Image notUnlockedBackground = entry.NotUnlockedBackground
		UnityEngine.Sprite backgroundSprite_NotUnlocked = entry.BackgroundSprite_NotUnlocked

		notUnlockedBackground.sprite = backgroundSprite_NotUnlocked
		UnityEngine.UI.Image notUnlockedIcon = entry.NotUnlockedIcon
		UnityEngine.Sprite sprite_NotUnlocked_Tech = entry.Sprite_NotUnlocked_Tech

		notUnlockedIcon.sprite = sprite_NotUnlocked_Tech

		INSN_181A668DB:
		UnityEngine.UI.Image notUnlockedBackground2 = entry.NotUnlockedBackground

		UnityEngine.GameObject gameObject5 = notUnlockedBackground2.gameObject
		System.Boolean local152 = gameObject5 == 0

		StunShared.UI.UIHelper.SetActive(gameObject5, local152) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image notUnlockedIcon2 = entry.NotUnlockedIcon

		UnityEngine.GameObject gameObject6 = notUnlockedIcon2.gameObject
		System.Boolean local158 = gameObject6 == 0

		StunShared.UI.UIHelper.SetActive(gameObject6, local158) //(GameObject gameObject, Boolean isActive)
		LocalizedText queuedCountText = entry.QueuedCountText

		UnityEngine.GameObject gameObject7 = queuedCountText.gameObject
		System.Boolean local164 = gameObject7 > 1

		StunShared.UI.UIHelper.SetActive(gameObject7, local164) //(GameObject gameObject, Boolean isActive)
		LocalizedText queuedCountText2 = entry.QueuedCountText

		System.String string = .ToString()

		queuedCountText2.ForceSet(string) //(String text)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: WorkstationRecipeGridSelectionEntry
	static System.String GetTimeString(System.Single timeLeft)
		System.Single local1 = timeLeft / 3600
		ulong local2 = 0
		System.Single local3 = local2 * 3600
		local1 = timeLeft
		System.Single local4 = local1 / 60
		ulong local5 = 0
		System.Single local6 = local5 * 60

		if ( > 0)

		    System.String string = .ToString()

		    System.String string2 = System.String.Concat("", string, " h ") //(String str0, String str1, String str2)
		endif
        

		if ( <= 0)
            goto INSN_181A65FD7
        endif

		System.String string3 = .ToString()

		System.String string4 = System.String.Concat("", string3, " min ") //(String str0, String str1, String str2)

		INSN_181A65FD7:

		if ( <= 0)
            goto INSN_181A6600C
        endif

		System.String string5 = .ToString()

		System.String string6 = System.String.Concat(string4, string5, " sec") //(String str0, String str1, String str2)
		return string6

		INSN_181A6600C:
		return string4



	Generated Pseudocode:

	Declaring Type: WorkstationRecipeGridSelectionEntry
	System.Void .ctor()
		this.RarityAlpha = 0.2
		this.Alpha_NotUnlocked = 50

		base..ctor()
		return


