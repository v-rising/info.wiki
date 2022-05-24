Type: MessageHandler


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	System.Void .ctor(System.Boolean isForServerSocket, System.Int32 messageBufferAmount, System.Int32 bufferSize)

		base..ctor()
		this._IsForServerSocket = isForServerSocket
		this._BufferSize = bufferSize
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.NetMessage> queue = new System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.NetMessage>()

		queue..ctor(messageBufferAmount) //(Int32 capacity)
		this._NewMessages = queue
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray> queue2 = new System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray>()

		queue2..ctor(messageBufferAmount) //(Int32 capacity)
		this._FreeByteArrays = queue2
		ulong local7 = 0

		if (messageBufferAmount > 0)
		    System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray> _FreeByteArrays = this._FreeByteArrays

		    while (constant15 == 0)
		        ulong local9 = 0

		        ..ctor()

		        _FreeByteArrays.Enqueue(local9) //(T item)
		        local7 += 1
		    endwhile
            
		    goto INSN_18446D010
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	System.Int32 ReadMessagesOnConnection(Steamworks.HSteamNetConnection connectionID, System.Int32 maxMessagesRead)
		. = 18446744073709551614
		System.UInt32 local3 = connectionID.m_HSteamNetConnection
		ulong local5 = 0

		if (this._IsForServerSocket == False)
		    Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate _NewMessageCallback = Stunlock.Network.Steam.Wrapper.MessageHandler._NewMessageCallback
		else
		    Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate _NewMessageCallback2 = Stunlock.Network.Steam.Wrapper.MessageHandler._NewMessageCallback
		endif
        

		if (constant33 != 0)
            goto INSN_18446C87A
        endif
		return local25

		INSN_18446C87A:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	System.Boolean GetNextMessage(Stunlock.Network.Steam.Wrapper.NetMessage& message)
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.NetMessage> _NewMessages = this._NewMessages

		if ( != 0)

		    T t = .Dequeue()
		      = .
		      = .
		    message.Info = constant10
		    message. = 
		    message. = 
		    return True
		endif
        
		ulong local4 = 0
		message.Info = local4
		message. = local4
		message. = local4
		message. = local4
		message. = local4
		message.Data = local4
		message. = local4
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	System.Void ReturnToCache(Stunlock.Network.Steam.Wrapper.ByteArray messageData)
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray> _FreeByteArrays = this._FreeByteArrays

		_FreeByteArrays.Enqueue()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	Stunlock.Network.Steam.Wrapper.ByteArray GetByteArray(System.Int32 requiredSize)
		  = requiredSize.
		ulong local2 = 0

		if ( < il2cppMethodInfo)

		    UnityEngine.Debug.LogWarning("SteamNetworking - Had to increase default BufferSize in MessageHandler! Not good. All cached byte arrays might have to get resized") //(Object message)
		    requiredSize. = il2cppMethodInfo
		endif
        
		  = requiredSize.

		if ( == 0)
            goto INSN_18446C295
        endif

		T t = .Dequeue()

		if (t >= il2cppMethodInfo)
            goto INSN_18446C27A
        endif
		throw new System.MissingMethodException()
		ulong local7 = 0

		..ctor()

		INSN_18446C27A:
		this. = local7
		return this

		INSN_18446C295:

		if (constant32 != 0)
            goto INSN_18446C2B1
        endif

		INSN_18446C2B1:
		ulong local9 = 0

		..ctor()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	Steamworks.EResult SendMessage(Steamworks.HSteamNetConnection targetConnection, Stunlock.Network.Steam.Wrapper.ByteArray byteArray, System.Int32 byteCount, System.Boolean reliable)
		System.UInt32 local6 = targetConnection.m_HSteamNetConnection
		ulong local7 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf<System.Byte>()
		System.Int32 local9 = int32 * byteCount

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(local9) //(Int32 cb)

		System.Void* unsafeReadOnlyPtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafeReadOnlyPtr<System.Byte>()

		System.Buffer.MemoryCopy()

		if (this._IsForServerSocket == False)
		else
		endif
        

		System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)

		if (local12 != 0)
            goto INSN_18446CB4F
        endif
		return local31

		INSN_18446CB4F:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	static System.Void NewMessage(Stunlock.Network.Steam.Wrapper.SteamMessageInfo messageInfo, System.IntPtr dataArrayPtr)
		System.Int32 channel = messageInfo.Channel

		Stunlock.Network.Steam.Wrapper.ByteArray byteArray = .GetByteArray(dataArrayPtr) //(Int32 requiredSize)
		System.Int32 channel2 = messageInfo.Channel

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()

		System.Buffer.MemoryCopy()
		System.Int32 channel3 = messageInfo.Channel
		//UNKNOWN CLASS OFFSET READ HERE

		.Enqueue()
		return

		UnityEngine.Debug.LogError("NewMessage - No MessageHandler set when receiving package. This is a bug!") //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	static System.Void SingleNewMessage(Stunlock.Network.Steam.Wrapper.SteamMessageInfo messageInfo, System.IntPtr dataArrayPtr)
		System.Int32 channel = messageInfo.Channel

		Stunlock.Network.Steam.Wrapper.ByteArray byteArray = .GetByteArray(dataArrayPtr) //(Int32 requiredSize)
		System.Int32 channel2 = messageInfo.Channel

		System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeArrayUnsafeUtility.GetUnsafePtr<System.Byte>()

		System.Buffer.MemoryCopy()
		System.Int32 channel3 = messageInfo.Channel
		ulong local11 = 0

		..ctor()

		UnityEngine.Debug.LogError("SingleNewMessage - No MessageHandler set when receiving package. This is a bug!") //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	System.Void Dispose()
		ulong local1 = 0
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray> _FreeByteArrays = this._FreeByteArrays

		while ( > 0)

		    T t = .Dequeue()
		    throw new System.MissingMethodException()
		    System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.ByteArray> _FreeByteArrays2 = this._FreeByteArrays
		endwhile
        
		System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.NetMessage> _NewMessages = this._NewMessages

		if ( > 0)

		    T t2 = .Dequeue()
		      = .
		    throw new System.MissingMethodException()
		    System.Collections.Generic.Queue`1<Stunlock.Network.Steam.Wrapper.NetMessage> _NewMessages2 = this._NewMessages

		    if (_NewMessages2 == 0)
		    endwhile
            
		    goto INSN_18446C093
            
		else

		    if ( != 0)

		        T value = .Value
		          = .
		        throw new System.MissingMethodException()
		    endif
            
		    return
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.MessageHandler
	static System.Void .cctor()
		Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate newMessageCallbackDelegate = new Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate()
		newMessageCallbackDelegate.method_ptr = NewMessage
		newMessageCallbackDelegate.method = NewMessage
		Stunlock.Network.Steam.Wrapper.MessageHandler._NewMessageCallback = newMessageCallbackDelegate
		Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate newMessageCallbackDelegate2 = new Stunlock.Network.Steam.Wrapper.Native/NewMessageCallbackDelegate()
		newMessageCallbackDelegate2.method_ptr = SingleNewMessage
		newMessageCallbackDelegate2.method = SingleNewMessage
		 += 8
		Stunlock.Network.Steam.Wrapper.MessageHandler._NewMessageCallback = newMessageCallbackDelegate2


