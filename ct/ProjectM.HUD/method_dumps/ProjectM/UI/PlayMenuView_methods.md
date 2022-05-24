Type: PlayMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.PlayMenuView>(this, local4) //(TContext inputContext, Int32 order)
		ProjectM.UI.MenuCollection menuCollection = this.MenuCollection

		menuCollection.SelectFirst()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void OnButtonClick_Join()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void OnButtonClick_Host()
		System.Int32 7 = 7

		ProjectM.UI.ViewManager.GoToView(7) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void OnButtonClick_Back()
		System.Int32 2 = 2

		ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void Update()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputDown = inputState.IsInputDown(0x40000000) //(InputFlag flag)

		if (isInputDown != False)
		    System.Int32 2 = 2

		    ProjectM.UI.ViewManager.GoToView(2) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PlayMenuView
	System.Void .ctor()

		base..ctor()
		return


