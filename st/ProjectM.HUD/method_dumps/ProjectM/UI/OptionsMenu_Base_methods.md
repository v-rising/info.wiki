Type: OptionsMenu_Base


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsMenu_Base
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.OptionsMenu_Base>(this, local4) //(TContext inputContext, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsMenu_Base
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsMenu_Base
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsMenu_Base
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsMenu_Base
	System.Void HandleInput(ProjectM.InputState inputState)

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.UI.Options_ControlsPanel componentInChildren = gameObject.GetComponentInChildren<ProjectM.UI.Options_ControlsPanel>()
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(componentInChildren, local6) //(Object x, Object y)

		if (boolean != False)

		    if (componentInChildren.CurrentState == 1)
                goto INSN_180831B32
            endif
		endif
        

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown == False)
            goto INSN_180831B32
        endif
		  = .

		ProjectM.UI.ViewManager.GoToView()

		INSN_180831B32:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.OptionsMenu_Base
	System.Void .ctor()

		base..ctor()
		return


