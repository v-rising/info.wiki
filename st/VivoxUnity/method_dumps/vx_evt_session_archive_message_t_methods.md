Type: vx_evt_session_archive_message_t


	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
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

		        VivoxCoreInstancePINVOKE.delete_vx_evt_session_archive_message_t(swigCPtr) //(HandleRef jarg1)
		    endif
            
		    ulong local11 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local11
		endif
        

		if ( == 0)
            goto INSN_183D00D5D
        endif

		System.Threading.Monitor.Exit()

		INSN_183D00D5D:

		if (constant15 != 0)
            goto INSN_183D00D72
        endif
		return

		INSN_183D00D72:



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.String get_session_handle()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_session_handle_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.String get_query_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_query_id_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.String get_time_stamp()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_time_stamp_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.String get_participant_uri()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_participant_uri_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.String get_message_body()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_message_body_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.String get_message_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_message_id_get(swigCPtr) //(HandleRef jarg1)
		return string



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.Int32 get_is_current_user()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.Int32 int32 = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_is_current_user_get(swigCPtr) //(HandleRef jarg1)
		return int32



	Generated Pseudocode:

	Declaring Type: vx_evt_session_archive_message_t
	System.String get_language()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr

		System.String string = VivoxCoreInstancePINVOKE.vx_evt_session_archive_message_t_language_get(swigCPtr) //(HandleRef jarg1)
		return string


