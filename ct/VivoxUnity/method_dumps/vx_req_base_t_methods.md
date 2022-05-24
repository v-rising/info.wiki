Type: vx_req_base_t


	Generated Pseudocode:

	Declaring Type: vx_req_base_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_req_base_t
	static System.Runtime.InteropServices.HandleRef getCPtr(vx_req_base_t obj)

		if (il2cppMethodInfo == 0)
		    ulong local1 = 0

		    [instruction error - managed method being called is null]
		    obj. = local1
		    return obj
		endif
        
		obj. = 
		return obj



	Generated Pseudocode:

	Declaring Type: vx_req_base_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_req_base_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_base_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_req_base_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_1855F198D
        endif

		System.Threading.Monitor.Exit()

		INSN_1855F198D:

		if (constant15 != 0)
            goto INSN_1855F19A2
        endif
		return

		INSN_1855F19A2:



	Generated Pseudocode:

	Declaring Type: vx_req_base_t
	System.Void set_cookie(System.String value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_req_base_t_cookie_set(swigCPtr, value) //(HandleRef jarg1, String jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_req_base_t
	System.String get_cookie()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_req_base_t_cookie_get(swigCPtr) //(HandleRef jarg1)
		return string


