Type: ServantCoffinstationSubMenu_ChangeNamePopup


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
	System.Void OnAwake()
		TMPro.TMP_InputField nameInputField = this.NameInputField
		System.Int32 1 = 1

		nameInputField.lineLimit = 1
		TMPro.TMP_InputField nameInputField2 = this.NameInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = nameInputField2.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		TMPro.TMP_InputField nameInputField3 = this.NameInputField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged2 = nameInputField3.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction..ctor(this, {'<OnAwake>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged2.AddListener(unityAction) //(UnityAction`1 call)
		ulong local9 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		this._Random = random
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
	System.Void Update()
		ulong local1 = 0
		TMPro.TMP_InputField nameInputField = this.NameInputField
		System.String m_Text = nameInputField.m_Text
		ulong local5 = 0

		Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult(m_Text, local5) //(String name, ValidNameMode nameMode)
		RandomLocalizationKeys randomLocalizationKeys = this.RandomLocalizationKeys
		System.Int32 local8 = validNameResult.value__
		LocalizedText nameStatus = this.NameStatus
		System.Int32 local11 = validNameResult.value__

		System.Boolean boolean = randomLocalizationKeys.TryGetLocalizationKey()

		StunShared.UI.UIHelper.SetActive<LocalizedText>(nameStatus, boolean) //(T behaviour, Boolean isActive)
		ProjectM.UI.SimpleStunButton confirmButton = this.ConfirmButton
		System.Boolean local14 = local8 == 1

		confirmButton.interactable = local14

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty == False)
		    LocalizedText nameStatus2 = this.NameStatus

		    nameStatus2.Set(local1) //(LocalizationKey localizationKey)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
	System.Void RandomizeServantName(ProjectM.GenderType genderType)
		TMPro.TMP_InputField nameInputField = this.NameInputField

		System.String randomServantName = this.GetRandomServantName(genderType) //(GenderType genderType)

		nameInputField.text = randomServantName
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
	System.String GetRandomServantName(ProjectM.GenderType genderType)
		System.Int32 local2 = genderType.value__

		if (this._Random == 0)
		    ulong local3 = 0

		    Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		    this._Random = random
		endif
        
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()

		if (local2 == 0)
            goto INSN_18169C23D
        endif

		if (local2 != 1)
            goto INSN_18169C2CA
        endif
		UnityEngine.TextAsset femaleServantNames = this.FemaleServantNames

		System.String text = femaleServantNames.text
		System.Char[] local9 = new System.Char[2]
		local9[0] = 10

		INSN_18169C23D:
		UnityEngine.TextAsset maleServantNames = this.MaleServantNames

		System.String text2 = maleServantNames.text
		System.Char[] local13 = new System.Char[2]
		local13[0] = 10
		local13[0] = 13

		System.String[] stringArray = text2.Split()

		list.AddRange(stringArray) //(IEnumerable`1 collection)

		INSN_18169C2CA:
		System.Int32 _size = list._size

		if (_size == 0)
            goto INSN_18169C325
        endif
		Unity.Mathematics.Random _Random = this._Random
		System.UInt32 local18 = _Random.state
		this._Random = local18
		System.UInt32 local19 = _Random.state
		System.UInt32 local20 = local19 * _size
		ulong local21 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = list._items
		T t = _items[local20]
		return t

		INSN_18169C325:
		return ""
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
	System.Void RandomizeMountName()

		if (this._Random == 0)
		    ulong local1 = 0

		    Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		    this._Random = random
		endif
        
		UnityEngine.TextAsset mountNames = this.MountNames

		System.String text = mountNames.text
		System.Char[] local6 = new System.Char[1]
		local6[0] = 10

		System.String[] stringArray = text.Split(local6) //(Char[] separator)
		System.Int32 length = stringArray.Length

		if (length == 0)
            goto INSN_18169C5D4
        endif
		Unity.Mathematics.Random _Random = this._Random
		System.UInt32 local11 = _Random.state
		System.UInt32 local12 = _Random.state
		this._Random = local11
		System.UInt32 local13 = local12 * length
		TMPro.TMP_InputField nameInputField = this.NameInputField
		System.String string = stringArray[local13]

		nameInputField.text = string

		INSN_18169C5D4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
	System.Void <OnAwake>b__8_0(System.String newValue)
		System.Int32 2 = 2

		System.Boolean boolean = Project.Shared.ValidNameChecker.TryStripRegexPattern(newValue, "[
        	]+", 2) //(String& input, String regexPattern, RegexOptions options)

		if (boolean != False)
		    TMPro.TMP_InputField nameInputField = this.NameInputField

		    nameInputField.SetTextWithoutNotify(newValue) //(String input)
		endif
        
		return
		throw new System.NullReferenceException()


