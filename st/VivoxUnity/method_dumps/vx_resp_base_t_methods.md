Type: vx_resp_base_t


	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_resp_base_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_183D0AE5D
        endif

		System.Threading.Monitor.Exit()

		INSN_183D0AE5D:

		if (constant15 != 0)
            goto INSN_183D0AE72
        endif
		return

		INSN_183D0AE72:



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	static vx_resp_connector_create_t op_Implicit(vx_resp_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_connector_create(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_resp_connector_create_t vx_resp_connector_create_t = new vx_resp_connector_create_t()

		vx_resp_connector_create_t..ctor()
		ulong local10 = 0
		vx_resp_connector_create_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_connector_create_t.swigCPtr = local10
		return vx_resp_connector_create_t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	static vx_resp_aux_get_render_devices_t op_Implicit(vx_resp_base_t t)

		if (constant2 == 0)
		endif
        
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_aux_get_render_devices(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean == False)
            goto INSN_183D0B5CC
        endif
		ulong local7 = 0
		return local7

		INSN_183D0B5CC:
		vx_resp_aux_get_render_devices_t vx_resp_aux_get_render_devices_t = new vx_resp_aux_get_render_devices_t()

		vx_resp_aux_get_render_devices_t..ctor()
		ulong local10 = 0
		vx_resp_aux_get_render_devices_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_aux_get_render_devices_t.swigCPtr = local10
		return vx_resp_aux_get_render_devices_t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	static vx_resp_aux_get_capture_devices_t op_Implicit(vx_resp_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_aux_get_capture_devices(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_resp_aux_get_capture_devices_t vx_resp_aux_get_capture_devices_t = new vx_resp_aux_get_capture_devices_t()

		vx_resp_aux_get_capture_devices_t..ctor()
		ulong local10 = 0
		vx_resp_aux_get_capture_devices_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_aux_get_capture_devices_t.swigCPtr = local10
		return vx_resp_aux_get_capture_devices_t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	System.Int32 get_return_code()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_resp_base_t_return_code_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	System.Int32 get_status_code()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_resp_base_t_status_code_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	vx_req_base_t get_request()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_request_get(swigCPtr) //(HandleRef jarg1)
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

	Declaring Type: vx_resp_base_t
	vx_resp_connector_create_t as_vx_resp_connector_create()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_connector_create(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_resp_connector_create_t vx_resp_connector_create_t = new vx_resp_connector_create_t()

		vx_resp_connector_create_t..ctor()
		ulong local10 = 0
		vx_resp_connector_create_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_connector_create_t.swigCPtr = local10
		return vx_resp_connector_create_t



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	vx_resp_aux_get_render_devices_t as_vx_resp_aux_get_render_devices()

		if (constant1 == 0)
		endif
        
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_aux_get_render_devices(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean == False)
            goto INSN_183D0B0A0
        endif
		ulong local7 = 0
		return local7

		INSN_183D0B0A0:
		vx_resp_aux_get_render_devices_t vx_resp_aux_get_render_devices_t = new vx_resp_aux_get_render_devices_t()

		vx_resp_aux_get_render_devices_t..ctor()
		ulong local10 = 0
		vx_resp_aux_get_render_devices_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_aux_get_render_devices_t.swigCPtr = local10
		return vx_resp_aux_get_render_devices_t



	Generated Pseudocode:

	Declaring Type: vx_resp_base_t
	vx_resp_aux_get_capture_devices_t as_vx_resp_aux_get_capture_devices()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_resp_base_t_as_vx_resp_aux_get_capture_devices(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_resp_aux_get_capture_devices_t vx_resp_aux_get_capture_devices_t = new vx_resp_aux_get_capture_devices_t()

		vx_resp_aux_get_capture_devices_t..ctor()
		ulong local10 = 0
		vx_resp_aux_get_capture_devices_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_aux_get_capture_devices_t.swigCPtr = local10
		return vx_resp_aux_get_capture_devices_t


