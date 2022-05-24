Type: CustomGameSettings_Slider


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void Initialize(StunLocalization.LocalizationKey textKey, System.Nullable`1<StunLocalization.LocalizationKey> tooltipKey, System.Single minValue, System.Single maxValue, System.Single defValue, System.Single initValue, System.Int32 decimals, System.Boolean wholeNumbers, System.Action`1<System.Single> onValueChange)

		[instruction error - managed method being called is null]
		System.Boolean has_value = tooltipKey.has_value

		this.Initialize()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void Initialize(StunLocalization.LocalizedString text, System.Nullable`1<StunLocalization.LocalizationKey> tooltipKey, System.Single minValue, System.Single maxValue, System.Single defValue, System.Single initValue, System.Int32 decimals, System.Boolean wholeNumbers, System.Action`1<System.Single> onValueChange)
		ulong local10 = 0
		ProjectM.UI.CustomGameSettings_Slider/<>c__DisplayClass13_0 enumeratorInstance = new ProjectM.UI.CustomGameSettings_Slider/<>c__DisplayClass13_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.defValue = 0
		LocalizedText headerText = this.HeaderText
		this._MinValue = minValue
		this._MaxValue = 0
		this._Decimals = 0
		ProjectM.AssetGuid _LocalizationGUID = text._LocalizationGUID

		headerText.Set()
		UnityEngine.UI.Slider slider = this.Slider
		UnityEngine.UI.Slider/SliderEvent m_OnValueChanged = slider.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		UnityEngine.UI.Slider slider2 = this.Slider
		UnityEngine.UI.Slider/SliderEvent m_OnValueChanged2 = slider2.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.Single> unityAction = new UnityEngine.Events.UnityAction`1<System.Single>()

		unityAction..ctor(this, {'Slider_OnValueChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged2.AddListener(unityAction) //(UnityAction`1 call)
		UnityEngine.UI.Slider slider3 = this.Slider

		slider3.set_wholeNumbers()
		UnityEngine.UI.Slider slider4 = this.Slider

		slider4.minValue = minValue
		UnityEngine.UI.Slider slider5 = this.Slider

		slider5.set_maxValue()
		UnityEngine.UI.Slider slider6 = this.Slider

		slider6.set_value()
		TMPro.TMP_InputField valueField = this.ValueField
		 += 2

		valueField.set_contentType()
		TMPro.TMP_InputField valueField2 = this.ValueField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged3 = valueField2.m_OnValueChanged

		m_OnValueChanged3.RemoveAllListeners()
		TMPro.TMP_InputField valueField3 = this.ValueField
		TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged4 = valueField3.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.String> unityAction2 = new UnityEngine.Events.UnityAction`1<System.String>()

		unityAction2..ctor(this, {'TextField_OnValueChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged4.AddListener(unityAction2) //(UnityAction`1 call)

		if ( != 0)

		    T value = .Value

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        ProjectM.UI.SimpleStunButton infoButton = this.InfoButton

		        T value2 = .Value
		        infoButton.m_NormalTooltipText = constant59
		    endif
            
		    ProjectM.UI.SimpleStunButton infoButton2 = this.InfoButton

		    UnityEngine.Transform transform = infoButton2.transform

		    if ( != 0)
                goto INSN_184B828F2
            endif

		    INSN_184B828F2:

		    T value3 = .Value

		    System.Boolean isEmpty2 = .IsEmpty
		    System.Boolean local53 = isEmpty2 == False

		    [instruction error - managed method being called is null]
		    ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = resetButton.m_OnClick

		    m_OnClick.RemoveAllListeners()
		    ProjectM.UI.SimpleStunButton resetButton2 = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = resetButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		    unityAction3..ctor(enumeratorInstance, {'<Initialize>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction3) //(UnityAction call)
		    this._OnValueChange = 0

		    if (m_OnClick2 == 0)
                goto INSN_184B829C9
            endif
		    System.Int64 local64 = 1

		    INSN_184B829C9:
		    UnityEngine.UI.Image modified = this.Modified

		    UnityEngine.GameObject gameObject = modified.gameObject
		    ulong local69 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local69) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.SimpleStunButton resetButton3 = this.ResetButton

		    resetButton3.interactable = local64
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void SetModified(System.Boolean modified, System.Boolean initDiff)
		UnityEngine.UI.Image modified = this.Modified

		UnityEngine.GameObject gameObject = modified.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, initDiff) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		initDiff = modified

		resetButton.interactable = initDiff
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void TextField_OnValueChange(System.String stringValue)

		System.Boolean boolean = System.Single.TryParse()

		if (boolean != False)
		    System.Single _Value = this._Value
		    System.Single _MaxValue = this._MaxValue
		    System.Single _MinValue = this._MinValue

		    System.Boolean isNaN = System.Single.IsNaN(_Value) //(Single f)

		    if (isNaN == False)

		        if (_Value > _MaxValue)
		        endif
                
		        _Value = _MaxValue
		    endif
            

		    System.Boolean isNaN2 = System.Single.IsNaN(_Value) //(Single f)

		    if (isNaN2 != False)
                goto INSN_184B82C73
            endif

		    if (_MinValue <= _Value)
                goto INSN_184B82C77
            endif

		    INSN_184B82C73:
		    _Value = _MinValue

		    INSN_184B82C77:
		    TMPro.TMP_InputField valueField = this.ValueField
		    this._Value = _Value
		    ulong local12 = 0

		    System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		    System.String string = .ToString(invariantCulture) //(IFormatProvider provider)

		    valueField.SetTextWithoutNotify(string) //(String input)
		    UnityEngine.UI.Slider slider = this.Slider
		    System.Single m_MaxValue = slider.m_MaxValue
		    System.Single m_MinValue = slider.m_MinValue
		    System.Single _Value2 = this._Value

		    System.Single single = UnityEngine.Mathf.Clamp(_Value2, m_MinValue, m_MaxValue) //(Single value, Single min, Single max)
		    m_MinValue = single

		    slider.SetValueWithoutNotify(m_MinValue) //(Single input)
		    System.Action`1<System.Single> _OnValueChange = this._OnValueChange

		    if (_OnValueChange == 0)
                goto INSN_184B82D28
            endif

		    _OnValueChange.Invoke()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void SetValue(System.Single newValue)
		System.Int32 _Decimals = this._Decimals
		ulong local3 = 0

		System.Double double = System.Math.Round(local3, _Decimals) //(Double value, Int32 digits)
		System.Action`1<System.Single> _OnValueChange = this._OnValueChange
		ulong local7 = 0

		if (_OnValueChange != 0)

		    _OnValueChange.Invoke(_Decimals) //(T obj)
		endif
        

		if (_OnValueChange == 0)
            goto INSN_184B82B6E
        endif
		UnityEngine.UI.Slider slider = this.Slider

		slider.SetValueWithoutNotify(local7) //(Single input)

		INSN_184B82B6E:
		TMPro.TMP_InputField valueField = this.ValueField

		System.String string = System.String.Format("{0}", local10) //(String format, Object arg0)

		valueField.text = string
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void Slider_OnValueChange(System.Single newVal)
		System.Int32 _Decimals = this._Decimals
		ulong local3 = 0

		System.Double double = System.Math.Round(local3, _Decimals) //(Double value, Int32 digits)
		System.Action`1<System.Single> _OnValueChange = this._OnValueChange
		ulong local7 = 0

		if (_OnValueChange != 0)

		    _OnValueChange.Invoke(_Decimals) //(T obj)
		endif
        

		if (_OnValueChange == 0)
            goto INSN_184B82B6E
        endif
		UnityEngine.UI.Slider slider = this.Slider

		slider.SetValueWithoutNotify(local7) //(Single input)

		INSN_184B82B6E:
		TMPro.TMP_InputField valueField = this.ValueField

		System.String string = System.String.Format("{0}", local10) //(String format, Object arg0)

		valueField.text = string
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void Update()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Single GetValue()
		System.Single _Value = this._Value
		return _Value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_Slider
	System.Void .ctor()

		base..ctor()
		return


