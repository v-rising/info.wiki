Type: Client


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	static System.String get_defaultRealm()
		ulong local0 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		System.String defaultRealm = instance.defaultRealm
		return defaultRealm
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	static System.Void set_defaultRealm(System.String value)
		ulong local1 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		instance.defaultRealm = value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Void CheckInitialized()

		System.Boolean initialized = this.Initialized

		if (initialized != False)
		    return
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Void .ctor(System.Uri serverUri)
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> readWriteDictionary = new VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession>()

		readWriteDictionary..ctor()
		this._loginSessions = readWriteDictionary
		ulong local3 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		VivoxUnity.Private.AudioInputDevices audioInputDevices = new VivoxUnity.Private.AudioInputDevices()

		audioInputDevices..ctor(instance) //(VxClient client)
		this._inputDevices = audioInputDevices
		ulong local7 = 0

		VivoxUnity.VxClient instance2 = VivoxUnity.VxClient.Instance
		VivoxUnity.Private.AudioOutputDevices audioOutputDevices = new VivoxUnity.Private.AudioOutputDevices()

		audioOutputDevices..ctor(instance2) //(VxClient client)
		this._outputDevices = audioOutputDevices
		System.Collections.Generic.Queue`1<System.IAsyncResult> queue = new System.Collections.Generic.Queue`1<System.IAsyncResult>()

		queue..ctor()
		this._pendingConnectorCreateRequests = queue

		base..ctor()
		this._serverUri = serverUri



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Void Initialize(VivoxUnity.VivoxConfig config)

		System.Boolean initialized = this.Initialized

		if (initialized == False)
		    ulong local4 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		    if (config == 0)
		        VivoxUnity.VivoxConfig vivoxConfig = new VivoxUnity.VivoxConfig()
		        vx_sdk_config_t vx_sdk_config_t = new vx_sdk_config_t()

		        vx_sdk_config_t..ctor()
		        vivoxConfig.vx_sdk_config = vx_sdk_config_t

		        vivoxConfig..ctor()
		    endif
            
		    vx_sdk_config_t vx_sdk_config = config.vx_sdk_config

		    instance.InternalStart(vx_sdk_config) //(vx_sdk_config_t config)
		    VivoxUnity.Private.AudioInputDevices _inputDevices = this._inputDevices
		    VivoxUnity.Private.AudioOutputDevices _outputDevices = this._outputDevices
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.IAsyncResult BeginGetConnectorHandle(System.Uri server, System.AsyncCallback callback)
		VivoxUnity.Client/<>c__DisplayClass21_0 enumeratorInstance = new VivoxUnity.Client/<>c__DisplayClass21_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		System.Boolean initialized = this.Initialized

		if (initialized != False)
		    VivoxUnity.AsyncResult`1<System.String> asyncResult = new VivoxUnity.AsyncResult`1<System.String>()

		    asyncResult..ctor(callback) //(AsyncCallback callback)
		    System.String _connectorHandle = this._connectorHandle

		    [instruction error - managed method being called is null]

		    if (asyncResult != 0)
		        System.Collections.Generic.Queue`1<System.IAsyncResult> _pendingConnectorCreateRequests = this._pendingConnectorCreateRequests

		        _pendingConnectorCreateRequests.Enqueue(asyncResult) //(T item)
		        System.Collections.Generic.Queue`1<System.IAsyncResult> _pendingConnectorCreateRequests2 = this._pendingConnectorCreateRequests
		        vx_req_connector_create_t vx_req_connector_create_t = new vx_req_connector_create_t()

		        vx_req_connector_create_t..ctor()
		        enumeratorInstance.request = vx_req_connector_create_t
		        vx_resp_connector_create_t vx_resp_connector_create_t = new vx_resp_connector_create_t()

		        vx_resp_connector_create_t..ctor()
		        enumeratorInstance.response = vx_resp_connector_create_t
		        vx_req_connector_create_t request = enumeratorInstance.request

		        System.String string = server.ToString()

		        request.acct_mgmt_server = string
		        System.Int32 _nextHandle = VivoxUnity.Client._nextHandle
		        System.Int32 local20 = _nextHandle + 1
		        VivoxUnity.Client._nextHandle = local20

		        System.String string2 = System.String.Format("C{0}", local20) //(String format, Object arg0)
		        enumeratorInstance.connectorHandle = string2
		        vx_req_connector_create_t request2 = enumeratorInstance.request
		        System.String connectorHandle = enumeratorInstance.connectorHandle

		        request2.connector_handle = connectorHandle
		        ulong local26 = 0

		        VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		        vx_req_connector_create_t request3 = enumeratorInstance.request

		        vx_req_base_t vx_req_base_t = vx_req_connector_create_t.op_Implicit(request3) //(vx_req_connector_create_t t)
		        System.AsyncCallback asyncCallback = new System.AsyncCallback()

		        asyncCallback..ctor(enumeratorInstance, {'<BeginGetConnectorHandle>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.IAsyncResult iAsyncResult = instance.BeginIssueRequest(vx_req_base_t, asyncCallback) //(vx_req_base_t request, AsyncCallback callback)
		        return asyncResult
		    endif
            
		    System.String _connectorHandle2 = this._connectorHandle

		    asyncResult.SetCompletedSynchronously(_connectorHandle2) //(T result)
		    throw new System.NullReferenceException()
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.String EndGetConnectorHandle(System.IAsyncResult result)
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local2 = 0

		if (result != 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( == AsyncResult`1)
		    else
		        ulong local4 = 0
		    endif
            

		    if (result == 0)
                goto INSN_18348DA88
            endif

		    System.String result = result.Result
		    return result
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Void RemoveLoginSession(VivoxUnity.AccountId accountId)
		VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> _loginSessions = this._loginSessions

		System.Boolean boolean = _loginSessions.Remove(accountId) //(TK key)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Void Uninitialize()

		System.Boolean initialized = this.Initialized

		if (initialized != False)
		    ulong local3 = 0

		    VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance
		    System.Int32 _startCount = instance._startCount

		    if (_startCount > 0)
		        instance._startCount = _startCount

		        if (_startCount == 0)
		            ulong local6 = 0

		            MessagePump instance2 = MessagePump.Instance
		            RunLoop runLoop = new RunLoop()
		            runLoop.method_ptr = InstanceOnMainLoopRun
		            runLoop.method = InstanceOnMainLoopRun
		            runLoop.m_target = instance

		            instance2.remove_MainLoopRun(runLoop) //(RunLoop value)
		            ulong local10 = 0

		            System.Int32 int32 = VivoxCoreInstance.Uninitialize()
		        endif
                

		        this.TTSShutdown()
		        VivoxUnity.Private.AudioInputDevices _inputDevices = this._inputDevices
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices = _inputDevices._devices

		        _devices.Clear()
		        VivoxUnity.Private.AudioDevice _defaultSystemDevice = _inputDevices._defaultSystemDevice
		        _inputDevices._activeDevice = _defaultSystemDevice
		        ulong local16 = 0
		        _inputDevices._effectiveDevice = local16
		        _inputDevices._muted = local16
		        _inputDevices._audioGain = local16
		        VivoxUnity.Private.AudioOutputDevices _outputDevices = this._outputDevices
		        VivoxUnity.Common.ReadWriteDictionary`3<System.String,VivoxUnity.IAudioDevice,VivoxUnity.Private.AudioDevice> _devices2 = _outputDevices._devices

		        _devices2.Clear()
		        VivoxUnity.Private.AudioDevice _defaultSystemDevice2 = _outputDevices._defaultSystemDevice
		        _outputDevices._activeDevice = _defaultSystemDevice2
		        _outputDevices._effectiveDevice = local16
		        _outputDevices._muted = local16
		        _outputDevices._volumeAdjustment = local16
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> _loginSessions = this._loginSessions

		        _loginSessions.Clear()
		        this._connectorHandle = local16
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	static System.Void Cleanup()
		ulong local0 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		instance.Cleanup()
		ulong local3 = 0

		System.Int32 int32 = VivoxCoreInstance.Uninitialize()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	VivoxUnity.ILoginSession GetLoginSession(VivoxUnity.AccountId accountId)

		if (accountId != 0)
		    System.String _name = accountId._name

		    [instruction error - managed method being called is null]

		    if (LoginSession != 0)
		        System.String _domain = accountId._domain

		        [instruction error - managed method being called is null]

		        if (LoginSession != 0)
		            System.String _issuer = accountId._issuer

		            [instruction error - managed method being called is null]

		            if (LoginSession != 0)
                        goto INSN_18348DBDA
                    endif
		        endif
                

		        System.Boolean initialized = this.Initialized

		        if (initialized == False)
                    goto INSN_18348DC29
                endif
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> _loginSessions = this._loginSessions

		        System.Boolean boolean = _loginSessions.ContainsKey(accountId) //(TK key)

		        if (boolean != False)
                    goto INSN_18348DBB3
                endif
		        VivoxUnity.Private.LoginSession loginSession = new VivoxUnity.Private.LoginSession()

		        loginSession..ctor(this, accountId) //(Client client, AccountId accountId)
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> _loginSessions2 = this._loginSessions

		        _loginSessions2.set_Item(accountId, loginSession) //(TK key, TI value)
		        return loginSession

		        INSN_18348DBB3:
		        VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> _loginSessions3 = this._loginSessions

		        VivoxUnity.ILoginSession item = _loginSessions3.Item
		        return item
		    endif
            
		    System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		    argumentNullException..ctor("accountId") //(String paramName)

		    INSN_18348DC29:
		    System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		    invalidOperationException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Boolean get_Initialized()
		ulong local5 = 0

		System.Boolean boolean = System.Convert.ToBoolean(local5) //(Int32 value)
		return boolean



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	VivoxUnity.IAudioDevices get_AudioInputDevices()
		VivoxUnity.Private.AudioInputDevices _inputDevices = this._inputDevices
		return _inputDevices



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	VivoxUnity.IAudioDevices get_AudioOutputDevices()
		VivoxUnity.Private.AudioOutputDevices _outputDevices = this._outputDevices
		return _outputDevices



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Void System.IDisposable.Dispose()

		this.Uninitialize()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	static System.Void RunOnce()
		ulong local0 = 0

		MessagePump instance = MessagePump.Instance
		LoopDone <>9__46_0 = VivoxUnity.Client/<>c.<>9__46_0

		if (<>9__46_0 == 0)
		    VivoxUnity.Client/<>c <>c = VivoxUnity.Client/<>c.<>9
		    LoopDone loopDone = new LoopDone()
		    loopDone.method_ptr = <RunOnce>b__46_0
		    loopDone.m_target = <>c
		    loopDone.method = <RunOnce>b__46_0
		     += 8
		    VivoxUnity.Client/<>c.<>9 = loopDone
		endif
        

		instance.RunOnce()

		System.Boolean boolean = <>9__46_0.Invoke()

		if (boolean != False)
            goto INSN_18348DF64
        endif
		System.Int32 20 = 20

		System.Threading.Thread.Sleep(20) //(Int32 millisecondsTimeout)

		instance.RunOnce()

		INSN_18348DF64:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client
	System.Void TTSShutdown()
		ulong local2 = 0

		if (this._ttsIsInitialized != local2)
		    VivoxUnity.Common.ReadWriteDictionary`3<VivoxUnity.AccountId,VivoxUnity.ILoginSession,VivoxUnity.Private.LoginSession> _loginSessions = this._loginSessions

		    System.Collections.Generic.IEnumerator`1<VivoxUnity.ILoginSession> enumerator = _loginSessions.GetEnumerator()

		    if (enumerator != 0)

		        if (local2 < local11)
		            local2 += local2

		            if (local2 == local11)
                        goto INSN_18348E210
                    endif
		            local2 += 1
		        endif
                
		          = enumerator.

		        if (local2 >= local13)
                    goto INSN_18348E1B7
                endif
		        local2 += local2
		        local2 += 1

		        INSN_18348E1B7:
		          = local2.
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != TextToSpeech)
                    goto INSN_18348E241
                endif

		        INSN_18348E210:
		         += TextToSpeech
		        //UNKNOWN CLASS OFFSET READ HERE
		        local2 += 312
		        local2 += constant35
		         += TextToSpeech
		        //UNKNOWN CLASS OFFSET READ HERE
		        local2 += 360
		        local2 += constant35

		        INSN_18348E241:
		        ulong local16 = 0

		        if (local2 == 0)
                    goto INSN_18348E2F9
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != TextToSpeech)
                    goto INSN_18348E276
                endif

		        INSN_18348E276:
		        ulong local18 = 0

		        if (local2 == 0)
                    goto INSN_18348E2F1
                endif

		        local2.CleanupTTS()
		    endwhile
            
		    goto INSN_18348E30B
            

		    if (enumerator == 0)
                goto INSN_18348E2D0
            endif

		    INSN_18348E2D0:

		    if (local20 != 0)
                goto INSN_18348E311
            endif
		    . = 0
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_18348E2F1:

		INSN_18348E2F9:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18348E30B:
		throw new System.NullReferenceException()

		INSN_18348E311:


