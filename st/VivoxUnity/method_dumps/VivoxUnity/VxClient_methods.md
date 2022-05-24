Type: VxClient


	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	static System.Boolean get_PlatformNotSupported()
		ulong local0 = 0
		return local0



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> dictionary = new System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>>()

		dictionary..ctor()
		this._pendingRequests = dictionary
		this._nextRequestId = 1
		VivoxUnity.VxTokenGen vxTokenGen = new VivoxUnity.VxTokenGen()

		vxTokenGen..ctor()
		this.tokenGen = vxTokenGen

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	static VivoxUnity.VxClient get_Instance()
		VivoxUnity.VxClient vxClient = new VivoxUnity.VxClient()
		System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> dictionary = new System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>>()

		dictionary..ctor()
		vxClient._pendingRequests = dictionary
		vxClient._nextRequestId = 1
		VivoxUnity.VxTokenGen vxTokenGen = new VivoxUnity.VxTokenGen()

		vxTokenGen..ctor()
		vxClient.tokenGen = vxTokenGen

		vxClient..ctor()
		VivoxUnity.VxClient._instance = vxClient
		VivoxUnity.VxClient _instance = VivoxUnity.VxClient._instance
		return _instance



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Boolean get_Started()
		System.Boolean local1 = this._startCount > 0
		return local1



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void add_EventMessageReceived(VivoxUnity.VxClient/HandleEventMessage value)
		VivoxUnity.VxClient/HandleEventMessage eventMessageReceived = this.EventMessageReceived

		System.Delegate delegate = System.Delegate.Combine(eventMessageReceived, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18198E2C3
            endif
		endif
        

		if (delegate == eventMessageReceived)
		    return

		    INSN_18198E2C3:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void remove_EventMessageReceived(VivoxUnity.VxClient/HandleEventMessage value)
		VivoxUnity.VxClient/HandleEventMessage eventMessageReceived = this.EventMessageReceived

		System.Delegate delegate = System.Delegate.Remove(eventMessageReceived, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18198E493
            endif
		endif
        

		if (delegate == eventMessageReceived)
		    return

		    INSN_18198E493:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void Start(VivoxUnity.VivoxConfig config)

		if (config == 0)
		    VivoxUnity.VivoxConfig vivoxConfig = new VivoxUnity.VivoxConfig()
		    vx_sdk_config_t vx_sdk_config_t = new vx_sdk_config_t()

		    vx_sdk_config_t..ctor()
		    vivoxConfig.vx_sdk_config = vx_sdk_config_t

		    vivoxConfig..ctor()
		endif
        
		vx_sdk_config_t vx_sdk_config = config.vx_sdk_config

		this.InternalStart(vx_sdk_config) //(vx_sdk_config_t config)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void InternalStart(vx_sdk_config_t config)
		System.Int32 _startCount = this._startCount

		config.app_id = "UNI"

		System.Runtime.InteropServices.HandleRef cPtr = vx_sdk_config_t.getCPtr()
		ulong local15 = 0

		MessagePump instance = MessagePump.Instance
		RunLoop runLoop = new RunLoop()
		runLoop.method_ptr = InstanceOnMainLoopRun
		runLoop.method = InstanceOnMainLoopRun
		runLoop.m_target = this
		RunLoop mainLoopRun = instance.MainLoopRun

		System.Delegate delegate = System.Delegate.Combine(mainLoopRun, runLoop) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18198DF70
            endif
		endif
        

		if (delegate == mainLoopRun)
		    ulong local22 = 0

		    VivoxUnity.VxUnityInterop instance2 = VivoxUnity.VxUnityInterop.Instance

		    System.Type componentType = instance2.ComponentType
		    return
		    componentType += 1
		    this._startCount = componentType
		    return

		    INSN_18198DF70:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void InstanceOnMainLoopRun(System.Boolean& didWork)
		ulong local4 = 0

		if (this._startCount > local4)
		    ulong local12 = 0

		    System.Boolean boolean = System.IntPtr.op_Equality({'constant33' (constant value of type System.IntPtr)}, local12) //(IntPtr value1, IntPtr value2)

		    if (boolean == False)
		        vx_message_base_t vx_message_base_t = new vx_message_base_t()

		        vx_message_base_t..ctor({'constant33' (constant value of type System.IntPtr)}, True) //(IntPtr cPtr, Boolean cMemoryOwn)

		        if (vx_message_base_t != 0)

		            vx_message_type type = vx_message_base_t.type

		            if (type != 3)

		                vx_message_type type2 = vx_message_base_t.type

		                if (type2 == 2)

		                    vx_resp_base_t vx_resp_base_t = vx_message_base_t.op_Implicit(vx_message_base_t) //(vx_message_base_t t)

		                    vx_req_base_t request = vx_resp_base_t.request

		                    System.String cookie = request.cookie
		                    System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests = this._pendingRequests

		                    System.Threading.Monitor.Enter()
		                    System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests2 = this._pendingRequests
		                    throw new System.NullReferenceException()

		                    if (local30 == 0)
                                goto INSN_18198DB97
                            endif
		                    System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests3 = this._pendingRequests

		                    VivoxUnity.AsyncResult`1<vx_resp_base_t> item = _pendingRequests3.Item
		                    System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests4 = this._pendingRequests

		                    System.Boolean boolean2 = _pendingRequests4.Remove(cookie) //(TKey key)

		                    INSN_18198DB97:
		                    local4 += 1

		                    if ( == 0)
                                goto INSN_18198DBEF
                            endif

		                    System.Threading.Monitor.Exit(_pendingRequests) //(Object obj)

		                    INSN_18198DBEF:

		                    if (local4 != 0)
                                goto INSN_18198DC87
                            endif

		                    if (local4 == 0)
                                goto INSN_18198DC11
                            endif
		                    System.Int32 -1 = 4294967295

		                    INSN_18198DC11:

		                    if (item != 0)

		                        item.SetComplete(vx_resp_base_t) //(T result)
		                    endif
                            
		                    VivoxUnity.VxClient/HandleEventMessage eventMessageReceived = this.EventMessageReceived

		                    if (eventMessageReceived != 0)

		                        vx_evt_base_t vx_evt_base_t = vx_message_base_t.op_Implicit(vx_message_base_t) //(vx_message_base_t t)

		                        eventMessageReceived.Invoke(vx_evt_base_t) //(vx_evt_base_t eventMessage)
		                    endif
                            
		                    return
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()

		                    INSN_18198DC87:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void Stop()
		System.Int32 _startCount = this._startCount

		if (_startCount > 0)
		    this._startCount = _startCount

		    if (_startCount == 0)
		        ulong local2 = 0

		        MessagePump instance = MessagePump.Instance
		        RunLoop runLoop = new RunLoop()
		        runLoop.method_ptr = InstanceOnMainLoopRun
		        runLoop.method = InstanceOnMainLoopRun
		        runLoop.m_target = this

		        instance.remove_MainLoopRun(runLoop) //(RunLoop value)
		        ulong local6 = 0

		        System.Int32 int32 = VivoxCoreInstance.Uninitialize()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void Cleanup()
		ulong local3 = 0
		ulong local4 = 0

		MessagePump instance = MessagePump.Instance
		RunLoop runLoop = new RunLoop()
		runLoop.method_ptr = InstanceOnMainLoopRun
		runLoop.method = InstanceOnMainLoopRun
		runLoop.m_target = this

		instance.remove_MainLoopRun(runLoop) //(RunLoop value)
		ulong local8 = 0

		System.Int32 int32 = VivoxCoreInstance.Uninitialize()
		VivoxUnity.VxTokenGen vxTokenGen = new VivoxUnity.VxTokenGen()

		vxTokenGen..ctor()
		this.tokenGen = vxTokenGen
		System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests = this._pendingRequests

		System.Threading.Monitor.Enter()
		System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests2 = this._pendingRequests

		_pendingRequests2.Clear()

		if ( != 0)

		    System.Threading.Monitor.Exit(_pendingRequests) //(Object obj)
		endif
        

		if (constant22 != 0)
            goto INSN_18198D515
        endif
		. = 0
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18198D515:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.IAsyncResult BeginIssueRequest(vx_req_base_t request, System.AsyncCallback callback)
		. = 18446744073709551614
		ulong local4 = 0

		if (request != 0)

		    if (this._startCount > local4)
		        System.Int64 _nextRequestId = this._nextRequestId
		        System.Int64 local6 = _nextRequestId + 1
		        this._nextRequestId = local6

		        System.String string = System.String.Format("{0}", local6) //(String format, Object arg0)

		        request.cookie = string
		        VivoxUnity.AsyncResult`1<vx_resp_base_t> asyncResult = new VivoxUnity.AsyncResult`1<vx_resp_base_t>()

		        asyncResult..ctor(callback) //(AsyncCallback callback)
		        asyncResult.<AsyncState>k__BackingField = string
		        System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests = this._pendingRequests

		        System.Threading.Monitor.Enter()
		        System.Collections.Generic.Dictionary`2<System.String,VivoxUnity.AsyncResult`1<vx_resp_base_t>> _pendingRequests2 = this._pendingRequests
		        throw new System.NullReferenceException()

		        if ( != 0)

		            System.Threading.Monitor.Exit(_pendingRequests) //(Object obj)
		        endif
                

		        if (constant24 != 0)
                    goto INSN_18198D2EC
                endif

		        if (local16 == 0)
                    goto INSN_18198D11F
                endif
		        System.UInt32 local18 = local16 - 1

		        INSN_18198D11F:

		        System.Runtime.InteropServices.HandleRef cPtr = vx_req_base_t.getCPtr()
		        return asyncResult

		        System.Threading.Monitor.Enter()

		        System.Boolean boolean = .Remove(string) //(TKey key)

		        System.Threading.Monitor.Exit(_pendingRequests) //(Object obj)

		        if (constant54 == 0)
                    goto INSN_18198D308
                endif
		    else
		        System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		        argumentNullException..ctor()
		        throw new System.NullReferenceException()

		        INSN_18198D2EC:
		        throw new System.NullReferenceException()
		    endif
            

		    INSN_18198D308:
		    VivoxUnity.VivoxApiException vivoxApiException = new VivoxUnity.VivoxApiException()

		    vivoxApiException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	vx_resp_base_t EndIssueRequest(System.IAsyncResult result)

		if (result != 0)
		    ulong local2 = 0

		    if (IAsyncResult == 0)
                goto INSN_18198D814
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local3 = 0

		    if (result == 0)
                goto INSN_18198D7DB
            endif

		    vx_resp_base_t result = result.Result

		    System.Int32 return_code = result.return_code

		    if (return_code == 1)
                goto INSN_18198D70E
            endif

		    vx_resp_base_t result2 = result.Result
		    return result2
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor()

		INSN_18198D70E:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		System.Int32 status_code = local11.status_code
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		vx_req_base_t request = local15.request
		throw new System.NullReferenceException()

		System.String cookie = request.cookie
		VivoxUnity.VivoxApiException vivoxApiException = new VivoxUnity.VivoxApiException()

		vivoxApiException..ctor(status_code, cookie) //(Int32 statusCode, String requestId)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void Dispose(System.Boolean disposing)

		if (this.disposed == False)
		    ulong local2 = 0

		    System.Int32 int32 = VivoxCoreInstance.Uninitialize()
		    this.disposed = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.VxClient
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        


