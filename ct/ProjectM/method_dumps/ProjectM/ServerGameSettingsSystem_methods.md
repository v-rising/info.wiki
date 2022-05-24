Type: ServerGameSettingsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem
	ProjectM.ServerGameSettings get_Settings()
		ProjectM.ServerGameSettings _Settings = this._Settings
		return _Settings



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem
	System.Void OnCreate()
		ulong local3 = 0

		UnityEngine.Debug.Log("[Debug] ServerGameSettingsSystem - OnCreate") //(Object message)
		ProjectM.ServerGameSettings serverGameSettings = new ProjectM.ServerGameSettings()

		serverGameSettings..ctor()
		this._Settings = serverGameSettings
		ProjectM.ServerGameSettings _Settings = this._Settings
		ulong local11 = 0
		System.String localPath = ProjectM.ServerGameSettings.LocalPath

		_Settings.LoadFromFile(localPath, local11) //(String filePath, Boolean logIfFileDoesntExist)
		ulong local13 = 0

		System.String[] commandLineArgs = System.Environment.GetCommandLineArgs()
		ulong local15 = 0

		System.Boolean boolean = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-saveName", local3, local15) //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		if (boolean == False)
		    ulong local17 = 0

		    System.Boolean boolean2 = ProjectM.Shared.CommandLineUtils.TryGetParameterString(commandLineArgs, "-serverSaveName", local3, local17) //(String[] commandLineArgs, String parameterName, String& parameterValue, String defaultValue)

		    if (boolean2 == False)
                goto INSN_1821216CF
            endif
		endif
        

		UnityEngine.Debug.Log("[Debug] ServerGameSettingsSystem - OnCreate - Loading ServerGameSettings via Commandline Parameter (serverSaveName)!") //(Object message)

		System.String combinedFullSavePath = ProjectM.ServerRuntimeSettings.GetCombinedFullSavePath(local3) //(String saveName)

		System.String string = System.String.Concat("[Debug] Loading ServerGameSettings from: ", combinedFullSavePath) //(String str0, String str1)

		UnityEngine.Debug.Log(string) //(Object message)
		ProjectM.ServerGameSettings _Settings2 = this._Settings

		System.String string2 = System.IO.Path.Combine(combinedFullSavePath, "ServerGameSettings") //(String path1, String path2)
		ulong local29 = 0

		_Settings2.LoadFromFile(string2, local29) //(String filePath, Boolean logIfFileDoesntExist)

		INSN_1821216CF:

		System.Boolean boolean3 = base.HasSingleton<ProjectM.ServerRuntimeSettings>()

		if (boolean3 == False)
            goto INSN_182121821
        endif

		UnityEngine.Debug.Log("[Debug] ServerGameSettingsSystem - OnCreate - Loading ServerGameSettings via ServerRuntimeSettings settings!") //(Object message)

		ProjectM.ServerRuntimeSettings singleton = .GetSingleton<ProjectM.ServerRuntimeSettings>()
		  = singleton.

		System.String string3 = .ToString()

		System.String combinedFullSavePath2 = ProjectM.ServerRuntimeSettings.GetCombinedFullSavePath(string3) //(String saveName)

		System.String string4 = System.String.Concat("[Debug] Loading ServerGameSettings from: ", combinedFullSavePath2) //(String str0, String str1)

		UnityEngine.Debug.Log(string4) //(Object message)
		ProjectM.ServerGameSettings _Settings3 = this._Settings

		System.String string5 = System.IO.Path.Combine(combinedFullSavePath2, "ServerGameSettings") //(String path1, String path2)
		ulong local50 = 0

		_Settings3.LoadFromFile(string5, local50) //(String filePath, Boolean logIfFileDoesntExist)

		INSN_182121821:
		ulong local51 = 0

		System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		System.String string6 = System.IO.Path.Combine(streamingAssetsPath, "GameSettingPresets") //(String path1, String path2)
		ulong local55 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		System.String gameSettingsPreset = serverHostSettings.GameSettingsPreset

		System.Boolean boolean4 = System.IO.Directory.Exists(string6) //(String path)

		if (boolean4 == False)
            goto INSN_1821219E7
        endif

		System.Boolean isNullOrEmpty = ProjectM.EnumerableExtensions.IsNullOrEmpty<System.Char>(gameSettingsPreset) //(IEnumerable`1 source)

		if (isNullOrEmpty != False)
            goto INSN_1821219E7
        endif

		System.String string7 = gameSettingsPreset.ToLower()

		System.Boolean boolean5 = System.String.op_Inequality(string7, "default") //(String a, String b)

		if (boolean5 == False)
            goto INSN_1821219E7
        endif

		System.String string8 = gameSettingsPreset.ToLower()

		System.Boolean boolean6 = System.String.op_Inequality(string8, "none") //(String a, String b)

		if (boolean6 == False)
            goto INSN_1821219E7
        endif
		ulong local69 = 0

		ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		System.String gameSettingsPreset2 = serverHostSettings2.GameSettingsPreset

		System.String string9 = System.IO.Path.Combine(string6, gameSettingsPreset2) //(String path1, String path2)
		ProjectM.ServerGameSettings _Settings4 = this._Settings
		ProjectM.PlayerInteractionSettings playerInteractionSettings = _Settings4.PlayerInteractionSettings
		ProjectM.ServerGameSettings serverGameSettings2 = new ProjectM.ServerGameSettings()
		ulong local78 = 0

		serverGameSettings2..ctor(local78) //(Boolean loadDefault)
		this._Settings = serverGameSettings2
		ProjectM.ServerGameSettings _Settings5 = this._Settings
		ulong local81 = 0

		_Settings5.LoadFromFile(string9, local81) //(String filePath, Boolean logIfFileDoesntExist)
		ProjectM.ServerGameSettings _Settings6 = this._Settings
		_Settings6.PlayerInteractionSettings = playerInteractionSettings

		System.String string10 = System.String.Concat("Loading from Preset: ", string9) //(String str0, String str1)

		UnityEngine.Debug.Log(string10) //(Object message)

		INSN_1821219E7:
		ProjectM.ServerGameSettings _Settings7 = this._Settings

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int64 local89 = 1
		Unity.Entities.ComponentType[] local90 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ServerGameBalanceSettings>()
		local90[0] = componentType

		Unity.Entities.Entity entity = .CreateEntity(local90) //(ComponentType[] types)

		ProjectM.ServerGameBalanceSettings serverGameBalanceSettings = .ToStruct()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.SetComponentData<ProjectM.ServerGameBalanceSettings>()

		Unity.Entities.World world = base.World

		ProjectM.ServerBootstrapSystem existingSystem = world.GetExistingSystem<ProjectM.ServerBootstrapSystem>()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._ServerBalanceSettings = constant138
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		UnityEngine.Debug.LogWarning()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem
	System.Void OnUpdate()

		T singleton = .GetSingleton()

		System.Boolean isCastlePvPEnabled = .IsCastlePvPEnabled()
		System.Boolean _WasCastlePvPEnabled = this._WasCastlePvPEnabled

		if (isCastlePvPEnabled != False)
		    System.Int32 2 = 2

		    this.SendEventToAllUsers(2) //(ToggleType type)
		endif
        

		if (_WasCastlePvPEnabled == False)
            goto INSN_182121D1D
        endif

		if (isCastlePvPEnabled != False)
            goto INSN_182121D1D
        endif
		System.Int32 3 = 3

		this.SendEventToAllUsers(3) //(ToggleType type)

		INSN_182121D1D:

		System.Boolean isVampirePvPEnabled = .IsVampirePvPEnabled()
		System.Boolean _WasVampirePvPEnabled = this._WasVampirePvPEnabled

		if (isVampirePvPEnabled == False)
            goto INSN_182121D4A
        endif
		ulong local14 = 0

		this.SendEventToAllUsers(local14) //(ToggleType type)
		System.Boolean _WasVampirePvPEnabled2 = this._WasVampirePvPEnabled

		INSN_182121D4A:

		if (_WasVampirePvPEnabled2 == False)
            goto INSN_182121D62
        endif

		if (isVampirePvPEnabled != False)
            goto INSN_182121D62
        endif
		System.Int32 1 = 1

		this.SendEventToAllUsers(1) //(ToggleType type)

		INSN_182121D62:
		this._WasCastlePvPEnabled = isCastlePvPEnabled
		this._WasVampirePvPEnabled = isVampirePvPEnabled
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem
	System.Void SendEventToAllUsers(ProjectM.Network.PvPToggleEvent/ToggleType type)
		. = 18446744073709551614
		System.Int32 local2 = type.value__

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local7 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SendEventToAllUsers_LambdaJob0_entityQuery = this.<>SendEventToAllUsers_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>SendEventToAllUsers_LambdaJob0_profilerMarker = this.<>SendEventToAllUsers_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>SendEventToAllUsers_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local7) //(IntPtr markerPtr)

		if (constant6 == 0)

		    .WriteToDisplayClass()
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 constant28 = 1
		this.<>SendEventToAllUsers_LambdaJob0_entityQuery = constant27

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SendEventToAllUsers_LambdaJob0", {'constant28' (constant value of type System.UInt16)}, local8, local9) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SendEventToAllUsers_LambdaJob0_profilerMarker = intPtr
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerRuntimeSettings>()
		local11[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerRuntimeSettings_6 = constant39
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerGameSettingsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSendEventToAllUsers_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.User>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


