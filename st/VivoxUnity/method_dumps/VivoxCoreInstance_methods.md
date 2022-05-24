Type: VivoxCoreInstance


	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static System.Boolean get_vx_initialized()
		ulong local4 = 0
		System.Boolean local6 = local4 != 0
		return local6



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static System.String vx_get_error_string(System.Int32 errorCode)
		return constant13



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static vx_message_base_t vx_get_message()
		ulong local4 = 0
		ulong local7 = 0

		System.Boolean boolean = local4.Equals(local7) //(Object obj)

		if (boolean != False)
		    ulong local9 = 0
		    return local9
		endif
        
		vx_message_base_t vx_message_base_t = new vx_message_base_t()

		vx_message_base_t..ctor(local4, True) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_message_base_t



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static System.Int32 IssueRequest(vx_req_base_t request)

		System.Runtime.InteropServices.HandleRef cPtr = vx_req_base_t.getCPtr()
		return constant15



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static System.Int32 Initialize(vx_sdk_config_t config)

		System.Runtime.InteropServices.HandleRef cPtr = vx_sdk_config_t.getCPtr()
		return constant21



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static System.Int32 Uninitialize()
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static vx_device_t get_device(System.Int32 idx, SWIGTYPE_p_p_vx_device devices)

		if (devices == 0)
		    ulong local2 = 0

		    [instruction error - managed method being called is null]
		else
		    System.Runtime.InteropServices.HandleRef swigCPtr = devices.swigCPtr
		endif
        
		ulong local16 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant20' (constant value of type System.IntPtr)}, local16) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
            goto INSN_18198C7D7
        endif
		ulong local18 = 0
		return local18

		INSN_18198C7D7:
		vx_device_t vx_device_t = new vx_device_t()

		vx_device_t..ctor()
		ulong local21 = 0
		vx_device_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_device_t.swigCPtr = local21
		return vx_device_t



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static vx_tts_status vx_tts_shutdown()
		ulong local4 = 0
		return local4



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static System.String vx_get_tts_status_string(vx_tts_status status_code)
		System.Int32 local1 = status_code.value__
		return constant13



	Generated Pseudocode:

	Declaring Type: VivoxCoreInstance
	static System.Void .cctor()
		VivoxCoreInstance.APP_UNIQUE_3_LETTERS_USER_AGENT_ID_STRING = constant13
		VivoxCoreInstance.SWIG = constant18
		VivoxCoreInstance.VX_E_NO_MESSAGE_AVAILABLE = constant23
		VivoxCoreInstance.VX_E_SUCCESS = constant28
		VivoxCoreInstance.VX_E_INVALID_XML = constant33
		VivoxCoreInstance.VX_E_NO_EXIST = constant38
		VivoxCoreInstance.VX_E_MAX_CONNECTOR_LIMIT_EXCEEDED = constant43
		VivoxCoreInstance.VX_E_MAX_SESSION_LIMIT_EXCEEDED = constant48
		VivoxCoreInstance.VX_E_FAILED = constant53
		VivoxCoreInstance.VX_E_ALREADY_LOGGED_IN = constant58
		VivoxCoreInstance.VX_E_ALREADY_LOGGED_OUT = constant63
		VivoxCoreInstance.VX_E_NOT_LOGGED_IN = constant68
		VivoxCoreInstance.VX_E_INVALID_ARGUMENT = constant73
		VivoxCoreInstance.VX_E_INVALID_USERNAME_OR_PASSWORD = constant78
		VivoxCoreInstance.VX_E_INSUFFICIENT_PRIVILEGE = constant83
		VivoxCoreInstance.VX_E_NO_SUCH_SESSION = constant88
		VivoxCoreInstance.VX_E_NOT_INITIALIZED = constant93
		VivoxCoreInstance.VX_E_REQUESTCONTEXT_NOT_FOUND = constant98
		VivoxCoreInstance.VX_E_LOGIN_FAILED = constant103
		VivoxCoreInstance.VX_E_SESSION_MAX = constant108
		VivoxCoreInstance.VX_E_WRONG_CONNECTOR = constant113
		VivoxCoreInstance.VX_E_NOT_IMPL = constant118
		VivoxCoreInstance.VX_E_REQUEST_CANCELLED = constant123
		VivoxCoreInstance.VX_E_INVALID_SESSION_STATE = constant128
		VivoxCoreInstance.VX_E_SESSION_CREATE_PENDING = constant133
		VivoxCoreInstance.VX_E_SESSION_TERMINATE_PENDING = constant138
		VivoxCoreInstance.VX_E_SESSION_CHANNEL_TEXT_DENIED = constant143
		VivoxCoreInstance.VX_E_SESSION_TEXT_DENIED = constant148
		VivoxCoreInstance.VX_E_SESSION_MESSAGE_BUILD_FAILED = constant153
		VivoxCoreInstance.VX_E_SESSION_MSG_CONTENT_TYPE_FAILED = constant158
		VivoxCoreInstance.VX_E_SESSION_MEDIA_CONNECT_FAILED = constant163
		VivoxCoreInstance.VX_E_SESSION_MEDIA_DISCONNECT_FAILED = constant168
		VivoxCoreInstance.VX_E_SESSION_DOES_NOT_HAVE_TEXT = constant173
		VivoxCoreInstance.VX_E_SESSION_DOES_NOT_HAVE_AUDIO = constant178
		VivoxCoreInstance.VX_E_SESSION_MUST_HAVE_MEDIA = constant183
		VivoxCoreInstance.VX_E_SESSION_IS_NOT_3D = constant188
		VivoxCoreInstance.VX_E_SESSIONGROUP_NOT_FOUND = constant193
		VivoxCoreInstance.VX_E_REQUEST_TYPE_NOT_SUPPORTED = constant198
		VivoxCoreInstance.VX_E_REQUEST_NOT_SUPPORTED = constant203
		VivoxCoreInstance.VX_E_MULTI_CHANNEL_DENIED = constant208
		VivoxCoreInstance.VX_E_MEDIA_DISCONNECT_NOT_ALLOWED = constant213
		VivoxCoreInstance.VX_E_PRELOGIN_INFO_NOT_RETURNED = constant218
		VivoxCoreInstance.VX_E_SUBSCRIPTION_NOT_FOUND = constant223
		VivoxCoreInstance.VX_E_INVALID_SUBSCRIPTION_RULE_TYPE = constant228
		VivoxCoreInstance.VX_E_INVALID_MASK = constant233
		VivoxCoreInstance.VX_E_INVALID_CONNECTOR_STATE = constant238
		VivoxCoreInstance.VX_E_BUFSIZE = constant243
		VivoxCoreInstance.VX_E_FILE_OPEN_FAILED = constant248
		VivoxCoreInstance.VX_E_FILE_CORRUPT = constant253
		VivoxCoreInstance.VX_E_FILE_WRITE_FAILED = constant258
		VivoxCoreInstance.VX_E_INVALID_FILE_OPERATION = constant263


