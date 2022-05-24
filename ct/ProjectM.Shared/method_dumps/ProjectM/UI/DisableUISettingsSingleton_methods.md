Type: DisableUISettingsSingleton


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.DisableUISettingsSingleton
	static ProjectM.UI.DisableUISettingsSingleton CreateFromPlayerSettings()
		ulong local1 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("ui.disable.hud", local1) //(String key, Int32 defaultValue)
		System.Boolean local3 = int == 1
		ulong local5 = 0

		System.Int32 int2 = UnityEngine.PlayerPrefs.GetInt("ui.disable.characterhuds", local5) //(String key, Int32 defaultValue)
		System.Boolean local7 = int2 == 1
		ulong local9 = 0

		System.Int32 int3 = UnityEngine.PlayerPrefs.GetInt("ui.disable.minimap", local9) //(String key, Int32 defaultValue)
		System.Boolean local11 = int3 == 1
		ulong local13 = 0

		System.Int32 int4 = UnityEngine.PlayerPrefs.GetInt("ui.disable.edgeicons", local13) //(String key, Int32 defaultValue)
		System.Boolean local15 = int4 == 1
		ulong local17 = 0

		System.Int32 int5 = UnityEngine.PlayerPrefs.GetInt("ui.disable.achievements", local17) //(String key, Int32 defaultValue)
		System.Boolean local19 = int5 == 1
		ulong local21 = 0

		System.Int32 int6 = UnityEngine.PlayerPrefs.GetInt("ui.disable.clan", local21) //(String key, Int32 defaultValue)
		System.Boolean local23 = int6 == 1
		ulong local25 = 0

		System.Int32 int7 = UnityEngine.PlayerPrefs.GetInt("ui.disable.replay", local25) //(String key, Int32 defaultValue)
		System.Boolean local27 = int7 == 1
		ulong local29 = 0

		System.Int32 int8 = UnityEngine.PlayerPrefs.GetInt("ui.disable.sct", local29) //(String key, Int32 defaultValue)
		System.Boolean local31 = int8 == 1
		ulong local32 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient
		ulong local35 = 0
		System.Boolean local36 = gameClient.EnableDebugLogsOverlayByDefault == local35

		System.Int32 int9 = UnityEngine.PlayerPrefs.GetInt("ui.disable.logs", local36) //(String key, Int32 defaultValue)
		System.Boolean local39 = int9 == 1
		ulong local41 = 0

		System.Int32 int10 = UnityEngine.PlayerPrefs.GetInt("ui.disable.menulinks", local41) //(String key, Int32 defaultValue)
		System.Boolean local43 = int10 == 1
		ulong local45 = 0

		System.Int32 int11 = UnityEngine.PlayerPrefs.GetInt("ui.disable.wakeupmenu", local45) //(String key, Int32 defaultValue)
		System.Boolean local47 = int11 == 1
		ulong local49 = 0

		System.Int32 int12 = UnityEngine.PlayerPrefs.GetInt("ui.disable.versiondata", local49) //(String key, Int32 defaultValue)
		System.Boolean local51 = int12 == 1
		ulong local53 = 0

		System.Int32 int13 = UnityEngine.PlayerPrefs.GetInt("ui.disable.hudmenus.v2", local53) //(String key, Int32 defaultValue)
		System.Boolean local55 = int13 == 1
		ulong local57 = 0

		System.Int32 int14 = UnityEngine.PlayerPrefs.GetInt("ui.disable.cursor", local57) //(String key, Int32 defaultValue)
		System.Boolean local59 = int14 == 1
		il2cppMethodInfo. = 0
		il2cppMethodInfo. = 0
		return il2cppMethodInfo
		throw new System.NullReferenceException()


