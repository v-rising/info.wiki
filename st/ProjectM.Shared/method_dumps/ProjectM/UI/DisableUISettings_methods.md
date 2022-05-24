Type: DisableUISettings


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideHUD()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.hud", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideHUD(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__2_0 = ProjectM.UI.DisableUISettings/<>c.<>9__2_0

		if (<>9__2_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideHUD>b__2_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.hud", newValue, clientWorld, <>9__2_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideCharacterHUDs()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.characterhuds", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideCharacterHUDs(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__5_0 = ProjectM.UI.DisableUISettings/<>c.<>9__5_0

		if (<>9__5_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideCharacterHUDs>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.characterhuds", newValue, clientWorld, <>9__5_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideMinimap()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.minimap", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideMinimap(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__8_0 = ProjectM.UI.DisableUISettings/<>c.<>9__8_0

		if (<>9__8_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideMinimap>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 24
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.minimap", newValue, clientWorld, <>9__8_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideEdgeIcons()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.edgeicons", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideEdgeIcons(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__11_0 = ProjectM.UI.DisableUISettings/<>c.<>9__11_0

		if (<>9__11_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideEdgeIcons>b__11_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 32
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.edgeicons", newValue, clientWorld, <>9__11_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideAchievements()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.achievements", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideAchievements(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__14_0 = ProjectM.UI.DisableUISettings/<>c.<>9__14_0

		if (<>9__14_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideAchievements>b__14_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 40
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.achievements", newValue, clientWorld, <>9__14_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideClan()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.clan", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideClan(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__17_0 = ProjectM.UI.DisableUISettings/<>c.<>9__17_0

		if (<>9__17_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideClan>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 48
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.clan", newValue, clientWorld, <>9__17_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideReplay()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.replay", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideReplay(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__20_0 = ProjectM.UI.DisableUISettings/<>c.<>9__20_0

		if (<>9__20_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideReplay>b__20_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 56
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.replay", newValue, clientWorld, <>9__20_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideSCT()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.sct", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideSCT(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__23_0 = ProjectM.UI.DisableUISettings/<>c.<>9__23_0

		if (<>9__23_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideSCT>b__23_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 64
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.sct", newValue, clientWorld, <>9__23_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Int32 get_HideLogsDefaultValue()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		ulong local3 = 0
		System.Boolean local4 = gameClient.EnableDebugLogsOverlayByDefault == local3
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideLogs()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		ulong local3 = 0
		System.Boolean local4 = gameClient.EnableDebugLogsOverlayByDefault == local3

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.logs", local4) //(String key, Int32 defaultValue)
		System.Boolean local7 = int == 1
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideLogs(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__28_0 = ProjectM.UI.DisableUISettings/<>c.<>9__28_0

		if (<>9__28_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideLogs>b__28_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 72
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.logs", newValue, clientWorld, <>9__28_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideMenuLinks()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.menulinks", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideMenuLinks(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__31_0 = ProjectM.UI.DisableUISettings/<>c.<>9__31_0

		if (<>9__31_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideMenuLinks>b__31_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 80
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.menulinks", newValue, clientWorld, <>9__31_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideWakeupMenu()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.wakeupmenu", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideWakeupMenu(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__34_0 = ProjectM.UI.DisableUISettings/<>c.<>9__34_0

		if (<>9__34_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideWakeupMenu>b__34_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 88
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.wakeupmenu", newValue, clientWorld, <>9__34_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideVersionData()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.versiondata", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideVersionData(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__37_0 = ProjectM.UI.DisableUISettings/<>c.<>9__37_0

		if (<>9__37_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideVersionData>b__37_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 96
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.versiondata", newValue, clientWorld, <>9__37_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideHUDMenus()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.hudmenus.v2", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideHUDMenus(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__40_0 = ProjectM.UI.DisableUISettings/<>c.<>9__40_0

		if (<>9__40_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideHUDMenus>b__40_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 104
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.hudmenus.v2", newValue, clientWorld, <>9__40_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Boolean GetHideCursor()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.cursor", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetHideCursor(System.Boolean newValue, Unity.Entities.World clientWorld)
		ProjectM.UI.DisableUISettings/SetSettingDelegate <>9__43_0 = ProjectM.UI.DisableUISettings/<>c.<>9__43_0

		if (<>9__43_0 == 0)
		    ProjectM.UI.DisableUISettings/<>c <>c = ProjectM.UI.DisableUISettings/<>c.<>9
		    ProjectM.UI.DisableUISettings/SetSettingDelegate setSettingDelegate = new ProjectM.UI.DisableUISettings/SetSettingDelegate()

		    setSettingDelegate..ctor(<>c, {'<SetHideCursor>b__43_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 112
		    ProjectM.UI.DisableUISettings/<>c.<>9 = setSettingDelegate
		endif
        

		ProjectM.UI.DisableUISettings.SetSetting("ui.disable.cursor", newValue, clientWorld, <>9__43_0) //(String disableConfigString, Boolean newValue, World clientWorld, SetSettingDelegate setSetting)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettings
	static System.Void SetSetting(System.String disableConfigString, System.Boolean newValue, Unity.Entities.World clientWorld, ProjectM.UI.DisableUISettings/SetSettingDelegate setSetting)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		UnityEngine.PlayerPrefs.SetInt(disableConfigString, newValue) //(String key, Int32 value)

		if (clientWorld != 0)

		    if (setSetting != 0)

		        Unity.Entities.EntityManager entityManager = clientWorld.EntityManager

		        SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		        System.Boolean boolean = .HasSingleton()

		        if (boolean != False)

		            Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		            Unity.Entities.EntityManager entityManager2 = clientWorld.EntityManager

		            ProjectM.UI.DisableUISettingsSingleton componentData = .GetComponentData<ProjectM.UI.DisableUISettingsSingleton>()
		            System.Boolean hideLogs = componentData.HideLogs
		            System.Boolean hideHUDMenus = componentData.HideHUDMenus

		            setSetting.Invoke(newValue, local4) //(Boolean valueToSet, DisableUISettingsSingleton& settings)

		            Unity.Entities.EntityManager entityManager3 = clientWorld.EntityManager

		            .SetComponentData<ProjectM.UI.DisableUISettingsSingleton>()
		        endif
                

		        .Dispose()

		        if (constant26 != 0)
                    goto INSN_1820046FE
                endif
		    endif
            
		    return

		    INSN_1820046FE:


