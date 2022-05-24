Type: vx_evt_base_t


	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	System.Void .ctor(System.IntPtr cPtr, System.Boolean cMemoryOwn)

		base..ctor()
		ulong local4 = 0
		this.swigCMemOwn = cMemoryOwn

		[instruction error - managed method being called is null]
		this.swigCPtr = local4
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	System.Void Finalize()
		ulong local3 = 0

		this.Dispose(local3) //(Boolean disposing)

		[instruction error - managed method being called is null]

		if (constant4 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	System.Void Dispose()

		this.Dispose(True) //(Boolean disposing)

		System.GC.SuppressFinalize(this) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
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
            goto INSN_1834B2D39
        endif

		System.Threading.Monitor.Exit()

		INSN_1834B2D39:

		if (constant20 != 0)
            goto INSN_1834B2D4C
        endif
		return

		INSN_1834B2D4C:



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_account_login_state_change_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_account_login_state_change_t vx_evt_account_login_state_change_t = new vx_evt_account_login_state_change_t()

		    vx_evt_account_login_state_change_t..ctor()
		    ulong local14 = 0
		    vx_evt_account_login_state_change_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_account_login_state_change_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_buddy_presence_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_buddy_presence_t vx_evt_buddy_presence_t = new vx_evt_buddy_presence_t()

		    vx_evt_buddy_presence_t..ctor()
		    ulong local14 = 0
		    vx_evt_buddy_presence_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_buddy_presence_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_subscription_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_subscription_t vx_evt_subscription_t = new vx_evt_subscription_t()
		    ulong local14 = 0

		    vx_evt_subscription_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_message_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_message_t vx_evt_message_t = new vx_evt_message_t()
		    ulong local14 = 0

		    vx_evt_message_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_session_archive_message_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_session_archive_message_t vx_evt_session_archive_message_t = new vx_evt_session_archive_message_t()
		    ulong local14 = 0

		    vx_evt_session_archive_message_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_transcribed_message_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_transcribed_message_t vx_evt_transcribed_message_t = new vx_evt_transcribed_message_t()
		    ulong local14 = 0

		    vx_evt_transcribed_message_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_session_archive_query_end_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_session_archive_query_end_t vx_evt_session_archive_query_end_t = new vx_evt_session_archive_query_end_t()
		    ulong local14 = 0

		    vx_evt_session_archive_query_end_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_aux_audio_properties_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_aux_audio_properties_t vx_evt_aux_audio_properties_t = new vx_evt_aux_audio_properties_t()
		    ulong local13 = 0

		    vx_evt_aux_audio_properties_t.OnStartParsing(local13) //(SmallXmlParser parser)
		    ulong local14 = 0
		    vx_evt_aux_audio_properties_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_aux_audio_properties_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_media_stream_updated_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_media_stream_updated_t vx_evt_media_stream_updated_t = new vx_evt_media_stream_updated_t()

		    vx_evt_media_stream_updated_t..ctor()
		    ulong local14 = 0
		    vx_evt_media_stream_updated_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_media_stream_updated_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_text_stream_updated_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_text_stream_updated_t vx_evt_text_stream_updated_t = new vx_evt_text_stream_updated_t()
		    ulong local14 = 0

		    vx_evt_text_stream_updated_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_session_removed_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_session_removed_t vx_evt_session_removed_t = new vx_evt_session_removed_t()
		    ulong local14 = 0

		    vx_evt_session_removed_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_participant_added_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_participant_added_t vx_evt_participant_added_t = new vx_evt_participant_added_t()
		    ulong local14 = 0

		    vx_evt_participant_added_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_participant_removed_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_participant_removed_t vx_evt_participant_removed_t = new vx_evt_participant_removed_t()
		    ulong local14 = 0

		    vx_evt_participant_removed_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_participant_updated_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_participant_updated_t vx_evt_participant_updated_t = new vx_evt_participant_updated_t()
		    ulong local14 = 0

		    vx_evt_participant_updated_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_media_completion_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_media_completion_t vx_evt_media_completion_t = new vx_evt_media_completion_t()

		    vx_evt_media_completion_t..ctor()
		    ulong local14 = 0
		    vx_evt_media_completion_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_media_completion_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_user_to_user_message_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_user_to_user_message_t vx_evt_user_to_user_message_t = new vx_evt_user_to_user_message_t()
		    ulong local14 = 0

		    vx_evt_user_to_user_message_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_account_archive_message_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_account_archive_message_t vx_evt_account_archive_message_t = new vx_evt_account_archive_message_t()

		    vx_evt_account_archive_message_t..ctor()
		    ulong local14 = 0
		    vx_evt_account_archive_message_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_account_archive_message_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_account_archive_query_end_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_account_archive_query_end_t vx_evt_account_archive_query_end_t = new vx_evt_account_archive_query_end_t()

		    vx_evt_account_archive_query_end_t..ctor()
		    ulong local14 = 0
		    vx_evt_account_archive_query_end_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_account_archive_query_end_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_account_send_message_failed_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_account_send_message_failed_t vx_evt_account_send_message_failed_t = new vx_evt_account_send_message_failed_t()

		    vx_evt_account_send_message_failed_t..ctor()
		    ulong local14 = 0
		    vx_evt_account_send_message_failed_t.swigCMemOwn = False

		    [instruction error - managed method being called is null]
		    vx_evt_account_send_message_failed_t.swigCPtr = local14
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_tts_injection_started_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_tts_injection_started_t vx_evt_tts_injection_started_t = new vx_evt_tts_injection_started_t()
		    ulong local14 = 0

		    vx_evt_tts_injection_started_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_tts_injection_ended_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_tts_injection_ended_t vx_evt_tts_injection_ended_t = new vx_evt_tts_injection_ended_t()
		    ulong local14 = 0

		    vx_evt_tts_injection_ended_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	static vx_evt_tts_injection_failed_t op_Implicit(vx_evt_base_t t)
		System.Runtime.InteropServices.HandleRef swigCPtr = t.swigCPtr
		ulong local2 = 0
		ulong local10 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant16' (constant value of type System.IntPtr)}, local10) //(IntPtr value1, IntPtr value2)

		if (boolean == False)
		    vx_evt_tts_injection_failed_t vx_evt_tts_injection_failed_t = new vx_evt_tts_injection_failed_t()
		    ulong local14 = 0

		    vx_evt_tts_injection_failed_t..ctor({'constant16' (constant value of type System.IntPtr)}, local14) //(IntPtr cPtr, Boolean cMemoryOwn)
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_event_type get_type()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		return constant13



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_account_login_state_change_t as_vx_evt_account_login_state_change()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_account_login_state_change_t vx_evt_account_login_state_change_t = new vx_evt_account_login_state_change_t()

		vx_evt_account_login_state_change_t..ctor()
		ulong local16 = 0
		vx_evt_account_login_state_change_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_account_login_state_change_t.swigCPtr = local16
		return vx_evt_account_login_state_change_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_buddy_presence_t as_vx_evt_buddy_presence()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_buddy_presence_t vx_evt_buddy_presence_t = new vx_evt_buddy_presence_t()

		vx_evt_buddy_presence_t..ctor()
		ulong local16 = 0
		vx_evt_buddy_presence_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_buddy_presence_t.swigCPtr = local16
		return vx_evt_buddy_presence_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_subscription_t as_vx_evt_subscription()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_subscription_t vx_evt_subscription_t = new vx_evt_subscription_t()
		ulong local16 = 0

		vx_evt_subscription_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_subscription_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_message_t as_vx_evt_message()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_message_t vx_evt_message_t = new vx_evt_message_t()
		ulong local16 = 0

		vx_evt_message_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_message_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_session_archive_message_t as_vx_evt_session_archive_message()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_session_archive_message_t vx_evt_session_archive_message_t = new vx_evt_session_archive_message_t()
		ulong local16 = 0

		vx_evt_session_archive_message_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_session_archive_message_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_transcribed_message_t as_vx_evt_transcribed_message()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_transcribed_message_t vx_evt_transcribed_message_t = new vx_evt_transcribed_message_t()
		ulong local16 = 0

		vx_evt_transcribed_message_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_transcribed_message_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_session_archive_query_end_t as_vx_evt_session_archive_query_end()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_session_archive_query_end_t vx_evt_session_archive_query_end_t = new vx_evt_session_archive_query_end_t()
		ulong local16 = 0

		vx_evt_session_archive_query_end_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_session_archive_query_end_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_aux_audio_properties_t as_vx_evt_aux_audio_properties()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_aux_audio_properties_t vx_evt_aux_audio_properties_t = new vx_evt_aux_audio_properties_t()
		ulong local15 = 0

		vx_evt_aux_audio_properties_t.OnStartParsing(local15) //(SmallXmlParser parser)
		ulong local16 = 0
		vx_evt_aux_audio_properties_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_aux_audio_properties_t.swigCPtr = local16
		return vx_evt_aux_audio_properties_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_media_stream_updated_t as_vx_evt_media_stream_updated()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_media_stream_updated_t vx_evt_media_stream_updated_t = new vx_evt_media_stream_updated_t()

		vx_evt_media_stream_updated_t..ctor()
		ulong local16 = 0
		vx_evt_media_stream_updated_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_media_stream_updated_t.swigCPtr = local16
		return vx_evt_media_stream_updated_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_text_stream_updated_t as_vx_evt_text_stream_updated()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_text_stream_updated_t vx_evt_text_stream_updated_t = new vx_evt_text_stream_updated_t()
		ulong local16 = 0

		vx_evt_text_stream_updated_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_text_stream_updated_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_session_removed_t as_vx_evt_session_removed()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_session_removed_t vx_evt_session_removed_t = new vx_evt_session_removed_t()
		ulong local16 = 0

		vx_evt_session_removed_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_session_removed_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_participant_added_t as_vx_evt_participant_added()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_participant_added_t vx_evt_participant_added_t = new vx_evt_participant_added_t()
		ulong local16 = 0

		vx_evt_participant_added_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_participant_added_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_participant_removed_t as_vx_evt_participant_removed()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_participant_removed_t vx_evt_participant_removed_t = new vx_evt_participant_removed_t()
		ulong local16 = 0

		vx_evt_participant_removed_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_participant_removed_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_participant_updated_t as_vx_evt_participant_updated()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_participant_updated_t vx_evt_participant_updated_t = new vx_evt_participant_updated_t()
		ulong local16 = 0

		vx_evt_participant_updated_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_participant_updated_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_media_completion_t as_vx_evt_media_completion()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_media_completion_t vx_evt_media_completion_t = new vx_evt_media_completion_t()

		vx_evt_media_completion_t..ctor()
		ulong local16 = 0
		vx_evt_media_completion_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_media_completion_t.swigCPtr = local16
		return vx_evt_media_completion_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_user_to_user_message_t as_vx_evt_user_to_user_message()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_user_to_user_message_t vx_evt_user_to_user_message_t = new vx_evt_user_to_user_message_t()
		ulong local16 = 0

		vx_evt_user_to_user_message_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_user_to_user_message_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_account_archive_message_t as_vx_evt_account_archive_message()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_account_archive_message_t vx_evt_account_archive_message_t = new vx_evt_account_archive_message_t()

		vx_evt_account_archive_message_t..ctor()
		ulong local16 = 0
		vx_evt_account_archive_message_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_account_archive_message_t.swigCPtr = local16
		return vx_evt_account_archive_message_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_account_archive_query_end_t as_vx_evt_account_archive_query_end()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_account_archive_query_end_t vx_evt_account_archive_query_end_t = new vx_evt_account_archive_query_end_t()

		vx_evt_account_archive_query_end_t..ctor()
		ulong local16 = 0
		vx_evt_account_archive_query_end_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_account_archive_query_end_t.swigCPtr = local16
		return vx_evt_account_archive_query_end_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_account_send_message_failed_t as_vx_evt_account_send_message_failed()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_account_send_message_failed_t vx_evt_account_send_message_failed_t = new vx_evt_account_send_message_failed_t()

		vx_evt_account_send_message_failed_t..ctor()
		ulong local16 = 0
		vx_evt_account_send_message_failed_t.swigCMemOwn = False

		[instruction error - managed method being called is null]
		vx_evt_account_send_message_failed_t.swigCPtr = local16
		return vx_evt_account_send_message_failed_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_tts_injection_started_t as_vx_evt_tts_injection_started()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_tts_injection_started_t vx_evt_tts_injection_started_t = new vx_evt_tts_injection_started_t()
		ulong local16 = 0

		vx_evt_tts_injection_started_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_tts_injection_started_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_tts_injection_ended_t as_vx_evt_tts_injection_ended()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_tts_injection_ended_t vx_evt_tts_injection_ended_t = new vx_evt_tts_injection_ended_t()
		ulong local16 = 0

		vx_evt_tts_injection_ended_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_tts_injection_ended_t



	Generated Pseudocode:

	Declaring Type: vx_evt_base_t
	vx_evt_tts_injection_failed_t as_vx_evt_tts_injection_failed()
		System.Runtime.InteropServices.HandleRef swigCPtr = this.swigCPtr
		ulong local11 = 0

		System.Boolean boolean = System.IntPtr.op_Equality({'constant15' (constant value of type System.IntPtr)}, local11) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    ulong local13 = 0
		    return local13
		endif
        
		vx_evt_tts_injection_failed_t vx_evt_tts_injection_failed_t = new vx_evt_tts_injection_failed_t()
		ulong local16 = 0

		vx_evt_tts_injection_failed_t..ctor({'constant15' (constant value of type System.IntPtr)}, local16) //(IntPtr cPtr, Boolean cMemoryOwn)
		return vx_evt_tts_injection_failed_t


