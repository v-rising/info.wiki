Type: vx_req_sessiongroup_add_session_t


	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void Dispose(System.Boolean disposing)
		ulong local3 = 0

		System.Threading.Monitor.Enter(this, local3) //(Object obj, Boolean& lockTaken)
		ulong local6 = 0
		System.IntPtr m_handle = this.swigCPtr.m_handle

		System.Boolean boolean = System.IntPtr.op_Inequality(m_handle, local6) //(IntPtr value1, IntPtr value2)

		if (boolean != False)

		    if (this.swigCMemOwn != local3)
		        this.swigCMemOwn = local3
		        System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		        VivoxCoreInstancePINVOKE.delete_vx_req_sessiongroup_add_session_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_183D084BD
        endif

		System.Threading.Monitor.Exit()

		INSN_183D084BD:

		if (constant15 != 0)
            goto INSN_183D084D2
        endif
		return

		INSN_183D084D2:



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	static vx_req_base_t op_Implicit(vx_req_sessiongroup_add_session_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_base__get(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_req_base_t vx_req_base_t = new vx_req_base_t()

		vx_req_base_t..ctor()
		ulong local10 = 0
		vx_req_base_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_req_base_t.swigCPtr = local10
		return vx_req_base_t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	vx_req_base_t get_base_()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_base__get(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_req_base_t vx_req_base_t = new vx_req_base_t()

		vx_req_base_t..ctor()
		ulong local10 = 0
		vx_req_base_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_req_base_t.swigCPtr = local10
		return vx_req_base_t



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void set_sessiongroup_handle(System.String value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_sessiongroup_handle_set(swigCPtr, value) //(HandleRef jarg1, String jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void set_uri(System.String value)

		if (constant1 == 0)
		endif
        
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_uri_set(swigCPtr, value) //(HandleRef jarg1, String jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void set_connect_audio(System.Int32 value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_connect_audio_set(swigCPtr, value) //(HandleRef jarg1, Int32 jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void set_connect_text(System.Int32 value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_connect_text_set(swigCPtr, value) //(HandleRef jarg1, Int32 jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void set_session_handle(System.String value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_session_handle_set(swigCPtr, value) //(HandleRef jarg1, String jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void set_access_token(System.String value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_access_token_set(swigCPtr, value) //(HandleRef jarg1, String jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void set_account_handle(System.String value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_sessiongroup_add_session_t_account_handle_set(swigCPtr, value) //(HandleRef jarg1, String jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_sessiongroup_add_session_t
	System.Void .ctor()
		ulong local1 = 0

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.new_vx_req_sessiongroup_add_session_t()

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = True

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return


