Type: SetCursorSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UI.OpenHUDMenuSystem existingSystem = world.GetExistingSystem<ProjectM.UI.OpenHUDMenuSystem>()
		this._HudMenuSystem = existingSystem

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local7 = 0
		this._DisableUISettingsAccessor = constant12

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		Unity.Entities.World world2 = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		ProjectM.UI.ViewLocationSystem existingSystem2 = world2.GetExistingSystem<ProjectM.UI.ViewLocationSystem>()
		this._ViewLocationSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		ProjectM.InputFlag inputsDown = inputState.InputsDown
		this._InputState = constant1
		ProjectM.InputFlag inputsUpInThisContext = inputState.InputsUpInThisContext
		this._InputState.InputsDown = inputsDown
		ProjectM.InputFlag inputsPressedInThisContext = inputState.InputsPressedInThisContext
		this._InputState.InputsUpInThisContext = inputsUpInThisContext
		System.Single single = inputState.MouseWorldPosition.z
		this._InputState.InputsPressedInThisContext = inputsPressedInThisContext
		Unity.Mathematics.float3 mouseWorldPositionPlayerPlane = inputState.MouseWorldPositionPlayerPlane
		this._InputState.MouseWorldPosition.z = single
		System.Single single2 = inputState.MouseWorldPositionPlayerPlaneTerrainProjection.y
		this._InputState.MouseWorldPositionPlayerPlane = mouseWorldPositionPlayerPlane
		  = inputState.
		this._InputState.MouseWorldPositionPlayerPlaneTerrainProjection.y = single2
		  = inputState.
		this. = mouseWorldPositionPlayerPlane
		this. = single2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World
		ulong local4 = 0

		_InputSystem.AddInputContext(this, world, local4) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void OnUpdate()
		ProjectM.UI.OpenHUDMenuSystem _HudMenuSystem = this._HudMenuSystem
		ProjectM.UI.HUDMenuType CurrentMenuType = _HudMenuSystem.<CurrentMenuType>k__BackingField
		ProjectM.UI.ViewLocationSystem _ViewLocationSystem = this._ViewLocationSystem
		ProjectM.UI.ViewLocation CurrentViewLocation = _ViewLocationSystem.<CurrentViewLocation>k__BackingField

		System.Boolean boolean = .HasSingleton()

		if (boolean == False)

		    ProjectM.UI.DisableUISettingsSingleton disableUISettingsSingleton = ProjectM.UI.DisableUISettingsSingleton.CreateFromPlayerSettings()
		else

		    T singleton = .GetSingleton()
		endif
        
		  = .

		if (CurrentMenuType != 0)
            goto INSN_180C3FF10
        endif

		if (CurrentViewLocation != 0)
            goto INSN_180C3FF10
        endif

		System.Boolean isInputPressed = .IsInputPressed(0x200000000000) //(InputFlag flag)

		if (isInputPressed != False)
            goto INSN_180C3FF09
        endif

		ProjectM.CursorController.Set()
		return

		INSN_180C3FF09:

		INSN_180C3FF10:
		System.Boolean local13 = constant17 != 0
		local13 += 1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SetCursorSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


