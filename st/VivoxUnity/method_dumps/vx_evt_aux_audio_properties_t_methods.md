Type: vx_evt_aux_audio_properties_t


	Generated Pseudocode:

	Declaring Type: vx_evt_aux_audio_properties_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base.FlushToDisk()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_aux_audio_properties_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_aux_audio_properties_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_aux_audio_properties_t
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
            goto INSN_181991159
        endif

		System.Threading.Monitor.Exit()

		INSN_181991159:

		if (constant20 != 0)
            goto INSN_18199116C
        endif
		return

		INSN_18199116C:



	Generated Pseudocode:

	Declaring Type: vx_evt_aux_audio_properties_t
	System.Double get_mic_energy()

		if (constant1 == 0)
		endif
        
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return swigCPtr



	Generated Pseudocode:

	Declaring Type: vx_evt_aux_audio_properties_t
	System.Double get_speaker_energy()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return swigCPtr


