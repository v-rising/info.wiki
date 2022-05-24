Type: vx_evt_account_archive_message_t


	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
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
		    endif
            
		    ulong local17 = 0

		    [instruction error - managed method being called is null]
		    this.swigCPtr = local17
		endif
        

		if ( == 0)
            goto INSN_18198F5A9
        endif

		System.Threading.Monitor.Exit()

		INSN_18198F5A9:

		if (constant20 != 0)
            goto INSN_18198F5BC
        endif
		return

		INSN_18198F5BC:



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_account_handle()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_query_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_time_stamp()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_channel_uri()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_participant_uri()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.Int32 get_is_inbound()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_message_body()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_message_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_message_t
	System.String get_language()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13


