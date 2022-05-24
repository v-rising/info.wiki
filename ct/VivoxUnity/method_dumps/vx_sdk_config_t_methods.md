Type: vx_sdk_config_t


	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
	static System.Runtime.InteropServices.HandleRef getCPtr(vx_sdk_config_t obj)

		if (il2cppMethodInfo == 0)
		    ulong local1 = 0

		    [instruction error - managed method being called is null]
		    obj. = local1
		    return obj
		endif
        
		obj. = 
		return obj



	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_sdk_config_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_1855F6F5D
        endif

		System.Threading.Monitor.Exit()

		INSN_1855F6F5D:

		if (constant15 != 0)
            goto INSN_1855F6F72
        endif
		return

		INSN_1855F6F72:



	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
	System.Void set_app_id(System.String value)
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		VivoxCoreInstancePINVOKE.vx_sdk_config_t_app_id_set(swigCPtr, value) //(HandleRef jarg1, String jarg2)
		return



	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
	System.Void .ctor()
		ulong local1 = 0

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.new_vx_sdk_config_t()

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = True

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_sdk_config_t
	static System.Void .cctor()
		ulong local0 = 0

		System.UInt32 uInt32 = VivoxCoreInstancePINVOKE.vx_sdk_config_t_configSize_get()
		vx_sdk_config_t.configSize = uInt32
		return


