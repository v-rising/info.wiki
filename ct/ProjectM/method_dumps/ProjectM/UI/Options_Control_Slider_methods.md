Type: Options_Control_Slider


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Slider
	System.Void Initialize(StunLocalization.LocalizationKey textKey, StunLocalization.LocalizationKey valueKey, System.Single minValue, System.Single maxValue, System.Single initValue, UnityEngine.Events.UnityAction`1<System.Single> onValueChange, System.Func`2<System.Single,System.Single> displayValueTransformer)
		LocalizedText name = this.Name

		name.Set()
		this._DisplayValueTransformer = 0
		StunLocalization.LocalizedKeyValue[] local11 = new StunLocalization.LocalizedKeyValue[1]
		System.Func`2<System.Single,System.Single> _DisplayValueTransformer = this._DisplayValueTransformer

		System.Single single = _DisplayValueTransformer.Invoke(1.401298464324817E-45) //(T arg)

		System.Single single2 = .Invoke()
		local11[0] = constant24
		local11[0] = constant19
		StunLocalization.LocalizedKeyValue local17 = local11[0]
		local11[0] = local17
		StunLocalization.LocalizedKeyValue local18 = local11[2]
		local11[0] = local18

		System.Boolean boolean = .Set()
		LocalizedText value = this.Value
		StunLocalization.LocalizedString _ValueString = this._ValueString
		ProjectM.AssetGuid _LocalizationGUID = this._ValueString._LocalizationGUID

		value.Set(_ValueString) //(LocalizedString localizedString)
		UnityEngine.UI.Slider slider = this.Slider

		slider.minValue = minValue
		UnityEngine.UI.Slider slider2 = this.Slider

		slider2.set_maxValue()
		UnityEngine.UI.Slider slider3 = this.Slider

		slider3.set_value()
		this._OnValueChange = 0
		UnityEngine.UI.Slider slider4 = this.Slider
		UnityEngine.UI.Slider/SliderEvent m_OnValueChanged = slider4.m_OnValueChanged

		m_OnValueChanged.RemoveAllListeners()
		UnityEngine.UI.Slider slider5 = this.Slider
		UnityEngine.UI.Slider/SliderEvent m_OnValueChanged2 = slider5.m_OnValueChanged
		UnityEngine.Events.UnityAction`1<System.Single> unityAction = new UnityEngine.Events.UnityAction`1<System.Single>()

		unityAction..ctor(this, {'OnValueChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnValueChanged2.AddListener(unityAction) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Slider
	System.Void OnValueChange(System.Single newValue)
		StunLocalization.LocalizedKeyValue[] local2 = new StunLocalization.LocalizedKeyValue[1]
		System.Func`2<System.Single,System.Single> _DisplayValueTransformer = this._DisplayValueTransformer

		System.Single single = _DisplayValueTransformer.Invoke(1.401298464324817E-45) //(T arg)

		System.Single single2 = .Invoke()
		local2[0] = constant15
		local2[0] = newValue
		StunLocalization.LocalizedKeyValue local8 = local2[0]
		local2[0] = local8
		StunLocalization.LocalizedKeyValue local9 = local2[2]
		local2[0] = local9

		[instruction error - managed method being called is null]
		LocalizedText value = this.Value
		StunLocalization.LocalizedString _ValueString = this._ValueString
		ProjectM.AssetGuid _LocalizationGUID = this._ValueString._LocalizationGUID

		value.Set(_ValueString) //(LocalizedString localizedString)
		UnityEngine.Events.UnityAction`1<System.Single> _OnValueChange = this._OnValueChange

		if (_OnValueChange != 0)

		    _OnValueChange.Invoke()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Slider
	System.Void .ctor()

		base..ctor()
		return


