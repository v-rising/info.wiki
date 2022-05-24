Type: Options_ControlsPanel


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void Awake()
		ulong local1 = 0
		this.CurrentState = local1

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'KeyCode' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Array values = System.Enum.GetValues(typeFromHandle) //(Type enumType)

		if (values != 0)

		    if (values == 0)
                goto INSN_184B60009
            endif
		endif
        
		this._Values = local1
		System.Int32[] _Values = this._Values
		System.Int32 length = _Values.Length
		System.Boolean[] local8 = new System.Boolean[length]
		this._Keys = local8

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		ProjectM.InputSystem existingSystem = world.GetExistingSystem<ProjectM.InputSystem>()
		this._InputSystem = existingSystem
		ProjectM.UI.SimpleStunButton resetButton = this.ResetButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = resetButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'OnResetButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		return

		INSN_184B60009:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void Start()
		StunLocalization.LocalizationKey lK_Category_Movement = this.LK_Category_Movement
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab, contentNode) //(T prefab, RectTransform anchor)

		optionsCategoryHeader.SetText(lK_Category_Movement) //(LocalizationKey localizationKey)
		System.Int32 2 = 2

		this.AddEntry(2, True) //(AnalogInput inputFlag, Boolean positive)
		ulong local8 = 0
		System.Int32 1 = 1

		this.AddEntry(1, local8) //(AnalogInput inputFlag, Boolean positive)
		ulong local10 = 0
		System.Int32 2 = 2

		this.AddEntry(2, local10) //(AnalogInput inputFlag, Boolean positive)
		System.Int32 1 = 1

		this.AddEntry(1, True) //(AnalogInput inputFlag, Boolean positive)

		this.AddEntry(0x4000000000000000) //(InputFlag inputFlag)
		StunLocalization.LocalizationKey lK_Category_SkillsAndAttacks = this.LK_Category_SkillsAndAttacks
		UnityEngine.RectTransform contentNode2 = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab2 = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader2 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab2, contentNode2) //(T prefab, RectTransform anchor)

		optionsCategoryHeader2.SetText(lK_Category_SkillsAndAttacks) //(LocalizationKey localizationKey)
		System.Int32 2 = 2

		this.AddEntry(2) //(InputFlag inputFlag)
		System.Int32 4 = 4

		this.AddEntry(4) //(InputFlag inputFlag)
		System.Int32 32 = 32

		this.AddEntry(32) //(InputFlag inputFlag)
		System.Int32 8 = 8

		this.AddEntry(8) //(InputFlag inputFlag)
		System.Int32 64 = 64

		this.AddEntry(64) //(InputFlag inputFlag)

		this.AddEntry(128) //(InputFlag inputFlag)

		this.AddEntry(256) //(InputFlag inputFlag)
		System.Int32 16 = 16

		this.AddEntry(16) //(InputFlag inputFlag)

		this.AddEntry(0x40000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x200000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x400000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x800000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x1000000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x2000000000000000) //(InputFlag inputFlag)
		StunLocalization.LocalizationKey lK_Category_General = this.LK_Category_General
		UnityEngine.RectTransform contentNode3 = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab3 = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader3 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab3, contentNode3) //(T prefab, RectTransform anchor)

		optionsCategoryHeader3.SetText(lK_Category_General) //(LocalizationKey localizationKey)
		System.Int32 1 = 1

		this.AddEntry(1) //(InputFlag inputFlag)

		this.AddEntry(0x2000000) //(InputFlag inputFlag)

		this.AddEntry(0x20000000) //(InputFlag inputFlag)

		this.AddEntry(0x10000000) //(InputFlag inputFlag)

		this.AddEntry(0x8000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x2000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x4000000) //(InputFlag inputFlag)

		this.AddEntry(0x100000000) //(InputFlag inputFlag)
		StunLocalization.LocalizationKey lK_Category_Camera = this.LK_Category_Camera
		UnityEngine.RectTransform contentNode4 = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab4 = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader4 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab4, contentNode4) //(T prefab, RectTransform anchor)

		optionsCategoryHeader4.SetText(lK_Category_Camera) //(LocalizationKey localizationKey)

		this.AddEntry(0x200000000000) //(InputFlag inputFlag)
		StunLocalization.LocalizationKey lK_Category_Panels = this.LK_Category_Panels
		UnityEngine.RectTransform contentNode5 = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab5 = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader5 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab5, contentNode5) //(T prefab, RectTransform anchor)

		optionsCategoryHeader5.SetText(lK_Category_Panels) //(LocalizationKey localizationKey)

		this.AddEntry(0x400000000) //(InputFlag inputFlag)

		this.AddEntry(0x800000000) //(InputFlag inputFlag)

		this.AddEntry(0x400000000000) //(InputFlag inputFlag)

		this.AddEntry(0x1000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x10000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x200000000) //(InputFlag inputFlag)
		StunLocalization.LocalizationKey lK_Category_ActionBar = this.LK_Category_ActionBar
		UnityEngine.RectTransform contentNode6 = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab6 = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader6 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab6, contentNode6) //(T prefab, RectTransform anchor)

		optionsCategoryHeader6.SetText(lK_Category_ActionBar) //(LocalizationKey localizationKey)

		this.AddEntry(1024) //(InputFlag inputFlag)

		this.AddEntry(0x800) //(InputFlag inputFlag)

		this.AddEntry(0x1000) //(InputFlag inputFlag)

		this.AddEntry(0x2000) //(InputFlag inputFlag)

		this.AddEntry(0x4000) //(InputFlag inputFlag)

		this.AddEntry(0x8000) //(InputFlag inputFlag)

		this.AddEntry(0x10000) //(InputFlag inputFlag)

		this.AddEntry(0x20000) //(InputFlag inputFlag)

		this.AddEntry(0x40000) //(InputFlag inputFlag)
		StunLocalization.LocalizationKey lK_Category_Building = this.LK_Category_Building
		UnityEngine.RectTransform contentNode7 = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab7 = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader7 = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab7, contentNode7) //(T prefab, RectTransform anchor)

		optionsCategoryHeader7.SetText(lK_Category_Building) //(LocalizationKey localizationKey)

		this.AddEntry(0x4000000000) //(InputFlag inputFlag)

		this.AddEntry(0x100000000000) //(InputFlag inputFlag)

		this.AddEntry(0x8000000000000000) //(InputFlag inputFlag)

		this.AddEntry(0x1000000000) //(InputFlag inputFlag)

		this.AddEntry(0x2000000000) //(InputFlag inputFlag)

		this.AddEntry(0x8000000) //(InputFlag inputFlag)

		this.AddEntry(0x8000000000) //(InputFlag inputFlag)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void AddHeader(StunLocalization.LocalizationKey localizationKey)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.OptionsCategoryHeader categoryHeaderPrefab = this.CategoryHeaderPrefab

		ProjectM.UI.OptionsCategoryHeader optionsCategoryHeader = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.OptionsCategoryHeader>(categoryHeaderPrefab, contentNode) //(T prefab, RectTransform anchor)

		optionsCategoryHeader.SetText()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void AddEntry(ProjectM.InputFlag inputFlag)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.ControlsInputEntry controlsInputEntryPrefab = this.ControlsInputEntryPrefab

		ProjectM.UI.ControlsInputEntry controlsInputEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ControlsInputEntry>(controlsInputEntryPrefab, contentNode) //(T prefab, RectTransform anchor)
		ProjectM.InputSystem _InputSystem = this._InputSystem
		System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean> action = new System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean>()

		action..ctor(this, {'OnEntryButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		controlsInputEntry.SetData(_InputSystem, inputFlag, action) //(InputSystem inputSystem, InputFlag inputFlag, Action`5 onClick)
		System.Collections.Generic.List`1<ProjectM.UI.ControlsInputEntry> _Entries = this._Entries

		_Entries.Add(controlsInputEntry) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void AddEntry(ProjectM.AnalogInput inputFlag, System.Boolean positive)
		UnityEngine.RectTransform contentNode = this.ContentNode
		ProjectM.UI.ControlsInputEntry controlsInputEntryPrefab = this.ControlsInputEntryPrefab

		ProjectM.UI.ControlsInputEntry controlsInputEntry = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<ProjectM.UI.ControlsInputEntry>(controlsInputEntryPrefab, contentNode) //(T prefab, RectTransform anchor)
		ProjectM.InputSystem _InputSystem = this._InputSystem
		System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean> action = new System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean>()

		action..ctor(this, {'OnEntryButtonClicked' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		controlsInputEntry.SetData(_InputSystem, inputFlag, positive, action) //(InputSystem inputSystem, AnalogInput inputFlag, Boolean positive, Action`5 onClick)
		System.Collections.Generic.List`1<ProjectM.UI.ControlsInputEntry> _Entries = this._Entries

		_Entries.Add(controlsInputEntry) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void OnEntryButtonClicked(ProjectM.UI.ControlsInputEntry entry, System.Boolean primary, ProjectM.InputFlag inputFlag, ProjectM.AnalogInput analogInput, System.Boolean positive)
		System.Int32 1 = 1

		this.SetState(1) //(State newState)
		this._SavedEntry = entry
		this._SavedAnalog = 0
		this._SavedInputFlag = inputFlag
		this._SavedPositive = 0
		this._SavedPrimary = primary
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void SetState(ProjectM.UI.Options_ControlsPanel/State newState)
		this.CurrentState = newState

		if (newState == 0)
		    UnityEngine.MonoBehaviour _Popup = this._Popup

		    UnityEngine.GameObject gameObject = _Popup.gameObject
		    ulong local6 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local6) //(GameObject gameObject, Boolean isActive)
		    return
		    return
		endif
        

		if (newState == 1)
		    UnityEngine.MonoBehaviour _Popup2 = this._Popup
		    ulong local9 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(_Popup2, local9) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_184B603CE
            endif
		    UnityEngine.RectTransform popupRect = this.PopupRect
		    UnityEngine.MonoBehaviour popupPrefab = this.PopupPrefab

		    UnityEngine.MonoBehaviour monoBehaviour = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<UnityEngine.MonoBehaviour>(popupPrefab, popupRect) //(T prefab, RectTransform anchor)
		    this._Popup = monoBehaviour

		    INSN_184B603CE:
		    UnityEngine.MonoBehaviour _Popup3 = this._Popup

		    UnityEngine.GameObject gameObject2 = _Popup3.gameObject

		    StunShared.UI.UIHelper.SetActive(gameObject2, True) //(GameObject gameObject, Boolean isActive)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void InitPopup()
		UnityEngine.MonoBehaviour _Popup = this._Popup
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_Popup, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RectTransform popupRect = this.PopupRect
		    UnityEngine.MonoBehaviour popupPrefab = this.PopupPrefab

		    UnityEngine.MonoBehaviour monoBehaviour = StunShared.UI.UIHelper.InstantiatePrefabUnderAnchor<UnityEngine.MonoBehaviour>(popupPrefab, popupRect) //(T prefab, RectTransform anchor)
		    this._Popup = monoBehaviour
		endif
        
		UnityEngine.MonoBehaviour _Popup2 = this._Popup

		UnityEngine.GameObject gameObject = _Popup2.gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, True) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void ClosePopup()
		UnityEngine.MonoBehaviour _Popup = this._Popup

		UnityEngine.GameObject gameObject = _Popup.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void Update()
		ProjectM.UI.Options_ControlsPanel/State currentState = this.CurrentState

		if (currentState != 0)

		    if (currentState == 1)
		        System.Int32[] _Values = this._Values
		        ulong local3 = 0

		        while (local3 < _Values.Length)
		            System.Int32 int32 = _Values[local3]
		            System.Boolean[] _Keys = this._Keys

		            [instruction error - managed method being called is null]
		            local3. = _Values
		            System.Boolean[] _Keys2 = this._Keys

		            if ( == local3)
		                System.Int32[] _Values2 = this._Values
		                local3 += 1
		            endwhile
                    
		            goto INSN_184B60ED5
                    
		            this.CurrentState = local3
		            UnityEngine.MonoBehaviour _Popup = this._Popup

		            UnityEngine.GameObject gameObject = _Popup.gameObject
		            ulong local13 = 0

		            StunShared.UI.UIHelper.SetActive(gameObject, local13) //(GameObject gameObject, Boolean isActive)

		            if (int32 == 0)
                        goto INSN_184B60ED5
                    endif

		            System.String string = System.String.Format("Key Pressed: {0}", gameObject) //(String format, Object arg0)

		            UnityEngine.Debug.Log(string) //(Object message)

		            if (int32 != 27)
                        goto INSN_184B60D7D
                    endif
		            Stunlock.Fmod.FmodEvent cancelSound = this.CancelSound

		            ProjectM.Audio.UIAudio.Play(cancelSound) //(FmodEvent fmodEvent)

		            INSN_184B60D7D:
		            ProjectM.InputFlag _SavedInputFlag = this._SavedInputFlag

		            if (int32 == 8)
                        goto INSN_184B60E13
                    endif

		            if (_SavedInputFlag == constant25)
                        goto INSN_184B60DCD
                    endif
		            ProjectM.InputSystem _InputSystem = this._InputSystem

		            _InputSystem.ModifyKeyInputSetting()
		            Stunlock.Fmod.FmodEvent assignSound = this.AssignSound

		            ProjectM.Audio.UIAudio.Play(assignSound) //(FmodEvent fmodEvent)

		            INSN_184B60DCD:
		            ProjectM.AnalogInput _SavedAnalog = this._SavedAnalog

		            if (_SavedAnalog == constant28)
                        goto INSN_184B60EA3
                    endif
		            ProjectM.InputSystem _InputSystem2 = this._InputSystem
		            System.Boolean _SavedPrimary = this._SavedPrimary

		            _InputSystem2.ModifyAnalogSetting()

		            INSN_184B60E13:

		            if (_SavedAnalog == constant30)
                        goto INSN_184B60E52
                    endif
		            ProjectM.InputSystem _InputSystem3 = this._InputSystem

		            _InputSystem3.ModifyKeyInputSetting()
		            Stunlock.Fmod.FmodEvent clearSound = this.ClearSound

		            ProjectM.Audio.UIAudio.Play(clearSound) //(FmodEvent fmodEvent)

		            INSN_184B60E52:
		            ProjectM.AnalogInput _SavedAnalog2 = this._SavedAnalog

		            if (_SavedAnalog2 == constant33)
                        goto INSN_184B60EA3
                    endif
		            ProjectM.InputSystem _InputSystem4 = this._InputSystem
		            System.Boolean _SavedPrimary2 = this._SavedPrimary
		            ulong local37 = 0
		            System.Boolean _SavedPositive = this._SavedPositive

		            _InputSystem4.ModifyAnalogSetting(_SavedAnalog2, local37, _SavedPositive, _SavedPrimary2) //(AnalogInput analogInput, KeyCode newKey, Boolean positive, Boolean primary)
		            Stunlock.Fmod.FmodEvent clearSound2 = this.ClearSound

		            ProjectM.Audio.UIAudio.Play(clearSound2) //(FmodEvent fmodEvent)

		            INSN_184B60EA3:
		            ProjectM.UI.ControlsInputEntry _SavedEntry = this._SavedEntry

		            _SavedEntry.Refresh()
		            this._SavedEntry = local3
		            this._SavedInputFlag = local3
		            this._SavedAnalog = local3

		            INSN_184B60ED5:
		        endif
                
		        return
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void UpdateEntry(UnityEngine.KeyCode pressedKeyCode)
		ulong local2 = 0
		System.Int32 local3 = pressedKeyCode.value__

		if (pressedKeyCode == 27)
		    Stunlock.Fmod.FmodEvent cancelSound = this.CancelSound

		    ProjectM.Audio.UIAudio.Play(cancelSound) //(FmodEvent fmodEvent)
		else
		    ProjectM.InputFlag _SavedInputFlag = this._SavedInputFlag

		    if (local3 != -9)

		        if (_SavedInputFlag != constant4)
		            ProjectM.InputSystem _InputSystem = this._InputSystem

		            _InputSystem.ModifyKeyInputSetting()
		            Stunlock.Fmod.FmodEvent assignSound = this.AssignSound

		            ProjectM.Audio.UIAudio.Play(assignSound) //(FmodEvent fmodEvent)
		        endif
                
		        ProjectM.AnalogInput _SavedAnalog = this._SavedAnalog

		        if (_SavedAnalog == constant7)
                    goto INSN_184B60B69
                endif
		        ProjectM.InputSystem _InputSystem2 = this._InputSystem
		        System.Boolean _SavedPrimary = this._SavedPrimary

		        _InputSystem2.ModifyAnalogSetting()
		    else

		        if (_SavedInputFlag != constant9)
		            ProjectM.InputSystem _InputSystem3 = this._InputSystem
		            System.Boolean _SavedPrimary2 = this._SavedPrimary
		            ulong local18 = 0

		            _InputSystem3.ModifyKeyInputSetting(_SavedInputFlag, local18, _SavedPrimary2) //(InputFlag inputFlag, KeyCode newKey, Boolean primary)
		            Stunlock.Fmod.FmodEvent clearSound = this.ClearSound

		            ProjectM.Audio.UIAudio.Play(clearSound) //(FmodEvent fmodEvent)
		        endif
                
		        ProjectM.AnalogInput _SavedAnalog2 = this._SavedAnalog

		        if (_SavedAnalog2 == constant12)
                    goto INSN_184B60B69
                endif
		        ProjectM.InputSystem _InputSystem4 = this._InputSystem
		        System.Boolean _SavedPrimary3 = this._SavedPrimary
		        ulong local24 = 0
		        System.Boolean _SavedPositive = this._SavedPositive

		        _InputSystem4.ModifyAnalogSetting(_SavedAnalog2, local24, _SavedPositive, _SavedPrimary3) //(AnalogInput analogInput, KeyCode newKey, Boolean positive, Boolean primary)
		        Stunlock.Fmod.FmodEvent clearSound2 = this.ClearSound
		    endif
            

		    ProjectM.Audio.UIAudio.Play(clearSound2) //(FmodEvent fmodEvent)

		    INSN_184B60B69:
		    ProjectM.UI.ControlsInputEntry _SavedEntry = this._SavedEntry

		    _SavedEntry.Refresh()
		endif
        
		this._SavedEntry = local2
		this._SavedInputFlag = local2
		this._SavedAnalog = local2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void OnResetButtonClicked()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		if (_InputSystem != 0)

		    _InputSystem.RestoreToDefault()
		endif
        

		this.RefreshAll()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void RefreshAll()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.UI.ControlsInputEntry> _Entries = this._Entries

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    local2.Refresh()
		endif
        

		.Dispose()

		if (local9 != 0)
            goto INSN_184B602D1
        endif
		return
		throw new System.NullReferenceException()

		INSN_184B602D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.Options_ControlsPanel
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.UI.ControlsInputEntry> list = new System.Collections.Generic.List`1<ProjectM.UI.ControlsInputEntry>()

		list..ctor()
		this._Entries = list

		base..ctor()
		return


