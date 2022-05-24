Type: ControlsInfoView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.ControlsInfoView>(this, local4) //(TContext inputContext, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void OnButtonClick_Back()
		System.Int32 9 = 9

		ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)
		    System.Int32 9 = 9

		    ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void GoBack()
		System.Int32 9 = 9

		ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ControlsInfoView
	System.Void .ctor()

		base..ctor()
		return


