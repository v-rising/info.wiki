Type: vx_evt_subscription_t


	Generated Pseudocode:

	Declaring Type: vx_evt_subscription_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_subscription_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_subscription_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_subscription_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_evt_subscription_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_1855ECF4D
        endif

		System.Threading.Monitor.Exit()

		INSN_1855ECF4D:

		if (constant15 != 0)
            goto INSN_1855ECF62
        endif
		return

		INSN_1855ECF62:



	Generated Pseudocode:

	Declaring Type: vx_evt_subscription_t
	System.String get_account_handle()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_subscription_t_account_handle_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_subscription_t
	System.String get_buddy_uri()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_subscription_t_buddy_uri_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_subscription_t
	System.String get_displayname()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_subscription_t_displayname_get(swigCPtr) //(HandleRef jarg1)
		return string


