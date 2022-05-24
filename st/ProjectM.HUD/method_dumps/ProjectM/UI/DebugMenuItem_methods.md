Type: DebugMenuItem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void OnDisable()
		TMPro.TMP_InputField inputField = this.InputField
		TMPro.TMP_InputField/SubmitEvent m_OnSubmit = inputField.m_OnSubmit

		m_OnSubmit.RemoveAllListeners()
		UnityEngine.UI.Button button = this.Button
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = button.m_OnClick

		m_OnClick.RemoveAllListeners()
		UnityEngine.UI.Slider slider = this.Slider
		UnityEngine.UI.Slider/SliderEvent m_OnValueChanged = slider.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		UnityEngine.UI.Toggle checkBox = this.CheckBox
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = checkBox.onValueChanged

		onValueChanged.RemoveAllListeners()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitInputField(System.String headerText, UnityEngine.Events.UnityAction`1<System.String> onInputSubmitted, System.Func`1<System.String> initialValueFunc, TMPro.TMP_InputField/ContentType contentType, System.String placeholderText)
		ulong local6 = 0

		this.SetDefaultHeight()
		UnityEngine.GameObject local7 = this.InputFieldSection
		ulong local8 = 0

		this.DisableAllSections()
		ulong local9 = 0

		local7.SetActive(True) //(Boolean value)
		TMPro.TMP_Text local10 = this.SharedItemTitleText
		ulong local11 = 0

		UnityEngine.GameObject local12 = local10.gameObject
		ulong local13 = 0

		local12.SetActive(True) //(Boolean value)
		TMPro.TMP_Text local14 = this.SharedItemTitleText

		local14.text = headerText
		TMPro.TMP_Text local15 = this.SharedItemTitleText
		ulong local16 = 0

		local15.fontSize = 18
		TMPro.TMP_InputField local17 = this.InputField
		TMPro.TMP_InputField/SubmitEvent local18 = local17.m_OnSubmit
		ulong local19 = 0

		local18.RemoveAllListeners()
		TMPro.TMP_InputField local20 = this.InputField
		TMPro.TMP_InputField/SubmitEvent local21 = local20.m_OnSubmit

		local21.AddListener(onInputSubmitted) //(UnityAction`1 call)
		TMPro.TMP_InputField local22 = this.InputField

		if (initialValueFunc != 0)

		    System.String local23 = initialValueFunc.Invoke()
		else
		endif
        
		ulong local24 = 0

		local22.SetTextWithoutNotify("") //(String input)
		TMPro.TMP_InputField local25 = this.InputField
		ulong local26 = 0

		local25.set_contentType()
		TMPro.TMP_InputField local27 = this.InputField
		UnityEngine.UI.Graphic local28 = local27.m_Placeholder
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local29 = 0
		ulong local30 = 0

		if (local28 == 0)
            goto INSN_181425E3F
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != TMP_Text)
            goto INSN_181425DF0
        endif

		INSN_181425DF0:
		ulong local31 = 0

		if (local28 == 0)
            goto INSN_181425E36
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitButton(System.String buttonText, UnityEngine.Events.UnityAction onButtonClick)

		this.SetHeight(52) //(Single height)
		UnityEngine.GameObject buttonSection = this.ButtonSection

		this.DisableAllSections()

		buttonSection.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject
		ulong local11 = 0

		gameObject.SetActive(local11) //(Boolean value)
		TMPro.TMP_Text buttonText = this.ButtonText

		buttonText.text = buttonText
		UnityEngine.UI.Button button = this.Button
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = button.m_OnClick

		m_OnClick.RemoveAllListeners()
		UnityEngine.UI.Button button2 = this.Button
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = button2.m_OnClick

		m_OnClick2.AddListener(onButtonClick) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitButton(System.String headerText, System.String buttonText, UnityEngine.Events.UnityAction onButtonClick)

		this.SetDefaultHeight()
		UnityEngine.GameObject buttonSection = this.ButtonSection

		this.DisableAllSections()

		buttonSection.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject

		gameObject.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText2 = this.SharedItemTitleText

		sharedItemTitleText2.text = headerText
		TMPro.TMP_Text sharedItemTitleText3 = this.SharedItemTitleText

		sharedItemTitleText3.fontSize = 18
		TMPro.TMP_Text buttonText = this.ButtonText

		buttonText.text = buttonText
		UnityEngine.UI.Button button = this.Button
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick = button.m_OnClick

		m_OnClick.RemoveAllListeners()
		UnityEngine.UI.Button button2 = this.Button
		UnityEngine.UI.Button/ButtonClickedEvent m_OnClick2 = button2.m_OnClick

		m_OnClick2.AddListener(onButtonClick) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitSlider(System.String headerText, System.Single minValue, System.Single maxValue, System.Single initialValue, UnityEngine.Events.UnityAction`1<System.Single> onValueChanged)

		this.SetDefaultHeight()
		UnityEngine.GameObject sliderSection = this.SliderSection

		this.DisableAllSections()

		sliderSection.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject

		gameObject.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText2 = this.SharedItemTitleText

		sharedItemTitleText2.text = headerText
		TMPro.TMP_Text sharedItemTitleText3 = this.SharedItemTitleText

		sharedItemTitleText3.fontSize = 18
		UnityEngine.UI.Slider slider = this.Slider
		UnityEngine.UI.Slider/SliderEvent m_OnValueChanged = slider.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		UnityEngine.UI.Slider slider2 = this.Slider
		UnityEngine.UI.Slider/SliderEvent m_OnValueChanged2 = slider2.m_OnValueChanged

		m_OnValueChanged2.AddListener()
		UnityEngine.UI.Slider slider3 = this.Slider

		slider3.minValue = minValue
		UnityEngine.UI.Slider slider4 = this.Slider
		minValue = maxValue

		slider4.maxValue = minValue
		UnityEngine.UI.Slider slider5 = this.Slider

		System.String id = slider5.id
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitCheckBox(System.String headerText, System.String checkBoxText, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChanged, System.Func`1<System.Boolean> getInitialValue)

		this.SetDefaultHeight()
		UnityEngine.GameObject checkBoxSection = this.CheckBoxSection

		this.DisableAllSections()

		checkBoxSection.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject

		gameObject.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText2 = this.SharedItemTitleText

		sharedItemTitleText2.text = headerText
		TMPro.TMP_Text sharedItemTitleText3 = this.SharedItemTitleText

		sharedItemTitleText3.fontSize = 18
		TMPro.TMP_Text checkBoxText = this.CheckBoxText

		checkBoxText.text = checkBoxText
		UnityEngine.UI.Toggle checkBox = this.CheckBox
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = checkBox.onValueChanged

		onValueChanged.RemoveAllListeners()
		UnityEngine.UI.Toggle checkBox2 = this.CheckBox
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged2 = checkBox2.onValueChanged

		onValueChanged2.AddListener(onValueChanged) //(UnityAction`1 call)

		if (constant23 != 0)

		    System.Boolean boolean = .Invoke()
		else
		    ulong local23 = 0
		endif
        
		UnityEngine.UI.Toggle checkBox3 = this.CheckBox
		UnityEngine.UI.Toggle/ToggleTransition toggleTransition = checkBox3.toggleTransition
		checkBox3.toggleTransition = 0
		UnityEngine.UI.Toggle checkBox4 = this.CheckBox

		checkBox4.SetIsOnWithoutNotify(local23) //(Boolean value)
		UnityEngine.UI.Toggle checkBox5 = this.CheckBox
		checkBox5.toggleTransition = toggleTransition
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitCheckBox(System.String checkBoxText, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChanged, System.Func`1<System.Boolean> getInitialValue)

		this.SetHeight(30) //(Single height)
		UnityEngine.GameObject checkBoxSection = this.CheckBoxSection

		this.DisableAllSections()

		checkBoxSection.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject
		ulong local12 = 0

		gameObject.SetActive(local12) //(Boolean value)
		TMPro.TMP_Text checkBoxText = this.CheckBoxText

		checkBoxText.text = checkBoxText

		if (getInitialValue != 0)

		    System.Boolean boolean = getInitialValue.Invoke()
		else
		    ulong local15 = 0
		endif
        
		UnityEngine.UI.Toggle checkBox = this.CheckBox
		UnityEngine.UI.Toggle/ToggleTransition toggleTransition = checkBox.toggleTransition
		checkBox.toggleTransition = 0
		UnityEngine.UI.Toggle checkBox2 = this.CheckBox

		checkBox2.SetIsOnWithoutNotify(local15) //(Boolean value)
		UnityEngine.UI.Toggle checkBox3 = this.CheckBox
		checkBox3.toggleTransition = toggleTransition
		UnityEngine.UI.Toggle checkBox4 = this.CheckBox
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = checkBox4.onValueChanged

		onValueChanged.RemoveAllListeners()
		UnityEngine.UI.Toggle checkBox5 = this.CheckBox
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged2 = checkBox5.onValueChanged

		onValueChanged2.AddListener(onValueChanged) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitSpacing(System.Single height)

		this.SetHeight(height) //(Single height)

		this.DisableAllSections()
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject
		ulong local8 = 0

		gameObject.SetActive(local8) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void InitHeader(System.String text, System.Single fontSize, System.Single marginBottom)
		UnityEngine.GameObject headerSection = this.HeaderSection

		this.DisableAllSections()

		headerSection.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject
		ulong local11 = 0

		gameObject.SetActive(local11) //(Boolean value)
		TMPro.TMP_Text headerText = this.HeaderText

		headerText.text = text
		TMPro.TMP_Text headerText2 = this.HeaderText

		headerText2.fontSize = fontSize

		this.SetHeight(fontSize) //(Single height)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void DisableAllSections()
		UnityEngine.GameObject inputFieldSection = this.InputFieldSection
		ulong local3 = 0

		inputFieldSection.SetActive(local3) //(Boolean value)
		UnityEngine.GameObject buttonSection = this.ButtonSection
		ulong local6 = 0

		buttonSection.SetActive(local6) //(Boolean value)
		UnityEngine.GameObject sliderSection = this.SliderSection
		ulong local9 = 0

		sliderSection.SetActive(local9) //(Boolean value)
		UnityEngine.GameObject checkBoxSection = this.CheckBoxSection
		ulong local12 = 0

		checkBoxSection.SetActive(local12) //(Boolean value)
		UnityEngine.GameObject headerSection = this.HeaderSection
		ulong local15 = 0

		headerSection.SetActive(local15) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void ActivateSection(UnityEngine.GameObject section)

		this.DisableAllSections()

		section.SetActive(True) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void SetHeight(System.Single height)
		UnityEngine.RectTransform mainTransform = this.MainTransform
		ulong local3 = 0

		UnityEngine.Rect rect = .rect
		UnityEngine.RectTransform mainTransform2 = this.MainTransform

		[instruction error - managed method being called is null]

		mainTransform2.set_sizeDelta()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void SetDefaultHeight()
		UnityEngine.RectTransform mainTransform = this.MainTransform
		ulong local2 = 0

		UnityEngine.Rect rect = .rect
		UnityEngine.RectTransform mainTransform2 = this.MainTransform

		[instruction error - managed method being called is null]

		mainTransform2.set_sizeDelta()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void DisableSharedItemTitle()
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject
		ulong local5 = 0

		gameObject.SetActive(local5) //(Boolean value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void SetItemTitleText(System.String text, System.Single fontSize)
		TMPro.TMP_Text sharedItemTitleText = this.SharedItemTitleText

		UnityEngine.GameObject gameObject = sharedItemTitleText.gameObject

		gameObject.SetActive(True) //(Boolean value)
		TMPro.TMP_Text sharedItemTitleText2 = this.SharedItemTitleText

		sharedItemTitleText2.text = text
		TMPro.TMP_Text sharedItemTitleText3 = this.SharedItemTitleText

		sharedItemTitleText3.fontSize = fontSize
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DebugMenuItem
	System.Void .ctor()

		base..ctor()
		return


