Type: SettingsManager


	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static ProjectM.VersionDataSettings get_VersionData()
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyVersionDataSettings()
		ProjectM.VersionDataSettings _VersionData = ProjectM.SettingsManager._VersionData
		return _VersionData



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static ProjectM.EditorSettings get_EditorSettings()
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyEditorSettings()
		ProjectM.EditorSettings _EditorSettings = ProjectM.SettingsManager._EditorSettings
		return _EditorSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static ProjectM.ClientSettings get_ClientSettings()

		if (constant1 == 0)
		endif
        
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyClientSettings()
		ProjectM.ClientSettings _ClientSettings = ProjectM.SettingsManager._ClientSettings
		return _ClientSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static ProjectM.ServerHostSettings get_ServerHostSettings()
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyServerSettings()
		ProjectM.ServerHostSettings _ServerHostSettings = ProjectM.SettingsManager._ServerHostSettings
		return _ServerHostSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static ProjectM.ServerVoipSettings get_ServerVoipSettings()
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyVoipSettings()
		ProjectM.ServerVoipSettings _ServerVoipSettings = ProjectM.SettingsManager._ServerVoipSettings
		return _ServerVoipSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static ProjectM.GameDataSettings get_GameDataSettings()
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyGameDataSettings()
		ProjectM.GameDataSettings _GameDataSettings = ProjectM.SettingsManager._GameDataSettings
		return _GameDataSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static ProjectM.ServerGameSettings get_ServerGameSettings()
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyServerGameSettings()
		ProjectM.ServerGameSettings _ServerGameSettings = ProjectM.SettingsManager._ServerGameSettings
		return _ServerGameSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void ReloadAllSettings()
		. = 0
		. = 0
		. = 0
		. = 0
		. = 0
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyVersionDataSettings()
		ulong local1 = 0

		ProjectM.SettingsManager.VerifyEditorSettings()
		ulong local2 = 0

		ProjectM.SettingsManager.VerifyGameDataSettings()
		ulong local3 = 0

		ProjectM.SettingsManager.VerifyClientSettings()
		ulong local4 = 0

		ProjectM.SettingsManager.VerifyVoipSettings()
		ulong local5 = 0

		ProjectM.SettingsManager.VerifyServerSettings()
		ulong local6 = 0

		ProjectM.SettingsManager.VerifyServerGameSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void TagEverythingForReload()
		. = 0
		. = 0
		. = 0
		. = 0
		. = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void ReloadVersionDataSettings()
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyVersionDataSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void ReloadClientSettings()
		. = 0
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyClientSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void ReloadServerSettings()
		. = 0
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyServerSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void ReloadVoipSettings()
		. = 0
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyVoipSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void ReloadGameDataSettings()
		. = 0
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyGameDataSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void ReloadEditorSettings()
		. = 0
		ulong local0 = 0

		ProjectM.SettingsManager.VerifyEditorSettings()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void VerifyVersionDataSettings()
		ProjectM.VersionDataSettings versionDataSettings = new ProjectM.VersionDataSettings()

		versionDataSettings..ctor()
		 += 8
		ProjectM.SettingsManager._InitializedVersionDataSettings = versionDataSettings
		ProjectM.VersionDataSettings _VersionData = ProjectM.SettingsManager._VersionData
		ulong local4 = 0

		System.String json = ProjectM.Shared.SettingsBase.GetJson(_VersionData, local4) //(Object thing, Object defaultThing)

		System.String string = System.String.Concat("Loaded VersionDataSettings:
        ", json) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void VerifyClientSettings()
		. = 1
		ProjectM.ClientSettings clientSettings = new ProjectM.ClientSettings()

		clientSettings..ctor()
		 += 24
		ProjectM.SettingsManager._InitializedVersionDataSettings = clientSettings
		ProjectM.ClientSettings _ClientSettings = ProjectM.SettingsManager._ClientSettings
		ulong local3 = 0
		ulong local4 = 0
		System.String localPath = ProjectM.ClientSettings.LocalPath

		_ClientSettings.TryLoadJsonFile(localPath, local4, local3) //(String path, Boolean logWarning, Boolean defaultSettings)
		ProjectM.ClientSettings _ClientSettings2 = ProjectM.SettingsManager._ClientSettings
		ulong local9 = 0

		System.String json = ProjectM.Shared.SettingsBase.GetJson(_ClientSettings2, local9) //(Object thing, Object defaultThing)

		System.String string = System.String.Concat("Loaded ClientSettings:
        ", json) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void VerifyServerSettings()
		ulong local1 = 0
		. = 1
		ProjectM.ServerHostSettings serverHostSettings = new ProjectM.ServerHostSettings()

		serverHostSettings..ctor()
		 += 32
		ProjectM.SettingsManager._InitializedVersionDataSettings = serverHostSettings
		ProjectM.ServerHostSettings _ServerHostSettings = ProjectM.SettingsManager._ServerHostSettings
		ulong local5 = 0
		ulong local6 = 0
		System.String localPath = ProjectM.ServerHostSettings.LocalPath

		_ServerHostSettings.TryLoadJsonFile(localPath, local6, local5) //(String path, Boolean logWarning, Boolean defaultSettings)
		ulong local8 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()
		ulong local10 = 0

		System.Boolean boolean = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-saveName", local1, local10) //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean == False)
		    ulong local12 = 0

		    System.Boolean boolean2 = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-serverSaveName", local1, local12) //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		    if (boolean2 == False)
                goto INSN_180BCF4B0
            endif
		endif
        
		ulong local14 = 0

		System.String standardSaveRoot = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		System.String string = System.IO.Path.Combine(standardSaveRoot, local1) //(String path1, String path2)

		System.String string2 = System.String.Concat("Loading ServerHostSettings from: ", string) //(String str0, String str1)

		UnityEngine.Debug.Log(string2) //(Object message)
		ProjectM.ServerHostSettings _ServerHostSettings2 = ProjectM.SettingsManager._ServerHostSettings

		System.String string3 = System.IO.Path.Combine(string, "ServerHostSettings") //(String path1, String path2)
		ulong local24 = 0
		ulong local25 = 0

		_ServerHostSettings2.TryLoadJsonFile(string3, local25, local24) //(String path, Boolean logWarning, Boolean defaultSettings)

		INSN_180BCF4B0:
		ProjectM.ServerHostSettings _ServerHostSettings3 = ProjectM.SettingsManager._ServerHostSettings

		System.Boolean boolean3 = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-serverName", local1, "") //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean3 == False)
            goto INSN_180BCF543
        endif

		System.String string4 = System.String.Concat("Commandline Parameter ServerName: "", local1, """) //(String str0, String str1, String str2)

		UnityEngine.Debug.Log(string4) //(Object message)

		INSN_180BCF543:

		System.String string5 = local1.Trim()

		System.String string6 = System.Text.RegularExpressions.Regex.Replace()
		System.Int32 m_stringLength = string6.m_stringLength
		System.Int32 64 = 64

		System.Int32 int32 = System.Math.Min(m_stringLength, 64) //(Int32 val1, Int32 val2)
		ulong local40 = 0

		System.String string7 = string6.Substring(local40, int32) //(Int32 startIndex, Int32 length)

		UnityEngine.Debug.LogError("Error (Exception) when validating ServerName:") //(Object message)

		UnityEngine.Debug.LogException()

		System.Boolean isNullOrWhiteSpace = System.String.IsNullOrWhiteSpace("") //(String value)

		if (isNullOrWhiteSpace == False)
            goto INSN_180BCF69E
        endif

		UnityEngine.Debug.LogWarning("No ServerName was set in ServerHostSettings or via the command line. Defaulting to MachineName.") //(Object message)
		ulong local47 = 0

		[instruction error - managed method being called is null]

		INSN_180BCF69E:
		ProjectM.ServerHostSettings _ServerHostSettings4 = ProjectM.SettingsManager._ServerHostSettings
		_ServerHostSettings4.Name = isNullOrWhiteSpace
		ProjectM.ServerHostSettings _ServerHostSettings5 = ProjectM.SettingsManager._ServerHostSettings
		ulong local51 = 0

		System.String json = ProjectM.Shared.SettingsBase.GetJson(_ServerHostSettings5, local51) //(Object thing, Object defaultThing)

		System.String string8 = System.String.Concat("Loaded ServerHostSettings:
        ", json) //(String str0, String str1)

		UnityEngine.Debug.Log(string8) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void VerifyVoipSettings()
		. = 1
		ProjectM.ServerVoipSettings serverVoipSettings = new ProjectM.ServerVoipSettings()
		serverVoipSettings.VOIPIssuer = ""
		serverVoipSettings.VOIPSecret = ""
		serverVoipSettings.VOIPAppUserId = ""
		serverVoipSettings.VOIPAppUserPwd = ""
		serverVoipSettings.VOIPVivoxDomain = ""
		serverVoipSettings.VOIPAPIEndpoint = ""
		serverVoipSettings.VOIPConversationalDistance = 5
		serverVoipSettings.VOIPAudibleDistance = 25
		serverVoipSettings.VOIPFadeIntensity = 1
		ulong local1 = 0
		System.Int64 local2 = 1
		System.String defaultPath = ProjectM.ServerVoipSettings.DefaultPath

		serverVoipSettings..ctor(defaultPath, local2, local1) //(String defaultFilePath, Boolean loadDefault, Boolean applyEnvironmentVariables)
		 += 40
		ProjectM.SettingsManager._InitializedVersionDataSettings = serverVoipSettings
		ProjectM.ServerVoipSettings _ServerVoipSettings = ProjectM.SettingsManager._ServerVoipSettings
		ulong local6 = 0
		ulong local7 = 0
		System.String localPath = ProjectM.ServerVoipSettings.LocalPath

		_ServerVoipSettings.TryLoadJsonFile(localPath, local7, local6) //(String path, Boolean logWarning, Boolean defaultSettings)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void VerifyGameDataSettings()
		. = 1
		ProjectM.GameDataSettings gameDataSettings = new ProjectM.GameDataSettings()

		gameDataSettings..ctor()
		 += 48
		ProjectM.SettingsManager._InitializedVersionDataSettings = gameDataSettings
		ProjectM.GameDataSettings _GameDataSettings = ProjectM.SettingsManager._GameDataSettings
		ulong local3 = 0
		ulong local4 = 0
		System.String localPath = ProjectM.GameDataSettings.LocalPath

		_GameDataSettings.TryLoadJsonFile(localPath, local4, local3) //(String path, Boolean logWarning, Boolean defaultSettings)
		ProjectM.GameDataSettings _GameDataSettings2 = ProjectM.SettingsManager._GameDataSettings
		ulong local9 = 0

		System.String json = ProjectM.Shared.SettingsBase.GetJson(_GameDataSettings2, local9) //(Object thing, Object defaultThing)

		System.String string = System.String.Concat("Loaded GameDataSettings:
        ", json) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void VerifyServerGameSettings()
		. = 1
		ProjectM.ServerGameSettings serverGameSettings = new ProjectM.ServerGameSettings()

		serverGameSettings..ctor()
		 += 56
		ProjectM.SettingsManager._InitializedVersionDataSettings = serverGameSettings
		ProjectM.ServerGameSettings _ServerGameSettings = ProjectM.SettingsManager._ServerGameSettings
		ulong local3 = 0
		ulong local4 = 0
		System.String localPath = ProjectM.ServerGameSettings.LocalPath

		_ServerGameSettings.TryLoadJsonFile(localPath, local4, local3) //(String path, Boolean logWarning, Boolean defaultSettings)
		ProjectM.ServerGameSettings _ServerGameSettings2 = ProjectM.SettingsManager._ServerGameSettings
		ulong local9 = 0

		System.String json = ProjectM.Shared.SettingsBase.GetJson(_ServerGameSettings2, local9) //(Object thing, Object defaultThing)

		System.String string = System.String.Concat("Loaded ServerGameSettings:
        ", json) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SettingsManager
	static System.Void VerifyEditorSettings()
		. = 1
		ProjectM.EditorSettings editorSettings = new ProjectM.EditorSettings()

		editorSettings..ctor()
		 += 16
		ProjectM.SettingsManager._InitializedVersionDataSettings = editorSettings
		return


