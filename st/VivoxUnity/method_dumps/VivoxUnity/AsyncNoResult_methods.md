Type: AsyncNoResult


	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void .ctor(System.AsyncCallback callback)

		base..ctor()
		this.<Callback>k__BackingField = callback
		this.<CompletedSynchronously>k__BackingField = False
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.AsyncCallback get_Callback()
		System.AsyncCallback Callback = this.<Callback>k__BackingField
		return Callback



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void set_Callback(System.AsyncCallback value)
		this.<Callback>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Object get_AsyncState()
		System.Object AsyncState = this.<AsyncState>k__BackingField
		return AsyncState



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Threading.WaitHandle get_AsyncWaitHandle()

		if (constant1 == 0)
		endif
        
		System.Threading.EventWaitHandle _waitHandle = this._waitHandle

		if (_waitHandle != 0)
            goto INSN_181962C2C
        endif
		System.Threading.EventWaitHandle eventWaitHandle = new System.Threading.EventWaitHandle()
		ulong local4 = 0
		System.Int32 1 = 1

		eventWaitHandle..ctor(local4, 1) //(Boolean initialState, EventResetMode mode)
		this._waitHandle = eventWaitHandle
		System.Threading.EventWaitHandle _waitHandle2 = this._waitHandle

		INSN_181962C2C:
		return _waitHandle2



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void CheckForError()

		if (this._exception == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Boolean get_CompletedSynchronously()
		System.Boolean CompletedSynchronously = this.<CompletedSynchronously>k__BackingField
		return CompletedSynchronously



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void set_CompletedSynchronously(System.Boolean value)
		this.<CompletedSynchronously>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Boolean get_IsCompleted()
		System.Boolean IsCompleted = this.<IsCompleted>k__BackingField
		return IsCompleted



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void set_IsCompleted(System.Boolean value)
		this.<IsCompleted>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void SetComplete()

		if (this.<IsCompleted>k__BackingField == False)
		    System.AsyncCallback Callback = this.<Callback>k__BackingField
		    this.<IsCompleted>k__BackingField = True

		    if (Callback != 0)

		        Callback.Invoke(this) //(IAsyncResult ar)
		    endif
            

		    if (constant6 != 0)
                goto INSN_181962A38
            endif

		    INSN_181962A38:
		    System.Threading.EventWaitHandle _waitHandle = this._waitHandle

		    if (_waitHandle != 0)
                goto INSN_181962A76
            endif
		    System.Threading.EventWaitHandle eventWaitHandle = new System.Threading.EventWaitHandle()
		    ulong local6 = 0
		    System.Int32 1 = 1

		    eventWaitHandle..ctor(local6, 1) //(Boolean initialState, EventResetMode mode)
		    this._waitHandle = eventWaitHandle

		    INSN_181962A76:

		    if (eventWaitHandle == 0)
                goto INSN_181962ACA
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local7 = 0

		    if (eventWaitHandle == 0)
                goto INSN_181962ACA
            endif

		    System.Boolean boolean = eventWaitHandle.Set()
		    return

		    INSN_181962ACA:
		    return
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void SetComplete(System.Exception exception)

		if (this.<IsCompleted>k__BackingField == False)
		    this._exception = exception

		    this.SetComplete()
		    return
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncNoResult
	System.Void Dispose()
		System.Threading.EventWaitHandle _waitHandle = this._waitHandle

		if (_waitHandle != 0)

		    _waitHandle.Dispose()
		    return
		endif
        
		return


