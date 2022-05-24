Type: ReviveCancelAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelAuthoring
	System.Void SetData(System.Single age, System.Single lifetime, ProjectM.InputFlag attack1, System.Boolean showAbortText, ProjectM.GameDataSystem gameDataSystem)
		UnityEngine.UI.Image progress = this.Progress

		progress.fillAmount = age
		ulong local10 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		inputSystem.GetKeyInputMap()
		LocalizedText textGiveUp = this.TextGiveUp

		UnityEngine.GameObject gameObject = textGiveUp.gameObject

		StunShared.UI.UIHelper.SetActive()
		LocalizedText textGiveUp2 = this.TextGiveUp
		StunLocalization.LocalizationKey lKey_GiveUp = this.LKey_GiveUp

		textGiveUp2.Set(lKey_GiveUp) //(LocalizationKey localizationKey)
		LocalizedText textGiveUp3 = this.TextGiveUp

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		System.String format = localizedKeyValue.IntValue.Format
		System.String format2 = localizedKeyValue.FloatValue.Format
		System.Type _ValueType = localizedKeyValue._ValueType

		textGiveUp3.SetKeyValue()
		LocalizedText textDowned = this.TextDowned
		StunLocalization.LocalizationKey lKey_Downed = this.LKey_Downed

		textDowned.Set(lKey_Downed) //(LocalizationKey localizationKey)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelAuthoring
	System.Void Update()
		StunShared.UI.Motion2DInOut motion2DInOut = this.Motion2DInOut

		if (this.Show == False)
		    ulong local3 = 0

		    StunShared.UI.Evaluateable/State state = motion2DInOut.Evaluate(local3) //(Boolean show)
		    return
		endif
        

		StunShared.UI.Evaluateable/State state2 = motion2DInOut.Evaluate(True) //(Boolean show)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelAuthoring
	System.Void .ctor()

		base..ctor()
		return


