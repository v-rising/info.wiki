Type: CallbackDispatcher


	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void ExceptionHandler(System.Exception e)

		UnityEngine.Debug.LogException(e) //(Exception exception)
		return



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Boolean get_IsInitialized()
		System.Boolean local0 = "{il2cpp field on {'constant10' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StaticFieldsPtr)}, offset 0x28}" > 0
		return local0



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void Initialize()
		ulong local1 = 0
		System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		System.Threading.Monitor.Enter(m_sync, local1) //(Object obj, Boolean& lockTaken)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CallbackMsg_t' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(int32) //(Int32 cb)
		Steamworks.CallbackDispatcher.m_pCallbackMsg = intPtr

		if ( != 0)

		    System.Threading.Monitor.Exit(m_sync) //(Object obj)
		endif
        

		if (constant53 != 0)
            goto INSN_183750088
        endif
		return

		INSN_183750088:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void Shutdown()
		ulong local1 = 0
		System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		System.Threading.Monitor.Enter(m_sync, local1) //(Object obj, Boolean& lockTaken)
		ulong local4 = 0

		Steamworks.CallbackDispatcher.UnregisterAll()
		System.IntPtr m_pCallbackMsg = Steamworks.CallbackDispatcher.m_pCallbackMsg

		System.Runtime.InteropServices.Marshal.FreeHGlobal(m_pCallbackMsg) //(IntPtr hglobal)
		Steamworks.CallbackDispatcher.m_pCallbackMsg = local1

		if ( != 0)

		    System.Threading.Monitor.Exit(m_sync) //(Object obj)
		endif
        

		if (constant37 != 0)
            goto INSN_183751379
        endif
		return

		INSN_183751379:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void Register(Steamworks.Callback cb)
		ulong local3 = 0

		System.Type callbackType = cb.GetCallbackType()

		System.Int32 callbackIdentity = Steamworks.CallbackIdentities.GetCallbackIdentity(callbackType) //(Type callbackStruct)

		System.Boolean isGameServer = cb.IsGameServer

		if (isGameServer != False)
		     += 8
		else
		endif
        
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> m_registeredCallbacks = Steamworks.CallbackDispatcher.m_registeredCallbacks
		System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		System.Threading.Monitor.Enter()

		System.Boolean boolean = m_registeredCallbacks.TryGetValue(callbackIdentity, local3) //(TKey key, TValue& value)

		if (boolean != False)
            goto INSN_1837504C0
        endif
		System.Collections.Generic.List`1<Steamworks.Callback> list = new System.Collections.Generic.List`1<Steamworks.Callback>()

		list..ctor()
		throw new System.NullReferenceException()

		INSN_1837504C0:

		list.Add(cb) //(T item)

		if ( == 0)
            goto INSN_1837504FD
        endif

		System.Threading.Monitor.Exit(m_sync) //(Object obj)

		INSN_1837504FD:

		if (constant41 != 0)
            goto INSN_183750520
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183750520:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void Register(Steamworks.SteamAPICall_t asyncCall, Steamworks.CallResult cr)
		ulong local3 = 0
		System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		System.Threading.Monitor.Enter(m_sync, local3) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults = Steamworks.CallbackDispatcher.m_registeredCallResults

		System.Boolean boolean = m_registeredCallResults.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.List`1<Steamworks.CallResult> list = new System.Collections.Generic.List`1<Steamworks.CallResult>()

		    list..ctor()
		    System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults2 = Steamworks.CallbackDispatcher.m_registeredCallResults
		    throw new System.NullReferenceException()
		endif
        

		local3.Add(cr) //(T item)

		if ( == 0)
            goto INSN_1837502C3
        endif

		System.Threading.Monitor.Exit(m_sync) //(Object obj)

		INSN_1837502C3:

		if (constant51 != 0)
            goto INSN_1837502ED
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1837502ED:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void Unregister(Steamworks.Callback cb)
		ulong local3 = 0

		System.Type callbackType = cb.GetCallbackType()

		System.Int32 callbackIdentity = Steamworks.CallbackIdentities.GetCallbackIdentity(callbackType) //(Type callbackStruct)

		System.Boolean isGameServer = cb.IsGameServer

		if (isGameServer != False)
		     += 8
		else
		endif
        
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> m_registeredCallbacks = Steamworks.CallbackDispatcher.m_registeredCallbacks
		System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		System.Threading.Monitor.Enter()

		System.Boolean boolean = m_registeredCallbacks.TryGetValue(callbackIdentity, local3) //(TKey key, TValue& value)

		if (boolean == False)
            goto INSN_183752045
        endif

		System.Boolean boolean2 = local3.Remove(cb) //(T item)

		if ( != 0)
            goto INSN_183752045
        endif

		System.Boolean boolean3 = m_registeredCallbacks.Remove(callbackIdentity) //(TKey key)

		INSN_183752045:

		if ( == 0)
            goto INSN_183752065
        endif

		System.Threading.Monitor.Exit(m_sync) //(Object obj)

		INSN_183752065:

		if (constant40 != 0)
            goto INSN_183752087
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183752087:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void Unregister(Steamworks.SteamAPICall_t asyncCall, Steamworks.CallResult cr)
		ulong local3 = 0
		System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		System.Threading.Monitor.Enter(m_sync, local3) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults = Steamworks.CallbackDispatcher.m_registeredCallResults

		System.Boolean boolean = m_registeredCallResults.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = local3.Remove(cr) //(T item)

		    if ( == 0)
		        System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults2 = Steamworks.CallbackDispatcher.m_registeredCallResults

		        System.Boolean boolean3 = m_registeredCallResults2.Remove()
		    endif
            

		    if ( == 0)
                goto INSN_183751E47
            endif

		    System.Threading.Monitor.Exit(m_sync) //(Object obj)

		    INSN_183751E47:

		    if (constant50 != 0)
                goto INSN_183751E76
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_183751E76:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void UnregisterAll()
		. = 18446744073709551614
		ulong local0 = 0
		ulong local1 = 0
		System.Collections.Generic.List`1<Steamworks.Callback> list = new System.Collections.Generic.List`1<Steamworks.Callback>()

		list..ctor()
		System.Collections.Generic.List`1<Steamworks.CallResult> list2 = new System.Collections.Generic.List`1<Steamworks.CallResult>()

		list2..ctor()
		System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		System.Threading.Monitor.Enter(m_sync, local1) //(Object obj, Boolean& lockTaken)
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> m_registeredCallbacks = Steamworks.CallbackDispatcher.m_registeredCallbacks

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    list.AddRange(local0) //(IEnumerable`1 collection)
		endif
        
		local1 += 1

		.Dispose()

		if (constant57 != 0)
            goto INSN_183751BB7
        endif

		if (local1 == 0)
            goto INSN_183751714
        endif
		System.Int32 -1 = 4294967295

		INSN_183751714:
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> m_registeredCallbacks2 = Steamworks.CallbackDispatcher.m_registeredCallbacks

		m_registeredCallbacks2.Clear()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> m_registeredGameServerCallbacks = Steamworks.CallbackDispatcher.m_registeredGameServerCallbacks

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current2 = enumerator2.current

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1837517E4
        endif

		list.AddRange(local0) //(IEnumerable`1 collection)

		INSN_1837517E4:
		local12 += 1

		.Dispose()

		if (constant84 != 0)
            goto INSN_183751BC8
        endif

		if (local12 == 0)
            goto INSN_183751847
        endif
		System.Int32 local20 = local12 - 1

		INSN_183751847:
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> m_registeredGameServerCallbacks2 = Steamworks.CallbackDispatcher.m_registeredGameServerCallbacks

		m_registeredGameServerCallbacks2.Clear()
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults = Steamworks.CallbackDispatcher.m_registeredCallResults

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator3 = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current3 = enumerator3.current

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_18375192A
        endif

		list2.AddRange(local0) //(IEnumerable`1 collection)

		INSN_18375192A:
		local20 += 1

		.Dispose()

		if (constant110 != 0)
            goto INSN_183751BD9
        endif

		if (local20 == 0)
            goto INSN_183751990
        endif
		System.Int32 local28 = local20 - 1
		local20 = local28
		if ( == 231) local20 = local28

		INSN_183751990:
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults2 = Steamworks.CallbackDispatcher.m_registeredCallResults

		m_registeredCallResults2.Clear()

		System.Collections.Generic.List`1/Enumerator<T> enumerator4 = .GetEnumerator()

		System.Boolean boolean4 = .MoveNext()

		if (boolean4 == False)
            goto INSN_183751A45
        endif

		System.Boolean boolean5 = local0.System.IConvertible.ToBoolean()

		INSN_183751A45:
		local20 += 1

		.Dispose()

		if (constant135 != 0)
            goto INSN_183751BEA
        endif

		if (local20 == 0)
            goto INSN_183751AA3
        endif
		System.Int32 local35 = local20 - 1
		local20 = local35
		if ( == 288) local20 = local35

		INSN_183751AA3:

		System.Collections.Generic.List`1/Enumerator<T> enumerator5 = .GetEnumerator()

		System.Boolean boolean6 = .MoveNext()

		if (boolean6 == False)
            goto INSN_183751B1B
        endif

		System.String string = local0.ToString()

		INSN_183751B1B:
		local20 += 1

		.Dispose()

		if (constant151 != 0)
            goto INSN_183751BFB
        endif

		if (local20 == 0)
            goto INSN_183751B71
        endif
		System.Int32 local41 = local20 - 1

		if ( != 345)
            goto INSN_183751B71
        endif

		INSN_183751B71:

		if ( == 0)
            goto INSN_183751B94
        endif

		System.Threading.Monitor.Exit(m_sync) //(Object obj)

		INSN_183751B94:

		if (constant157 != 0)
            goto INSN_183751C2E
        endif
		return
		throw new System.NullReferenceException()

		INSN_183751BB7:
		throw new System.NullReferenceException()

		INSN_183751BC8:
		throw new System.NullReferenceException()

		INSN_183751BD9:
		throw new System.NullReferenceException()

		INSN_183751BEA:
		throw new System.NullReferenceException()

		INSN_183751BFB:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183751C2E:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void RunFrame(System.Boolean isGameServer)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0

		if (isGameServer != False)

		    System.Int32 int32 = Steamworks.NativeMethods.SteamGameServer_GetHSteamPipe()
		else

		    System.Int32 int322 = Steamworks.NativeMethods.SteamAPI_GetHSteamPipe()
		endif
        

		if (isGameServer == False)
            goto INSN_183750832
        endif
		 += 8

		INSN_183750832:
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> m_registeredCallbacks = Steamworks.CallbackDispatcher.m_registeredCallbacks
		System.IntPtr m_pCallbackMsg = Steamworks.CallbackDispatcher.m_pCallbackMsg
		System.IntPtr m_pCallbackMsg2 = Steamworks.CallbackDispatcher.m_pCallbackMsg

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'CallbackMsg_t' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(m_pCallbackMsg2, typeFromHandle) //(IntPtr ptr, Type structureType)
		local32 = object

		if (local32 != 703)

		    System.Boolean boolean = m_registeredCallbacks.TryGetValue()

		    if (boolean == False)
                goto INSN_183751007
            endif
		    System.Object m_sync = Steamworks.CallbackDispatcher.m_sync

		    System.Threading.Monitor.Enter()
		    System.Collections.Generic.List`1<Steamworks.Callback> list = new System.Collections.Generic.List`1<Steamworks.Callback>()

		    list..ctor(local4) //(IEnumerable`1 collection)
		    local6 += 1

		    if ( != 0)

		        System.Threading.Monitor.Exit(m_sync) //(Object obj)
		    endif
            

		    if (local5 != 0)
                goto INSN_18375112B
            endif

		    if (local6 == 0)
                goto INSN_183750B19
            endif
		    System.Int32 -1 = 4294967295

		    INSN_183750B19:

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 == False)
                goto INSN_183750B9E
            endif

		    System.TypeCode typeCode = local4.GetTypeCode()

		    INSN_183750B9E:
		    local40 += 1

		    .Dispose()

		    if (local5 != 0)
                goto INSN_183751145
            endif

		    if (local40 == 0)
                goto INSN_183751007
            endif
		    System.Int32 local46 = local40 - 1

		    if ( != 451)
                goto INSN_183751007
            endif
		else

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'SteamAPICallCompleted_t' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Object object2 = System.Runtime.InteropServices.Marshal.PtrToStructure()
		    local51 = object2

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal()

		    System.Boolean boolean3 = Steamworks.NativeMethods.SteamAPI_ManualDispatch_GetAPICallResult()

		    if (boolean3 != False)
		        System.Object m_sync2 = Steamworks.CallbackDispatcher.m_sync

		        System.Threading.Monitor.Enter()
		        System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults = Steamworks.CallbackDispatcher.m_registeredCallResults

		        System.Boolean boolean4 = m_registeredCallResults.TryGetValue()

		        if (boolean4 != False)
		            System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> m_registeredCallResults2 = Steamworks.CallbackDispatcher.m_registeredCallResults

		            System.Boolean boolean5 = m_registeredCallResults2.Remove()

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean6 = .MoveNext()

		            if (boolean6 != False)

		                System.String string = local4.ToString()
		            endif
                    
		            local6 += 1

		            .Dispose()

		            if (local5 != 0)
                        goto INSN_183751169
                    endif

		            if (local6 == 0)
                        goto INSN_183750F72
                    endif
		            System.Int32 -1 = 4294967295
		        endif
                
		        local6 += 1

		        if ( == 0)
                    goto INSN_183750FBD
                endif

		        System.Threading.Monitor.Exit(m_sync2) //(Object obj)

		        INSN_183750FBD:

		        if (local5 != 0)
                    goto INSN_18375118C
                endif

		        if (local6 == 0)
                    goto INSN_183750FDF
                endif
		        System.Int32 -1 = 4294967295
		    endif
            

		    System.Runtime.InteropServices.Marshal.FreeHGlobal(intPtr) //(IntPtr hglobal)
		endif
        
		local6 += 1

		Steamworks.CallbackDispatcher.ExceptionHandler()
		local6 += 1

		Steamworks.NativeMethods.SteamAPI_ManualDispatch_FreeLastCallback()

		if (local5 != 0)
            goto INSN_1837511AD
        endif

		if (local6 == 0)
            goto INSN_1837510F0
        endif
		System.Int32 -1 = 4294967295

		if ( == 467)
            goto INSN_1837510FC
        endif

		INSN_1837510F0:
		endwhile
    
		goto INSN_18375088E
    
		return

		INSN_18375112B:
		throw new System.NullReferenceException()

		INSN_183751145:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183751169:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18375118C:
		throw new System.NullReferenceException()

		INSN_1837511AD:



	Generated Pseudocode:

	Declaring Type: Steamworks.CallbackDispatcher
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>>()

		dictionary..ctor()
		Steamworks.CallbackDispatcher.m_registeredCallbacks = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,System.Collections.Generic.List`1<Steamworks.Callback>>()

		dictionary2..ctor()
		 += 8
		Steamworks.CallbackDispatcher.m_registeredCallbacks = dictionary2
		System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>> dictionary3 = new System.Collections.Generic.Dictionary`2<System.UInt64,System.Collections.Generic.List`1<Steamworks.CallResult>>()

		dictionary3..ctor()
		 += 16
		Steamworks.CallbackDispatcher.m_registeredCallbacks = dictionary3
		System.Object object = new System.Object()

		object..ctor()
		 += 24
		Steamworks.CallbackDispatcher.m_registeredCallbacks = object


