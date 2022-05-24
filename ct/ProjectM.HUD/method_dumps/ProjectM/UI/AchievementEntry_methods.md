Type: AchievementEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Boolean get_Refresh()
		System.Boolean Refresh = this.<Refresh>k__BackingField
		return Refresh



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void set_Refresh(System.Boolean value)
		this.<Refresh>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Boolean get_ClaimButtonHover()
		ProjectM.UI.SimpleStunButton claimButton = this.ClaimButton

		if (claimButton.IsHovered == False)
		    ulong local2 = 0
		    return local2
		endif
        
		UnityEngine.GameObject claimButtonParent = this.ClaimButtonParent

		UnityEngine.Transform transform = claimButtonParent.transform

		UnityEngine.Vector3 localScale = .localScale
		System.Single single = localScale.z
		return single
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Boolean get_BackgroundHover()
		System.Boolean _BackgroundHover = this._BackgroundHover
		return _BackgroundHover



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void SetQuestText(StunLocalization.LocalizationKey questKey, System.String color, System.Int32 value1, System.Int32 value2)
		LocalizedText text_Quest = this.Text_Quest
		StunLocalization.LocalizationKey questTextFormat = this.QuestTextFormat
		StunLocalization.LocalizedKeyValue[] local7 = new StunLocalization.LocalizedKeyValue[4]

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local7[0] = constant16
		local7[0] = local12
		local7[0] = local13
		local7[0] = local14

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		local7[8] = constant21
		local7[8] = local18
		local7[8] = local19
		local7[8] = local20

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		local7[16] = constant26
		local7[16] = local24
		local7[16] = local25
		local7[16] = local26

		StunLocalization.LocalizedKeyValue localizedKeyValue4 = StunLocalization.LocalizedKeyValue.Create()
		local7[24] = constant32
		local7[24] = local30
		local7[24] = local31
		local7[24] = local32

		text_Quest.Set(questTextFormat, local7) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void SetQuestText(StunLocalization.LocalizationKey questKey)
		LocalizedText text_Quest = this.Text_Quest

		text_Quest.Set()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void OnBackgroundEnter()
		this._BackgroundHover = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void OnBackgroundExit()
		this._BackgroundHover = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void OnIconEnter()
		UnityEngine.RectTransform iconTooltip = this.IconTooltip

		UnityEngine.GameObject gameObject = iconTooltip.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void OnIconExit()
		UnityEngine.RectTransform iconTooltip = this.IconTooltip

		UnityEngine.GameObject gameObject = iconTooltip.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void ReInit()
		this.<Refresh>k__BackingField = True
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementEntry
	System.Void .ctor()
		this.<Refresh>k__BackingField = True

		base..ctor()
		return


