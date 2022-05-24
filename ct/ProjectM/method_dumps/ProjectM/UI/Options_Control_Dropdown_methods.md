Type: Options_Control_Dropdown


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Dropdown
	System.Void Initialize(StunLocalization.LocalizationKey textKey, System.Collections.Generic.List`1<System.String> options, System.Int32 initialValue, UnityEngine.Events.UnityAction`1<System.Int32> onValueChanged)
		LocalizedText name = this.Name

		name.Set()
		TMPro.TMP_Dropdown dropdown = this.Dropdown

		dropdown.ClearOptions()
		TMPro.TMP_Dropdown dropdown2 = this.Dropdown

		dropdown2.AddOptions(options) //(List`1 options)
		TMPro.TMP_Dropdown dropdown3 = this.Dropdown

		dropdown3.SetValueWithoutNotify(initialValue) //(Int32 input)
		TMPro.TMP_Dropdown dropdown4 = this.Dropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged = dropdown4.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		TMPro.TMP_Dropdown dropdown5 = this.Dropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged2 = dropdown5.m_OnValueChanged

		m_OnValueChanged2.AddListener()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Dropdown
	System.Void Initialize(StunLocalization.LocalizationKey textKey, System.Collections.Generic.List`1<System.Tuple`2<System.Guid,System.String>> options, System.Int32 initialValue, UnityEngine.Events.UnityAction`1<System.Int32> onValueChanged)
		LocalizedText name = this.Name

		name.Set()
		TMPro.TMP_Dropdown dropdown = this.Dropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged = dropdown.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		TMPro.TMP_Dropdown dropdown2 = this.Dropdown
		TMPro.TMP_Dropdown/DropdownEvent m_OnValueChanged2 = dropdown2.m_OnValueChanged

		m_OnValueChanged2.AddListener()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Dropdown
	System.Void SetOptions(System.Collections.Generic.List`1<System.String> options, System.Int32 initialValue)
		TMPro.TMP_Dropdown dropdown = this.Dropdown

		dropdown.ClearOptions()
		TMPro.TMP_Dropdown dropdown2 = this.Dropdown

		dropdown2.AddOptions(options) //(List`1 options)
		TMPro.TMP_Dropdown dropdown3 = this.Dropdown

		dropdown3.SetValueWithoutNotify(initialValue) //(Int32 input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Dropdown
	System.Void .ctor()

		base..ctor()
		return


