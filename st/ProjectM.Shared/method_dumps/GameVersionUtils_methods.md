Type: GameVersionUtils


	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static ProjectM.PersistenceVersion GetOrLoadPersistenceVersion()
		ulong local0 = 0

		System.Boolean isEditor = UnityEngine.Application.isEditor

		if (isEditor != False)
		    ulong local2 = 0

		    GameVersionUtils.TryInitializePersistenceVersion()
		endif
        
		System.Int64 local3 = 0xFFFFFFFF
		 += 8

		System.Int32 valueOrDefault = .GetValueOrDefault(local3) //(T defaultValue)
		return valueOrDefault



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static GameVersionData GetVersionData()
		ulong local0 = 0

		System.Boolean isEditor = UnityEngine.Application.isEditor

		if (isEditor != False)
		    ulong local2 = 0

		    GameVersionUtils.GenerateData()
		    GameVersionData _GameVersionData = GameVersionUtils._GameVersionData
		    ulong local4 = 0
		    _GameVersionData.Major = local4
		    GameVersionData _GameVersionData2 = GameVersionUtils._GameVersionData
		    _GameVersionData2.Minor = 5
		    GameVersionData _GameVersionData3 = GameVersionUtils._GameVersionData
		    System.Int32 major = _GameVersionData3.Major
		    GameVersionData _GameVersionData4 = GameVersionUtils._GameVersionData
		    System.Int32 minor = _GameVersionData4.Minor
		    GameVersionData _GameVersionData5 = GameVersionUtils._GameVersionData
		    System.Int32 revision = _GameVersionData5.Revision

		    System.String string = System.String.Format("{0}.{1}.{2}", major, major, major) //(String format, Object arg0, Object arg1, Object arg2)
		    _GameVersionData3.VersionString = string
		    GameVersionData _GameVersionData6 = GameVersionUtils._GameVersionData
		    System.String[] local14 = new System.String[5]

		    if ("v" != 0)

		        if ("v" == 0)
                    goto INSN_184B2620C
                endif
		    endif
            
		    local14[0] = "v"
		    GameVersionData _GameVersionData7 = GameVersionUtils._GameVersionData
		    System.String versionString = _GameVersionData7.VersionString

		    if (versionString == 0)
                goto INSN_184B25AA3
            endif

		    if (GameVersionUtils == 0)
                goto INSN_184B2622C
            endif

		    INSN_184B25AA3:
		    local14[1] = versionString

		    if (" (" == 0)
                goto INSN_184B25AE7
            endif

		    if (" (" == 0)
                goto INSN_184B2624C
            endif

		    INSN_184B25AE7:
		    local14[2] = " ("
		    GameVersionData _GameVersionData8 = GameVersionUtils._GameVersionData
		    System.String date = _GameVersionData8.Date

		    if (date == 0)
                goto INSN_184B25B3B
            endif

		    if (GameVersionUtils == 0)
                goto INSN_184B2626C
            endif

		    INSN_184B25B3B:
		    local14[3] = date

		    if (")" == 0)
                goto INSN_184B25B7F
            endif

		    if (")" == 0)
                goto INSN_184B2628C
            endif

		    INSN_184B25B7F:
		    local14[4] = ")"

		    System.String string2 = System.String.Concat(local14) //(String[] values)
		    _GameVersionData6.SmallVersionString = string2
		    GameVersionData _GameVersionData9 = GameVersionUtils._GameVersionData
		    System.String[] local22 = new System.String[6]
		    GameVersionData _GameVersionData10 = GameVersionUtils._GameVersionData
		    System.String name = _GameVersionData10.Name

		    if (name == 0)
                goto INSN_184B25C23
            endif

		    if (local22 == 0)
                goto INSN_184B262AC
            endif

		    INSN_184B25C23:
		    local22[0] = name

		    if (" v" == 0)
                goto INSN_184B25C67
            endif

		    if (" v" == 0)
                goto INSN_184B262CC
            endif

		    INSN_184B25C67:
		    local22[1] = " v"
		    GameVersionData _GameVersionData11 = GameVersionUtils._GameVersionData
		    System.String versionString2 = _GameVersionData11.VersionString

		    if (versionString2 == 0)
                goto INSN_184B25CBB
            endif

		    if (GameVersionUtils == 0)
                goto INSN_184B262EC
            endif

		    INSN_184B25CBB:
		    local22[2] = versionString2

		    if (" (" == 0)
                goto INSN_184B25CFF
            endif

		    if (" (" == 0)
                goto INSN_184B2630C
            endif

		    INSN_184B25CFF:
		    local22[3] = " ("
		    GameVersionData _GameVersionData12 = GameVersionUtils._GameVersionData
		    System.String date2 = _GameVersionData12.Date

		    if (date2 == 0)
                goto INSN_184B25D53
            endif

		    if (GameVersionUtils == 0)
                goto INSN_184B2632C
            endif

		    INSN_184B25D53:
		    local22[4] = date2

		    if (")" == 0)
                goto INSN_184B25D97
            endif

		    if (")" == 0)
                goto INSN_184B2634C
            endif

		    INSN_184B25D97:
		    local22[5] = ")"

		    System.String string3 = System.String.Concat(local22) //(String[] values)
		    _GameVersionData9.MidVersionString = string3
		    GameVersionData _GameVersionData13 = GameVersionUtils._GameVersionData
		    System.String[] local32 = new System.String[8]
		    GameVersionData _GameVersionData14 = GameVersionUtils._GameVersionData
		    System.String name2 = _GameVersionData14.Name

		    if (name2 == 0)
                goto INSN_184B25E3B
            endif

		    if (local32 == 0)
                goto INSN_184B2636C
            endif

		    INSN_184B25E3B:
		    local32[0] = name2

		    if (" v" == 0)
                goto INSN_184B25E7F
            endif

		    if (" v" == 0)
                goto INSN_184B2638C
            endif

		    INSN_184B25E7F:
		    local32[1] = " v"
		    GameVersionData _GameVersionData15 = GameVersionUtils._GameVersionData
		    System.String versionString3 = _GameVersionData15.VersionString

		    if (versionString3 == 0)
                goto INSN_184B25ED3
            endif

		    if (GameVersionUtils == 0)
                goto INSN_184B263AC
            endif

		    INSN_184B25ED3:
		    local32[2] = versionString3

		    if (" (" == 0)
                goto INSN_184B25F17
            endif

		    if (" (" == 0)
                goto INSN_184B263CC
            endif

		    INSN_184B25F17:
		    local32[3] = " ("
		    GameVersionData _GameVersionData16 = GameVersionUtils._GameVersionData
		    System.String date3 = _GameVersionData16.Date

		    if (date3 == 0)
                goto INSN_184B25F6B
            endif

		    if (GameVersionUtils == 0)
                goto INSN_184B263EC
            endif

		    INSN_184B25F6B:
		    local32[4] = date3

		    if (") (" == 0)
                goto INSN_184B25FAF
            endif

		    if (") (" == 0)
                goto INSN_184B2640C
            endif

		    INSN_184B25FAF:
		    local32[5] = ") ("
		    ulong local39 = 0

		    System.String buildMode = GameVersionUtils.GetBuildMode()

		    if (buildMode == 0)
                goto INSN_184B25FEF
            endif

		    if (buildMode == 0)
                goto INSN_184B2642C
            endif

		    INSN_184B25FEF:
		    local32[6] = buildMode

		    if (")" == 0)
                goto INSN_184B26033
            endif

		    if (")" == 0)
                goto INSN_184B2644C
            endif

		    INSN_184B26033:
		    local32[7] = ")"

		    System.String string4 = System.String.Concat(local32) //(String[] values)
		    _GameVersionData13.FullVersionString = string4
		    ulong local43 = 0

		    System.String string5 = System.String.Format("v{0}.{1}.{2}", local44, local45, local47) //(String format, Object arg0, Object arg1, Object arg2)
		    GameVersionData gameVersionData = new GameVersionData()
		    ulong local50 = 0

		    gameVersionData.FieldGetter(local50, local45, local47) //(String typeName, String fieldName, Object& val)
		    ulong local51 = 0
		    gameVersionData.HasData = local43

		    System.String productName = UnityEngine.Application.productName
		    gameVersionData.Name = productName
		    gameVersionData.Major = local43
		    gameVersionData.Revision = 18446744073709551615
		    ulong local53 = 0

		    System.String dateStringUTC = GameVersionUtils.GetDateStringUTC()
		    gameVersionData.Date = dateStringUTC
		    gameVersionData.VersionString = string5

		    System.String string6 = System.String.Concat(string5, " (NO VERSION DATA)") //(String str0, String str1)
		    gameVersionData.MidVersionString = string6

		    System.String string7 = System.String.Concat(string5, " (NO VERSION DATA)") //(String str0, String str1)
		    gameVersionData.FullVersionString = string7
		    GameVersionUtils._GameVersionData = gameVersionData
		endif
        
		GameVersionData _GameVersionData17 = GameVersionUtils._GameVersionData
		return _GameVersionData17
		throw new System.NullReferenceException()

		INSN_184B2620C:

		INSN_184B2622C:

		INSN_184B2624C:

		INSN_184B2626C:

		INSN_184B2628C:

		INSN_184B262AC:

		INSN_184B262CC:

		INSN_184B262EC:

		INSN_184B2630C:

		INSN_184B2632C:

		INSN_184B2634C:

		INSN_184B2636C:

		INSN_184B2638C:

		INSN_184B263AC:

		INSN_184B263CC:

		INSN_184B263EC:

		INSN_184B2640C:

		INSN_184B2642C:

		INSN_184B2644C:



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.Void TryInitializePersistenceVersion()
		ulong local0 = 0
		System.Nullable`1<System.Int32> _PersistenceVersion = GameVersionUtils._PersistenceVersion

		GameVersionData versionData = GameVersionUtils.GetVersionData()
		System.Int32 revision = versionData.Revision
		ulong local4 = 0

		..ctor(revision) //(T value)
		GameVersionUtils._PersistenceVersion = local4
		ulong local5 = 0

		ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings
		System.Int32 persistenceVersionOverride = serverHostSettings.PersistenceVersionOverride

		if (persistenceVersionOverride > 0)

		    ..ctor(persistenceVersionOverride) //(T value)
		    GameVersionUtils._PersistenceVersion = local4
		    System.Nullable`1<System.Int32> _PersistenceVersion2 = GameVersionUtils._PersistenceVersion
		    System.Boolean local9 = _PersistenceVersion == _PersistenceVersion2
		    System.Boolean local10 = _PersistenceVersion == _PersistenceVersion2

		    if (local10 == local9)
		         += 8

		        System.Int32 value = .Value

		        System.String string = System.String.Format("PersistenceVersionOverride value found from {0}: {1}", "ServerHostSettings", value) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.Log(string) //(Object message)
		    endif
            
		    ulong local15 = 0

		    ProjectM.VersionDataSettings versionData2 = ProjectM.SettingsManager.VersionData
		    System.Int32 persistenceVersion = versionData2.PersistenceVersion

		    if (persistenceVersion <= 0)
                goto INSN_184B2693A
            endif

		    ..ctor(persistenceVersion) //(T value)
		    GameVersionUtils._PersistenceVersion = local4
		    System.Nullable`1<System.Int32> _PersistenceVersion3 = GameVersionUtils._PersistenceVersion
		    System.Boolean local19 = _PersistenceVersion == _PersistenceVersion3
		    System.Boolean local20 = _PersistenceVersion == _PersistenceVersion3

		    if (local20 != local19)
                goto INSN_184B26941
            endif
		     += 8

		    System.Int32 value2 = .Value

		    System.String string2 = System.String.Format("PersistenceVersionOverride value found from {0}: {1}", "VersionDataSettings", value2) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string2) //(Object message)

		    INSN_184B2693A:

		    INSN_184B26941:
		    System.Nullable`1<System.Int32> _PersistenceVersion4 = GameVersionUtils._PersistenceVersion
		    System.Boolean local26 = _PersistenceVersion == _PersistenceVersion4
		    System.Boolean local27 = _PersistenceVersion == _PersistenceVersion4

		    if (local27 != local26)
                goto INSN_184B26A1D
            endif
		     += 8

		    System.Int32 value3 = .Value

		    System.String string3 = System.String.Format("Persistence Version initialized as: {0}", value3) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string3) //(Object message)

		    INSN_184B26A1D:
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static GameVersion GetGameVersion()
		ulong local0 = 0

		GameVersionData versionData = GameVersionUtils.GetVersionData()
		System.Int32 major = versionData.Major
		System.Int32 minor = versionData.Minor
		System.Int32 revision = versionData.Revision
		il2cppMethodInfo. = revision
		return il2cppMethodInfo
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.Int32 GetNetworkVersion()
		ulong local0 = 0

		GameVersionData versionData = GameVersionUtils.GetVersionData()
		ulong local3 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)
		    ulong local5 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient = clientSettings.GameClient

		    if (gameClient.NetworkVersionOverride <= 0)
                goto INSN_184B2563F
            endif
		    ulong local8 = 0

		    ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		    ProjectM.GameClientSettings gameClient2 = clientSettings2.GameClient
		else
		    ulong local12 = 0

		    ProjectM.ServerHostSettings serverHostSettings = ProjectM.SettingsManager.ServerHostSettings

		    if (serverHostSettings.NetworkVersionOverride > 0)
		        ulong local14 = 0

		        ProjectM.ServerHostSettings serverHostSettings2 = ProjectM.SettingsManager.ServerHostSettings
		    endif
            
		    ulong local17 = 0

		    ProjectM.VersionDataSettings versionData2 = ProjectM.SettingsManager.VersionData

		    if (versionData2.NetworkVersion <= 0)
                goto INSN_184B25660
            endif
		    ulong local19 = 0

		    ProjectM.VersionDataSettings versionData3 = ProjectM.SettingsManager.VersionData
		    System.Int32 networkVersion = versionData3.NetworkVersion

		    INSN_184B25660:
		    return networkVersion
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.String GetDateStringUTC()
		ulong local1 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		System.String string = .ToString("yyyy-MM-dd HH:mm") //(String format)

		System.String string2 = System.String.Concat(string, " UTC") //(String str0, String str1)
		return string2



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.String GetDateStringUTCShort()
		ulong local1 = 0

		System.DateTime utcNow = System.DateTime.UtcNow

		System.String string = .ToString("yyMMdd HH:mm") //(String format)
		return string



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.String GetBuildMode()
		ulong local0 = 0

		System.Boolean isDebugBuild = UnityEngine.Debug.isDebugBuild
		string local2 = isDebugBuild == False ? "Release" : "Debug"
		return local2



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.Boolean get_IsEditor()
		ulong local0 = 0

		System.Boolean isEditor = UnityEngine.Application.isEditor
		return isEditor



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.Void GenerateData()
		GameVersionData gameVersionData = new GameVersionData()

		gameVersionData..ctor()
		gameVersionData.HasData = True
		gameVersionData.Name = "VRisingServer"
		ulong local2 = 0
		gameVersionData.Revision = 41258
		gameVersionData.Major = local2
		ulong local3 = 0

		System.String date = GameVersionUtils.GetDate()
		gameVersionData.Date = date
		gameVersionData.VersionString = "0.0.41258"
		ulong local5 = 0

		System.String date2 = GameVersionUtils.GetDate()

		System.String string = System.String.Concat("v0.0.41258 (", date2, ")") //(String str0, String str1, String str2)
		gameVersionData.SmallVersionString = string
		ulong local9 = 0

		System.String date3 = GameVersionUtils.GetDate()

		System.String string2 = System.String.Concat("VRisingServer v0.0.41258 (", date3, ")") //(String str0, String str1, String str2)
		gameVersionData.MidVersionString = string2
		System.String[] local13 = new System.String[7]

		if ("VRisingServer v0.0.41258 (" != 0)

		    if ("VRisingServer v0.0.41258 (" == 0)
                goto INSN_184B25066
            endif
		endif
        
		local13[0] = "VRisingServer v0.0.41258 ("
		ulong local14 = 0

		System.String date4 = GameVersionUtils.GetDate()

		if (date4 == 0)
            goto INSN_184B24E5A
        endif

		if (date4 == 0)
            goto INSN_184B25086
        endif

		INSN_184B24E5A:
		local13[1] = date4

		if (") (" == 0)
            goto INSN_184B24E9E
        endif

		if (") (" == 0)
            goto INSN_184B250A6
        endif

		INSN_184B24E9E:
		local13[2] = ") ("
		ulong local16 = 0

		[instruction error - managed method being called is null]
		string date4 = "Editor" != 0 ? "Editor" : "Build"

		if (date4 == 0)
            goto INSN_184B24F3E
        endif

		if ("Editor" == 0)
            goto INSN_184B250C6
        endif

		INSN_184B24F3E:
		local13[3] = date4

		if (") (" == 0)
            goto INSN_184B24F82
        endif

		if (") (" == 0)
            goto INSN_184B250E6
        endif

		INSN_184B24F82:
		local13[4] = ") ("
		ulong local17 = 0

		System.String buildMode = GameVersionUtils.GetBuildMode()

		if (buildMode == 0)
            goto INSN_184B24FC2
        endif

		if (buildMode == 0)
            goto INSN_184B25106
        endif

		INSN_184B24FC2:
		local13[5] = buildMode

		if (") (m)" == 0)
            goto INSN_184B25006
        endif

		if (") (m)" == 0)
            goto INSN_184B25126
        endif

		INSN_184B25006:
		local13[6] = ") (m)"

		System.String string3 = System.String.Concat(local13) //(String[] values)
		gameVersionData.FullVersionString = string3
		GameVersionUtils._GameVersionData = gameVersionData
		throw new System.NullReferenceException()

		INSN_184B25066:

		INSN_184B25086:

		INSN_184B250A6:

		INSN_184B250C6:

		INSN_184B250E6:

		INSN_184B25106:

		INSN_184B25126:



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.Boolean IsDedicatedServer(System.Boolean forceReloadEditorSettings)
		System.Boolean local1 = "{il2cpp field on {'constant19' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x10}" == 1
		return local1



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.Boolean IsDedicatedClient(System.Boolean forceReloadEditorSettings)
		System.Boolean local1 = "{il2cpp field on {'constant19' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x10}" == 2
		return local1



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static ProjectM.ApplicationType GetApplicationType(System.Boolean forceReloadEditorSettings)
		ProjectM.ApplicationType _ApplicationType = GameVersionUtils._ApplicationType
		return _ApplicationType



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static ProjectM.ApplicationType ApplicationConversionTargetToApplicationType(ProjectM.ApplicationConversionTarget applicationConversionTarget)

		if (applicationConversionTarget != 0)

		    if (applicationConversionTarget != 0)

		        if (applicationConversionTarget != 0)

		            if (applicationConversionTarget != 0)

		                if (applicationConversionTarget == 1)
		                else
		                    System.Int64 local1 = 2
		                    return local1
		                endif
                        
		                System.Int64 local2 = 1
		                return local2
		            endif
                    
		            System.Int64 local3 = 3
		            return local3
		        endif
                
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        System.NotImplementedException notImplementedException = new System.NotImplementedException()

		        notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.String GetDate()
		ulong local0 = 0

		System.Boolean isEditor = UnityEngine.Application.isEditor

		if (isEditor != False)
		    ulong local2 = 0

		    System.String dateStringUTC = GameVersionUtils.GetDateStringUTC()
		    return dateStringUTC
		endif
        
		return "2022-05-19 12:26 UTC"



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.String GetMeta()
		ulong local0 = 0

		System.Boolean isEditor = UnityEngine.Application.isEditor
		string local2 = isEditor != False ? "Editor" : "Build"
		return local2



	Generated Pseudocode:

	Declaring Type: GameVersionUtils
	static System.Void .cctor()
		ulong local1 = 0
		GameVersionUtils._PersistenceVersion = local1
		. = 1
		return


