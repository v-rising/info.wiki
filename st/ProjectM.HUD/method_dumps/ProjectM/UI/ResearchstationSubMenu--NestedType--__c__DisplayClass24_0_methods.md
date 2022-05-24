Type: <>c__DisplayClass24_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu/<>c__DisplayClass24_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ResearchstationSubMenu/<>c__DisplayClass24_0
	System.Void <StunShared.UI.IInitializeableUI.InitializeUI>b__1(ResearchEntry entry, ResearchEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		ResearchGroupEntry category = this.category
		  = data.
		StunLocalization.LocalizedKeyValue[] values = data.Desc.Values
		System.Int32 int32 = data.Desc._LocalizationGUID._c
		UnityEngine.Sprite itemSprite = data.ItemSprite
		System.Collections.Generic.List`1<CostData> requirements = data.Requirements
		System.Boolean neverShowQuestionmarkResearch = data.NeverShowQuestionmarkResearch

		ResearchEntry.RefreshData()
		return
		throw new System.NullReferenceException()


