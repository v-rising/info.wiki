Type: Popup_ServerSettingDetails_SettingEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails_SettingEntry
	System.Void SetTooltip(StunLocalization.LocalizationKey mappingTooltip)
		ProjectM.UI.SimpleStunButton tooltipHover = this.TooltipHover

		System.Boolean isEmpty = mappingTooltip.IsEmpty
		System.Boolean local5 = isEmpty == False

		StunShared.UI.UIHelper.SetActive(tooltipHover, local5) //(MonoBehaviour behaviour, Boolean isActive)

		System.Boolean isEmpty2 = mappingTooltip.IsEmpty

		if (isEmpty2 == False)
		    ProjectM.UI.SimpleStunButton tooltipHover2 = this.TooltipHover
		    tooltipHover2.m_NormalTooltipText = constant4
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Popup_ServerSettingDetails_SettingEntry
	System.Void .ctor()

		base..ctor()
		return


