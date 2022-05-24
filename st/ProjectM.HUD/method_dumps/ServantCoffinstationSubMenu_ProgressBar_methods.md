Type: ServantCoffinstationSubMenu_ProgressBar


	Generated Pseudocode:

	Declaring Type: ServantCoffinstationSubMenu_ProgressBar
	System.Void Refresh(System.Single currentProgress, System.Single finishedProgress, System.Boolean isFinished, System.Single multiplier)
		UnityEngine.UI.Image image = this.Image

		image.fillAmount = currentProgress

		if (isFinished == False)
		    ProjectM.UI.LocalizationTimeKeys timeKeys = this.TimeKeys
		    ulong local8 = 0
		      = finishedProgress * .

		    StunLocalization.LocalizedString localizedString = .BuildTimeString()
		    System.Int64 local10 = 1
		    LocalizedText text = this.Text
		    StunLocalization.LocalizationKey lKey_InProgress = this.LKey_InProgress
		    StunLocalization.LocalizedKeyValue[] local13 = new StunLocalization.LocalizedKeyValue[1]

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local13[0] = constant17
		    local13[0] = local17
		    local13[0] = local18
		    local13[0] = local19

		    text.Set(lKey_InProgress, local13) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		    return
		endif
        
		LocalizedText text2 = this.Text
		StunLocalization.LocalizationKey lKey_Finished = this.LKey_Finished

		text2.Set(lKey_Finished) //(LocalizationKey localizationKey)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ServantCoffinstationSubMenu_ProgressBar
	System.Void .ctor()

		base..ctor()
		return


