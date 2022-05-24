Type: <>c__DisplayClass21_0


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client/<>c__DisplayClass21_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Client/<>c__DisplayClass21_0
	System.Void <BeginGetConnectorHandle>b__0(System.IAsyncResult ar)
		. = 18446744073709551614
		ulong local3 = 0

		VivoxUnity.VxClient instance = VivoxUnity.VxClient.Instance

		vx_resp_base_t vx_resp_base_t = instance.EndIssueRequest(ar) //(IAsyncResult result)
		System.Runtime.InteropServices.HandleRef swigCPtr = vx_resp_base_t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_connector_create(swigCPtr) //(HandleRef jarg1)
		ulong local11 = 0

		System.Boolean boolean = intPtr.Equals(local11) //(Object obj)

		if (boolean != False)
		else
		    vx_resp_connector_create_t vx_resp_connector_create_t = new vx_resp_connector_create_t()

		    vx_resp_connector_create_t..ctor()
		    vx_resp_connector_create_t.swigCMemOwn = False
		    ulong local16 = 0

		    [instruction error - managed method being called is null]
		    vx_resp_connector_create_t.swigCPtr = local16
		endif
        
		this.response = vx_resp_connector_create_t
		VivoxUnity.Client <>4__this = this.<>4__this
		System.String connectorHandle = this.connectorHandle
		<>4__this._connectorHandle = connectorHandle
		vx_resp_connector_create_t response = this.response
		System.Runtime.InteropServices.HandleRef swigCPtr2 = response.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_resp_connector_create_t_default_realm_get(swigCPtr2) //(HandleRef jarg1)

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_1855E79ED
        endif
		vx_resp_connector_create_t response2 = this.response

		System.String default_realm = response2.default_realm

		VivoxUnity.Client.defaultRealm = default_realm

		INSN_1855E79ED:
		VivoxUnity.Client <>4__this2 = this.<>4__this
		System.Collections.Generic.Queue`1<System.IAsyncResult> _pendingConnectorCreateRequests = <>4__this2._pendingConnectorCreateRequests

		if ( <= 0)
            goto INSN_1855E7C79
        endif
		System.Collections.Generic.Queue`1<System.IAsyncResult> _pendingConnectorCreateRequests2 = <>4__this2._pendingConnectorCreateRequests

		System.IAsyncResult iAsyncResult = _pendingConnectorCreateRequests2.Dequeue()
		VivoxUnity.Client <>4__this3 = this.<>4__this
		System.String _connectorHandle = <>4__this3._connectorHandle
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != AsyncResult`1)
            goto INSN_1855E7A89
        endif

		INSN_1855E7A89:
		ulong local37 = 0

		if (iAsyncResult == 0)
            goto INSN_1855E7CA4
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != AsyncResult`1)
            goto INSN_1855E7ABD
        endif

		INSN_1855E7ABD:
		ulong local40 = 0

		if (iAsyncResult == 0)
            goto INSN_1855E7C9B
        endif

		iAsyncResult.SetComplete(_connectorHandle) //(T result)
		VivoxUnity.Client <>4__this4 = this.<>4__this
		ulong local43 = 0

		VivoxUnity.VivoxDebug instance2 = VivoxUnity.VivoxDebug.Instance

		System.Type type = local43.GetType()

		System.String name = type.Name

		System.String string2 = System.String.Format()

		instance2.VxExceptionMessage(string2) //(String message)
		  = string2.

		if ( <= 0)
            goto INSN_1855E7C5F
        endif
		  = string2.

		T t = name.Dequeue()

		.SetComplete()

		INSN_1855E7C5F:
		ulong local53 = 0

		VivoxUnity.VivoxDebug instance3 = VivoxUnity.VivoxDebug.Instance

		if (instance3.throwInternalExcepetions != False)
            goto INSN_1855E7CFB
        endif

		INSN_1855E7C79:
		return
		throw new System.NullReferenceException()

		INSN_1855E7CA4:


