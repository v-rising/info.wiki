Type: vx_evt_tts_injection_started_t


	Generated Pseudocode:

	Declaring Type: vx_evt_tts_injection_started_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_tts_injection_started_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_tts_injection_started_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_tts_injection_started_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_evt_tts_injection_started_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_1855EDEFD
        endif

		System.Threading.Monitor.Exit()

		INSN_1855EDEFD:

		if (constant15 != 0)
            goto INSN_1855EDF12
        endif
		return

		INSN_1855EDF12:



	Generated Pseudocode:

	Declaring Type: vx_evt_tts_injection_started_t
	System.UInt32 get_num_consumers()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.UInt32 uInt32 = VivoxCoreInstancePINVOKE.vx_evt_tts_injection_started_t_num_consumers_get(swigCPtr) //(HandleRef jarg1)
		return uInt32



	Generated Pseudocode:

	Declaring Type: vx_evt_tts_injection_started_t
	System.UInt32 get_utterance_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.UInt32 uInt32 = VivoxCoreInstancePINVOKE.vx_evt_tts_injection_started_t_utterance_id_get(swigCPtr) //(HandleRef jarg1)
		return uInt32



	Generated Pseudocode:

	Declaring Type: vx_evt_tts_injection_started_t
	System.Double get_utterance_duration()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Double double = VivoxCoreInstancePINVOKE.vx_evt_tts_injection_started_t_utterance_duration_get(swigCPtr) //(HandleRef jarg1)
		return double


