Type: ConsoleSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem

		UnityEngine.Font font = UnityEngine.Resources.Load<UnityEngine.Font>("ConsoleFont/NotoSansMono-Regular") //(String path)

		Engine.Console.Unity.ConsoleUI_Unity consoleUI_Unity = Engine.Console.Unity.ConsoleUI_Unity.CreateConsoleInstance(font) //(Font font)

		Engine.Console.StunConsole.RegisterUI(consoleUI_Unity) //(IConsoleUI consoleUI)
		Engine.Console.PublicInterface.ConsoleSettingHandler Settings = Engine.Console.StunConsole.<Settings>k__BackingField
		System.Action`1<System.String> action = new System.Action`1<System.String>()

		action..ctor(this, {'SetClipboardText' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		Settings.InitializeCopyCommand(action) //(Action`1 copyToClipboardDelegate)
		ulong local10 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		System.String string = System.IO.Path.Combine(persistentDataPath, "ConsoleProfile") //(String path1, String path2)
		ulong local14 = 0

		[instruction error - managed method being called is null]
		System.Int32 1 = 1

		Engine.Console.StunConsole.Configure(string, string, 1) //(String consoleDataStorageFolder, String defaultProfileName, ConsoleProfileUsage profileUsage)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void SetClipboardText(System.String text)

		ProjectM.UnityClipboard.SetText(text) //(String text)

		if (constant2 != 0)
		else
		    ulong local4 = 0
		endif
        

		System.String string = System.String.Concat("^rException while copying to clipboard: ", local4) //(String str0, String str1)

		Engine.Console.StunConsole.Write(string) //(String message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void OnDestroy()
		ulong local1 = 0

		Engine.Console.StunConsole.ResetConsole()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void OnUpdate()
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField
		System.Boolean _PreviousConsoleEnabled = this._PreviousConsoleEnabled

		if (UI._IsVisible != False)

		    if (_PreviousConsoleEnabled == False)
		        ProjectM.InputSystem _InputSystem = this._InputSystem

		        Unity.Entities.World world = base.World
		        ulong local6 = 0

		        _InputSystem.AddInputContext(this, world, local6) //(IInputContext inputContext, World contextOwner, Int32 order)
		    else

		        if (_PreviousConsoleEnabled != False)
		            ProjectM.InputSystem _InputSystem2 = this._InputSystem

		            _InputSystem2.RemoveInputContext(this) //(IInputContext inputContext)
		        endif
                
		    endif
            
		    Engine.Console.PublicInterface.ConsoleUIHandler UI2 = Engine.Console.StunConsole.<UI>k__BackingField
		    System.Boolean _IsVisible = UI2._IsVisible
		    this._PreviousConsoleEnabled = _IsVisible
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


