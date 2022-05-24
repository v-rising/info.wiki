Type: vx_evt_account_archive_query_end_t


	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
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
            goto INSN_1834B1759
        endif

		System.Threading.Monitor.Exit()

		INSN_1834B1759:

		if (constant20 != 0)
            goto INSN_1834B176C
        endif
		return

		INSN_1834B176C:



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.String get_account_handle()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.String get_query_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.Int32 get_return_code()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.Int32 get_status_code()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.String get_first_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.String get_last_id()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.UInt32 get_first_index()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_account_archive_query_end_t
	System.UInt32 get_count()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13


