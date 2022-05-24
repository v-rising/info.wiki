Type: CharacterCreationScreen


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void InitializeUI()
		ProjectM.UI.ImageGridSelectionEntry genderEntryPrefab = this.GenderEntryPrefab
		UnityEngine.UI.GridLayoutGroup genderEntriesParent = this.GenderEntriesParent
		System.Action`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> action = new System.Action`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data>()

		action..ctor(this, {'<InitializeUI>b__55_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data> gridSelectionGroup = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ImageGridSelectionEntry,ProjectM.UI.ImageGridSelectionEntry/Data>()
		ulong local5 = 0

		gridSelectionGroup..ctor(genderEntryPrefab, genderEntriesParent, action, local7, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.GenderImageSelectionGroup = gridSelectionGroup
		ProjectM.UI.ColorGridSelectionEntry newColorEntryPrefab = this.NewColorEntryPrefab
		UnityEngine.UI.GridLayoutGroup skintoneColorEntriesParent = this.SkintoneColorEntriesParent
		System.Action`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> action2 = new System.Action`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>()

		action2..ctor(this, {'<InitializeUI>b__55_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> gridSelectionGroup2 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>()

		gridSelectionGroup2..ctor(newColorEntryPrefab, skintoneColorEntriesParent, action2, local13, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.SkintoneColorSelectionGroup = gridSelectionGroup2
		ProjectM.UI.ColorGridSelectionEntry newColorEntryPrefab2 = this.NewColorEntryPrefab
		UnityEngine.UI.GridLayoutGroup eyeColorEntriesParent = this.EyeColorEntriesParent
		System.Action`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> action3 = new System.Action`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>()

		action3..ctor(this, {'<InitializeUI>b__55_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> gridSelectionGroup3 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>()

		gridSelectionGroup3..ctor(newColorEntryPrefab2, eyeColorEntriesParent, action3, local19, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.EyeColorSelectionGroup = gridSelectionGroup3
		ProjectM.UI.ColorGridSelectionEntry newColorEntryPrefab3 = this.NewColorEntryPrefab
		UnityEngine.UI.GridLayoutGroup hairColorEntriesParent = this.HairColorEntriesParent
		System.Action`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> action4 = new System.Action`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>()

		action4..ctor(this, {'<InitializeUI>b__55_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data> gridSelectionGroup4 = new ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.ColorGridSelectionEntry,ProjectM.UI.ColorGridSelectionEntry/Data>()

		gridSelectionGroup4..ctor(newColorEntryPrefab3, hairColorEntriesParent, action4, local25, local5, local5) //(T prefab, LayoutGroup parent, Action`2 onEntryUpdate, Boolean canSelectEntries, Action`1 onEntryInitialized, List`1 preInstantiatedEntries)
		this.HairColorSelectionGroup = gridSelectionGroup4
		TMPro.TMP_InputField nameInputField = this.NameInputField
		System.Int32 24 = 24

		nameInputField.characterLimit = 24
		TMPro.TMP_InputField nameInputField2 = this.NameInputField
		System.Int32 1 = 1

		nameInputField2.lineLimit = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void Awake()

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string = System.String.Concat(name, " - Awake") //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void ShowResponse(ProjectM.CreateCharacterFailureReason failureReason)
		System.Int64 local2 = 1

		if (failureReason != 1)
		else
		    LocalizedText responseText = this.ResponseText
		      = responseText.
		      = responseText.
		    StunLocalization.LocalizationKey lK_NameInvalid = this.LK_NameInvalid

		    responseText.Set(lK_NameInvalid) //(LocalizationKey localizationKey)
		endif
        
		UnityEngine.RectTransform _ResponsePopup = this._ResponsePopup

		UnityEngine.GameObject gameObject = _ResponsePopup.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local2) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void ShowResponse(ProjectM.RegisterCharacterNameResult result)
		System.Int64 local2 = 1

		if (result != 1)
		else
		    LocalizedText responseText = this.ResponseText
		      = responseText.
		      = responseText.
		    StunLocalization.LocalizationKey lK_NameInvalid = this.LK_NameInvalid

		    responseText.Set(lK_NameInvalid) //(LocalizationKey localizationKey)
		endif
        
		UnityEngine.RectTransform _ResponsePopup = this._ResponsePopup

		UnityEngine.GameObject gameObject = _ResponsePopup.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, local2) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void <InitializeUI>b__55_0(ProjectM.UI.ImageGridSelectionEntry entry, ProjectM.UI.ImageGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		ProjectM.UI.ImageGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void <InitializeUI>b__55_1(ProjectM.UI.ColorGridSelectionEntry entry, ProjectM.UI.ColorGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		ProjectM.UI.ColorGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void <InitializeUI>b__55_2(ProjectM.UI.ColorGridSelectionEntry entry, ProjectM.UI.ColorGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		ProjectM.UI.ColorGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationScreen
	System.Void <InitializeUI>b__55_3(ProjectM.UI.ColorGridSelectionEntry entry, ProjectM.UI.ColorGridSelectionEntry/Data data)
		ulong local3 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()

		ProjectM.UI.ColorGridSelectionEntry.RefreshData()
		return
		throw new System.NullReferenceException()


