Type: CallResult`1


	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	static Steamworks.CallResult`1<T> Create(Steamworks.CallResult`1/APIDispatchDelegate<T> func)
		Steamworks.CallResult`1<T> callResult = new Steamworks.CallResult`1<T>()

		callResult..ctor(func) //(APIDispatchDelegate )
		return callResult



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Void .ctor(Steamworks.CallResult`1/APIDispatchDelegate<T> func)
		Steamworks.SteamAPICall_t invalid = Steamworks.SteamAPICall_t.Invalid
		this.m_hAPICall = invalid

		base..ctor()
		this.m_Func = func



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Void Finalize()

		this.Dispose()

		[instruction error - managed method being called is null]

		if (constant6 == 0)
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Void Dispose()

		if ( == 0)

		    System.GC.SuppressFinalize(this) //(Object obj)

		    this.Cancel()
		    this.m_bDisposed = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Void Set(Steamworks.SteamAPICall_t hAPICall, Steamworks.CallResult`1/APIDispatchDelegate<T> func)

		if (func != 0)
		    this.m_Func = func
		endif
        

		if ( == 0)
            goto INSN_182B5DC75
        endif
		Steamworks.SteamAPICall_t m_hAPICall = this.m_hAPICall
		Steamworks.SteamAPICall_t invalid = Steamworks.SteamAPICall_t.Invalid

		System.Boolean boolean = Steamworks.SteamAPICall_t.op_Inequality(m_hAPICall, invalid) //(SteamAPICall_t x, SteamAPICall_t y)

		if (boolean == False)
            goto INSN_182B5DBF4
        endif
		Steamworks.SteamAPICall_t m_hAPICall2 = this.m_hAPICall

		Steamworks.CallbackDispatcher.Unregister(m_hAPICall2, this) //(SteamAPICall_t asyncCall, CallResult cr)

		INSN_182B5DBF4:
		this.m_hAPICall = hAPICall
		Steamworks.SteamAPICall_t invalid2 = Steamworks.SteamAPICall_t.Invalid

		System.Boolean boolean2 = Steamworks.SteamAPICall_t.op_Inequality(hAPICall, invalid2) //(SteamAPICall_t x, SteamAPICall_t y)

		if (boolean2 == False)
            goto INSN_182B5DC65
        endif

		Steamworks.CallbackDispatcher.Register(hAPICall, this) //(SteamAPICall_t asyncCall, CallResult cr)

		INSN_182B5DC65:
		return

		INSN_182B5DC75:
		System.Exception exception = new System.Exception()

		exception..ctor("CallResult function was null, you must either set it in the CallResult Constructor or via Set()") //(String message)



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Boolean IsActive()
		Steamworks.SteamAPICall_t m_hAPICall = this.m_hAPICall
		Steamworks.SteamAPICall_t invalid = Steamworks.SteamAPICall_t.Invalid

		System.Boolean boolean = Steamworks.SteamAPICall_t.op_Inequality(m_hAPICall, invalid) //(SteamAPICall_t x, SteamAPICall_t y)
		return boolean



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Void Cancel()

		System.Boolean isActive = this.IsActive()

		if (isActive != False)
		    Steamworks.SteamAPICall_t m_hAPICall = this.m_hAPICall

		    Steamworks.CallbackDispatcher.Unregister(m_hAPICall, this) //(SteamAPICall_t asyncCall, CallResult cr)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Void OnRunCallResult(System.IntPtr pvParam, System.Boolean bFailed, System.UInt64 hSteamAPICall_)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (Type != 0)
		    Steamworks.CallResult`1/APIDispatchDelegate<T> m_Func = this.m_Func
		      = this.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(pvParam, typeFromHandle) //(IntPtr ptr, Type structureType)
		      = object.
		      = pvParam.

		    if ( == 1)
		    endif
            
		      = typeFromHandle.
		    local13 = object
		      = local13.
		    local14 = object

		    Steamworks.CallbackDispatcher.ExceptionHandler()
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.CallResult`1
	System.Void SetUnregistered()
		Steamworks.SteamAPICall_t invalid = Steamworks.SteamAPICall_t.Invalid
		this.m_hAPICall = invalid
		return


