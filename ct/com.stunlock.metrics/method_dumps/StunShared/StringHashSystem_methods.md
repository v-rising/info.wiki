Type: StringHashSystem


	Generated Pseudocode:

	Declaring Type: StunShared.StringHashSystem
	System.Void .ctor(StunShared.HashType hashType, System.Int32 capacity)
		System.Int32 local3 = hashType.value__

		base..ctor()
		this.HashType = local3
		StunCore.Concurrency.ConcurrentDictionary`2<System.Int32,System.String> concurrentDictionary = new StunCore.Concurrency.ConcurrentDictionary`2<System.Int32,System.String>()

		concurrentDictionary..ctor()
		this._HashToString = concurrentDictionary
		StunCore.Concurrency.ConcurrentDictionary`2<System.String,System.Int32> concurrentDictionary2 = new StunCore.Concurrency.ConcurrentDictionary`2<System.String,System.Int32>()

		concurrentDictionary2..ctor()
		this._StringToHash = concurrentDictionary2
		this.InitialCapacity = capacity
		return



	Generated Pseudocode:

	Declaring Type: StunShared.StringHashSystem
	System.Int32 Add(System.String text)
		StunCore.Concurrency.ConcurrentDictionary`2<System.String,System.Int32> _StringToHash = this._StringToHash

		System.Boolean boolean = _StringToHash.TryGetValue()

		if (boolean == False)
		    StunShared.HashType hashType = this.HashType

		    if (hashType != 0)

		        if (hashType == 1)

		            System.Int32 int32 = StunShared.MurMurHash3.Hash(text) //(String text)
		        else
		        else
		            StunCore.Concurrency.ConcurrentDictionary`2<System.Int32,System.String> _HashToString = this._HashToString

		            System.Int32 count = _HashToString.Count
		            count += 1
		        endif
                
		    endif
            
		    StunCore.Concurrency.ConcurrentDictionary`2<System.Int32,System.String> _HashToString2 = this._HashToString

		    System.Boolean boolean2 = _HashToString2.ContainsKey(count) //(TKey key)
		    StunCore.Concurrency.ConcurrentDictionary`2<System.Int32,System.String> _HashToString3 = this._HashToString

		    if (boolean2 != False)
                goto INSN_183F497A5
            endif

		    System.Boolean boolean3 = _HashToString3.TryAdd(count, text) //(TKey key, TValue value)
		    StunCore.Concurrency.ConcurrentDictionary`2<System.String,System.Int32> _StringToHash2 = this._StringToHash

		    System.Boolean boolean4 = _StringToHash2.TryAdd(text, count) //(TKey key, TValue value)
		endif
        
		return local3

		INSN_183F497A5:

		System.String item = _StringToHash.Item

		System.Boolean boolean5 = System.String.op_Inequality(item, text) //(String a, String b)

		if (boolean5 == False)
            goto INSN_183F4978C
        endif
		System.Action`1<System.String> logError = StunMetrics.MetricsLogger.LogError
		System.String[] local20 = new System.String[5]

		if ("StringHashSystem - hash collision between '" == 0)
            goto INSN_183F4982D
        endif

		if ("StringHashSystem - hash collision between '" == 0)
            goto INSN_183F49966
        endif

		INSN_183F4982D:
		local20[0] = "StringHashSystem - hash collision between '"

		if (text == 0)
            goto INSN_183F49863
        endif

		if ("StringHashSystem - hash collision between '" == 0)
            goto INSN_183F49986
        endif

		INSN_183F49863:
		local20[1] = text

		if ("' and '" == 0)
            goto INSN_183F498A7
        endif

		if ("' and '" == 0)
            goto INSN_183F499A6
        endif

		INSN_183F498A7:
		local20[2] = "' and '"

		if (item == 0)
            goto INSN_183F498DD
        endif

		if ("' and '" == 0)
            goto INSN_183F499C6
        endif

		INSN_183F498DD:
		local20[3] = item

		if ("'!" == 0)
            goto INSN_183F49921
        endif

		if ("'!" == 0)
            goto INSN_183F499E6
        endif

		INSN_183F49921:
		local20[4] = "'!"

		System.String string = System.String.Concat(local20) //(String[] values)

		logError.Invoke(string) //(T obj)
		throw new System.NullReferenceException()

		INSN_183F49966:

		INSN_183F49986:

		INSN_183F499A6:

		INSN_183F499C6:

		INSN_183F499E6:



	Generated Pseudocode:

	Declaring Type: StunShared.StringHashSystem
	System.Boolean TryGet(System.Int32 nameHash, System.String& name)
		StunCore.Concurrency.ConcurrentDictionary`2<System.Int32,System.String> _HashToString = this._HashToString

		System.Boolean boolean = _HashToString.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunShared.StringHashSystem
	System.Int32 GetOrAddHash(System.String name)
		StunCore.Concurrency.ConcurrentDictionary`2<System.String,System.Int32> _StringToHash = this._StringToHash

		System.Boolean boolean = _StringToHash.TryGetValue()

		if (boolean == False)

		    System.Int32 int32 = this.Add(name) //(String text)
		    return int32
		endif
        
		return local3
		throw new System.NullReferenceException()


