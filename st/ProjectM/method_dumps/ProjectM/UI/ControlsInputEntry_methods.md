Type: ControlsInputEntry


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void Awake()
		ProjectM.UI.SimpleStunButton primaryButton = this.PrimaryButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = primaryButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'PrimaryButtonClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton secondaryButton = this.SecondaryButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = secondaryButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'SecondaryButtonClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void PrimaryButtonClick()
		System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean> _OnClick = this._OnClick

		if (_OnClick != 0)
		    ProjectM.InputFlag _InputFlag = this._InputFlag
		    System.Boolean _Positive = this._Positive
		    ProjectM.AnalogInput _AnalogInput = this._AnalogInput

		    _OnClick.Invoke(this, True, _InputFlag, _AnalogInput, _Positive) //(T1 arg1, T2 arg2, T3 arg3, T4 arg4, T5 arg5)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SecondaryButtonClick()
		System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean> _OnClick = this._OnClick

		if (_OnClick != 0)
		    ulong local2 = 0
		    ProjectM.InputFlag _InputFlag = this._InputFlag
		    System.Boolean _Positive = this._Positive
		    ProjectM.AnalogInput _AnalogInput = this._AnalogInput

		    _OnClick.Invoke(this, local2, _InputFlag, _AnalogInput, _Positive) //(T1 arg1, T2 arg2, T3 arg3, T4 arg4, T5 arg5)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetInputName(System.String text)
		LocalizedText inputName = this.InputName

		if (inputName != 0)

		    inputName.ForceSet(text) //(String text)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetInputName(StunLocalization.LocalizationKey loc)
		LocalizedText inputName = this.InputName

		if (inputName != 0)

		    inputName.Set()
		    LocalizedText inputName2 = this.InputName

		    if (inputName2 != 0)

		        inputName2.Set()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetInputName(ProjectM.InputFlag inputFlag)
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local3 = 0
		ProjectM.InputFlag _InputFlag = this._InputFlag

		System.Boolean boolean = _InputSystem.TryGetInputFlagLocalization(_InputFlag, local3) //(InputFlag inputFlag, LocalizationKey& loc)

		if (boolean == False)

		    System.String string = boolean.ToString()
		    local8 = boolean
		    LocalizedText inputName = this.InputName

		    if (inputName != 0)

		        inputName.ForceSet(string) //(String text)
		    endif
            
		    return
		endif
        
		LocalizedText inputName2 = this.InputName

		if (inputName2 == 0)
            goto INSN_184A1EBEB
        endif

		inputName2.Set(local3) //(LocalizationKey localizationKey)
		LocalizedText inputName3 = this.InputName

		if (inputName3 == 0)
            goto INSN_184A1EBEB
        endif

		inputName3.Set(local3) //(LocalizationKey localizationKey)

		INSN_184A1EBEB:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetInputName(ProjectM.AnalogInput analogInput)
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local3 = 0
		System.Boolean _Positive = this._Positive
		ProjectM.AnalogInput _AnalogInput = this._AnalogInput

		System.Boolean boolean = _InputSystem.TryGetAnalogInputLocalization(_AnalogInput, _Positive, local3) //(AnalogInput analogInput, Boolean positive, LocalizationKey& loc)

		if (boolean == False)

		    System.String string = boolean.ToString()
		    local8 = boolean
		    LocalizedText inputName = this.InputName

		    if (inputName != 0)

		        inputName.ForceSet(string) //(String text)
		    endif
            
		    return
		endif
        
		LocalizedText inputName2 = this.InputName

		if (inputName2 == 0)
            goto INSN_184A1EAB8
        endif

		inputName2.Set(local3) //(LocalizationKey localizationKey)
		LocalizedText inputName3 = this.InputName

		if (inputName3 == 0)
            goto INSN_184A1EAB8
        endif

		inputName3.Set(local3) //(LocalizationKey localizationKey)

		INSN_184A1EAB8:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetPrimary(System.String text)
		LocalizedText primaryKeyName = this.PrimaryKeyName

		UnityEngine.GameObject gameObject = primaryKeyName.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image primaryIcon = this.PrimaryIcon

		UnityEngine.GameObject gameObject2 = primaryIcon.gameObject
		ulong local10 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local10) //(GameObject gameObject, Boolean isActive)
		LocalizedText primaryKeyName2 = this.PrimaryKeyName

		if (primaryKeyName2 != 0)

		    primaryKeyName2.ForceSet(text) //(String text)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetPrimary(UnityEngine.Sprite sprite)
		LocalizedText primaryKeyName = this.PrimaryKeyName

		UnityEngine.GameObject gameObject = primaryKeyName.gameObject
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image primaryIcon = this.PrimaryIcon

		UnityEngine.GameObject gameObject2 = primaryIcon.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image primaryIcon2 = this.PrimaryIcon

		primaryIcon2.sprite = sprite
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetSecondary(System.String text)
		LocalizedText secondaryKeyName = this.SecondaryKeyName

		UnityEngine.GameObject gameObject = secondaryKeyName.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image secondaryIcon = this.SecondaryIcon

		UnityEngine.GameObject gameObject2 = secondaryIcon.gameObject
		ulong local10 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local10) //(GameObject gameObject, Boolean isActive)
		LocalizedText secondaryKeyName2 = this.SecondaryKeyName

		if (secondaryKeyName2 != 0)

		    secondaryKeyName2.ForceSet(text) //(String text)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetSecondary(UnityEngine.Sprite sprite)
		LocalizedText secondaryKeyName = this.SecondaryKeyName

		UnityEngine.GameObject gameObject = secondaryKeyName.gameObject
		ulong local6 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image secondaryIcon = this.SecondaryIcon

		UnityEngine.GameObject gameObject2 = secondaryIcon.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image secondaryIcon2 = this.SecondaryIcon

		secondaryIcon2.sprite = sprite
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void ClearSecondary()
		LocalizedText secondaryKeyName = this.SecondaryKeyName

		UnityEngine.GameObject gameObject = secondaryKeyName.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		UnityEngine.UI.Image secondaryIcon = this.SecondaryIcon

		UnityEngine.GameObject gameObject2 = secondaryIcon.gameObject
		ulong local10 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local10) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetData(ProjectM.InputSystem inputSystem, ProjectM.InputFlag inputFlag, System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean> onClick)
		this._InputSystem = inputSystem
		this._OnClick = onClick
		this._InputFlag = inputFlag
		this._AnalogInput = 0

		this.Refresh()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void SetData(ProjectM.InputSystem inputSystem, ProjectM.AnalogInput inputFlag, System.Boolean positive, System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean> onClick)
		this._InputSystem = inputSystem
		this._OnClick = 0
		this._AnalogInput = inputFlag
		this._InputFlag = 0
		this._Positive = positive

		this.Refresh()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void Refresh()
		ProjectM.InputFlag _InputFlag = this._InputFlag
		ulong local2 = 0

		if (_InputFlag != constant5)
		    ProjectM.InputFlag _InputFlag2 = this._InputFlag
		    ProjectM.InputSystem _InputSystem = this._InputSystem
		    ulong local6 = 0

		    System.Boolean boolean = _InputSystem.TryGetInputFlagLocalization(_InputFlag2, null) //(InputFlag inputFlag, LocalizationKey& loc)

		    if (boolean == False)

		        System.String string = boolean.ToString()
		        local9 = boolean
		        LocalizedText inputName = this.InputName

		        if (inputName == 0)
                    goto INSN_184A1E4E3
                endif

		        inputName.ForceSet(string) //(String text)
		    else
		        LocalizedText inputName2 = this.InputName

		        if (inputName2 != 0)

		            inputName2.Set()
		            LocalizedText inputName3 = this.InputName

		            if (inputName3 != 0)
		                ulong local15 = 0

		                inputName3.Set()
		            endif
                    
		            ProjectM.InputSystem _InputSystem2 = this._InputSystem
		            ProjectM.InputFlag _InputFlag3 = this._InputFlag

		            _InputSystem2.GetKeyInputMap(_InputFlag3, local15, local6, local18) //(InputFlag input, String& inputText, Sprite& inputIcon, Boolean primary)
		            ProjectM.InputSystem _InputSystem3 = this._InputSystem
		            ProjectM.InputFlag _InputFlag4 = this._InputFlag

		            _InputSystem3.GetKeyInputMap(_InputFlag4, local15, local6, local2) //(InputFlag input, String& inputText, Sprite& inputIcon, Boolean primary)
		            ulong local22 = 0

		            System.Boolean boolean2 = UnityEngine.Object.op_Inequality()

		            if (boolean2 != False)
                        goto INSN_184A1E577
                    endif

		            this.SetPrimary(local22) //(String text)

		            INSN_184A1E577:

		            this.SetPrimary(local22) //(Sprite sprite)
		            ulong local26 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality()

		            if (boolean3 != False)
                        goto INSN_184A1E67D
                    endif

		            this.SetSecondary(local26) //(String text)
		        endif
                
		        ProjectM.AnalogInput _AnalogInput = this._AnalogInput

		        if (_AnalogInput == constant30)
                    goto INSN_184A1E7B6
                endif
		        ProjectM.InputSystem _InputSystem4 = this._InputSystem

		        System.Boolean boolean4 = _InputSystem4.TryGetAnalogInputLocalization()

		        if (boolean4 != False)
                    goto INSN_184A1E68B
                endif

		        System.String string2 = boolean4.ToString()
		        local36 = boolean4
		        LocalizedText inputName4 = this.InputName

		        if (inputName4 == 0)
                    goto INSN_184A1E6C3
                endif

		        inputName4.ForceSet(string2) //(String text)

		        INSN_184A1E67D:

		        inputName4.SetSecondary()

		        INSN_184A1E68B:
		        LocalizedText inputName5 = this.InputName

		        if (inputName5 == 0)
                    goto INSN_184A1E6C3
                endif

		        inputName5.Set()
		        LocalizedText inputName6 = this.InputName

		        if (inputName6 == 0)
                    goto INSN_184A1E6C3
                endif

		        inputName6.Set()

		        INSN_184A1E6C3:
		        ProjectM.InputSystem _InputSystem5 = this._InputSystem

		        _InputSystem5.GetInputFlagFromAnalogInputMap()
		        ProjectM.InputSystem _InputSystem6 = this._InputSystem

		        _InputSystem6.GetInputFlagFromAnalogInputMap()
		        ulong local53 = 0

		        System.Boolean boolean5 = UnityEngine.Object.op_Inequality()

		        if (boolean5 != False)
                    goto INSN_184A1E76B
                endif

		        this.SetPrimary(local53) //(String text)

		        INSN_184A1E76B:

		        this.SetPrimary(local53) //(Sprite sprite)
		        ulong local57 = 0

		        System.Boolean boolean6 = UnityEngine.Object.op_Inequality()

		        if (boolean6 != False)
                    goto INSN_184A1E7DA
                endif

		        this.SetSecondary(local57) //(String text)

		        INSN_184A1E7B6:
		        return

		        INSN_184A1E7DA:

		        this.SetSecondary(local57) //(Sprite sprite)
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInputEntry
	System.Void .ctor()

		base..ctor()
		return


