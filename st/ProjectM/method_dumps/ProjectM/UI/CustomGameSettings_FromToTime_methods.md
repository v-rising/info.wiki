Type: CustomGameSettings_FromToTime


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void Initialize(StunLocalization.LocalizationKey textKey, System.Nullable`1<StunLocalization.LocalizationKey> tooltipKey, ProjectM.StartEndTimeData defValue, ProjectM.StartEndTimeData initValue, System.Action`1<ProjectM.StartEndTimeData> onValueChange)

		[instruction error - managed method being called is null]
		System.Boolean has_value = tooltipKey.has_value

		this.Initialize()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void Initialize(StunLocalization.LocalizedString text, System.Nullable`1<StunLocalization.LocalizationKey> tooltipKey, ProjectM.StartEndTimeData defValue, ProjectM.StartEndTimeData initValue, System.Action`1<ProjectM.StartEndTimeData> onValueChange)
		LocalizedText headerText = this.HeaderText
		ulong local7 = 0
		ProjectM.AssetGuid _LocalizationGUID = text._LocalizationGUID

		headerText.Set()
		this._DefaultValue = defValue
		this._InitValue = 0
		ProjectM.StartEndTimeData startEndTimeData = new ProjectM.StartEndTimeData()

		startEndTimeData..ctor()
		this._CurrentValue = startEndTimeData
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		_CurrentValue.StartHour = startEndTimeData
		ProjectM.StartEndTimeData _CurrentValue2 = this._CurrentValue
		_CurrentValue2.StartMinute = startEndTimeData
		ProjectM.StartEndTimeData _CurrentValue3 = this._CurrentValue
		_CurrentValue3.EndHour = startEndTimeData
		ProjectM.StartEndTimeData _CurrentValue4 = this._CurrentValue
		_CurrentValue4.EndMinute = startEndTimeData

		if ( != 0)

		    T value = .Value

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty == False)
		        ProjectM.UI.SimpleStunButton infoButton = this.InfoButton

		        T value2 = .Value
		        infoButton.m_NormalTooltipText = constant41
		    endif
            
		    ProjectM.UI.SimpleStunButton infoButton2 = this.InfoButton

		    UnityEngine.Transform transform = infoButton2.transform

		    if ( != 0)
                goto INSN_184B80DC8
            endif

		    INSN_184B80DC8:

		    T value3 = .Value

		    System.Boolean isEmpty2 = .IsEmpty
		    System.Boolean local32 = isEmpty2 == False

		    [instruction error - managed method being called is null]
		    ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = resetButton.m_OnClick

		    m_OnClick.RemoveAllListeners()
		    ProjectM.UI.SimpleStunButton resetButton2 = this.ResetButton
		    ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = resetButton2.m_OnClick
		    UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		    unityAction..ctor(this, {'<Initialize>b__14_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnClick2.AddListener(unityAction) //(UnityAction call)
		    ProjectM.StartEndTimeData _DefaultValue = this._DefaultValue
		    System.Byte endMinute = _DefaultValue.EndMinute
		    System.Byte endHour = _DefaultValue.EndHour
		    System.Byte startMinute = _DefaultValue.StartMinute
		    System.Byte startHour = _DefaultValue.StartHour

		    this.UpdateFields(startHour, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		    TMPro.TMP_InputField fromHourValueField = this.FromHourValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged = fromHourValueField.m_OnValueChanged

		    m_OnValueChanged.RemoveAllListeners()
		    TMPro.TMP_InputField fromHourValueField2 = this.FromHourValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged2 = fromHourValueField2.m_OnValueChanged
		    UnityEngine.Events.UnityAction`1<System.String> unityAction2 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction2..ctor(this, {'<Initialize>b__14_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnValueChanged2.AddListener(unityAction2) //(UnityAction`1 call)
		    TMPro.TMP_InputField fromHourValueField3 = this.FromHourValueField
		    TMPro.TMP_InputField/SelectionEvent m_OnDeselect = fromHourValueField3.m_OnDeselect
		    UnityEngine.Events.UnityAction`1<System.String> unityAction3 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction3..ctor(this, {'<Initialize>b__14_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnDeselect.AddListener(unityAction3) //(UnityAction`1 call)
		    TMPro.TMP_InputField fromMinuteValueField = this.FromMinuteValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged3 = fromMinuteValueField.m_OnValueChanged

		    m_OnValueChanged3.RemoveAllListeners()
		    TMPro.TMP_InputField fromMinuteValueField2 = this.FromMinuteValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged4 = fromMinuteValueField2.m_OnValueChanged
		    UnityEngine.Events.UnityAction`1<System.String> unityAction4 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction4..ctor(this, {'<Initialize>b__14_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnValueChanged4.AddListener(unityAction4) //(UnityAction`1 call)
		    TMPro.TMP_InputField fromMinuteValueField3 = this.FromMinuteValueField
		    TMPro.TMP_InputField/SelectionEvent m_OnDeselect2 = fromMinuteValueField3.m_OnDeselect
		    UnityEngine.Events.UnityAction`1<System.String> unityAction5 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction5..ctor(this, {'<Initialize>b__14_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnDeselect2.AddListener(unityAction5) //(UnityAction`1 call)
		    TMPro.TMP_InputField toHourValueField = this.ToHourValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged5 = toHourValueField.m_OnValueChanged

		    m_OnValueChanged5.RemoveAllListeners()
		    TMPro.TMP_InputField toHourValueField2 = this.ToHourValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged6 = toHourValueField2.m_OnValueChanged
		    UnityEngine.Events.UnityAction`1<System.String> unityAction6 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction6..ctor(this, {'<Initialize>b__14_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnValueChanged6.AddListener(unityAction6) //(UnityAction`1 call)
		    TMPro.TMP_InputField toHourValueField3 = this.ToHourValueField
		    TMPro.TMP_InputField/SelectionEvent m_OnDeselect3 = toHourValueField3.m_OnDeselect
		    UnityEngine.Events.UnityAction`1<System.String> unityAction7 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction7..ctor(this, {'<Initialize>b__14_6' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnDeselect3.AddListener(unityAction7) //(UnityAction`1 call)
		    TMPro.TMP_InputField toMinuteValueField = this.ToMinuteValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged7 = toMinuteValueField.m_OnValueChanged

		    m_OnValueChanged7.RemoveAllListeners()
		    TMPro.TMP_InputField toMinuteValueField2 = this.ToMinuteValueField
		    TMPro.TMP_InputField/OnChangeEvent m_OnValueChanged8 = toMinuteValueField2.m_OnValueChanged
		    UnityEngine.Events.UnityAction`1<System.String> unityAction8 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction8..ctor(this, {'<Initialize>b__14_7' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnValueChanged8.AddListener(unityAction8) //(UnityAction`1 call)
		    TMPro.TMP_InputField toMinuteValueField3 = this.ToMinuteValueField
		    TMPro.TMP_InputField/SelectionEvent m_OnDeselect4 = toMinuteValueField3.m_OnDeselect
		    UnityEngine.Events.UnityAction`1<System.String> unityAction9 = new UnityEngine.Events.UnityAction`1<System.String>()

		    unityAction9..ctor(this, {'<Initialize>b__14_8' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    m_OnDeselect4.AddListener(unityAction9) //(UnityAction`1 call)
		    this._OnValueChange = 0
		    ProjectM.StartEndTimeData _CurrentValue5 = this._CurrentValue
		    ProjectM.StartEndTimeData _DefaultValue2 = this._DefaultValue
		    System.Byte startHour2 = _DefaultValue2.StartHour

		    if (_CurrentValue5.StartHour != startHour2)
                goto INSN_184B81245
            endif
		    System.Byte startMinute2 = _DefaultValue2.StartMinute

		    if (_CurrentValue5.StartMinute != startMinute2)
                goto INSN_184B81245
            endif
		    System.Byte endHour2 = _DefaultValue2.EndHour

		    if (_CurrentValue5.EndHour != endHour2)
                goto INSN_184B81245
            endif
		    System.Byte endMinute2 = _DefaultValue2.EndMinute
		    System.Boolean local90 = _CurrentValue5.EndMinute != endMinute2

		    INSN_184B81245:
		    UnityEngine.UI.Image modified = this.Modified

		    UnityEngine.GameObject gameObject = modified.gameObject
		    ulong local95 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local95) //(GameObject gameObject, Boolean isActive)
		    ProjectM.UI.SimpleStunButton resetButton3 = this.ResetButton

		    resetButton3.interactable = True
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void SetDefaultValues(System.Boolean apply)

		if (apply != False)
		    ProjectM.StartEndTimeData _DefaultValue = this._DefaultValue
		    System.Byte endMinute = _DefaultValue.EndMinute
		    System.Byte endHour = _DefaultValue.EndHour
		    System.Byte startMinute = _DefaultValue.StartMinute
		    System.Byte startHour = _DefaultValue.StartHour

		    this.OnValueChanged(startHour, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		endif
        
		ProjectM.StartEndTimeData _DefaultValue2 = this._DefaultValue
		System.Byte endMinute2 = _DefaultValue2.EndMinute
		System.Byte endHour2 = _DefaultValue2.EndHour
		System.Byte startMinute2 = _DefaultValue2.StartMinute
		System.Byte startHour2 = _DefaultValue2.StartHour

		this.UpdateFields(startHour2, startMinute2, endHour2, endMinute2) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Int32 TryGetValue(System.String text)
		ulong local2 = 0

		System.Boolean boolean = System.Int32.TryParse(text, local2) //(String s, Int32& result)
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void OnValueChanged(System.Int32 fromHour, System.Int32 fromMinute, System.Int32 toHour, System.Int32 toMinute)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		_CurrentValue.StartHour = fromHour
		ProjectM.StartEndTimeData _CurrentValue2 = this._CurrentValue
		_CurrentValue2.StartMinute = fromMinute
		ProjectM.StartEndTimeData _CurrentValue3 = this._CurrentValue
		_CurrentValue3.EndHour = toHour
		ProjectM.StartEndTimeData _CurrentValue4 = this._CurrentValue
		_CurrentValue4.EndMinute = 59
		System.Action`1<ProjectM.StartEndTimeData> _OnValueChange = this._OnValueChange

		if (_OnValueChange != 0)
		    ProjectM.StartEndTimeData _CurrentValue5 = this._CurrentValue

		    _OnValueChange.Invoke(_CurrentValue5) //(T obj)
		endif
        
		ProjectM.StartEndTimeData _CurrentValue6 = this._CurrentValue
		ProjectM.StartEndTimeData _DefaultValue = this._DefaultValue
		System.Byte startHour = _CurrentValue6.StartHour

		if (startHour != _DefaultValue.StartHour)
            goto INSN_184B8149B
        endif
		System.Byte startMinute = _DefaultValue.StartMinute

		if (_CurrentValue6.StartMinute != startMinute)
            goto INSN_184B8149B
        endif
		System.Byte endHour = _DefaultValue.EndHour

		if (_CurrentValue6.EndHour != endHour)
            goto INSN_184B8149B
        endif
		System.Byte endMinute = _DefaultValue.EndMinute
		System.Boolean local18 = _CurrentValue6.EndMinute != endMinute

		INSN_184B8149B:
		ProjectM.StartEndTimeData _InitValue = this._InitValue

		if (startHour != _InitValue.StartHour)
            goto INSN_184B814D1
        endif
		System.Byte startMinute2 = _InitValue.StartMinute

		if (_CurrentValue6.StartMinute != startMinute2)
            goto INSN_184B814D1
        endif
		System.Byte endHour2 = _InitValue.EndHour

		if (_CurrentValue6.EndHour != endHour2)
            goto INSN_184B814D1
        endif
		System.Byte endMinute2 = _InitValue.EndMinute
		System.Boolean local23 = _CurrentValue6.EndMinute != endMinute2

		INSN_184B814D1:
		UnityEngine.UI.Image modified = this.Modified

		UnityEngine.GameObject gameObject = modified.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton resetButton = this.ResetButton

		resetButton.interactable = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Boolean TimeDiff(ProjectM.StartEndTimeData x, ProjectM.StartEndTimeData y)
		System.Byte startHour = y.StartHour

		if (x.StartHour == startHour)
		    System.Byte startMinute = y.StartMinute

		    if (x.StartMinute == startMinute)
		        System.Byte endHour = y.EndHour

		        if (x.EndHour == endHour)
		            System.Byte endMinute = y.EndMinute
		            System.Boolean local7 = x.EndMinute != endMinute
		            return local7
		        endif
                
		        return True
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void UpdateFields(System.Int32 fromHour, System.Int32 fromMinute, System.Int32 toHour, System.Int32 toMinute)
		TMPro.TMP_InputField fromHourValueField = this.FromHourValueField

		System.String string = .ToString("00") //(String format)

		fromHourValueField.SetTextWithoutNotify(string) //(String input)
		TMPro.TMP_InputField fromMinuteValueField = this.FromMinuteValueField

		System.String string2 = .ToString("00") //(String format)

		fromMinuteValueField.SetTextWithoutNotify(string2) //(String input)
		TMPro.TMP_InputField toHourValueField = this.ToHourValueField

		System.String string3 = .ToString("00") //(String format)

		toHourValueField.SetTextWithoutNotify(string3) //(String input)
		TMPro.TMP_InputField toMinuteValueField = this.ToMinuteValueField

		System.String string4 = .ToString("00") //(String format)

		toMinuteValueField.SetTextWithoutNotify(string4) //(String input)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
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

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void Update()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_0()
		ProjectM.StartEndTimeData _DefaultValue = this._DefaultValue
		System.Byte endMinute = _DefaultValue.EndMinute
		System.Byte endHour = _DefaultValue.EndHour
		System.Byte startMinute = _DefaultValue.StartMinute
		System.Byte startHour = _DefaultValue.StartHour

		this.OnValueChanged(startHour, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		ProjectM.StartEndTimeData _DefaultValue2 = this._DefaultValue
		System.Byte endMinute2 = _DefaultValue2.EndMinute
		System.Byte endHour2 = _DefaultValue2.EndHour
		System.Byte startMinute2 = _DefaultValue2.StartMinute
		System.Byte startHour2 = _DefaultValue2.StartHour

		this.UpdateFields(startHour2, startMinute2, endHour2, endMinute2) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_1(System.String v)
		ulong local2 = 0

		System.Boolean boolean = System.Int32.TryParse(v, local2) //(String s, Int32& result)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte endMinute = _CurrentValue.EndMinute
		System.Byte endHour = _CurrentValue.EndHour
		System.Byte startMinute = _CurrentValue.StartMinute

		this.OnValueChanged(local2, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_2(System.String v)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte endMinute = _CurrentValue.EndMinute
		System.Byte endHour = _CurrentValue.EndHour
		System.Byte startMinute = _CurrentValue.StartMinute
		System.Byte startHour = _CurrentValue.StartHour

		this.UpdateFields(startHour, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_3(System.String v)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte startHour = _CurrentValue.StartHour
		ulong local4 = 0

		System.Boolean boolean = System.Int32.TryParse(v, local4) //(String s, Int32& result)
		ProjectM.StartEndTimeData _CurrentValue2 = this._CurrentValue
		System.Byte endMinute = _CurrentValue2.EndMinute
		System.Byte endHour = _CurrentValue2.EndHour

		this.OnValueChanged(startHour, local4, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_4(System.String v)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte endMinute = _CurrentValue.EndMinute
		System.Byte endHour = _CurrentValue.EndHour
		System.Byte startMinute = _CurrentValue.StartMinute
		System.Byte startHour = _CurrentValue.StartHour

		this.UpdateFields(startHour, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_5(System.String v)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte startHour = _CurrentValue.StartHour
		System.Byte startMinute = _CurrentValue.StartMinute
		ulong local5 = 0

		System.Boolean boolean = System.Int32.TryParse(v, local5) //(String s, Int32& result)
		ProjectM.StartEndTimeData _CurrentValue2 = this._CurrentValue
		System.Byte endMinute = _CurrentValue2.EndMinute

		this.OnValueChanged(startHour, startMinute, local5, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_6(System.String v)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte endMinute = _CurrentValue.EndMinute
		System.Byte endHour = _CurrentValue.EndHour
		System.Byte startMinute = _CurrentValue.StartMinute
		System.Byte startHour = _CurrentValue.StartHour

		this.UpdateFields(startHour, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_7(System.String v)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte endHour = _CurrentValue.EndHour
		System.Byte startHour = _CurrentValue.StartHour
		System.Byte startMinute = _CurrentValue.StartMinute
		ulong local7 = 0

		System.Boolean boolean = System.Int32.TryParse(v, local7) //(String s, Int32& result)

		this.OnValueChanged(startHour, startMinute, endHour, local7) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CustomGameSettings_FromToTime
	System.Void <Initialize>b__14_8(System.String v)
		ProjectM.StartEndTimeData _CurrentValue = this._CurrentValue
		System.Byte endMinute = _CurrentValue.EndMinute
		System.Byte endHour = _CurrentValue.EndHour
		System.Byte startMinute = _CurrentValue.StartMinute
		System.Byte startHour = _CurrentValue.StartHour

		this.UpdateFields(startHour, startMinute, endHour, endMinute) //(Int32 fromHour, Int32 fromMinute, Int32 toHour, Int32 toMinute)
		return
		throw new System.NullReferenceException()


