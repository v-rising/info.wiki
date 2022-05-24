Type: vx_resp_aux_get_capture_devices_t


	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_resp_aux_get_capture_devices_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_183D0A20D
        endif

		System.Threading.Monitor.Exit()

		INSN_183D0A20D:

		if (constant15 != 0)
            goto INSN_183D0A222
        endif
		return

		INSN_183D0A222:



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	System.Int32 get_count()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_count_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	SWIGTYPE_p_p_vx_device get_capture_devices()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_capture_devices_get(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		SWIGTYPE_p_p_vx_device sWIGTYPE_p_p_vx_device = new SWIGTYPE_p_p_vx_device()
		ulong local10 = 0

		sWIGTYPE_p_p_vx_device..ctor(intPtr, local10) //(IntPtr cPtr, Boolean futureUse)
		return sWIGTYPE_p_p_vx_device



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	vx_device_t get_effective_capture_device()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_effective_capture_device_get(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_device_t vx_device_t = new vx_device_t()
		ulong local10 = 0

		vx_device_t..ctor(intPtr, local10) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_device_t



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	vx_device_t get_default_capture_device()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_default_capture_device_get(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_device_t vx_device_t = new vx_device_t()
		ulong local10 = 0

		vx_device_t..ctor(intPtr, local10) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_device_t



	Generated Pseudocode:

	Declaring Type: vx_resp_aux_get_capture_devices_t
	vx_device_t get_default_communication_capture_device()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_aux_get_capture_devices_t_default_communication_capture_device_get(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_device_t vx_device_t = new vx_device_t()
		ulong local10 = 0

		vx_device_t..ctor(intPtr, local10) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_device_t


