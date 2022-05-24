Type: AsyncResult`1


	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void .ctor(System.AsyncCallback callback)

		base..ctor()
		ulong local3 = 0

		this.set_IsCompleted(local3) //(Boolean )

		System.Boolean isCompleted = base.IsCompleted
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	T get_Result()

		if ( == 0)
		    T _result = this._result
		    return _result
		endif
        



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void set_Result(T value)
		this._result = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.AsyncCallback get_Callback()
		System.AsyncCallback Callback = this.<Callback>k__BackingField
		return Callback



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void set_Callback(System.AsyncCallback value)
		this.<Callback>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Object get_AsyncState()
		System.Object AsyncState = this.<AsyncState>k__BackingField
		return AsyncState



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void set_AsyncState(System.Object value)
		this.<AsyncState>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Threading.WaitHandle get_AsyncWaitHandle()
		System.Threading.EventWaitHandle _waitHandle = this._waitHandle

		if (_waitHandle == 0)
		    System.Threading.EventWaitHandle eventWaitHandle = new System.Threading.EventWaitHandle()
		    ulong local4 = 0
		    System.Int32 1 = 1

		    eventWaitHandle..ctor(local4, 1) //(Boolean initialState, EventResetMode mode)
		    this._waitHandle = eventWaitHandle
		endif
        
		return _waitHandle



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Boolean get_CompletedSynchronously()
		System.Boolean CompletedSynchronously = this.<CompletedSynchronously>k__BackingField
		return CompletedSynchronously



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void set_CompletedSynchronously(System.Boolean value)
		this.<CompletedSynchronously>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Boolean get_IsCompleted()
		System.Boolean IsCompleted = this.<IsCompleted>k__BackingField
		return IsCompleted



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void set_IsCompleted(System.Boolean value)
		this.<IsCompleted>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void SetComplete(T result)

		System.Boolean isCompleted = this.get_IsCompleted()

		if (isCompleted == False)

		    this.set_Result(result) //(T )

		    this.set_IsCompleted(True) //(Boolean )

		    System.AsyncCallback callback = this.get_Callback()

		    if (callback != 0)

		        callback.Invoke(this) //(IAsyncResult ar)
		    endif
            

		    System.Threading.WaitHandle asyncWaitHandle = this.get_AsyncWaitHandle()

		    if (asyncWaitHandle == 0)
                goto INSN_182C2AB8D
            endif

		    System.Boolean boolean = asyncWaitHandle.Set()

		    INSN_182C2AB8D:
		    return
		    throw new System.NullReferenceException()
		endif
        
		throw new System.NullReferenceException()

		System.Type type = base.GetType()
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void SetComplete(System.Exception exception)

		System.Boolean isCompleted = this.get_IsCompleted()

		if (isCompleted == False)
		    this._exception = exception

		    this.set_IsCompleted(True) //(Boolean )

		    System.AsyncCallback callback = this.get_Callback()

		    if (callback != 0)

		        callback.Invoke(this) //(IAsyncResult ar)
		    endif
            

		    System.Threading.WaitHandle asyncWaitHandle = this.get_AsyncWaitHandle()

		    if (asyncWaitHandle == 0)
                goto INSN_182C2AA02
            endif

		    System.Boolean boolean = asyncWaitHandle.Set()

		    INSN_182C2AA02:
		    return
		    throw new System.NullReferenceException()
		endif
        
		throw new System.NullReferenceException()

		System.Type type = base.GetType()
		throw new System.NullReferenceException()

		System.String string = System.String.Concat()
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void SetCompletedSynchronously(T result)

		System.Boolean isCompleted = this.get_IsCompleted()

		if (isCompleted == False)

		    this.set_Result(result) //(T )

		    this.set_CompletedSynchronously(True) //(Boolean )

		    this.set_IsCompleted(True) //(Boolean )

		    System.AsyncCallback callback = this.get_Callback()

		    if (callback != 0)

		        callback.Invoke(this) //(IAsyncResult ar)
		    endif
            

		    System.Threading.WaitHandle asyncWaitHandle = this.get_AsyncWaitHandle()

		    if (asyncWaitHandle == 0)
                goto INSN_182C2AD36
            endif

		    System.Boolean boolean = asyncWaitHandle.Set()

		    INSN_182C2AD36:
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.AsyncResult`1
	System.Void Dispose()
		System.Threading.EventWaitHandle _waitHandle = this._waitHandle

		if (_waitHandle != 0)

		    _waitHandle.Dispose()
		    return
		endif
        
		return


