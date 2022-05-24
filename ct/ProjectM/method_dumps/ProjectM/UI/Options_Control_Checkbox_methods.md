Type: Options_Control_Checkbox


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Checkbox
	System.Void Initialize(StunLocalization.LocalizationKey textKey, System.Boolean initValue, UnityEngine.Events.UnityAction`1<System.Boolean> onValueChange)
		LocalizedText name = this.Name

		name.Set()
		UnityEngine.UI.Toggle toggle = this.Toggle

		toggle.isOn = initValue
		this._OnValueChange = onValueChange
		UnityEngine.UI.Toggle toggle2 = this.Toggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged = toggle2.onValueChanged

		onValueChanged.RemoveAllListeners()
		UnityEngine.UI.Toggle toggle3 = this.Toggle
		UnityEngine.UI.Toggle/ToggleEvent onValueChanged2 = toggle3.onValueChanged
		UnityEngine.Events.UnityAction`1<System.Boolean> unityAction = new UnityEngine.Events.UnityAction`1<System.Boolean>()

		unityAction..ctor(this, {'OnValueChange' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		onValueChanged2.AddListener(unityAction) //(UnityAction`1 call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Checkbox
	System.Void OnValueChange(System.Boolean newValue)
		UnityEngine.Events.UnityAction`1<System.Boolean> _OnValueChange = this._OnValueChange

		if (_OnValueChange != 0)

		    _OnValueChange.Invoke(newValue) //(T0 arg0)
		endif
        
		ProjectM.UISoundType clickSound = this.ClickSound
		ProjectM.UISoundMapping uISoundMapping = this.UISoundMapping

		ProjectM.Audio.UIAudio.Play(uISoundMapping, clickSound) //(UISoundMapping soundMapping, UISoundType soundType)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_Control_Checkbox
	System.Void .ctor()

		base..ctor()
		return


