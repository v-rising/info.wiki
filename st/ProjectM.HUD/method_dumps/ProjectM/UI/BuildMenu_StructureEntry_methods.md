Type: BuildMenu_StructureEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureEntry
	System.Void Awake()

		UnityEngine.CanvasGroup component = base.GetComponent<UnityEngine.CanvasGroup>()
		this._CanvasGroup = component



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureEntry
	System.Void RefreshData(ProjectM.UI.BuildMenu_SubStructureEntry_Data& data, ProjectM.PrefabGUID selectedStructure)
		System.Int32 local3 = selectedStructure.GuidHash
		UnityEngine.UI.Image icon = this.Icon

		icon.set_sprite()
		ProjectM.PrefabGUID prefabGuid = data.PrefabGuid
		ulong local8 = 0
		this.PrefabGuid = prefabGuid

		[instruction error - managed method being called is null]
		UnityEngine.CanvasGroup _CanvasGroup = this._CanvasGroup
		this.TooltipPrefabGuid = prefabGuid
		System.Int32 stacks = data.Stacks
		this.Stacks = stacks

		if (data.Disabled != False)
		else
		endif
        

		_CanvasGroup.alpha = 1
		UnityEngine.UI.Image highlighted = this.Highlighted

		UnityEngine.GameObject gameObject = highlighted.gameObject
		System.Boolean highlighted2 = data.Highlighted

		StunShared.UI.UIHelper.SetActive(gameObject, highlighted2) //(GameObject gameObject, Boolean isActive)
		LocalizedText amount = this.Amount

		UnityEngine.GameObject gameObject2 = amount.gameObject
		System.Boolean local21 = this.Stacks > 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local21) //(GameObject gameObject, Boolean isActive)
		System.Int32 stacks2 = data.Stacks
		LocalizedText amount2 = this.Amount

		System.String string = .ToString()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		System.String format = localizedKeyValue.IntValue.Format
		System.String format2 = localizedKeyValue.FloatValue.Format
		System.Type _ValueType = localizedKeyValue._ValueType

		amount2.SetKeyValue()
		ProjectM.UI.SimpleStunButton button = this.Button

		[instruction error - managed method being called is null]

		button.set_ForceHilight()
		ProjectM.UI.SimpleStunButton button2 = this.Button
		UnityEngine.UI.Navigation m_Navigation = button2.m_Navigation
		UnityEngine.UI.Selectable m_SelectOnDown = button2.m_Navigation.m_SelectOnDown

		button2.set_navigation()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenu_StructureEntry
	System.Void .ctor()

		base..ctor()
		return


