Type: EOSPlatform


	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	Epic.OnlineServices.ProductUserId get_LocalProductUserId()
		Epic.OnlineServices.ProductUserId _LocalProductUserId = this._LocalProductUserId
		return _LocalProductUserId



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void .ctor(System.Action`1<System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError>> getSteamEncryptedAppTicketAction)

		base..ctor()
		this._GetEncryptedAppTicket = getSteamEncryptedAppTicketAction



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void Update()
		Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface = this._ClientPlatformInterface
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Handle.op_Inequality(_ClientPlatformInterface, local3) //(Handle lhs, Handle rhs)

		if (boolean != False)
		    Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface2 = this._ClientPlatformInterface

		    _ClientPlatformInterface2.Tick()
		endif
        
		Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface = this._ServerPlatformInterface
		ulong local10 = 0

		System.Boolean boolean2 = Epic.OnlineServices.Handle.op_Inequality(_ServerPlatformInterface, local10) //(Handle lhs, Handle rhs)

		if (boolean2 == False)
            goto INSN_184A2F598
        endif
		ulong local12 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble

		if (this._SessionReadyForNextUpdate == False)
            goto INSN_184A2F588
        endif

		if (this._SessionReadyForNextUpdate <= False)
            goto INSN_184A2F588
        endif
		Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface2 = this._ServerPlatformInterface

		Epic.OnlineServices.Sessions.SessionsInterface sessionsInterface = _ServerPlatformInterface2.GetSessionsInterface()
		Epic.OnlineServices.Sessions.UpdateSessionModificationOptions updateSessionModificationOptions = new Epic.OnlineServices.Sessions.UpdateSessionModificationOptions()

		updateSessionModificationOptions..ctor()
		updateSessionModificationOptions.<SessionName>k__BackingField = "DedicatedServerGame"

		Epic.OnlineServices.Result result = sessionsInterface.UpdateSessionModification()

		if (result != 0)
            goto INSN_184A2F588
        endif

		Epic.OnlineServices.Sessions.SessionModificationAddAttributeOptions sessionModificationAddAttributeOptions = ProjectM.Auth.EOSUtils.CreateCustomAttribute()

		Epic.OnlineServices.Result result2 = local4.AddAttribute(sessionModificationAddAttributeOptions) //(SessionModificationAddAttributeOptions options)
		Epic.OnlineServices.Sessions.UpdateSessionOptions updateSessionOptions = new Epic.OnlineServices.Sessions.UpdateSessionOptions()

		updateSessionOptions..ctor()
		updateSessionOptions.<SessionModificationHandle>k__BackingField = local4
		Epic.OnlineServices.Sessions.OnUpdateSessionCallback onUpdateSessionCallback = new Epic.OnlineServices.Sessions.OnUpdateSessionCallback()

		onUpdateSessionCallback..ctor(this, {'<Update>b__10_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local30 = 0

		sessionsInterface.UpdateSession(updateSessionOptions, local30, onUpdateSessionCallback) //(UpdateSessionOptions options, Object clientData, OnUpdateSessionCallback completionDelegate)

		INSN_184A2F588:
		Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface3 = this._ServerPlatformInterface

		_ServerPlatformInterface3.Tick()

		INSN_184A2F598:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void SetNextSessionUpdate(System.Double time)
		this._SessionReadyForNextUpdate = True
		ulong local2 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void Destroy()
		Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface = this._ClientPlatformInterface
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Handle.op_Inequality(_ClientPlatformInterface, local3) //(Handle lhs, Handle rhs)

		if (boolean != False)
		    Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface2 = this._ClientPlatformInterface

		    _ClientPlatformInterface2.Release()
		    this._ClientPlatformInterface = 0
		endif
        
		Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface = this._ServerPlatformInterface
		ulong local10 = 0

		System.Boolean boolean2 = Epic.OnlineServices.Handle.op_Inequality(_ServerPlatformInterface, local10) //(Handle lhs, Handle rhs)

		if (boolean2 == False)
            goto INSN_184A2E7A7
        endif
		Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface2 = this._ServerPlatformInterface

		Epic.OnlineServices.Sessions.SessionsInterface sessionsInterface = _ServerPlatformInterface2.GetSessionsInterface()
		Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface3 = this._ServerPlatformInterface

		_ServerPlatformInterface3.Release()
		this._ServerPlatformInterface = 0

		INSN_184A2E7A7:

		if (this._latformInterfaceInitialized == False)
            goto INSN_184A2E7B4
        endif
		ulong local18 = 0

		Epic.OnlineServices.Result result = Epic.OnlineServices.Platform.PlatformInterface.Shutdown()

		INSN_184A2E7B4:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Boolean TryInitPlatform()

		if (this._latformInterfaceInitialized == False)
		    Epic.OnlineServices.Platform.InitializeOptions initializeOptions = new Epic.OnlineServices.Platform.InitializeOptions()

		    initializeOptions..ctor()
		    initializeOptions.<ProductName>k__BackingField = "V Rising"

		    GameVersion gameVersion = GameVersionUtils.GetGameVersion()
		    System.Int32 revision = gameVersion.Revision

		    System.String string = System.String.Format("{0}", revision) //(String format, Object arg0)
		    initializeOptions.<ProductVersion>k__BackingField = string

		    Epic.OnlineServices.Result result = Epic.OnlineServices.Platform.PlatformInterface.Initialize(initializeOptions) //(InitializeOptions options)
		    System.Int64 local11 = 0x7FFFFFFF
		    System.Boolean local12 = result == 0
		    this._latformInterfaceInitialized = local12

		    Epic.OnlineServices.Result result2 = Epic.OnlineServices.Logging.LoggingInterface.SetLogLevel()
		    System.Int32 1 = 1

		    Epic.OnlineServices.Result result3 = Epic.OnlineServices.Logging.LoggingInterface.SetLogLevel()
		    Epic.OnlineServices.Logging.LogMessageFunc <>9__13_0 = ProjectM.Auth.EOSPlatform/<>c.<>9__13_0

		    if (<>9__13_0 == 0)
		        ProjectM.Auth.EOSPlatform/<>c <>c = ProjectM.Auth.EOSPlatform/<>c.<>9
		        Epic.OnlineServices.Logging.LogMessageFunc logMessageFunc = new Epic.OnlineServices.Logging.LogMessageFunc()

		        logMessageFunc..ctor(<>c, {'<TryInitPlatform>b__13_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.Auth.EOSPlatform/<>c.<>9 = logMessageFunc
		    endif
            

		    Epic.OnlineServices.Result result4 = Epic.OnlineServices.Logging.LoggingInterface.SetCallback(<>9__13_0) //(LogMessageFunc callback)
		    System.Boolean _latformInterfaceInitialized = this._latformInterfaceInitialized
		    return _latformInterfaceInitialized
		endif
        
		System.Int64 local25 = 1
		return local25
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Boolean TryInitServer()

		System.Boolean boolean = this.TryInitPlatform()

		if (boolean != False)
		    Epic.OnlineServices.Platform.Options options = new Epic.OnlineServices.Platform.Options()

		    options..ctor()
		    options.<IsServer>k__BackingField = True
		    options.<ProductId>k__BackingField = "8c080bf03b404418a295102823d7b8dc"
		    options.<SandboxId>k__BackingField = "ab64e07a0fcb4322a1f415c4c3066894"
		    options.<DeploymentId>k__BackingField = "2777d70dd0b44cb3a627f2f49257481b"
		    Epic.OnlineServices.Platform.ClientCredentials clientCredentials = new Epic.OnlineServices.Platform.ClientCredentials()

		    clientCredentials..ctor()
		    clientCredentials.<ClientId>k__BackingField = "xyza78916S8y4KZTHq2emYcgysf3MfXH"
		    clientCredentials.<ClientSecret>k__BackingField = "KMSlqQaMWWFDd1KZaFh4oGwGiGPrK7X46ScZhnTF3ns"
		    options.<ClientCredentials>k__BackingField = clientCredentials
		    options.<Flags>k__BackingField = 2

		    Epic.OnlineServices.Platform.PlatformInterface platformInterface = Epic.OnlineServices.Platform.PlatformInterface.Create(options) //(Options options)
		    this._ServerPlatformInterface = platformInterface
		    Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface = this._ServerPlatformInterface
		    ulong local11 = 0

		    System.Boolean boolean2 = Epic.OnlineServices.Handle.op_Equality(_ServerPlatformInterface, local11) //(Handle lhs, Handle rhs)

		    if (boolean2 == False)
		        Epic.OnlineServices.Platform.PlatformInterface _ServerPlatformInterface2 = this._ServerPlatformInterface
		        System.Action`1<System.Double> action = new System.Action`1<System.Double>()

		        action..ctor(this, {'SetNextSessionUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        ProjectM.Auth.EOSUtils.CreateSession(_ServerPlatformInterface2, "DedicatedServerGame", action) //(PlatformInterface platformInterface, String sessionName, Action`1 setNextSessionUpdate)
		        return True
		    endif
            

		    UnityEngine.Debug.LogWarning(" -- EOS - PlatformInterface Create Failed!") //(Object message)
		    ulong local17 = 0
		    return local17
		endif
        
		ulong local18 = 0
		return local18
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Boolean TryInitClient(ProjectM.Auth.PlatformInitState& initState)

		System.Boolean boolean = this.TryInitPlatform()

		if (boolean != False)
		    Epic.OnlineServices.Platform.Options options = new Epic.OnlineServices.Platform.Options()

		    options..ctor()
		    options.<IsServer>k__BackingField = False
		    options.<ProductId>k__BackingField = "8c080bf03b404418a295102823d7b8dc"
		    options.<SandboxId>k__BackingField = "ab64e07a0fcb4322a1f415c4c3066894"
		    options.<DeploymentId>k__BackingField = "2777d70dd0b44cb3a627f2f49257481b"
		    Epic.OnlineServices.Platform.ClientCredentials clientCredentials = new Epic.OnlineServices.Platform.ClientCredentials()

		    clientCredentials..ctor()
		    clientCredentials.<ClientId>k__BackingField = "xyza7891vaE7l9PHlLH6Act7H117hrJ5"
		    clientCredentials.<ClientSecret>k__BackingField = "BLinHVxMoiIUsSeLR1bspn6eKnRbo+JjF1vRI7kBCic"
		    options.<ClientCredentials>k__BackingField = clientCredentials

		    Epic.OnlineServices.Platform.PlatformInterface platformInterface = Epic.OnlineServices.Platform.PlatformInterface.Create(options) //(Options options)
		    this._ClientPlatformInterface = platformInterface
		    Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface = this._ClientPlatformInterface
		    ulong local12 = 0

		    System.Boolean boolean2 = Epic.OnlineServices.Handle.op_Equality(_ClientPlatformInterface, local12) //(Handle lhs, Handle rhs)

		    if (boolean2 == False)
		        System.Action`1<System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError>> _GetEncryptedAppTicket = this._GetEncryptedAppTicket
		        System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError> action = new System.Action`2<System.Byte[],ProjectM.Auth.SteamPlatformSystem/PlatformError>()

		        action..ctor(this, {'<TryInitClient>b__15_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        _GetEncryptedAppTicket.Invoke(action) //(T obj)
		    else
		        ulong local16 = 0
		    endif
            
		    return local16
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void Connect_Login(System.Byte[] ticket)
		Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface = this._ClientPlatformInterface

		Epic.OnlineServices.Connect.ConnectInterface connectInterface = _ClientPlatformInterface.GetConnectInterface()
		Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface2 = this._ClientPlatformInterface

		Epic.OnlineServices.Auth.AuthInterface authInterface = _ClientPlatformInterface2.GetAuthInterface()

		System.String string = Epic.OnlineServices.Common.ToString(ticket) //(Byte[] byteArray)

		System.String string2 = System.BitConverter.ToString(ticket) //(Byte[] value)

		System.String string3 = string2.Replace("-", "") //(String oldValue, String newValue)

		System.String string4 = System.Convert.ToBase64String(ticket) //(Byte[] inArray)
		System.String[] local16 = new System.String[6]

		if (" -- STEAM - EncryptedAppTicket:
        " != 0)

		    if (local16 == 0)
                goto INSN_184A2E65C
            endif
		endif
        
		local16[0] = " -- STEAM - EncryptedAppTicket:
        "

		if (string == 0)
            goto INSN_184A2E444
        endif

		if (local16 == 0)
            goto INSN_184A2E67C
        endif

		INSN_184A2E444:
		local16[1] = string

		if ("
        " == 0)
            goto INSN_184A2E488
        endif

		if ("
        " == 0)
            goto INSN_184A2E69C
        endif

		INSN_184A2E488:
		local16[2] = "
        "

		if (string3 == 0)
            goto INSN_184A2E4BE
        endif

		if ("
        " == 0)
            goto INSN_184A2E6BC
        endif

		INSN_184A2E4BE:
		local16[3] = string3

		if ("
        " == 0)
            goto INSN_184A2E502
        endif

		if ("
        " == 0)
            goto INSN_184A2E6DC
        endif

		INSN_184A2E502:
		local16[4] = "
        "

		if (string4 == 0)
            goto INSN_184A2E538
        endif

		if ("
        " == 0)
            goto INSN_184A2E6FC
        endif

		INSN_184A2E538:
		local16[5] = string4

		System.String string5 = System.String.Concat(local16) //(String[] values)

		UnityEngine.Debug.Log(string5) //(Object message)
		Epic.OnlineServices.Connect.LoginOptions loginOptions = new Epic.OnlineServices.Connect.LoginOptions()

		loginOptions..ctor()
		Epic.OnlineServices.Connect.Credentials credentials = new Epic.OnlineServices.Connect.Credentials()

		credentials..ctor()
		credentials.<Token>k__BackingField = string
		credentials.<Type>k__BackingField = 1
		loginOptions.<Credentials>k__BackingField = credentials
		ulong local24 = 0
		loginOptions.<UserLoginInfo>k__BackingField = local24
		Epic.OnlineServices.Connect.OnLoginCallback onLoginCallback = new Epic.OnlineServices.Connect.OnLoginCallback()

		onLoginCallback..ctor(this, {'OnConnectLogin' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		connectInterface.Login(loginOptions, connectInterface, onLoginCallback) //(LoginOptions options, Object clientData, OnLoginCallback completionDelegate)
		return
		throw new System.NullReferenceException()

		INSN_184A2E65C:

		INSN_184A2E67C:

		INSN_184A2E69C:

		INSN_184A2E6BC:

		INSN_184A2E6DC:

		INSN_184A2E6FC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void Auth_Login(System.Byte[] ticket)
		Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface = this._ClientPlatformInterface

		Epic.OnlineServices.Auth.AuthInterface authInterface = _ClientPlatformInterface.GetAuthInterface()

		System.String string = Epic.OnlineServices.Common.ToString(ticket) //(Byte[] byteArray)
		Epic.OnlineServices.Auth.Credentials credentials = new Epic.OnlineServices.Auth.Credentials()

		credentials..ctor()
		credentials.<Token>k__BackingField = string
		credentials.<Type>k__BackingField = 7
		credentials.<ExternalType>k__BackingField = 1
		Epic.OnlineServices.Auth.Credentials credentials2 = new Epic.OnlineServices.Auth.Credentials()

		credentials2..ctor()
		credentials2.<Type>k__BackingField = 6
		Epic.OnlineServices.Auth.LoginOptions loginOptions = new Epic.OnlineServices.Auth.LoginOptions()

		loginOptions..ctor()
		loginOptions.<Credentials>k__BackingField = credentials2
		loginOptions.<ScopeFlags>k__BackingField = 7
		Epic.OnlineServices.Auth.OnLoginCallback <>9__17_0 = ProjectM.Auth.EOSPlatform/<>c.<>9__17_0

		if (<>9__17_0 == 0)
		    ProjectM.Auth.EOSPlatform/<>c <>c = ProjectM.Auth.EOSPlatform/<>c.<>9
		    Epic.OnlineServices.Auth.OnLoginCallback onLoginCallback = new Epic.OnlineServices.Auth.OnLoginCallback()

		    onLoginCallback..ctor(<>c, {'<Auth_Login>b__17_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    ProjectM.Auth.EOSPlatform/<>c.<>9 = onLoginCallback
		endif
        
		ulong local18 = 0

		authInterface.Login(loginOptions, local18, <>9__17_0) //(LoginOptions options, Object clientData, OnLoginCallback completionDelegate)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void OnConnectLogin(Epic.OnlineServices.Connect.LoginCallbackInfo loginData)
		Epic.OnlineServices.Result ResultCode = loginData.<ResultCode>k__BackingField

		System.String string = System.String.Format(" -- EOS - {0} result: {1}", "OnLoginCallback", ResultCode) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		Epic.OnlineServices.Result ResultCode2 = loginData.<ResultCode>k__BackingField

		if (ResultCode2 != 0)

		    if (ResultCode2 != 3)

		        System.String string2 = System.String.Format(" -- EOS - LOGIN VIA STEAM IDENTITY PROVIDER FAILED ({0})!", ResultCode2) //(String format, Object arg0)

		        UnityEngine.Debug.LogWarning(string2) //(Object message)
		        return
		    endif
            
		    Epic.OnlineServices.Connect.CreateUserOptions createUserOptions = new Epic.OnlineServices.Connect.CreateUserOptions()

		    createUserOptions..ctor()
		    Epic.OnlineServices.ContinuanceToken ContinuanceToken = loginData.<ContinuanceToken>k__BackingField
		    createUserOptions.<ContinuanceToken>k__BackingField = ContinuanceToken
		    Epic.OnlineServices.Platform.PlatformInterface _ClientPlatformInterface = this._ClientPlatformInterface

		    Epic.OnlineServices.Connect.ConnectInterface connectInterface = _ClientPlatformInterface.GetConnectInterface()
		    Epic.OnlineServices.Connect.OnCreateUserCallback onCreateUserCallback = new Epic.OnlineServices.Connect.OnCreateUserCallback()

		    onCreateUserCallback..ctor(this, {'<OnConnectLogin>b__18_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    ulong local19 = 0

		    connectInterface.CreateUser(createUserOptions, local19, onCreateUserCallback) //(CreateUserOptions options, Object clientData, OnCreateUserCallback completionDelegate)
		    return
		endif
        
		Epic.OnlineServices.ProductUserId LocalUserId = loginData.<LocalUserId>k__BackingField

		System.String string3 = System.String.Format(" -- EOS - LOGIN VIA STEAM IDENTITY PROVIDER SUCCESS! - LocalUserId: {0}", LocalUserId) //(String format, Object arg0)

		UnityEngine.Debug.Log(string3) //(Object message)
		Epic.OnlineServices.ProductUserId LocalUserId2 = loginData.<LocalUserId>k__BackingField
		this._LocalProductUserId = LocalUserId2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void <Update>b__10_0(Epic.OnlineServices.Sessions.UpdateSessionCallbackInfo a)
		this._SessionReadyForNextUpdate = True
		ulong local2 = 0

		System.Double realtimeSinceStartupAsDouble = UnityEngine.Time.realtimeSinceStartupAsDouble
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void <TryInitClient>b__15_0(System.Byte[] ticket, ProjectM.Auth.SteamPlatformSystem/PlatformError error)
		System.Int32 local3 = error.value__

		if (local3 != 0)

		    UnityEngine.Debug.LogError(" -- STEAM - Getting EncryptedAppTicket failed!") //(Object message)
		    return
		endif
        

		this.Connect_Login(ticket) //(Byte[] ticket)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Auth.EOSPlatform
	System.Void <OnConnectLogin>b__18_0(Epic.OnlineServices.Connect.CreateUserCallbackInfo createUserData)
		Epic.OnlineServices.Result ResultCode = createUserData.<ResultCode>k__BackingField

		System.String string = System.String.Format(" -- EOS - {0} result: {1}", "OnCreateUserCallback", ResultCode) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.Log(string) //(Object message)
		Epic.OnlineServices.Result ResultCode2 = createUserData.<ResultCode>k__BackingField

		if (ResultCode2 != 0)

		    System.String string2 = System.String.Format(" -- EOS - CREATE USER FAILED ({0})!", ResultCode2) //(String format, Object arg0)

		    UnityEngine.Debug.LogWarning(string2) //(Object message)
		    return
		endif
        
		Epic.OnlineServices.ProductUserId LocalUserId = createUserData.<LocalUserId>k__BackingField

		System.String string3 = System.String.Format(" -- EOS - CREATE USER SUCCESS! - ProductUserId: {0}", LocalUserId) //(String format, Object arg0)

		UnityEngine.Debug.Log(string3) //(Object message)
		Epic.OnlineServices.ProductUserId LocalUserId2 = createUserData.<LocalUserId>k__BackingField
		this._LocalProductUserId = LocalUserId2
		throw new System.NullReferenceException()


