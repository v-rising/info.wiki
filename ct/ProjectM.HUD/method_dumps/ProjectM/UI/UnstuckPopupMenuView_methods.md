Type: UnstuckPopupMenuView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void Start()
		ulong local1 = 0
		ulong local2 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ulong local4 = 0

		.AddInputContext<ProjectM.UI.UnstuckPopupMenuView>(this, local4) //(TContext inputContext, Int32 order)
		ulong local6 = 0

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    Unity.Entities.EntityManager entityManager = world.EntityManager

		    SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		    System.Boolean boolean = .HasSingleton()

		    if (boolean != False)

		        T singleton = .GetSingleton()
		    endif
            
		    LocalizedText warningText = this.WarningText

		    if (local6 == 0)
                goto INSN_1827D0074
            endif

		    INSN_1827D0074:
		    StunLocalization.LocalizationKey unstuckWarning = this.UnstuckWarning

		    warningText.Set(unstuckWarning) //(LocalizationKey localizationKey)
		    ProjectM.UI.MenuCollection menuCollection = this.MenuCollection

		    menuCollection.SelectFirst()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void OnButtonClick_Decline()
		System.Int32 9 = 9

		ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void OnButtonClick_Confirm()

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    Unity.Entities.EntityManager entityManager = world.EntityManager
		    ulong local5 = 0

		    Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.KillEvent>()
		endif
        
		ulong local9 = 0

		ProjectM.UI.ViewManager.GoToView(local9) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void HandleInput(ProjectM.InputState inputState)

		System.Boolean isInputUpInThisContext = inputState.IsInputUpInThisContext(0x40000000) //(InputFlag flag)

		if (isInputUpInThisContext != False)
		    System.Int32 9 = 9

		    ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void GoBack()
		System.Int32 9 = 9

		ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UnstuckPopupMenuView
	System.Void .ctor()

		base..ctor()
		return


