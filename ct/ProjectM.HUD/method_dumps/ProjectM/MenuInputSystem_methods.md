Type: MenuInputSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void GetConsumedInputs(ProjectM.ControllerType controllerType, ProjectM.InputFlag& keyFlags, ProjectM.AnalogInput& analogFlags)



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void OnCreate()
		ulong local1 = 0

		ProjectM.InputSystem inputSystem = ProjectM.InputHelper.GetInputSystem()
		this._InputSystem = inputSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void OnStartRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		Unity.Entities.World world = base.World

		_InputSystem.AddInputContext(this, world, 600) //(IInputContext inputContext, World contextOwner, Int32 order)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void OnStopRunning()
		ProjectM.InputSystem _InputSystem = this._InputSystem

		_InputSystem.RemoveInputContext(this) //(IInputContext inputContext)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void HandleInput(ProjectM.InputState inputState)
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = base.GetSingletonEntity<ProjectM.Network.LocalUser>()
		    ulong local7 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = this.GetComponentData<ProjectM.Controller>(local7) //(Entity entity)

		    System.Boolean boolean2 = this.TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_181E01BD9
            endif
		    ulong local13 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = this.Exists(local13) //(Entity entity)
		else
		    ulong local17 = 0

		    [instruction error - managed method being called is null]
		    ulong local18 = 0

		    [instruction error - managed method being called is null]
		endif
        
		ulong local19 = 0

		ProjectM.UI.ViewLocation currentView = ProjectM.UI.ViewManager.GetCurrentView()

		if (currentView != 0)
            goto INSN_181E01ED9
        endif

		Unity.Entities.World world = base.World

		ProjectM.UI.HUDMenuType currentMenu = ProjectM.UI.HUDMenuManager.GetCurrentMenu(world) //(World clientWorld)
		System.Int32 local26 = currentMenu.value__

		System.Boolean isInputDown = inputState.IsInputDown(0x400000000) //(InputFlag flag)

		if (isInputDown == False)
            goto INSN_181E01C39
        endif

		Unity.Entities.World world2 = base.World
		System.Int32 1 = 1

		ProjectM.UI.HUDMenuManager.ToggleMenu(world2, 1) //(World clientWorld, HUDMenuType menu)

		INSN_181E01C39:

		System.Boolean isInputDown2 = inputState.IsInputDown(0x200000000) //(InputFlag flag)

		if (isInputDown2 == False)
            goto INSN_181E01C6B
        endif

		Unity.Entities.World world3 = base.World
		System.Int32 26 = 26

		ProjectM.UI.HUDMenuManager.ToggleMenu(world3, 26) //(World clientWorld, HUDMenuType menu)

		INSN_181E01C6B:
		ulong local36 = 0

		System.Boolean isInputDown3 = inputState.IsInputDown(0x800000000) //(InputFlag flag)

		if (isInputDown3 == False)
            goto INSN_181E01D5D
        endif
		ulong local38 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.AttachedBuffer>(entityManager3, local38, local36) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		if (boolean4 == False)
            goto INSN_181E01D26
        endif

		System.Int32 length = entityManager3.Length

		if (length <= 0)
            goto INSN_181E01D26
        endif
		ulong local42 = 0

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		T item = this.Item
		  = .

		System.Boolean boolean5 = this.HasComponent<ProjectM.BuildMenuImpairBuff>(local42) //(Entity entity)

		if (boolean5 != False)
            goto INSN_181E01D5D
        endif
		local3 += 1

		System.Int32 length2 = this.Length

		INSN_181E01D26:

		this..ctor()

		Unity.Entities.World world4 = base.World

		ProjectM.UI.HUDMenuManager.ToggleMenu<ProjectM.UI.CharacterMenu/InitData>()

		INSN_181E01D5D:

		System.Boolean isInputUp = inputState.IsInputUp(0x400000000000) //(InputFlag flag)

		if (isInputUp == False)
            goto INSN_181E01DDC
        endif

		inputState..ctor()

		Unity.Entities.World world5 = base.World

		ProjectM.UI.HUDMenuManager.ToggleMenu<ProjectM.UI.MapMenu/InitData>()

		INSN_181E01DDC:

		System.Boolean isInputUp2 = inputState.IsInputUp(0x800000) //(InputFlag flag)

		if (isInputUp2 == False)
            goto INSN_181E01E09
        endif

		Unity.Entities.World world6 = base.World
		ulong local58 = 0
		System.Int32 19 = 19

		ProjectM.UI.HUDMenuManager.ToggleMenu(world6, 19, local58) //(World clientWorld, HUDMenuType menu)

		INSN_181E01E09:

		System.Boolean isInputUp3 = inputState.IsInputUp(0x1000000000000) //(InputFlag flag)

		if (isInputUp3 == False)
            goto INSN_181E01E3B
        endif

		Unity.Entities.World world7 = base.World
		ulong local63 = 0
		System.Int32 21 = 21

		ProjectM.UI.HUDMenuManager.ToggleMenu(world7, 21, local63) //(World clientWorld, HUDMenuType menu)

		INSN_181E01E3B:

		System.Boolean isInputUp4 = inputState.IsInputUp(0x10000000000000) //(InputFlag flag)

		if (isInputUp4 == False)
            goto INSN_181E01E6D
        endif

		Unity.Entities.World world8 = base.World
		ulong local68 = 0
		System.Int32 23 = 23

		ProjectM.UI.HUDMenuManager.ToggleMenu(world8, 23, local68) //(World clientWorld, HUDMenuType menu)

		INSN_181E01E6D:

		System.Boolean isInputUp5 = inputState.IsInputUp(0x40000000) //(InputFlag flag)

		if (isInputUp5 == False)
            goto INSN_181E01EA4
        endif

		if (local26 != 0)
            goto INSN_181E01E92
        endif
		System.Int32 9 = 9

		ProjectM.UI.ViewManager.GoToView(9) //(ViewLocation view)

		INSN_181E01E92:

		Unity.Entities.World world9 = base.World

		ProjectM.UI.HUDMenuManager.CloseMenu(world9) //(World clientWorld)

		INSN_181E01EA4:

		System.Boolean isInputDown4 = inputState.IsInputDown(0x2000000000000) //(InputFlag flag)

		if (isInputDown4 == False)
            goto INSN_181E01ED9
        endif

		Unity.Entities.World world10 = base.World

		ProjectM.UI.ChatHelper.ToggleChat(world10) //(World clientWorld)

		INSN_181E01ED9:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Boolean TryGetLocalPlayer(Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser)
		ulong local3 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalUser>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = base.GetSingletonEntity<ProjectM.Network.LocalUser>()
		    localUser.Index = singletonEntity

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    ProjectM.Controller componentData = .GetComponentData<ProjectM.Controller>()
		    System.Int32 version = componentData.PreviouslyControlled.Version

		    System.Boolean boolean2 = .TryGetSyncedEntity(localPlayer) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_181E020C8
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean3 = .Exists()
		    return boolean3
		endif
        
		ulong local17 = 0

		[instruction error - managed method being called is null]
		ulong local18 = 0
		localUser.Index = boolean

		[instruction error - managed method being called is null]
		localPlayer.Index = boolean

		INSN_181E020C8:
		ulong local19 = 0
		return local19



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MenuInputSystem
	System.Void OnCreateForCompiler()

		this.OnUpdate()
		return


