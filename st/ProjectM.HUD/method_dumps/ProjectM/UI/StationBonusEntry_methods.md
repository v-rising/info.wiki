Type: StationBonusEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StationBonusEntry
	static System.Void RefreshData(ProjectM.UI.StationBonusEntry entry, ProjectM.UI.StationBonusEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data> parent)
		UnityEngine.Sprite sprite_Locked = data.Sprite_Locked
		UnityEngine.UI.Image sprite = entry.Sprite
		StunLocalization.LocalizationKey bonusKey = data.BonusKey
		StunLocalization.LocalizationKey textRequirements = data.TextRequirements
		StunLocalization.LocalizationKey textBonus = data.TextBonus
		  = data.

		if (constant9 != 0)
		    UnityEngine.Sprite sprite_Locked2 = data.Sprite_Locked
		    StunLocalization.LocalizationKey bonusKey2 = data.BonusKey
		    StunLocalization.LocalizationKey textRequirements2 = data.TextRequirements
		    StunLocalization.LocalizationKey textBonus2 = data.TextBonus
		      = data.
		else
		    UnityEngine.Sprite sprite_Locked3 = data.Sprite_Locked
		    StunLocalization.LocalizationKey textRequirements3 = data.TextRequirements
		    StunLocalization.LocalizationKey bonusKey3 = data.BonusKey
		    StunLocalization.LocalizationKey textBonus3 = data.TextBonus
		      = data.
		endif
        

		sprite.sprite = sprite_Locked3
		UnityEngine.UI.Image bonusTextImage = entry.BonusTextImage

		UnityEngine.GameObject gameObject = bonusTextImage.gameObject
		UnityEngine.Sprite sprite_Locked4 = data.Sprite_Locked
		StunLocalization.LocalizationKey bonusKey4 = data.BonusKey
		StunLocalization.LocalizationKey textRequirements4 = data.TextRequirements
		StunLocalization.LocalizationKey textBonus4 = data.TextBonus
		  = data.

		System.Boolean boolean = UnityEngine.Object.op_Inequality()

		StunShared.UI.UIHelper.SetActive(gameObject, boolean) //(GameObject gameObject, Boolean isActive)
		LocalizedText bonusText = entry.BonusText

		UnityEngine.GameObject gameObject2 = bonusText.gameObject
		ulong local43 = 0
		UnityEngine.Sprite sprite_Locked5 = data.Sprite_Locked
		  = data.
		StunLocalization.LocalizationKey bonusKey5 = data.BonusKey
		StunLocalization.LocalizationKey textRequirements5 = data.TextRequirements
		StunLocalization.LocalizationKey textBonus5 = data.TextBonus

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(bonusText, local43) //(Object x, Object y)

		StunShared.UI.UIHelper.SetActive(gameObject2, boolean2) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image bonusImage = entry.BonusImage

		UnityEngine.GameObject gameObject3 = bonusImage.gameObject
		ulong local57 = 0
		UnityEngine.Sprite sprite_Locked6 = data.Sprite_Locked
		  = data.
		StunLocalization.LocalizationKey bonusKey6 = data.BonusKey
		StunLocalization.LocalizationKey textRequirements6 = data.TextRequirements
		StunLocalization.LocalizationKey textBonus6 = data.TextBonus

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(bonusImage, local57) //(Object x, Object y)

		StunShared.UI.UIHelper.SetActive(gameObject3, boolean3) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image bonusImage2 = entry.BonusImage
		UnityEngine.Sprite sprite_Locked7 = data.Sprite_Locked
		StunLocalization.LocalizationKey bonusKey7 = data.BonusKey
		StunLocalization.LocalizationKey textRequirements7 = data.TextRequirements
		StunLocalization.LocalizationKey textBonus7 = data.TextBonus
		  = data.

		bonusImage2.set_sprite()
		UnityEngine.Sprite sprite_Locked8 = data.Sprite_Locked
		UnityEngine.UI.Image bonusImage3 = entry.BonusImage
		StunLocalization.LocalizationKey bonusKey8 = data.BonusKey
		StunLocalization.LocalizationKey textRequirements8 = data.TextRequirements
		StunLocalization.LocalizationKey textBonus8 = data.TextBonus
		  = data.

		if (constant28 == 0)
            goto INSN_180C46910
        endif

		INSN_180C46910:

		bonusImage3.set_color()
		UnityEngine.Sprite sprite_Locked9 = data.Sprite_Locked
		StunLocalization.LocalizationKey bonusKey9 = data.BonusKey
		StunLocalization.LocalizationKey textRequirements9 = data.TextRequirements
		StunLocalization.LocalizationKey textBonus9 = data.TextBonus

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		LocalizedText bonusText2 = entry.BonusText
		StunLocalization.LocalizedKeyValue[] local100 = new StunLocalization.LocalizedKeyValue[1]
		ulong local101 = 0
		local100[0] = constant39
		local100[0] = local97
		local100[0] = local98
		local100[0] = local99

		bonusText2.Set(local101, local100) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		LocalizedText bonusText3 = entry.BonusText

		if (constant44 == 0)
            goto INSN_180C46A2A
        endif

		INSN_180C46A2A:

		bonusText3.SetColor(local101) //(Color color)
		UnityEngine.UI.Image bonusTextImage2 = entry.BonusTextImage

		if (constant47 == 0)
            goto INSN_180C46A67
        endif
		  = data.

		INSN_180C46A67:
		UnityEngine.Sprite sprite_Locked_ImageText = data.Sprite_Locked_ImageText

		bonusTextImage2.sprite = sprite_Locked_ImageText
		LocalizedText bonusTitle = entry.BonusTitle
		StunLocalization.LocalizedKeyValue[] local112 = new StunLocalization.LocalizedKeyValue[1]
		ulong local113 = 0
		local112[0] = constant39
		local112[0] = local97
		local112[0] = local98
		local112[0] = local99

		bonusTitle.Set(local113, local112) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		LocalizedText bonusTitle2 = entry.BonusTitle

		if (constant56 == 0)
            goto INSN_180C46B00
        endif

		INSN_180C46B00:

		bonusTitle2.SetColor(local113) //(Color color)
		UnityEngine.UI.Image status = entry.Status

		UnityEngine.GameObject gameObject4 = status.gameObject

		StunShared.UI.UIHelper.SetActive()
		StunLocalization.LocalizationKey textRequirements10 = data.TextRequirements
		System.Nullable`1<StunLocalization.LocalizationKey> floorType = data.FloorType
		entry.LKey_Requirement = textRequirements10
		StunLocalization.LocalizationKey textBonus10 = data.TextBonus
		entry.LKey_FloorType = floorType
		entry.LKey_Bonus = textBonus10
		  = data.
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.StationBonusEntry
	System.Void .ctor()

		base..ctor()
		return


