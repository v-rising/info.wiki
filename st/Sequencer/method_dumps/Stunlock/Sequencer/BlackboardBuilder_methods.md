Type: BlackboardBuilder


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	Stunlock.Sequencer.BlackboardConstant[] get_BlackboardContants()
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant> _BlackboardContants = this._BlackboardContants

		Stunlock.Sequencer.BlackboardConstant[] blackboardConstantArray = _BlackboardContants.ToArray()
		return blackboardConstantArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	Stunlock.Sequencer.BlackboardRegister[] get_BlackboardRegisters()
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters

		Stunlock.Sequencer.BlackboardRegister[] blackboardRegisterArray = _BlackboardRegisters.ToArray()
		return blackboardRegisterArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Void .ctor()

		base..ctor()
		Stunlock.Sequencer.ConstantNameCache constantNameCache = new Stunlock.Sequencer.ConstantNameCache()

		constantNameCache..ctor()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor(100) //(Int32 capacity)
		constantNameCache._CachedStrings = list
		System.Int32 100 = 100

		constantNameCache.CreateStrings(100) //(Int32 count)
		Stunlock.Sequencer.BlackboardBuilder._ConstantNameCache = constantNameCache
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> structList = new Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister>()

		structList..ctor(100) //(Int32 capacity)
		this._BlackboardRegisters = structList
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant> structList2 = new Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant>()

		structList2..ctor(100) //(Int32 capacity)
		this._BlackboardContants = structList2
		System.Collections.Generic.Dictionary`2<System.String,System.String> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.String>()

		dictionary..ctor(50) //(Int32 capacity)
		this._BlackboardParameterMappings = dictionary



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Void AddMapping(System.String fromGuid, System.String toGuid)
		System.Collections.Generic.Dictionary`2<System.String,System.String> _BlackboardParameterMappings = this._BlackboardParameterMappings

		_BlackboardParameterMappings.Add(fromGuid, toGuid) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.String GetMappedGuidIfExists(System.String guid)

		[instruction error - managed method being called is null]

		if ( == 0)
		    System.Collections.Generic.Dictionary`2<System.String,System.String> _BlackboardParameterMappings = this._BlackboardParameterMappings
		    throw new System.NullReferenceException()

		    if (local4 != 0)
		        System.Collections.Generic.Dictionary`2<System.String,System.String> _BlackboardParameterMappings2 = this._BlackboardParameterMappings

		        System.String item = _BlackboardParameterMappings2.Item

		        System.String mappedGuidIfExists = this.GetMappedGuidIfExists(item) //(String guid)
		        return mappedGuidIfExists
		    endif
            
		    return guid
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.String GetParameterGuid(System.String guid)
		return guid



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.String GetParameterGuidForParent(System.String guid)
		return guid



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.String AddConstant(Stunlock.Sequencer.SocketDefaultValue value, Stunlock.Sequencer.BlackboardRegisterType type)
		System.Int32 local3 = type.value__
		ulong local5 = 0
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant> _BlackboardContants = this._BlackboardContants

		if (local5 < )
		    T[] values = _BlackboardContants.Values

		    if ( == local3)
		         local9 = values[local5]
		        System.Int32 local10 = local3 - 1

		        if (local10 > 12)
                    goto INSN_18455CF5A
                endif
		        local5 += constant10

		        System.Boolean boolean = local5.Equals()

		        if (local10 == 12)

		            if (local10 == 12)

		                if (local10 == 12)

		                    if (local10 == 12)

		                        if (local10 == 12)

		                            if (local10 == 12)

		                                if (local10 == 12)

		                                    if (local10 == 12)

		                                        if (local10 == 12)

		                                            System.Boolean boolean2 = local5.Equals()

		                                            if (boolean2 == local5)
                                                        goto INSN_18455CB6D
                                                    endif
		                                        endif
                                                

		                                        INSN_18455CB6D:
		                                        System.Boolean local19 = boolean == local5

		                                        if (boolean == local5)

		                                            if (boolean == local5)
		                                                System.Boolean local20 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0xFFFFFFFFFFFFFF8F}" == boolean
		                                                System.Boolean local21 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0xFFFFFFFFFFFFFF93}" == constant25
		                                                ulong local23 = 0

		                                                System.Boolean boolean3 = local5.Equals()
		                                                 local25 = values[local23]

		                                                [instruction error - managed method being called is null]

		                                                [instruction error - managed method being called is null]
		                                                 = local25

		                                                System.Boolean boolean4 = local25.Equals()

		                                                if (boolean4 != False)
                                                            goto INSN_18455CD31
                                                        endif
		                                            endif
                                                    
		                                            Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant> _BlackboardContants2 = this._BlackboardContants
		                                            local5 += 1
		                                        endwhile
                                                
		                                        goto INSN_18455CD70
                                                

		                                        if (local5 <= -1)
                                                    goto INSN_18455CD70
                                                endif
		                                        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant> _BlackboardContants3 = this._BlackboardContants
		                                        T[] values2 = _BlackboardContants3.Values
		                                        local5 += 1
		                                         local32 = values2[local5]
		                                    else
		                                        System.Int32 _CreatedConstants = this._CreatedConstants
		                                        System.Int32 local34 = _CreatedConstants + 1
		                                        Stunlock.Sequencer.ConstantNameCache _ConstantNameCache = Stunlock.Sequencer.BlackboardBuilder._ConstantNameCache
		                                        this._CreatedConstants = local34
		                                        System.Collections.Generic.List`1<System.String> _CachedStrings = _ConstantNameCache._CachedStrings
		                                        System.Int32 _size = _CachedStrings._size

		                                        _ConstantNameCache.CreateStrings(local34) //(Int32 count)
		                                        System.Collections.Generic.List`1<System.String> _CachedStrings2 = _ConstantNameCache._CachedStrings
		                                        ulong local40 = 0

		                                        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                                        T[] _items = _CachedStrings2._items
		                                        T t = _items[_CreatedConstants]
		                                        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardConstant> _BlackboardContants4 = this._BlackboardContants

		                                        _BlackboardContants4.Add()
		                                        ulong local44 = 0

		                                        if (constant59 == local44)
		                                        endif
                                                
		                                        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters

		                                        _BlackboardRegisters.Add()
		                                        System.Int32 _RegisterSize = this._RegisterSize

		                                        System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		                                        sizeOfRegister += _RegisterSize
		                                        this._RegisterSize = sizeOfRegister
		                                    endif
                                            
		                                    return sizeOfRegister
		                                    throw new System.NullReferenceException()

		                                    INSN_18455CF5A:
		                                    System.NotImplementedException notImplementedException = new System.NotImplementedException()

		                                    notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 AddRegisterWithName(System.String guid, Stunlock.Sequencer.BlackboardRegisterType type, System.String name, Stunlock.Sequencer.SocketDefaultValue defaultValue)
		System.Int32 local5 = type.value__

		if (constant1 == 0)
		endif
        
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		ulong local8 = 0

		_BlackboardRegisters.Add()
		System.Int32 _RegisterSize = this._RegisterSize

		System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		sizeOfRegister += _RegisterSize
		this._RegisterSize = sizeOfRegister
		sizeOfRegister = local6
		return sizeOfRegister
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.String CreateRegister(Stunlock.Sequencer.BlackboardRegisterType type, System.String name)
		System.Int32 local3 = type.value__
		ulong local4 = 0

		System.Guid guid = System.Guid.NewGuid()

		System.String string = .ToString()
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters

		_BlackboardRegisters.Add()
		System.Int32 _RegisterSize = this._RegisterSize

		System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		sizeOfRegister += _RegisterSize
		this._RegisterSize = sizeOfRegister
		return string
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 AddRegister(System.String guid, System.String name, Stunlock.Sequencer.BlackboardRegisterType type)
		System.Int32 local4 = type.value__
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		ulong local7 = 0

		_BlackboardRegisters.Add()
		System.Int32 _RegisterSize = this._RegisterSize

		System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		sizeOfRegister += _RegisterSize
		this._RegisterSize = sizeOfRegister
		sizeOfRegister = local5
		return sizeOfRegister
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 GetOrAddRegister(System.String guid, Stunlock.Sequencer.BlackboardRegisterType type)
		System.Int32 local3 = type.value__

		System.Int32 orAddRegister = this.GetOrAddRegister()
		return orAddRegister



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 GetOrAddRegister(System.String guid, System.String name, Stunlock.Sequencer.BlackboardRegisterType type)
		System.Int32 local4 = type.value__

		System.Int32 int32 = this.FindIndex(guid) //(String guid)
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		ulong local9 = 0

		_BlackboardRegisters.Add()
		System.Int32 _RegisterSize = this._RegisterSize

		System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		sizeOfRegister += _RegisterSize
		this._RegisterSize = sizeOfRegister
		sizeOfRegister = local7
		return sizeOfRegister

		System.Int32 int322 = this.FindIndex(guid) //(String guid)
		ulong local16 = 0
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters2 = this._BlackboardRegisters
		T[] values = _BlackboardRegisters2.Values

		if (local16 == local4)
		    Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters3 = this._BlackboardRegisters

		    while (local16 < )
		        T[] values2 = _BlackboardRegisters3.Values
		        System.Int32 0 = 0

		        [instruction error - managed method being called is null]

		        if (0 != 0)
                    goto INSN_18455D7D1
                endif
		        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters4 = this._BlackboardRegisters
		        T[] values3 = _BlackboardRegisters4.Values

		        System.Int32 sizeOfRegister2 = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		        local16 += sizeOfRegister2
		        local16 += 1
		        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters5 = this._BlackboardRegisters
		    endwhile
            

		    System.String string = System.String.Concat("Register with guid: ", guid, " hasn't been registered.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    System.Int64 local30 = 0xFFFFFFFF

		    INSN_18455D7D1:
		    return local30
		endif
        

		System.String string2 = System.String.Format()
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	Stunlock.Sequencer.SocketDefaultValue GetRegisterDefaultValue(System.String guid)

		System.Int32 int32 = guid.FindIndex()
		ulong local4 = 0
		this. = local4
		return this
		System.Int32 m_stringLength = guid.m_stringLength
		  = m_stringLength.
		return constant2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	Stunlock.Sequencer.BlackboardRegisterType GetRegisterType(System.String guid)

		System.Int32 int32 = this.FindIndex(guid) //(String guid)
		ulong local4 = 0
		return local4
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		T[] values = _BlackboardRegisters.Values
		System.Int32 0 = 0
		return 0
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 GetRegisterIndex(System.String guid)
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		ulong local3 = 0

		while (local3 < )
		    T[] values = _BlackboardRegisters.Values
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]

		    if (0 == 0)
		        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters2 = this._BlackboardRegisters
		        T[] values2 = _BlackboardRegisters2.Values

		        System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		        local3 += sizeOfRegister
		        local3 += 1
		        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters3 = this._BlackboardRegisters
		    endwhile
            
		    goto INSN_18455DC33
            
		    return local3

		    INSN_18455DC33:

		    System.String string = System.String.Concat("Register with guid: ", guid, " hasn't been registered.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.String GetRegisterName(System.String guid)

		System.Int32 int32 = this.FindIndex(guid) //(String guid)

		System.String string = System.String.Concat("Register with guid: ", guid, " hasn't been registered.") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string) //(Object message)
		return "ERROR"
		System.Int32 m_stringLength = string.m_stringLength
		return "ERROR"
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 GetRegisterIndexWithName(System.String name)
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		ulong local3 = 0

		while (local3 < )
		    T[] values = _BlackboardRegisters.Values
		    System.Int32 0 = 0
		    T t = values[]

		    [instruction error - managed method being called is null]

		    if (0 == 0)
		        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters2 = this._BlackboardRegisters
		        T[] values2 = _BlackboardRegisters2.Values

		        System.Int32 sizeOfRegister = Stunlock.Sequencer.BlackboardBuilder.GetSizeOfRegister()
		        local3 += sizeOfRegister
		        local3 += 1
		        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters3 = this._BlackboardRegisters
		    endwhile
            
		    goto INSN_18455DA93
            
		    return local3

		    INSN_18455DA93:

		    System.String string = System.String.Concat("Register with name: ", name, " hasn't been registered.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Boolean HasRegister(System.String guid)

		System.Int32 int32 = this.FindIndex(guid) //(String guid)
		System.Boolean local4 = int32 > -1
		return local4



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Boolean HasRegisterWithName(System.String name)
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		ulong local3 = 0

		while (local3 < )
		    T[] values = _BlackboardRegisters.Values
		    System.Int32 0 = 0
		    T t = values[]

		    [instruction error - managed method being called is null]

		    if (local3 == 0)
		        Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters2 = this._BlackboardRegisters
		        local3 += 1
		    endwhile
            
		    goto INSN_18455E11C
            
		    return True

		    INSN_18455E11C:
		    ulong local8 = 0
		    return local8
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 FindIndex(System.String guid)
		Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters = this._BlackboardRegisters
		System.Int32 _Count = _BlackboardRegisters._Count
		ulong local4 = 0

		if (_Count > 0)
		    Stunlock.Sequencer.StructList`1<Stunlock.Sequencer.BlackboardRegister> _BlackboardRegisters2 = this._BlackboardRegisters
		    T[] values = _BlackboardRegisters2.Values
		    local4 += 1
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]

		    if (0 != 0)
                goto INSN_18455D454
            endif
		    local4 += 1
		endif
        
		return -1

		INSN_18455D454:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	System.Int32 GetSize()
		System.Int32 _RegisterSize = this._RegisterSize
		return _RegisterSize



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.BlackboardBuilder
	static System.Int32 GetSizeOfRegister(Stunlock.Sequencer.BlackboardRegisterType type)
		System.Int32 local1 = type.value__

		if (local1 <= 13)
		     += constant19

		    UnityEngine.Debug.LogError("A Sequencer blackboard variable of undefined type was sent to GetSizeOfRegister. This means there is a corrupt sequence in the project.") //(Object message)

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.quaternion>()
		    return int32

		    System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Single>()
		    return int322

		    System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.float2>()
		    return int323

		    System.Int32 int324 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.float3>()
		    return int324

		    System.Int32 int325 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.float4>()
		    return int325

		    System.Int32 int326 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Int32>()
		    return int326

		    System.Int32 int327 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.int2>()
		    return int327

		    System.Int32 int328 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.int3>()
		    return int328

		    System.Int32 int329 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Mathematics.int4>()
		    return int329

		    System.Int32 int3210 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Unity.Entities.Entity>()
		    return int3210

		    System.Int32 int3211 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Boolean>()
		    return int3211

		    System.Int32 int3212 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<Stunlock.Sequencer.HybridBoneEnum>()
		    return int3212

		    System.Int32 int3213 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Double>()
		    return int3213
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


