Type: PlaySelectModeMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void Awake()
		ulong local3 = 0
		this._SelectedGameMode = local3
		this. = local3
		ProjectM.UI.SimpleStunButton gameModePVE_Button = this.GameModePVE_Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick = gameModePVE_Button.m_OnClick
		UnityEngine.Events.UnityAction unityAction = new UnityEngine.Events.UnityAction()

		unityAction..ctor(this, {'<Awake>b__32_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick.AddListener(unityAction) //(UnityAction call)
		ProjectM.UI.SimpleStunButton gameModePVP_Button = this.GameModePVP_Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick2 = gameModePVP_Button.m_OnClick
		UnityEngine.Events.UnityAction unityAction2 = new UnityEngine.Events.UnityAction()

		unityAction2..ctor(this, {'<Awake>b__32_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick2.AddListener(unityAction2) //(UnityAction call)
		ProjectM.UI.SimpleStunButton gameModeFullLootPVP_Button = this.GameModeFullLootPVP_Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick3 = gameModeFullLootPVP_Button.m_OnClick
		UnityEngine.Events.UnityAction unityAction3 = new UnityEngine.Events.UnityAction()

		unityAction3..ctor(this, {'<Awake>b__32_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick3.AddListener(unityAction3) //(UnityAction call)
		ProjectM.UI.SimpleStunButton gameModeSoloPVP_Button = this.GameModeSoloPVP_Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick4 = gameModeSoloPVP_Button.m_OnClick
		UnityEngine.Events.UnityAction unityAction4 = new UnityEngine.Events.UnityAction()

		unityAction4..ctor(this, {'<Awake>b__32_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick4.AddListener(unityAction4) //(UnityAction call)
		ProjectM.UI.SimpleStunButton gameModeDuoPVP_Button = this.GameModeDuoPVP_Button
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick5 = gameModeDuoPVP_Button.m_OnClick
		UnityEngine.Events.UnityAction unityAction5 = new UnityEngine.Events.UnityAction()

		unityAction5..ctor(this, {'<Awake>b__32_4' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick5.AddListener(unityAction5) //(UnityAction call)
		ProjectM.UI.SimpleStunButton backButton = this.BackButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick6 = backButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction6 = new UnityEngine.Events.UnityAction()

		unityAction6..ctor(this, {'GoBack' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick6.AddListener(unityAction6) //(UnityAction call)
		ProjectM.UI.SimpleStunButton findServersButton = this.FindServersButton
		ProjectM.UI.SimpleStunButton/ButtonClickedEvent m_OnClick7 = findServersButton.m_OnClick
		UnityEngine.Events.UnityAction unityAction7 = new UnityEngine.Events.UnityAction()

		unityAction7..ctor(this, {'FindServersButton_OnClick' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		m_OnClick7.AddListener(unityAction7) //(UnityAction call)
		ProjectM.UI.SimpleStunButton gameModePVP_Button2 = this.GameModePVP_Button

		this.SetStuff(gameModePVP_Button2, 1, 3) //(SimpleStunButton button, GameModeSelectionFlow2 gameMode, ClanSizeFilterSetting clanSize)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void SetStuff(ProjectM.UI.SimpleStunButton button, ProjectM.GameModeSelectionFlow2 gameMode, ProjectM.UI.ClanSizeFilterSetting clanSize)
		System.Int32 local4 = clanSize.value__
		ProjectM.UI.SimpleStunButton _SelectedGameModeButton = this._SelectedGameModeButton
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedGameModeButton, local7) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SimpleStunButton _SelectedGameModeButton2 = this._SelectedGameModeButton
		    ulong local11 = 0

		    _SelectedGameModeButton2.ForceHilight = local11
		endif
        
		this._SelectedGameModeButton = button

		..ctor(gameMode) //(T value)
		this._SelectedGameMode2 = boolean

		..ctor(local4) //(T value)
		ProjectM.UI.SimpleStunButton _SelectedGameModeButton3 = this._SelectedGameModeButton
		this._SelectedClanSize = boolean
		System.Int64 local15 = 1

		_SelectedGameModeButton3.ForceHilight = local15

		if (gameMode == constant17)
            goto INSN_18277EA3A
        endif

		if (gameMode == constant17)
            goto INSN_18277EA04
        endif

		if (gameMode == constant17)
            goto INSN_18277E9CA
        endif

		if (gameMode == constant17)
            goto INSN_18277E98D
        endif

		if (gameMode != constant18)
            goto INSN_18277EA7A
        endif
		LocalizedText gameModeHeaderText = this.GameModeHeaderText

		gameModeHeaderText.Set()
		LocalizedText gameModeDescriptionText = this.GameModeDescriptionText

		INSN_18277E98D:
		LocalizedText gameModeHeaderText2 = this.GameModeHeaderText

		gameModeHeaderText2.Set()
		LocalizedText gameModeDescriptionText2 = this.GameModeDescriptionText

		INSN_18277E9CA:
		LocalizedText gameModeHeaderText3 = this.GameModeHeaderText

		gameModeHeaderText3.Set()
		LocalizedText gameModeDescriptionText3 = this.GameModeDescriptionText

		INSN_18277EA04:
		LocalizedText gameModeHeaderText4 = this.GameModeHeaderText

		gameModeHeaderText4.Set()
		LocalizedText gameModeDescriptionText4 = this.GameModeDescriptionText

		INSN_18277EA3A:
		LocalizedText gameModeHeaderText5 = this.GameModeHeaderText

		gameModeHeaderText5.Set()
		LocalizedText gameModeDescriptionText5 = this.GameModeDescriptionText

		gameModeDescriptionText5.Set()

		INSN_18277EA7A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void Update()
		ProjectM.UI.SimpleStunButton findServersButton = this.FindServersButton

		if ( == 0)
		else
		      = this.
		endif
        
		System.Boolean local3 =  != 0

		findServersButton.interactable = local3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void SetGameMode(ProjectM.UI.SimpleStunButton button, ProjectM.GameModeSelectionFlow mode)
		ProjectM.UI.SimpleStunButton _SelectedGameModeButton = this._SelectedGameModeButton
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedGameModeButton, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SimpleStunButton _SelectedGameModeButton2 = this._SelectedGameModeButton
		    ulong local9 = 0

		    _SelectedGameModeButton2.ForceHilight = local9
		endif
        
		this._SelectedGameModeButton = button
		ulong local10 = 0

		..ctor(mode) //(T value)
		ProjectM.UI.SimpleStunButton _SelectedGameModeButton3 = this._SelectedGameModeButton
		this._SelectedGameMode = local10
		System.Int64 local13 = 1

		_SelectedGameModeButton3.ForceHilight = local13

		if (mode == constant16)
            goto INSN_18277E78D
        endif

		if (mode == constant16)
            goto INSN_18277E72A
        endif

		if (mode != constant17)
            goto INSN_18277E77A
        endif
		ProjectM.UI.SimpleStunButton clanSize1Button = this.ClanSize1Button

		[instruction error - managed method being called is null]
		ProjectM.UI.SimpleStunButton clanSize2Button = this.ClanSize2Button

		[instruction error - managed method being called is null]
		ProjectM.UI.SimpleStunButton clanSize4Button = this.ClanSize4Button

		[instruction error - managed method being called is null]
		LocalizedText clanSizeText = this.ClanSizeText

		INSN_18277E72A:
		ProjectM.UI.SimpleStunButton clanSize1Button2 = this.ClanSize1Button

		[instruction error - managed method being called is null]
		ProjectM.UI.SimpleStunButton clanSize2Button2 = this.ClanSize2Button

		[instruction error - managed method being called is null]
		ProjectM.UI.SimpleStunButton clanSize4Button2 = this.ClanSize4Button

		[instruction error - managed method being called is null]
		LocalizedText clanSizeText2 = this.ClanSizeText
		StunLocalization.LocalizationKey lK_ClanSize_PvP = this.LK_ClanSize_PvP

		clanSizeText2.Set(lK_ClanSize_PvP) //(LocalizationKey localizationKey)

		INSN_18277E77A:
		return

		INSN_18277E78D:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		clanSizeText2.Set(lK_ClanSize_PvP) //(LocalizationKey localizationKey)
		System.Int32 3 = 3

		.SetClanSize()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void SetClanSize(ProjectM.UI.SimpleStunButton button, ProjectM.UI.ClanSizeFilterSetting clanSize)
		System.Int32 local3 = clanSize.value__
		ProjectM.UI.SimpleStunButton _SelectedClanSizeButton = this._SelectedClanSizeButton
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_SelectedClanSizeButton, local6) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UI.SimpleStunButton _SelectedClanSizeButton2 = this._SelectedClanSizeButton
		    ulong local10 = 0

		    _SelectedClanSizeButton2.ForceHilight = local10
		endif
        

		..ctor(local3) //(T value)
		this._SelectedClanSize = local11
		this._SelectedClanSizeButton = button
		ProjectM.UI.SimpleStunButton _SelectedClanSizeButton3 = this._SelectedClanSizeButton

		_SelectedClanSizeButton3.ForceHilight = True
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void FindServersButton_OnClick()

		if ( != 0)

		    if ( != 0)

		        ProjectM.GameModeSelectionFlow2 value = .Value

		        if (value != constant13)

		            if (value != constant13)

		                if (value == constant13)
                            goto INSN_18277E37D
                        endif

		                if (value != constant13)

		                    if (value == constant14)
		                    endif
                            

		                    INSN_18277E37D:
		                else
		                    ulong local6 = 0
		                endif
                        

		                ProjectM.UI.ClanSizeFilterSetting value2 = .Value
		                ulong local8 = 0

		                ..ctor(local9) //(T value)
		                System.Int64 local10 = 6

		                ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlayJoinMenuView/InitData>()
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void GotoNextMenu(ProjectM.GameModeSelectionFlow selectedMode)
		ulong local2 = 0

		..ctor(selectedMode) //(T value)

		ProjectM.UI.ViewManager.GoToView<ProjectM.UI.PlaySelectMenuView/InitData>(17, local2) //(ViewLocation view, Nullable`1 initData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.PlaySelectModeMenuView>(this, local4) //(TContext inputContext, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)
		    System.Int32 17 = 17

		    ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void GoBack()
		System.Int32 17 = 17

		ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void <Awake>b__32_0()
		ProjectM.UI.SimpleStunButton gameModePVE_Button = this.GameModePVE_Button
		ulong local2 = 0

		this.SetStuff(gameModePVE_Button, local2, 3) //(SimpleStunButton button, GameModeSelectionFlow2 gameMode, ClanSizeFilterSetting clanSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void <Awake>b__32_1()
		ProjectM.UI.SimpleStunButton gameModePVP_Button = this.GameModePVP_Button

		this.SetStuff(gameModePVP_Button, 1, 3) //(SimpleStunButton button, GameModeSelectionFlow2 gameMode, ClanSizeFilterSetting clanSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void <Awake>b__32_2()
		ProjectM.UI.SimpleStunButton gameModeFullLootPVP_Button = this.GameModeFullLootPVP_Button

		this.SetStuff(gameModeFullLootPVP_Button, 2, 3) //(SimpleStunButton button, GameModeSelectionFlow2 gameMode, ClanSizeFilterSetting clanSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void <Awake>b__32_3()
		ProjectM.UI.SimpleStunButton gameModeSoloPVP_Button = this.GameModeSoloPVP_Button

		this.SetStuff(gameModeSoloPVP_Button, 3, 1) //(SimpleStunButton button, GameModeSelectionFlow2 gameMode, ClanSizeFilterSetting clanSize)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlaySelectModeMenuView
	System.Void <Awake>b__32_4()
		ProjectM.UI.SimpleStunButton gameModeDuoPVP_Button = this.GameModeDuoPVP_Button

		this.SetStuff(gameModeDuoPVP_Button, 4, 2) //(SimpleStunButton button, GameModeSelectionFlow2 gameMode, ClanSizeFilterSetting clanSize)
		return


