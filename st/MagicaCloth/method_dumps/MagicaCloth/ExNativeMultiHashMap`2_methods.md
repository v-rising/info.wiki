Type: ExNativeMultiHashMap`2


	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<TKey,System.Int32>()

		dictionary..ctor()
		dictionary. = dictionary

		base..ctor()
		ulong local3 = 0

		..ctor()
		this.nativeMultiHashMap = local3

		System.Int32 nativeCount = this.get_NativeCount()
		this.useKeyDict = nativeCount
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Dispose()

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)

		    .Dispose()
		endif
        
		this.useKeyDict = 0
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Int32 get_NativeCount()

		System.Int32 int32 = .Count()
		return int32



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Boolean get_IsCreated()

		System.Boolean isCreated = .IsCreated
		return isCreated



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Add(TKey key, TValue value)

		[instruction error - managed method being called is null]
		  = this.

		System.Boolean boolean = .ContainsKey(key) //(TKey )
		  = this.

		if (boolean == False)
		    System.Int64 local4 = 1

		    .set_Item(key, local4) //(TKey , TValue )
		else

		    System.Int32 item = .get_Item(key) //(TKey )
		    System.Int32 local6 = item + 1

		    .set_Item(key, local6) //(TKey , TValue )
		endif
        

		System.Int32 nativeCount = this.get_NativeCount()
		this.useKeyDict = nativeCount
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Remove(TKey key, TValue value)
		ulong local3 = 0
		. = 0

		[instruction error - managed method being called is null]

		if (constant4 != 0)

		    System.Boolean boolean = .Equals()

		    if (boolean == False)

		        System.Boolean boolean2 = .TryGetNextValue()

		        if (boolean2 == False)
		        else

		            [instruction error - managed method being called is null]
		              = this.

		            System.Int32 item = .get_Item(key) //(TKey )

		            if (item == 1)
		                  = this.

		                System.Boolean boolean3 = .Remove(key) //(TKey )
		            endif
                    

		            System.Int32 nativeCount = this.get_NativeCount()
		            this.useKeyDict = nativeCount
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Remove(System.Func`3<TKey,TValue,System.Boolean> func)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<TKey> list = new System.Collections.Generic.List`1<TKey>()

		list..ctor()
		  = this.

		System.Collections.Generic.Dictionary`2/KeyCollection<TKey,System.Int32> keys = list.get_Keys()

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,System.Int32> enumerator = .GetEnumerator()

		[instruction error - managed method being called is null]

		if (constant22 != 0)

		    [instruction error - managed method being called is null]

		    if (constant29 != 0)

		        System.Boolean boolean = func.Invoke(local3, local4) //(T1 , T2 )

		        if (boolean == False)
                    goto INSN_180E27784
                endif

		        [instruction error - managed method being called is null]
		          = this.

		        System.Int32 item = .get_Item(local3) //(TKey )

		        if (item != 1)
                    goto INSN_180E27784
                endif

		        INSN_180E27784:

		        System.Boolean boolean2 = .TryGetNextValue(local4, local3) //(TValue& item, NativeMultiHashMapIterator`1& it)

		        if (boolean2 != False)
                    goto INSN_180E276D1
                endif
		    endwhile
            
		    goto INSN_180E27A4D
            
		endif
        
		local4 += 1
		ulong local14 = 0
		  = local4.

		if ( != 1)
            goto INSN_180E2781D
        endif

		INSN_180E2781D:
		  = func.

		if (local14 >= constant19)
            goto INSN_180E27859
        endif
		  = func.
		local14 += local14
		local14 += 1

		INSN_180E27859:
		  = local14.

		if (local4 != 0)
            goto INSN_180E27A53
        endif
		 += IDisposable
		local14 += 312
		local14 += func

		if (local4 == 0)
            goto INSN_180E278B2
        endif
		System.Int32 -1 = 4294967295

		INSN_180E278B2:

		[instruction error - managed method being called is null]

		if (-1 == 0)
            goto INSN_180E27940
        endif
		  = list.

		INSN_180E27940:
		ulong local18 = 0

		if (local18 >= local3)
            goto INSN_180E279C9
        endif
		local18 += local18
		local18 += 1

		INSN_180E279C9:
		  = local18.

		if (local4 != 0)
            goto INSN_180E27A64
        endif
		 += constant82
		local18 += 312
		local18 += -1
		  = local18.
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180E27A4D:
		throw new System.NullReferenceException()

		INSN_180E27A53:
		throw new System.NullReferenceException()

		INSN_180E27A64:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Replace(System.Func`3<TKey,TValue,System.Boolean> func, System.Func`2<TValue,TValue> datafunc)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		  = this.

		System.Collections.Generic.Dictionary`2/KeyCollection<TKey,System.Int32> keys = .get_Keys()

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,System.Int32> enumerator = .GetEnumerator()

		[instruction error - managed method being called is null]

		if (constant14 != 0)

		    [instruction error - managed method being called is null]

		    if (constant21 != 0)

		        System.Boolean boolean = func.Invoke(local3, local4) //(T1 , T2 )

		        if (boolean != False)
                    goto INSN_180E27C2E
                endif

		        System.Boolean boolean2 = .TryGetNextValue(local4, local3) //(TValue& item, NativeMultiHashMapIterator`1& it)

		        if (boolean2 != False)
                    goto INSN_180E27BD1
                endif
		    endwhile
            
		    goto INSN_180E27DCD
            

		    INSN_180E27C2E:

		    TValue tValue = .Invoke(local4) //(T )

		    [instruction error - managed method being called is null]
		    local4 += 1
		else
		    local4 += 1
		    ulong local14 = 0
		endif
        
		  = local4.

		if ( != 1)
            goto INSN_180E27D00
        endif

		INSN_180E27D00:

		if (local14 >= constant16)
            goto INSN_180E27D36
        endif
		local14 += local14
		local14 += 1

		INSN_180E27D36:
		  = local14.

		if (constant50 != 0)
            goto INSN_180E27DD3
        endif
		 += constant55
		local14 += 312
		local14 += 

		if (local4 == 0)
            goto INSN_180E27D8E
        endif
		System.Int32 -1 = 4294967295

		if ( == 131)
            goto INSN_180E27DAE
        endif

		INSN_180E27D8E:

		INSN_180E27DAE:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180E27DCD:
		throw new System.NullReferenceException()

		INSN_180E27DD3:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Process(System.Action`2<TKey,TValue> act)
		ulong local3 = 0
		ulong local4 = 0
		  = this.

		System.Collections.Generic.Dictionary`2/KeyCollection<TKey,System.Int32> keys = .get_Keys()

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,System.Int32> enumerator = .GetEnumerator()

		[instruction error - managed method being called is null]

		if (constant14 != 0)

		    [instruction error - managed method being called is null]

		    if (constant21 != 0)

		        act.Invoke(local3, local4) //(T1 , T2 )

		        System.Boolean boolean = .TryGetNextValue(local4, local3) //(TValue& item, NativeMultiHashMapIterator`1& it)

		        if (boolean == False)
		        endwhile
                
		        goto INSN_180E26816
                
		    endif
            
		    ulong local11 = 0
		      = local4.

		    if (local11 >= constant16)
                goto INSN_180E267C6
            endif
		    local11 += local11
		    local11 += 1

		    INSN_180E267C6:
		      = local11.

		    if (local10 != 0)
                goto INSN_180E2681C
            endif
		     += constant43
		    local11 += 312
		    local11 += constant37
		    return

		    INSN_180E26816:
		    throw new System.NullReferenceException()

		    INSN_180E2681C:



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Process(TKey key, System.Action`1<TValue> act)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		if (constant6 != 0)

		    act.Invoke(local4) //(T )

		    System.Boolean boolean = .TryGetNextValue()

		    if (boolean == False)
		    endwhile
            
		    goto INSN_180E26B81
            
		    return

		    INSN_180E26B81:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Boolean Contains(TKey key, TValue value)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		if (constant6 != 0)

		    System.Boolean boolean = .Equals()

		    if (boolean != False)
                goto INSN_180E262EC
            endif

		    System.Boolean boolean2 = .TryGetNextValue()

		    if (boolean2 == False)
		    endif
            
		    ulong local9 = 0
		    return local9

		    INSN_180E262EC:
		    return True



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Boolean Contains(TKey key)
		  = this.

		System.Object object = base.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Remove(TKey key)

		[instruction error - managed method being called is null]
		  = this.

		System.Boolean boolean = .Remove(key) //(TKey )

		System.Int32 nativeCount = this.get_NativeCount()
		this.useKeyDict = nativeCount
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Int32 get_Count()
		System.Collections.Generic.Dictionary`2<TKey,System.Int32> useKeyDict = this.useKeyDict
		return useKeyDict



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	System.Void Clear()

		.Clear()
		  = this.
		this.useKeyDict = 0

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.ExNativeMultiHashMap`2
	Unity.Collections.NativeMultiHashMap`2<TKey,TValue> get_Map()
		this. = 
		return this


