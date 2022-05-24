Type: vx_evt_participant_updated_t


	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_evt_participant_updated_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_183D006FD
        endif

		System.Threading.Monitor.Exit()

		INSN_183D006FD:

		if (constant15 != 0)
            goto INSN_183D00712
        endif
		return

		INSN_183D00712:



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.String get_session_handle()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_session_handle_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.String get_participant_uri()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_participant_uri_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Int32 get_is_moderator_muted()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_is_moderator_muted_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Int32 get_is_speaking()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_is_speaking_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Int32 get_volume()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_volume_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Double get_energy()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Double double = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_energy_get(swigCPtr) //(HandleRef jarg1)
		return double



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Int32 get_active_media()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_active_media_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Int32 get_is_muted_for_me()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_is_muted_for_me_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Int32 get_has_unavailable_capture_device()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_has_unavailable_capture_device_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_evt_participant_updated_t
	System.Int32 get_has_unavailable_render_device()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_participant_updated_t_has_unavailable_render_device_get(swigCPtr) //(HandleRef jarg1)
		return int32


