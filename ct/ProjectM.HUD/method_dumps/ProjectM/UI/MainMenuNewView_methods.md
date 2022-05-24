Type: MainMenuNewView


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void Start()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem
		ProjectM.InputSystem _InputSystem = this._InputSystem
		ulong local4 = 0

		_InputSystem.AddInputContext<ProjectM.UI.MainMenuNewView>(this, local4) //(TContext inputContext, Int32 order)
		ProjectM.UI.MenuCollection menuCollection = this.MenuCollection

		menuCollection.SelectFirst()
		ulong local7 = 0

		ProjectM.GraphicsSettingsManager.InitializeGameSettings()
		ulong local8 = 0

		ProjectM.Auth.SteamPlatformSystem system = ProjectM.Auth.SteamPlatformSystem.GetSystem()
		this._SteamPlatformSystem = system

		UnityEngine.Shader.SetGlobalFloat("_g_GammaCorrection", 2.200000047683716) //(String name, Single value)
		ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem = this._SteamPlatformSystem
		ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate onNewLaunchParamsReceivedDelegate = new ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate()

		onNewLaunchParamsReceivedDelegate..ctor(this, {'HandleLaunchParameters' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_SteamPlatformSystem.remove_OnNewLaunchParamsReceived(onNewLaunchParamsReceivedDelegate) //(OnNewLaunchParamsReceivedDelegate value)
		ProjectM.Auth.SteamPlatformSystem _SteamPlatformSystem2 = this._SteamPlatformSystem
		ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate onNewLaunchParamsReceivedDelegate2 = new ProjectM.Auth.SteamPlatformSystem/OnNewLaunchParamsReceivedDelegate()

		onNewLaunchParamsReceivedDelegate2..ctor(this, {'HandleLaunchParameters' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		_SteamPlatformSystem2.add_OnNewLaunchParamsReceived(onNewLaunchParamsReceivedDelegate2) //(OnNewLaunchParamsReceivedDelegate value)
		UnityEngine.CanvasGroup videoAlpha = this.VideoAlpha

		videoAlpha.alpha = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void HandleLaunchParameters(ProjectM.Auth.SteamPlatformSystem/CommandLineData commandLineData)

		if ( != 0)
		    ulong local4 = 0

		    Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		    ProjectM.ClientWorldManager existingSystem = defaultWorld.GetExistingSystem<ProjectM.ClientWorldManager>()

		    existingSystem.DestroyClientWorlds()
		      = existingSystem.
		      = existingSystem.
		      = existingSystem.
		      = existingSystem.
		      = existingSystem.
		      = existingSystem.
		      = existingSystem.
		      = existingSystem.
		      = existingSystem.

		    Stunlock.Network.ConnectAddress connectAddressPreferSDR = .GetConnectAddressPreferSDR()
		    ulong local16 = 0
		      = connectAddressPreferSDR.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		      = local16.
		    ulong local19 = 0

		    ProjectM.UI.GameHelper.LaunchGame()

		    ProjectM.UI.GameHelper.LaunchPasswordProtectedGame()

		    ProjectM.GameBootstrap gameBootstrap = UnityEngine.Object.FindObjectOfType<ProjectM.GameBootstrap>()
		    ulong local22 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(gameBootstrap, local22) //(Object x, Object y)

		    if (boolean != False)
		        System.Int64 local25 = 1
		        System.Int32 1 = 1

		        existingSystem.BeginCreateClientWorlds(1, local25) //(Int32 numClientWorlds, Boolean canAutoConnect)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void SinglePlayerButton_OnClick()
		ulong local5 = 0
		System.Int64 local7 = 0x2694

		Stunlock.Network.ConnectAddress connectAddress = ProjectM.ConnectAddressUtility.CreateIPv4()
		  = connectAddress.
		System.Byte byte0028 = connectAddress.Address.bytes.byte0028

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		  = fixedString512.

		ProjectM.UI.GameHelper.LaunchGame()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void PlayButton_OnClick()
		System.Int32 17 = 17

		ProjectM.UI.ViewManager.GoToView(17) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void OptionsButton_OnClick()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void ExtrasButton_OnClick()
		System.Int32 18 = 18

		ProjectM.UI.ViewManager.GoToView(18) //(ViewLocation view)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void ExitButton_OnClick()
		ulong local1 = 0

		UnityEngine.Application.Quit()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void OnDestroy()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void Update()
		ProjectM.UI.SimpleStunButton debugServerListButton = this.DebugServerListButton

		UnityEngine.GameObject gameObject = debugServerListButton.gameObject
		ulong local5 = 0

		StunShared.UI.UIHelper.SetActive(gameObject, local5) //(GameObject gameObject, Boolean isActive)
		ProjectM.UI.SimpleStunButton debugStartHeartbeatButton = this.DebugStartHeartbeatButton

		UnityEngine.GameObject gameObject2 = debugStartHeartbeatButton.gameObject
		ulong local10 = 0

		StunShared.UI.UIHelper.SetActive(gameObject2, local10) //(GameObject gameObject, Boolean isActive)
		UnityEngine.Video.VideoPlayer videoPlayer = this.VideoPlayer

		System.Boolean isPrepared = videoPlayer.isPrepared

		if (isPrepared != False)
		    UnityEngine.CanvasGroup videoAlpha = this.VideoAlpha

		    System.Single alpha = videoAlpha.alpha
		    ulong local17 = 0

		    System.Single deltaTime = UnityEngine.Time.deltaTime
		    deltaTime = alpha

		    System.Boolean isNaN = System.Single.IsNaN(deltaTime) //(Single f)
		    ulong local21 = 0

		    if (isNaN == False)

		        if (local21 > alpha)
		        endif
                
		    endif
            

		    videoAlpha.alpha = alpha
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	static System.Void InitialRefresh()
		ulong local0 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.UI.ServerListSystem existingSystem = defaultWorld.GetExistingSystem<ProjectM.UI.ServerListSystem>()

		System.Boolean boolean = existingSystem.Refresh(True, True) //(Boolean force, Boolean initialRefresh)

		if (boolean != False)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void HandleInput(ProjectM.InputState inputState)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	System.Void .ctor()
		this.VideoFadeInTime = 1

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MainMenuNewView
	static System.Void .cctor()


