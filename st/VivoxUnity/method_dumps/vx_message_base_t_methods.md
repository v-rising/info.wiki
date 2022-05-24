Type: vx_message_base_t


	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	System.Void Finalize()

		this.Dispose()

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	System.Void Dispose()
		ulong local2 = 0
		ulong local3 = 0

		System.Boolean vx_initialized = VivoxCoreInstance.vx_initialized

		if (vx_initialized != False)

		    System.Threading.Monitor.Enter(this, local2) //(Object obj, Boolean& lockTaken)
		    ulong local7 = 0
		    System.IntPtr m_handle = this.swigCPtr.m_handle

		    System.Boolean boolean = System.IntPtr.op_Inequality(m_handle, local7) //(IntPtr value1, IntPtr value2)

		    if (boolean != False)

		        if (this.swigCMemOwn != False)
		            this.swigCMemOwn = False
		            System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		            VivoxCoreInstancePINVOKE.delete_vx_message_base_t(swigCPtr) //(HandleRef jarg1)
		        endif
                
		        ulong local12 = 0

		        [instruction error - managed method being called is null]
		        this.swigCPtr = local12
		    endif
            

		    System.GC.SuppressFinalize(this) //(Object obj)

		    if ( == 0)
                goto INSN_183D033BA
            endif

		    System.Threading.Monitor.Exit()

		    INSN_183D033BA:

		    if (constant29 != 0)
                goto INSN_183D033CF
            endif
		endif
        
		return

		INSN_183D033CF:



	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	static vx_resp_base_t op_Implicit(vx_message_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_message_base_t_as_resp_base(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_resp_base_t vx_resp_base_t = new vx_resp_base_t()

		vx_resp_base_t..ctor()
		ulong local10 = 0
		vx_resp_base_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_base_t.swigCPtr = local10
		return vx_resp_base_t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	static vx_evt_base_t op_Implicit(vx_message_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_message_base_t_as_evt_base(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_evt_base_t vx_evt_base_t = new vx_evt_base_t()
		ulong local10 = 0

		vx_evt_base_t..ctor(intPtr, local10) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_base_t
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	vx_message_type get_type()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_message_base_t_type_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	vx_resp_base_t as_resp_base()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_message_base_t_as_resp_base(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_resp_base_t vx_resp_base_t = new vx_resp_base_t()

		vx_resp_base_t..ctor()
		ulong local10 = 0
		vx_resp_base_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_resp_base_t.swigCPtr = local10
		return vx_resp_base_t



	Generated Pseudocode:

	Declaring Type: vx_message_base_t
	vx_evt_base_t as_evt_base()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.IntPtr intPtr = VivoxCoreInstancePINVOKE.vx_message_base_t_as_evt_base(swigCPtr) //(HandleRef jarg1)
		ulong local5 = 0

		System.Boolean boolean = intPtr.Equals(local5) //(Object obj)

		if (boolean != False)
		    ulong local7 = 0
		    return local7
		endif
        
		vx_evt_base_t vx_evt_base_t = new vx_evt_base_t()
		ulong local10 = 0

		vx_evt_base_t..ctor(intPtr, local10) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_base_t


