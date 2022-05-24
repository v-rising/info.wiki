Type: GameBootstrap


	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Boolean get_ShouldHaveDedicatedServerRunning()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Boolean get_IsLocalServer()
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Boolean get_IsDedicatedServerRunning()
		ProjectM.Shared.StunProcess _DedicatedServerProcess = this._DedicatedServerProcess

		if (_DedicatedServerProcess != 0)

		    System.Boolean boolean = _DedicatedServerProcess.HasProcessExited()
		    System.Boolean local4 = boolean == False
		else

		    UnityEngine.Debug.LogException()
		    ulong local7 = 0
		endif
        
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	Unity.Entities.World get_PrefabConversionWorld()
		Unity.Entities.World _PrefabConversionWorld = this._PrefabConversionWorld
		return _PrefabConversionWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void Awake()
		ulong local5 = 0

		UnityEngine.Physics.autoSimulation = local5
		ulong local6 = 0

		System.Int32 jobQueueWorkerThreadCount = Unity.Jobs.LowLevel.Unsafe.JobsUtility.GetJobQueueWorkerThreadCount()
		this._StartThreadCount = jobQueueWorkerThreadCount
		System.Int32 2 = 2

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("JobWorkerCount", 2) //(String key, Int32 defaultValue)
		ulong local10 = 0

		System.Int32 jobWorkerMaximumCount = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobWorkerMaximumCount

		System.Int32 int32 = System.Math.Min(int, jobWorkerMaximumCount) //(Int32 val1, Int32 val2)
		int = int32

		Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobWorkerCount = int

		UnityEngine.Debug.LogException()
		ulong local16 = 0

		Unity.Entities.LogStuckMainThread.Initialize()

		ProjectM.CompatibilityCLI.CheckIfGenerateCompatibility()

		ProjectM.CompatibilityCLI.CheckIfCheckCompatibility()
		ulong local19 = 0

		UnityEngine.Application.Quit()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	ProjectM.GameDataBootstrap GetGameDataBootstrap(System.Boolean displayDialogOnError)

		ProjectM.GameDataBootstrap component = base.GetComponent<ProjectM.GameDataBootstrap>()
		return component



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	ProjectM.EditorSettings get_EditorSettings()
		ProjectM.EditorSettings EditorSettings = this.<EditorSettings>k__BackingField
		return EditorSettings



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void set_EditorSettings(ProjectM.EditorSettings value)
		this.<EditorSettings>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void Start()
		ulong local3 = 0
		ulong local4 = 0
		System.Int64 local8 = 1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", local8) //(String name, Boolean includeInactive)

		ProjectM.Auth.SteamPlatformSystem existingSystem = world.GetExistingSystem<ProjectM.Auth.SteamPlatformSystem>()
		ulong local11 = 0

		ProjectM.EditorSettings editorSettings = ProjectM.SettingsManager.EditorSettings
		this.<EditorSettings>k__BackingField = editorSettings
		ulong local13 = 0

		ProjectM.PersistenceVersion orLoadPersistenceVersion = GameVersionUtils.GetOrLoadPersistenceVersion()
		ulong local15 = 0

		GameVersionData versionData = GameVersionUtils.GetVersionData()
		ulong local17 = 0

		ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings
		ulong local19 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		ulong local21 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GameClientSettings gameClient = clientSettings.GameClient

		ProjectM.GameDataBootstrap component = base.GetComponent<ProjectM.GameDataBootstrap>()

		ProjectM.ServerWorldManager existingSystem2 = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		ProjectM.ClientWorldManager existingSystem3 = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		ProjectM.SceneLoadSystem existingSystem4 = world.GetExistingSystem<ProjectM.SceneLoadSystem>()

		Unity.Scenes.SceneSystemGroup existingSystem5 = world.GetExistingSystem<Unity.Scenes.SceneSystemGroup>()
		ProjectM.PrefabConversionMethod conversionMethod = gameDataSettings.ConversionMethod

		if (conversionMethod != 0)
		    Unity.Entities.World _PrefabConversionWorld = this._PrefabConversionWorld

		    if (_PrefabConversionWorld != 0)

		        _PrefabConversionWorld.Dispose()
		    endif
            
		    System.Boolean local33 = conversionMethod == 1

		    Unity.Entities.World world2 = component.ConvertIntoPrefabWorldWithoutSubScenes(local33) //(Boolean enableConvertOnDemand)
		    this._PrefabConversionWorld = world2
		endif
        
		ProjectM.ServerHostData serverHostData = new ProjectM.ServerHostData()

		serverHostData..ctor()
		this.ServerHostData = serverHostData
		System.Int32 port = serverHostSettings.Port
		serverHostData.ServerPort = port
		System.String address = serverHostSettings.Address
		port += 24
		port.m_value = address
		System.Int32 maxConnectedUsers = serverHostSettings.MaxConnectedUsers
		serverHostData.ServerMaxConnectedUsers = maxConnectedUsers
		System.Int32 maxConnectedAdmins = serverHostSettings.MaxConnectedAdmins
		serverHostData.ServerMaxConnectedAdmins = maxConnectedAdmins
		System.Int32 minFreeSlotsNeededForNewUsers = serverHostSettings.MinFreeSlotsNeededForNewUsers
		serverHostData.ServerMinFreeSlotsNeededForNewUsers = minFreeSlotsNeededForNewUsers
		serverHostData.InitializeTerrainFlags = 5
		serverHostData.OwnerPlatformId = local4
		serverHostData.EnableAiDebug = local4
		ProjectM.ClientCreateData clientCreateData = new ProjectM.ClientCreateData()

		clientCreateData..ctor()
		this.ClientCreateData = clientCreateData
		ProjectM.ClientCreateData clientCreateData2 = this.ClientCreateData
		System.Boolean recordClientReplay = gameClient.RecordClientReplay
		clientCreateData2.RecordClientReplay = recordClientReplay
		ProjectM.ClientCreateData clientCreateData3 = this.ClientCreateData
		System.Boolean playLatestClientReplay = gameClient.PlayLatestClientReplay
		clientCreateData3.PlayClientReplay = playLatestClientReplay

		existingSystem5.Update()

		if (existingSystem2 == 0)
            goto INSN_18226B3FB
        endif
		existingSystem2._GameBootstrap = this

		INSN_18226B3FB:

		if (existingSystem3 == 0)
            goto INSN_18226B417
        endif
		existingSystem3._GameBootstrap = this

		INSN_18226B417:
		ProjectM.EditorSettings EditorSettings = this.<EditorSettings>k__BackingField

		if (EditorSettings.CreateServer != local4)
            goto INSN_18226B432
        endif

		INSN_18226B432:
		ProjectM.ClientCreateData clientCreateData4 = this.ClientCreateData
		System.Boolean local51 = clientCreateData4.PlayClientReplay == local4
		ulong local52 = 0
		System.Boolean createClient = EditorSettings.CreateClient
		ProjectM.FirstTimeSpawnServerSetting firstSpawnSettings = this.FirstSpawnSettings
		System.Boolean adminOnlyDebugEvents = serverHostSettings.AdminOnlyDebugEvents
		System.Boolean disableDebugEvents = serverHostSettings.DisableDebugEvents
		System.Boolean enableDangerousDebugEvents = serverHostSettings.EnableDangerousDebugEvents
		System.Boolean everyoneIsAdmin = serverHostSettings.EveryoneIsAdmin
		System.Int32 serverFps = serverHostSettings.ServerFps
		System.String saveName = serverHostSettings.SaveName
		ulong local62 = 0

		System.Boolean isDedicatedServer = GameVersionUtils.IsDedicatedServer(local62) //(Boolean forceReloadEditorSettings)

		if (isDedicatedServer != False)
            goto INSN_18226B8E3
        endif

		Unity.Entities.EntityManager entityManager = world.EntityManager
		System.Int64 local66 = 1
		Unity.Entities.ComponentType[] local67 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameConnect' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local67[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Collections.NativeArray`1<ProjectM.GameConnect> nativeArray = .ToComponentDataArray<ProjectM.GameConnect>()

		if ( == 0)
            goto INSN_18226B83F
        endif
		System.Int64 local80 = 4

		if ( != 0)
            goto INSN_18226B621
        endif

		System.String string = System.String.Format()

		UnityEngine.Debug.Log(string) //(Object message)

		System.String string2 = .ToString()

		if ( == 0)
            goto INSN_18226B734
        endif
		System.Boolean local86 =  == local4

		INSN_18226B734:

		System.String string3 = .ToString()
		ProjectM.ClientCreateData clientCreateData5 = this.ClientCreateData
		clientCreateData5.PlayClientReplay = 0
		ProjectM.ClientCreateData clientCreateData6 = this.ClientCreateData
		clientCreateData6.ClientReplayFilePath = constant150
		clientCreateData6.ClientReplayFilePath = 
		clientCreateData6.ClientReplayFilePath = constant150
		clientCreateData6.ClientReplayFilePath = 
		clientCreateData6.ClientReplayFilePath = constant150
		clientCreateData6.ClientReplayFilePath = 
		clientCreateData6.ClientReplayFilePath = constant150
		clientCreateData6.ClientReplayFilePath = 

		if (clientCreateData6 != 0)
            goto INSN_18226B7B0
        endif
		ulong local93 = 0
		System.Int32 4 = 4

		INSN_18226B83F:
		System.Int64 local96 = 1
		throw new System.MissingMethodException()

		if (local93 != 0)
            goto INSN_18226D319
        endif

		if (local96 == 0)
            goto INSN_18226B895
        endif
		System.UInt32 local98 = local96 - 1

		if ( != 834)
            goto INSN_18226B895
        endif

		INSN_18226B895:
		ulong local99 = 0
		System.Int32 4 = 4

		.Dispose()

		if (constant188 != 0)
            goto INSN_18226D324
        endif

		INSN_18226B8E3:
		System.Int64 local101 = 1
		ulong local103 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()
		ulong local105 = 0

		System.String commandLine = System.Environment.CommandLine

		System.Boolean boolean = commandLine.Contains(".clientreplay") //(String value)

		if (boolean == False)
            goto INSN_18226BA25
        endif
		System.Int32 length = commandLineArgs.Length

		if (local99 >= length)
            goto INSN_18226BA25
        endif
		System.String string4 = commandLineArgs[local99]

		System.Boolean boolean2 = string4.Contains(".clientreplay") //(String value)

		if (boolean2 != False)
            goto INSN_18226B97F
        endif
		local99 += 1

		INSN_18226B97F:
		boolean2. = 1
		System.String string5 = commandLineArgs[local99]

		Unity.Collections.FixedString512 fixedString512 = Unity.Collections.FixedString512.op_Implicit()
		  = fixedString512.

		if (local101 != 0)
            goto INSN_18226B9D0
        endif

		INSN_18226BA25:
		ulong local123 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)
            goto INSN_18226C624
        endif

		System.Boolean boolean3 = System.Linq.Enumerable.Contains<System.String>(commandLineArgs, "-hostServer") //(IEnumerable`1 source, TSource value)

		System.String string6 = System.String.Format("Check Host Server - HostServer: {0}, DedicatedServer: {1}", boolean3, local126) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string6) //(Object message)
		ulong local130 = 0

		System.String commandLine2 = System.Environment.CommandLine

		System.String string7 = System.String.Concat("BatchMode Host - CommandLine: ", commandLine2) //(String str0, String str1)

		UnityEngine.Debug.Log(string7) //(Object message)
		ulong local135 = 0

		ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		System.String password = serverHostSettings2.Password

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(password) //(String value)

		if (isNullOrEmpty != False)
            goto INSN_18226BC03
        endif
		ulong local140 = 0

		ProjectM.ServerHostSettings serverHostSettings3 = ProjectM.SettingsManager.ServerHostSettings
		System.String password2 = serverHostSettings3.Password
		System.Int32 m_stringLength = password2.m_stringLength

		if (m_stringLength <= 64)
            goto INSN_18226BC03
        endif

		System.String string8 = System.String.Format("Password too long ({0})! Maximum allowed length is: {1}", password2, local145) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string8) //(Object message)
		ulong local149 = 0

		UnityEngine.Application.Quit()
		return

		INSN_18226BC03:
		string8. = 5
		System.Int64 local150 = 1
		ulong local152 = 0

		System.Boolean boolean4 = ProjectM.Shared.CommandLineUtils.TryGetParameterULong(commandLineArgs, "-owner", local4, local152) //(String[] commandLineArgs, String parameterName, UInt64& parameterValue, UInt64 defaultValue)

		if (boolean4 == False)
            goto INSN_18226BCE1
        endif
		commandLineArgs[2] = local4
		  = local4.

		System.String string9 = System.String.Format("{0} OwnerPlatformId: {1}", "Server Host -", local154) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string9) //(Object message)

		INSN_18226BCE1:
		ulong local158 = 0

		System.Boolean boolean5 = ProjectM.Shared.CommandLineUtils.TryGetParameterUInt(commandLineArgs, "-parentPID", local4, local158) //(String[] commandLineArgs, String parameterName, UInt32& parameterValue, UInt32 defaultValue)

		if (boolean5 == False)
            goto INSN_18226BDAE
        endif

		[instruction error - managed method being called is null]
		local4.m_value = boolean5
		. = 1

		UnityEngine.Debug.LogException(local4) //(Exception exception)
		ulong local162 = 0

		INSN_18226BDAE:
		ulong local163 = 0

		System.Boolean boolean6 = ProjectM.Shared.CommandLineUtils.TryGetParameterUShort(commandLineArgs, "-gamePort", local4, local163) //(String[] commandLineArgs, String parameterName, UInt16& parameterValue, UInt16 defaultValue)

		if (boolean6 == False)
            goto INSN_18226BE62
        endif
		commandLineArgs.m_firstChar = local4
		  = local4.

		System.String string10 = System.String.Format("{0} GamePort: {1}", "Server Host -", local165) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string10) //(Object message)

		INSN_18226BE62:
		ulong local169 = 0

		System.Boolean boolean7 = ProjectM.Shared.CommandLineUtils.TryGetParameterUShort(commandLineArgs, "-serverPort", local4, local169) //(String[] commandLineArgs, String parameterName, UInt16& parameterValue, UInt16 defaultValue)

		if (boolean7 == False)
            goto INSN_18226BF24
        endif
		commandLineArgs.m_firstChar = local4
		  = local4.

		System.String string11 = System.String.Format("{0} ServerPort: {1}", "Server Host -", local171) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string11) //(Object message)

		UnityEngine.Debug.LogWarning("Server Host - The '-serverPort' parameter is depricated! Use '-gamePort' instead.") //(Object message)

		INSN_18226BF24:

		System.Boolean boolean8 = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-serverAddress", local4, "") //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean8 == False)
            goto INSN_18226BFBD
        endif
		commandLineArgs. = local4
		  = local4.

		System.String string12 = System.String.Concat("Server Host - ServerAddress: ", local4) //(String str0, String str1)

		INSN_18226BFBD:
		ulong local179 = 0

		System.Boolean boolean9 = ProjectM.Shared.CommandLineUtils.TryGetParameterInt(commandLineArgs, "-serverFps", local4, local179) //(String[] commandLineArgs, String parameterName, Int32& parameterValue, Int32 defaultValue)

		if (boolean9 == False)
            goto INSN_18226C04D
        endif

		System.String string13 = System.String.Format("{0} ServerFps: {1}", "Server Host -", local181) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string13) //(Object message)

		INSN_18226C04D:

		System.Boolean boolean10 = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-saveName", local4, "") //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean10 == False)
            goto INSN_18226C0C1
        endif

		System.String string14 = System.String.Concat("Server Host - SaveName: ", local4) //(String str0, String str1)

		UnityEngine.Debug.Log(string14) //(Object message)

		INSN_18226C0C1:

		System.Boolean boolean11 = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-serverSaveName", local4, "") //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean11 == False)
            goto INSN_18226C143
        endif

		System.String string15 = System.String.Concat("Server Host - ServerSaveName: ", local4) //(String str0, String str1)

		UnityEngine.Debug.Log(string15) //(Object message)

		UnityEngine.Debug.LogWarning("Server Host - The '-serverSaveName' parameter is depricated! Use '-saveName' instead.") //(Object message)

		INSN_18226C143:
		ulong local194 = 0

		System.Boolean boolean12 = ProjectM.Shared.CommandLineUtils.TryGetParameterInt(commandLineArgs, "-maxConnectedUsers", local4, local194) //(String[] commandLineArgs, String parameterName, Int32& parameterValue, Int32 defaultValue)

		if (boolean12 == False)
            goto INSN_18226C1F6
        endif
		commandLineArgs[0] = local4
		  = local4.

		System.String string16 = System.String.Format("{0} MaxConnectedUsers: {1}", "Server Host -", local196) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string16) //(Object message)

		INSN_18226C1F6:
		ulong local200 = 0

		System.Boolean boolean13 = ProjectM.Shared.CommandLineUtils.TryGetParameterInt(commandLineArgs, "-maxConnectedAdmins", local4, local200) //(String[] commandLineArgs, String parameterName, Int32& parameterValue, Int32 defaultValue)

		if (boolean13 == False)
            goto INSN_18226C2A9
        endif
		commandLineArgs[0] = local4
		  = local4.

		System.String string17 = System.String.Format("{0} MaxConnectedAdmins: {1}", "Server Host -", local202) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string17) //(Object message)

		INSN_18226C2A9:
		ulong local206 = 0

		System.Boolean boolean14 = ProjectM.Shared.CommandLineUtils.TryGetParameterInt(commandLineArgs, "-minFreeSlotsNeededForNewUsers", local4, local206) //(String[] commandLineArgs, String parameterName, Int32& parameterValue, Int32 defaultValue)

		if (boolean14 == False)
            goto INSN_18226C35C
        endif
		commandLineArgs[1] = local4
		  = local4.

		System.String string18 = System.String.Format("{0} MaxConnectedAdmins: {1}", "Server Host -", local208) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string18) //(Object message)

		INSN_18226C35C:
		ulong local212 = 0

		System.Boolean boolean15 = ProjectM.Shared.CommandLineUtils.TryGetParameterBool(commandLineArgs, "-adminOnlyDebugEvents", local4, local212) //(String[] commandLineArgs, String parameterName, Boolean& parameterValue, Boolean defaultValue)

		if (boolean15 == False)
            goto INSN_18226C3E4
        endif

		System.String string19 = System.String.Format("{0} AdminOnlyDebugEvents: {1}", "Server Host -", local214) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string19) //(Object message)

		INSN_18226C3E4:
		ulong local218 = 0

		System.Boolean boolean16 = ProjectM.Shared.CommandLineUtils.TryGetParameterBool(commandLineArgs, "-disableDebugEvents", local4, local218) //(String[] commandLineArgs, String parameterName, Boolean& parameterValue, Boolean defaultValue)

		if (boolean16 == False)
            goto INSN_18226C46C
        endif

		System.String string20 = System.String.Format("{0} DisableDebugEvents: {1}", "Server Host -", local220) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string20) //(Object message)

		INSN_18226C46C:
		ulong local224 = 0

		System.Boolean boolean17 = ProjectM.Shared.CommandLineUtils.TryGetParameterBool(commandLineArgs, "-enableDangerousDebugEvents", local4, local224) //(String[] commandLineArgs, String parameterName, Boolean& parameterValue, Boolean defaultValue)

		if (boolean17 == False)
            goto INSN_18226C4F4
        endif

		System.String string21 = System.String.Format("{0} EnableDangerousDebugEvents: {1}", "Server Host -", local226) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string21) //(Object message)

		INSN_18226C4F4:
		ulong local230 = 0

		System.Boolean boolean18 = ProjectM.Shared.CommandLineUtils.TryGetParameterBool(commandLineArgs, "-keepAliveOnError", local4, local230) //(String[] commandLineArgs, String parameterName, Boolean& parameterValue, Boolean defaultValue)

		if (boolean18 == False)
            goto INSN_18226C581
        endif

		System.String string22 = System.String.Format("{0} KeepAliveOnError: {1}", "Server Host -", local232) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string22) //(Object message)

		INSN_18226C581:

		if (boolean3 == False)
            goto INSN_18226C624
        endif
		System.Threading.ThreadStart threadStart = new System.Threading.ThreadStart()

		threadStart..ctor()
		System.Threading.Thread thread = new System.Threading.Thread()

		thread..ctor(threadStart) //(ThreadStart start)
		threadStart. = thread

		.Name = "CheckForQuitThread"
		System.Int64 local242 = 1

		.IsBackground = local242

		.Start()

		INSN_18226C624:

		if (local150 != 0)
            goto INSN_18226C62D
        endif

		INSN_18226C62D:
		ulong local244 = 0

		System.Boolean isEditor = UnityEngine.Application.isEditor
		System.Boolean local246 = isEditor == False

		if ( == local246)
            goto INSN_18226CD42
        endif
		ulong local247 = 0

		System.Diagnostics.Process currentProcess = System.Diagnostics.Process.GetCurrentProcess()

		System.Int32 id = currentProcess.Id
		System.Int64 local251 = 6
		System.String[] local252 = new System.String[6]

		System.String environmentVariable = System.Environment.GetEnvironmentVariable("AppData") //(String variable)

		if (environmentVariable == 0)
            goto INSN_18226C6C9
        endif

		if (environmentVariable == 0)
            goto INSN_18226D3EB
        endif

		INSN_18226C6C9:
		local252[0] = environmentVariable

		if (".." == 0)
            goto INSN_18226C70D
        endif

		if (".." == 0)
            goto INSN_18226D409
        endif

		INSN_18226C70D:
		local252[1] = ".."

		if ("LocalLow" == 0)
            goto INSN_18226C751
        endif

		if ("LocalLow" == 0)
            goto INSN_18226D427
        endif

		INSN_18226C751:
		local252[2] = "LocalLow"
		ulong local255 = 0

		System.String companyName = UnityEngine.Application.companyName

		if (companyName == 0)
            goto INSN_18226C791
        endif

		if (companyName == 0)
            goto INSN_18226D445
        endif

		INSN_18226C791:
		local252[3] = companyName
		ulong local257 = 0

		System.String productName = UnityEngine.Application.productName

		if (productName == 0)
            goto INSN_18226C7D1
        endif

		if (productName == 0)
            goto INSN_18226D463
        endif

		INSN_18226C7D1:
		local252[4] = productName

		if ("Player-server.log" == 0)
            goto INSN_18226C815
        endif

		if ("Player-server.log" == 0)
            goto INSN_18226D481
        endif

		INSN_18226C815:
		local252[5] = "Player-server.log"

		System.String string23 = System.IO.Path.Combine(local252) //(String[] paths)
		ulong local261 = 0

		System.Int32 processorCount = UnityEngine.SystemInfo.processorCount

		if (processorCount <= 4)
            goto INSN_18226C912
        endif
		System.Int64 local264 = 3

		UnityEngine.Debug.LogException()
		ulong local266 = 0

		INSN_18226C912:
		ulong local267 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GeneralSettings general = clientSettings2.General
		System.String serverPath = general.ServerPath

		System.String fullPath = System.IO.Path.GetFullPath(serverPath) //(String path)

		System.Boolean boolean19 = System.IO.File.Exists(fullPath) //(String path)

		if (boolean19 != False)
            goto INSN_18226C99A
        endif

		System.Diagnostics.ProcessModule mainModule = currentProcess.MainModule
		System.String filename = mainModule.filename

		INSN_18226C99A:
		System.Int64 local278 = 6
		System.Object[] local279 = new System.Object[6]

		if (string23 == 0)
            goto INSN_18226C9D4
        endif

		if (local279 == 0)
            goto INSN_18226D49F
        endif

		INSN_18226C9D4:
		local279[0] = string23

		if (local4 == 0)
            goto INSN_18226CA0A
        endif

		if (local279 == 0)
            goto INSN_18226D4C2
        endif

		INSN_18226CA0A:
		local279[1] = local4
		ulong local280 = 0

		System.String persistentDataPath = UnityEngine.Application.persistentDataPath

		if (persistentDataPath == 0)
            goto INSN_18226CA4A
        endif

		if (persistentDataPath == 0)
            goto INSN_18226D4E0
        endif

		INSN_18226CA4A:
		local279[2] = persistentDataPath

		System.UInt64 userID = existingSystem.UserID

		if (userID == 0)
            goto INSN_18226CAB7
        endif

		if (userID == 0)
            goto INSN_18226D4FE
        endif

		INSN_18226CAB7:
		local279[3] = userID

		if (local284 == 0)
            goto INSN_18226CB12
        endif

		if (local284 == 0)
            goto INSN_18226D51C
        endif

		INSN_18226CB12:
		local279[4] = local284

		if (local285 == 0)
            goto INSN_18226CB6D
        endif

		if (local285 == 0)
            goto INSN_18226D53A
        endif

		INSN_18226CB6D:
		local279[5] = local285

		System.String string24 = System.String.Format("-batchMode -nographics -logFile "{0}" -saveName "{1}" -persistentDataPath "{2}" -owner {3} -hostServer -parentPID {4} -keepAliveOnError -job-worker-count {5}", local279) //(String format, Object[] args)
		  = .

		System.IO.File.Delete()

		UnityEngine.Debug.LogException()
		ulong local290 = 0
		ProjectM.Shared.StunProcess_PInvoke stunProcess_PInvoke = new ProjectM.Shared.StunProcess_PInvoke()

		stunProcess_PInvoke..ctor()
		ulong local293 = 0

		System.String currentDirectory = System.Environment.CurrentDirectory

		stunProcess_PInvoke.Start(filename, string24, currentDirectory, local297, local296) //(String fileName, String arguments, String dir, Boolean hidden, Boolean redirectStandardInput)

		System.UInt32 processId = stunProcess_PInvoke.ProcessId

		System.String string25 = System.String.Format("Started DedicatedServerProcess with Pid: {0}", processId) //(String format, Object arg0)
		ulong local301 = 0

		UnityEngine.Debug.Log(string25) //(Object message)
		ulong local302 = 0

		INSN_18226CD42:

		if (local302 != 0)
            goto INSN_18226CE31
        endif

		if ( == 0)
            goto INSN_18226CD9E
        endif
		System.Boolean local303 =  == 0
		  = string25.

		existingSystem3.BeginCreateClientWorlds(local301, local303) //(Int32 numClientWorlds, Boolean canAutoConnect)

		INSN_18226CD9E:

		if (local302 == 0)
            goto INSN_18226CDB7
        endif

		existingSystem2.FinalizeCreateServerWorld()

		INSN_18226CDB7:

		UnityEngine.Debug.LogException()
		ulong local308 = 0

		INSN_18226CE31:
		System.Boolean persistenceDebuggingEnabled = serverHostSettings.PersistenceDebuggingEnabled

		[instruction error - managed method being called is null]

		if ("Attempting to load most recent save file for SaveDirectory: " != 0)
            goto INSN_18226CEF6
        endif
		ulong local311 = 0

		System.String standardSaveRoot = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		System.String string26 = System.IO.Path.Combine(standardSaveRoot, local4) //(String path1, String path2)

		INSN_18226CEF6:

		UnityEngine.Debug.Log("ServerSaveName not set, defaulting to 'Server01'") //(Object message)
		ulong local316 = 0

		System.String standardSaveRoot2 = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		System.String string27 = System.IO.Path.Combine(standardSaveRoot2, "Server01") //(String path1, String path2)

		System.Boolean boolean20 = ProjectM.ServerRuntimeSettings.TryFindMostRecentSave(string27, local308) //(String saveDirectoryPath, String& mostRecentSave)

		if (boolean20 == False)
            goto INSN_18226CFFA
        endif

		System.String string28 = System.String.Concat("Attempting to load most recent save file for SaveDirectory: ", string27, ". SaveToLoad: ", local308) //(String str0, String str1, String str2, String str3)

		UnityEngine.Debug.Log(string28) //(Object message)

		INSN_18226CFFA:

		ProjectM.ServerRuntimeSettings serverRuntimeSettings = .CreateSaveConfiguration()
		  = serverRuntimeSettings.

		if (existingSystem2 != 0)
            goto INSN_18226D090
        endif

		existingSystem2.BeginCreateServerWorld()
		ulong local335 = 0
		System.Int32 -1 = 4294967295

		UnityEngine.Application.targetFrameRate = -1

		UnityEngine.Application.targetFrameRate = local4

		UnityEngine.Debug.LogException(local290) //(Exception exception)
		. = 1
		System.Int32 1 = 1

		UnityEngine.Diagnostics.Utils.ForceCrash(1) //(ForcedCrashCategory crashCategory)

		if ( == 0)
            goto INSN_18226D29E
        endif

		TimeControl timeControl = UnityEngine.Object.FindObjectOfType<TimeControl>()
		ulong local340 = 0

		System.Boolean boolean21 = UnityEngine.Object.op_Equality(timeControl, local340) //(Object x, Object y)

		if (boolean21 == False)
            goto INSN_18226D29E
        endif
		System.Int64 local342 = 1
		System.Type[] local343 = new System.Type[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'TimeControl' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		if (typeFromHandle2 == 0)
            goto INSN_18226D264
        endif

		if (typeFromHandle2 == 0)
            goto INSN_18226D59D
        endif

		INSN_18226D264:
		local343[0] = typeFromHandle2
		UnityEngine.GameObject gameObject = new UnityEngine.GameObject()

		gameObject..ctor("TimeControl_Replay", local343) //(String name, Type[] components)

		INSN_18226D29E:
		 += 8
		ProjectM.CursorController._CursorType = typeFromHandle2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	static System.Void GetServerSaveSettings(System.String serverSaveName, ProjectM.ServerHostSettings serverHostSettings, System.String& saveDirectoryPath, System.String& saveToLoadOnStart)

		[instruction error - managed method being called is null]

		if ("Attempting to load most recent save file for SaveDirectory: " == 0)
		    ulong local5 = 0

		    System.String standardSaveRoot = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		    System.String string = System.IO.Path.Combine(standardSaveRoot, serverSaveName) //(String path1, String path2)
		else

		    UnityEngine.Debug.Log("ServerSaveName not set, defaulting to 'Server01'") //(Object message)
		    ulong local10 = 0

		    System.String standardSaveRoot2 = ProjectM.ServerRuntimeSettings.GetStandardSaveRoot()

		    System.String string2 = System.IO.Path.Combine(standardSaveRoot2, "Server01") //(String path1, String path2)
		endif
        
		saveDirectoryPath. = string2
		ulong local14 = 0
		saveToLoadOnStart. = local14

		System.Boolean boolean = ProjectM.ServerRuntimeSettings.TryFindMostRecentSave()

		if (boolean == False)
            goto INSN_18226961E
        endif

		System.String string3 = System.String.Concat()

		UnityEngine.Debug.Log(string3) //(Object message)

		INSN_18226961E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void WarmupSubScenes(ProjectM.GameDataBootstrap gameDataBootstrap, ProjectM.SceneLoadSystem waitForSceneLoadSystem)
		ulong local3 = 0

		ProjectM.GameDataSettings gameDataSettings = ProjectM.SettingsManager.GameDataSettings

		if (gameDataSettings.UseSubscenesForUI != False)
		    Unity.Scenes.SubScene hUDSubScene = this.HUDSubScene
		    ulong local7 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(hUDSubScene, local7) //(Object x, Object y)

		    if (boolean != False)
		        Unity.Scenes.SubScene hUDSubScene2 = this.HUDSubScene

		        waitForSceneLoadSystem.WarmupSceneWithoutLoading(hUDSubScene2, "HUDSubScene", True) //(SubScene subScene, String tag, Boolean waitForSceneLoad)

		        Unity.Entities.World world = waitForSceneLoadSystem.World

		        Unity.Scenes.SceneSystemGroup existingSystem = world.GetExistingSystem<Unity.Scenes.SceneSystemGroup>()

		        if (existingSystem != 0)

		            existingSystem.Update()
		        endif
                

		        Unity.Entities.World world2 = waitForSceneLoadSystem.World

		        ProjectM.SceneLoadSystem existingSystem2 = world2.GetExistingSystem<ProjectM.SceneLoadSystem>()

		        if (existingSystem2 == 0)
                    goto INSN_18226DA2C
                endif

		        existingSystem2.Update()
		    endif
            
		    System.Boolean local17 = gameDataSettings.ConversionMethod == 0

		    gameDataBootstrap.WarmupSubScenes(waitForSceneLoadSystem, local17) //(SceneLoadSystem waitForSceneLoadSystem, Boolean useSubscenes)
		    Unity.Scenes.SubScene worldMapSubscene = this.WorldMapSubscene
		    ulong local21 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(worldMapSubscene, local21) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_18226DAAC
            endif
		    Unity.Scenes.SubScene worldMapSubscene2 = this.WorldMapSubscene

		    waitForSceneLoadSystem.WarmupSceneWithoutLoading(worldMapSubscene2, "WorldMap", True) //(SubScene subScene, String tag, Boolean waitForSceneLoad)

		    INSN_18226DAAC:
		    ProjectM.Terrain.WorldBehaviour terrainOwner = this.TerrainOwner

		    terrainOwner.WarmupTerrain(waitForSceneLoadSystem) //(SceneLoadSystem warmupSceneSystem)

		    Unity.Entities.World world3 = waitForSceneLoadSystem.World

		    Unity.Scenes.SceneSystemGroup existingSystem3 = world3.GetExistingSystem<Unity.Scenes.SceneSystemGroup>()

		    if (existingSystem3 == 0)
                goto INSN_18226DB07
            endif

		    existingSystem3.Update()

		    INSN_18226DB07:

		    Unity.Entities.World world4 = waitForSceneLoadSystem.World

		    ProjectM.SceneLoadSystem existingSystem4 = world4.GetExistingSystem<ProjectM.SceneLoadSystem>()

		    if (existingSystem4 == 0)
                goto INSN_18226DB3E
            endif

		    existingSystem4.Update()

		    INSN_18226DB3E:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void RegisterCursors()
		ProjectM.CursorData[] cursors = this.Cursors
		 += 8
		ProjectM.CursorController._CursorType = cursors



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void Update()

		if (this._Quit != False)
		    ulong local2 = 0

		    UnityEngine.Application.Quit()
		endif
        

		if (this._ParentProcessLifetimeActive == False)
            goto INSN_18226D8AA
        endif
		ProjectM.Shared.StunProcess _ParentProcess = this._ParentProcess

		System.Boolean boolean = _ParentProcess.HasProcessExited()

		if (boolean == False)
            goto INSN_18226D83F
        endif
		ulong local5 = 0

		UnityEngine.Application.Quit()

		INSN_18226D83F:

		UnityEngine.Debug.LogException()
		 += 560

		INSN_18226D8AA:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void OnDestroy()

		UnityEngine.Debug.Log("OnDestroy()") //(Object message)

		this.SaveAndShutdownServer()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void OnApplicationQuit()

		UnityEngine.Debug.Log("OnApplicationQuit()") //(Object message)

		this.SaveAndShutdownServer()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void SaveAndShutdownServer()

		if (this._AlreadyShutdown == False)
		    this._AlreadyShutdown = True
		    ulong local2 = 0

		    Unity.Entities.LogStuckMainThread.Dispose()

		    this.SaveOnExit()

		    this.KillServerProcessIfExists()
		    System.Int32 _StartThreadCount = this._StartThreadCount

		    Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobWorkerCount = _StartThreadCount

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Default World", True) //(String name, Boolean includeInactive)

		    if (world != 0)

		        ProjectM.ServerWorldManager existingSystem = world.GetExistingSystem<ProjectM.ServerWorldManager>()

		        if (existingSystem != 0)

		            existingSystem.DestroyServerWorld()
		        endif
                

		        ProjectM.ClientWorldManager existingSystem2 = world.GetExistingSystem<ProjectM.ClientWorldManager>()

		        if (existingSystem2 == 0)
                    goto INSN_182269BCD
                endif

		        existingSystem2.DestroyClientWorlds()
		    endif
            
		    System.Threading.Thread _CheckForQuitThread = this._CheckForQuitThread

		    if (_CheckForQuitThread == 0)
                goto INSN_182269BE1
            endif

		    _CheckForQuitThread.Abort()

		    INSN_182269BE1:

		    UnityEngine.Debug.LogException()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void SaveOnExit()

		if (this._StartupFailure == False)
		    System.Int64 local4 = 1

		    Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Server", local4) //(String name, Boolean includeInactive)

		    if (world == 0)

		        UnityEngine.Debug.Log("SaveOnExit() - No Server World") //(Object message)
		        return
		    endif
            

		    ProjectM.TriggerPersistenceSaveSystem existingSystem = world.GetExistingSystem<ProjectM.TriggerPersistenceSaveSystem>()

		    System.Boolean boolean = existingSystem.HasSingleton<ProjectM.ServerRuntimeSettings>()

		    if (boolean == False)
                goto INSN_182269FF0
            endif

		    ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		    System.Int64 local10 = 8

		    if (boolean != False)
                goto INSN_182269DC1
            endif
		      = singleton.

		    if (boolean != False)
                goto INSN_182269E30
            endif

		    if ( == local10)
                goto INSN_182269FCE
            endif

		    UnityEngine.Debug.Log("SaveOnExit() - Saving the world on exit!") //(Object message)

		    System.Boolean boolean2 = .ShouldSave()

		    if (boolean2 == False)
                goto INSN_182269F64
            endif

		    if (boolean2 != False)
                goto INSN_182269EF0
            endif

		    existingSystem.TriggerAutoSave()

		    INSN_182269F64:

		    ProjectM.SerializePersistenceSystemV2 existingSystem2 = world.GetExistingSystem<ProjectM.SerializePersistenceSystemV2>()
		    System.Int64 local17 = 1

		    existingSystem2.ManualSave(local17) //(Boolean synchronousSave)

		    UnityEngine.Debug.Log("SaveOnExit() - Finished saving the world on exit!") //(Object message)
		endif
        
		return

		INSN_182269FCE:

		INSN_182269FF0:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void KillServerProcessIfExists()

		if ("Dedicated server process didn't exit within {0} milliseconds. Killed it!" != 0)

		    if ("Dedicated server process didn't exit within {0} milliseconds. Killed it!" == 0)

		        System.String string = System.String.Format("Attempting to close the server process. Pid: {0}", "Dedicated server process didn't exit within {0} milliseconds. Killed it!") //(String format, Object arg0)

		        UnityEngine.Debug.Log(string) //(Object message)

		        System.Int16 int16 = string.System.IConvertible.ToInt16()

		        System.Byte byte = string.System.IConvertible.ToByte()

		        if (byte == constant29)

		            System.Char char = string.System.IConvertible.ToChar()

		            System.String string2 = System.String.Format("Dedicated server process didn't exit within {0} milliseconds. Killed it!", local12) //(String format, Object arg0)

		            UnityEngine.Debug.LogWarning(string2) //(Object message)
		        endif
                
		        //UNKNOWN CLASS OFFSET READ HERE
		          = byte.
		    else

		        UnityEngine.Debug.Log("Server process had already exited when we tried to close it.") //(Object message)
		    endif
            
		endif
        

		System.String string3 = System.String.Format()

		UnityEngine.Debug.LogError(string3) //(Object message)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void SetupServerWorld(Unity.Entities.World world, ProjectM.ServerHostData& serverHostData)
		ulong local4 = 0
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> characterPrefab = this.CharacterPrefab

		ProjectM.PrefabGUID prefabGUID = characterPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> userPrefab = this.UserPrefab

		ProjectM.PrefabGUID prefabGUID2 = userPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> userCommandDataPrefab = this.UserCommandDataPrefab

		ProjectM.PrefabGUID prefabGUID3 = userCommandDataPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> progressionPrefabGuid = this.ProgressionPrefabGuid

		ProjectM.PrefabGUID prefabGUID4 = progressionPrefabGuid.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> dayCyclePrefab = this.DayCyclePrefab

		ProjectM.PrefabGUID prefabGUID5 = dayCyclePrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> castleIslandPrefab = this.CastleIslandPrefab

		ProjectM.PrefabGUID prefabGUID6 = castleIslandPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> serverTimePrefab = this.ServerTimePrefab

		ProjectM.PrefabGUID prefabGUID7 = serverTimePrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> fadeToBlackPrefab = this.FadeToBlackPrefab

		ProjectM.PrefabGUID prefabGUID8 = fadeToBlackPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> serverDebugViewDataPrefab = this.ServerDebugViewDataPrefab

		ProjectM.PrefabGUID prefabGUID9 = serverDebugViewDataPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> serverDebugSettingsPrefab = this.ServerDebugSettingsPrefab

		ProjectM.PrefabGUID prefabGUID10 = serverDebugSettingsPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> serverDebugLogsPrefab = this.ServerDebugLogsPrefab

		ProjectM.PrefabGUID prefabGUID11 = serverDebugLogsPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> playerTeamPrefab = this.PlayerTeamPrefab

		ProjectM.PrefabGUID prefabGUID12 = playerTeamPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> neutralTeamPrefab = this.NeutralTeamPrefab

		ProjectM.PrefabGUID prefabGUID13 = neutralTeamPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> unitTeamPrefab = this.UnitTeamPrefab

		ProjectM.PrefabGUID prefabGUID14 = unitTeamPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> timeScalePrefab = this.TimeScalePrefab

		ProjectM.PrefabGUID prefabGUID15 = timeScalePrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> customMapMarkerPrefab = this.CustomMapMarkerPrefab

		ProjectM.PrefabGUID prefabGUID16 = customMapMarkerPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> castleBuffsSettingsPrefab = this.CastleBuffsSettingsPrefab

		ProjectM.PrefabGUID prefabGUID17 = castleBuffsSettingsPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> prisonerInteractBuff = this.PrisonerInteractBuff

		ProjectM.PrefabGUID prefabGUID18 = prisonerInteractBuff.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> pvPProtectionBuff = this.PvPProtectionBuff

		ProjectM.PrefabGUID prefabGUID19 = pvPProtectionBuff.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<ProjectM.FactionAsset> playerFaction = this.PlayerFaction

		ProjectM.PrefabGUID prefabGUID20 = playerFaction.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> vampirePvPBuff = this.VampirePvPBuff

		ProjectM.PrefabGUID prefabGUID21 = vampirePvPBuff.GetPrefabGUID()
		System.Collections.Generic.List`1<ProjectM.PrefabGUID> list = new System.Collections.Generic.List`1<ProjectM.PrefabGUID>()

		list..ctor()
		list. = list
		System.Collections.Generic.List`1<ProjectM.WeakAssetReference`1<ProjectM.ItemSetAsset>> startingItemSets = this.StartingItemSets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    list.Add()
		endif
        
		ulong local76 = 0

		.Dispose()

		if (local75 != 0)
            goto INSN_18226A6A1
        endif
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		list2. = list2
		System.Int64 local78 = 32

		while (local76 < )
		    ulong local79 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = list2._items
		     local81 = _items[local78]

		    [instruction error - managed method being called is null]
		    ProjectM.ServerGameSettings serverGameSettings = new ProjectM.ServerGameSettings()
		    ulong local85 = 0

		    serverGameSettings..ctor(local85) //(Boolean loadDefault)

		    serverGameSettings.PopulateFromJson()

		    System.String string = serverGameSettings.ToTemplateHash()
		    System.Single buildCostModifier = serverGameSettings.BuildCostModifier

		    buildCostModifier.Add(string) //(T item)
		    local76 += 1
		    local78 += 8
		endwhile
        

		.SetupWorldShared()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18226A6A1:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void SetupClientWorld(Unity.Entities.World world, ProjectM.ClientCreateData& clientCreateData)

		this.SetupWorldShared(world) //(World world)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void SetupWorldShared(Unity.Entities.World world)
		ProjectM.WeakAssetReference`1<UnityEngine.GameObject> knockbackBuff = this.KnockbackBuff

		if (knockbackBuff != 0)

		    if (this.InterruptBuff != 0)

		        ProjectM.PrefabGUID prefabGUID = knockbackBuff.GetPrefabGUID()
		        ProjectM.WeakAssetReference`1<UnityEngine.GameObject> interruptBuff = this.InterruptBuff

		        ProjectM.PrefabGUID prefabGUID2 = interruptBuff.GetPrefabGUID()

		        Unity.Entities.EntityManager entityManager = world.EntityManager

		        Unity.Entities.Entity entity = .CreateEntity()

		        Unity.Entities.EntityManager entityManager2 = world.EntityManager

		        System.Boolean boolean = .AddComponentData<ProjectM.KnockbackAssetsSingleton>()
		    endif
            

		    ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> scrollingCombatTextEventPrefab = this.ScrollingCombatTextEventPrefab

		    ProjectM.PrefabGUID prefabGUID3 = scrollingCombatTextEventPrefab.GetPrefabGUID()
		    existingSystem.ScrollingCombatTextEventPrefabGUID = prefabGUID3
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> dropItemPrefab = this.DropItemPrefab

		    ProjectM.PrefabGUID prefabGUID4 = dropItemPrefab.GetPrefabGUID()
		    existingSystem.DropItemPrefabGUID = prefabGUID4
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> networkedSequencePrefab = this.NetworkedSequencePrefab

		    ProjectM.PrefabGUID prefabGUID5 = networkedSequencePrefab.GetPrefabGUID()
		    existingSystem.NetworkedSequencePrefabGUID = prefabGUID5
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> deathContainerPrefab = this.DeathContainerPrefab

		    ProjectM.PrefabGUID prefabGUID6 = deathContainerPrefab.GetPrefabGUID()
		    existingSystem.DeathContainerPrefabGUID = prefabGUID6
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> playerDeathContainerAnyonePrefab = this.PlayerDeathContainerAnyonePrefab

		    ProjectM.PrefabGUID prefabGUID7 = playerDeathContainerAnyonePrefab.GetPrefabGUID()
		    existingSystem.PlayerDeathContainerAnyonePrefabGUID = prefabGUID7
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> playerDeathContainerClanMembersPrefab = this.PlayerDeathContainerClanMembersPrefab

		    ProjectM.PrefabGUID prefabGUID8 = playerDeathContainerClanMembersPrefab.GetPrefabGUID()
		    existingSystem.PlayerDeathContainerClanMembersPrefabGUID = prefabGUID8
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> playerDeathContainerOnlySelfPrefab = this.PlayerDeathContainerOnlySelfPrefab

		    ProjectM.PrefabGUID prefabGUID9 = playerDeathContainerOnlySelfPrefab.GetPrefabGUID()
		    existingSystem.PlayerDeathContainerOnlySelfPrefabGUID = prefabGUID9
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> userMapZoneDataPrefab = this.UserMapZoneDataPrefab

		    ProjectM.PrefabGUID prefabGUID10 = userMapZoneDataPrefab.GetPrefabGUID()
		    existingSystem.UserMapZoneDataPrefabGUID = prefabGUID10
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> teleportBuffPrefab = this.TeleportBuffPrefab

		    ProjectM.PrefabGUID prefabGUID11 = teleportBuffPrefab.GetPrefabGUID()
		    existingSystem.TeleportBuffPrefabGUID = prefabGUID11
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> bossWoundedBuffPrefab = this.BossWoundedBuffPrefab

		    ProjectM.PrefabGUID prefabGUID12 = bossWoundedBuffPrefab.GetPrefabGUID()
		    existingSystem.BossWoundedBuffPrefabGUID = prefabGUID12
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> playerCombatBuffPrefab = this.PlayerCombatBuffPrefab

		    ProjectM.PrefabGUID prefabGUID13 = playerCombatBuffPrefab.GetPrefabGUID()
		    existingSystem.PlayerCombatBuffPrefabGUID = prefabGUID13
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> topDownCameraPrefab = this.TopDownCameraPrefab

		    ProjectM.PrefabGUID prefabGUID14 = topDownCameraPrefab.GetPrefabGUID()
		    existingSystem.TopDownCameraPrefabGUID = prefabGUID14
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> orbitCameraPrefab = this.OrbitCameraPrefab

		    ProjectM.PrefabGUID prefabGUID15 = orbitCameraPrefab.GetPrefabGUID()
		    existingSystem.OrbitCameraPrefabGUID = prefabGUID15
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> freeCameraPrefab = this.FreeCameraPrefab

		    ProjectM.PrefabGUID prefabGUID16 = freeCameraPrefab.GetPrefabGUID()
		    existingSystem.FreeCameraPrefabGUID = prefabGUID16
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> clanTeamPrefab = this.ClanTeamPrefab

		    ProjectM.PrefabGUID prefabGUID17 = clanTeamPrefab.GetPrefabGUID()
		    existingSystem.ClanTeamPrefabGUID = prefabGUID17
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> clanInvitePrefab = this.ClanInvitePrefab

		    ProjectM.PrefabGUID prefabGUID18 = clanInvitePrefab.GetPrefabGUID()
		    existingSystem.ClanInvitePrefabGUID = prefabGUID18
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> playerTeamPrefab = this.PlayerTeamPrefab

		    ProjectM.PrefabGUID prefabGUID19 = playerTeamPrefab.GetPrefabGUID()
		    existingSystem.PlayerTeamPrefabGUID = prefabGUID19
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> castleTeamPrefab = this.CastleTeamPrefab

		    ProjectM.PrefabGUID prefabGUID20 = castleTeamPrefab.GetPrefabGUID()
		    existingSystem.CastleTeamPrefabGUID = prefabGUID20
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> abilityGroupSlotPrefab = this.AbilityGroupSlotPrefab

		    ProjectM.PrefabGUID prefabGUID21 = abilityGroupSlotPrefab.GetPrefabGUID()
		    existingSystem.AbilityGroupSlotPrefabGUID = prefabGUID21
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> hideCharacterBuffPrefab = this.HideCharacterBuffPrefab

		    ProjectM.PrefabGUID prefabGUID22 = hideCharacterBuffPrefab.GetPrefabGUID()
		    existingSystem.HideCharacterBuffGUID = prefabGUID22
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> characterHUDEntryCollection = this.CharacterHUDEntryCollection

		    ProjectM.PrefabGUID prefabGUID23 = characterHUDEntryCollection.GetPrefabGUID()
		    existingSystem.CharacterHUDEntryCollectionGUID = prefabGUID23
		    ProjectM.WeakAssetReference`1<ProjectM.UI.SCTTypeCollectionAsset> sCTCollection = this.SCTCollection

		    ProjectM.PrefabGUID prefabGUID24 = sCTCollection.GetPrefabGUID()
		    existingSystem.SCTCollectionGUID = prefabGUID24
		    ProjectM.WeakAssetReference`1<ProjectM.UI.GeneralGameplayCollectionAsset> generalGameplayCollection = this.GeneralGameplayCollection

		    ProjectM.PrefabGUID prefabGUID25 = generalGameplayCollection.GetPrefabGUID()
		    existingSystem.GeneralGameplayCollectionGUID = prefabGUID25
		    ProjectM.WeakAssetReference`1<ProjectM.Gameplay.Clan.ClanSystemSettings> clanSystemSettings = this.ClanSystemSettings

		    ProjectM.PrefabGUID prefabGUID26 = clanSystemSettings.GetPrefabGUID()
		    existingSystem.ClanSystemSettingsGUID = prefabGUID26
		    ProjectM.WeakAssetReference`1<ProjectM.CharacterCustomizationSettings> characterCustomizationSettings = this.CharacterCustomizationSettings

		    ProjectM.PrefabGUID prefabGUID27 = characterCustomizationSettings.GetPrefabGUID()
		    existingSystem.CharacterCustomizationSettingsGUID = prefabGUID27
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> castleRoomPrefab = this.CastleRoomPrefab

		    ProjectM.PrefabGUID prefabGUID28 = castleRoomPrefab.GetPrefabGUID()
		    existingSystem.CastleRoomPrefabGUID = prefabGUID28
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> bloodFountainPrefab = this.BloodFountainPrefab

		    ProjectM.PrefabGUID prefabGUID29 = bloodFountainPrefab.GetPrefabGUID()
		    existingSystem.BloodFountainGUID = prefabGUID29
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> territoryTesterPrefab = this.TerritoryTesterPrefab

		    ProjectM.PrefabGUID prefabGUID30 = territoryTesterPrefab.GetPrefabGUID()
		    existingSystem.TerritoryTesterPrefabGUID = prefabGUID30
		    ProjectM.WeakAssetReference`1<UnityEngine.GameObject> vampirePvPRespawnBuffPrefab = this.VampirePvPRespawnBuffPrefab

		    ProjectM.PrefabGUID prefabGUID31 = vampirePvPRespawnBuffPrefab.GetPrefabGUID()
		    existingSystem.VampirePvPRespawnBuffPrefabGUID = prefabGUID31
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void AddOrUpdatePhysicsSingleton(Unity.Entities.World targetWorld, System.Boolean disableDynamicPhysics)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Physics.Authoring.PhysicsStepAuthoring component = base.GetComponent<Unity.Physics.Authoring.PhysicsStepAuthoring>()
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local7) //(Object x, Object y)

		if (boolean == False)

		    Unity.Entities.EntityManager entityManager = targetWorld.EntityManager

		    SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()

		    System.Boolean boolean2 = .HasSingleton()

		    if (boolean2 == False)

		        Unity.Entities.EntityManager entityManager2 = targetWorld.EntityManager
		        Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[1]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'PhysicsStep' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local16[0] = componentType

		        Unity.Entities.Entity entity = .CreateEntity(local16) //(ComponentType[] types)
		    else

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    endif
            

		    Unity.Physics.PhysicsStep asComponent = .AsComponent
		    System.Int32 solverIterationCount = asComponent.SolverIterationCount
		    System.Byte multiThreaded = asComponent.MultiThreaded

		    Unity.Entities.EntityManager entityManager3 = targetWorld.EntityManager

		    .SetComponentData<Unity.Physics.PhysicsStep>(singletonEntity, local4) //(Entity entity, T componentData)

		    .Dispose()

		    if (solverIterationCount != 0)
                goto INSN_1822692E6
            endif
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1822692E6:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void InstantiateMagicaPhysics()

		MagicaCloth.MagicaPhysicsManager magicaPhysicsManager = UnityEngine.Object.FindObjectOfType<MagicaCloth.MagicaPhysicsManager>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(magicaPhysicsManager, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.GameObject magicaPhysicsManager2 = this.MagicaPhysicsManager

		    UnityEngine.GameObject gameObject = UnityEngine.Object.Instantiate<UnityEngine.GameObject>(magicaPhysicsManager2) //(T original)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameBootstrap
	System.Void <Start>b__89_0()
		ulong local3 = 0

		System.String string = System.Console.ReadLine()

		System.Boolean boolean = System.String.Equals(string, "Quit") //(String a, String b)

		if (boolean == False)
		endif
        

		UnityEngine.Debug.Log("Got Quit text over StandardInput. Quitting.") //(Object message)
		. = 1

		UnityEngine.Debug.LogException()
		return

		UnityEngine.Debug.LogException()
		return


