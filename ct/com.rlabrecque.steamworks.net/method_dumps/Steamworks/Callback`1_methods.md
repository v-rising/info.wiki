Type: Callback`1


	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	static Steamworks.Callback`1<T> Create(Steamworks.Callback`1/DispatchDelegate<T> func)
		Steamworks.Callback`1<T> callback = new Steamworks.Callback`1<T>()
		ulong local2 = 0

		callback..ctor(func, local2) //(DispatchDelegate , Boolean )
		return callback



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	static Steamworks.Callback`1<T> CreateGameServer(Steamworks.Callback`1/DispatchDelegate<T> func)
		Steamworks.Callback`1<T> callback = new Steamworks.Callback`1<T>()

		callback..ctor(func, True) //(DispatchDelegate , Boolean )
		return callback



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Void .ctor(Steamworks.Callback`1/DispatchDelegate<T> func, System.Boolean bGameServer)

		base..ctor()
		this.m_bGameServer = bGameServer

		base.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Void Finalize()

		this.Dispose()

		[instruction error - managed method being called is null]

		if (constant6 == 0)
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Void Dispose()

		if ( == 0)

		    System.GC.SuppressFinalize(this) //(Object obj)

		    if ( != 0)

		        this.Unregister()
		    endif
            
		    this.m_bDisposed = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Void Register(Steamworks.Callback`1/DispatchDelegate<T> func)

		if (func != 0)

		    if ( != 0)

		        this.Unregister()
		    endif
            
		    this.m_Func = func

		    Steamworks.CallbackDispatcher.Register(this) //(Callback cb)
		    this.m_bIsRegistered = True
		    return
		endif
        
		System.Exception exception = new System.Exception()

		exception..ctor("Callback function must not be null.") //(String message)



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Void Unregister()

		Steamworks.CallbackDispatcher.Unregister(this) //(Callback cb)
		this.m_bIsRegistered = False
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Boolean get_IsGameServer()
		System.Boolean m_bGameServer = this.m_bGameServer
		return m_bGameServer



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Type GetCallbackType()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()
		return typeFromHandle



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Void OnRunCallback(System.IntPtr pvParam)
		Steamworks.Callback`1/DispatchDelegate<T> m_Func = this.m_Func

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(pvParam, typeFromHandle) //(IntPtr ptr, Type structureType)
		local8 = object

		m_Func.Invoke(local8) //(T )

		Steamworks.CallbackDispatcher.ExceptionHandler()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Steamworks.Callback`1
	System.Void SetUnregistered()
		this.m_bIsRegistered = False
		return


