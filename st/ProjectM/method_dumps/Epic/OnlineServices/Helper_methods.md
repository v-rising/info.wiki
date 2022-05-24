Type: Helper


	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Int32 GetAllocationCount()
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations = Epic.OnlineServices.Helper.s_Allocations

		System.Int32 count = s_Allocations.Count
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(T[] source, System.UInt32& target)

		[instruction error - managed method being called is null]
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, T& target)

		source.GetObjectData()
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(TSource source, TTarget& target)
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.Int32 source, System.Boolean& target)
		System.Boolean local2 = source != 0
		target.m_value = local2
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.Boolean source, System.Int32& target)
		target.m_value = source
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.Int64 source, System.Nullable`1<System.DateTimeOffset>& target)
		ulong local2 = 0
		ulong local3 = 0
		target.value = local2
		target. = local2
		target. = local2

		..ctor()
		ulong local5 = 0

		[instruction error - managed method being called is null]
		System.Int64 local6 = source * 0x989680
		ulong local7 = 0
		System.TimeSpan zero = System.TimeSpan.Zero

		..ctor(local5, zero) //(Int64 ticks, TimeSpan offset)
		ulong local10 = 0

		..ctor(local7) //(T value)
		target.value = local10
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, T[]& target, System.Int32 arrayLength, System.Boolean isElementAllocated)

		source.GetObjectData()
		return constant9



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, T[]& target, System.UInt32 arrayLength, System.Boolean isElementAllocated)

		source.GetObjectData()
		return constant9



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, T[]& target, System.Int32 arrayLength)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isValueType = typeFromHandle.IsValueType
		System.Boolean local7 = isValueType == False
		return isValueType
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, T[]& target, System.UInt32 arrayLength)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isValueType = typeFromHandle.IsValueType
		System.Boolean local7 = isValueType == False
		return isValueType
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGetHandle(System.IntPtr source, THandle[]& target, System.UInt32 arrayLength)

		source.GetObjectData()
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(TSource[] source, TTarget[]& target)

		[instruction error - managed method being called is null]
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, TTarget[]& target, System.Int32 arrayLength)
		target. = Helper

		if (Helper == 0)
		else
		endif
        
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, TTarget[]& target, System.UInt32 arrayLength)

		source.GetObjectData()
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, System.Nullable`1<T>& target)

		source.GetObjectData()
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.Byte[] source, System.String& target)
		ulong local2 = 0
		target. = local2

		if (source != 0)
		    System.Int32 length = source.Length

		    while (local2 < length)

		        if ( != 0)
		            local2 += 1
		            local2 += 1
		        endwhile
                
		        ulong local5 = 0

		        System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		        System.Collections.Generic.IEnumerable`1<System.Byte> iEnumerable = System.Linq.Enumerable.Take<System.Byte>(source, local2) //(IEnumerable`1 source, Int32 count)

		        System.Byte[] byteArray = System.Linq.Enumerable.ToArray<System.Byte>(iEnumerable) //(IEnumerable`1 source)

		        System.String string = uTF8.GetString(byteArray) //(Byte[] bytes)
		        target. = string
		    else
		        ulong local10 = 0
		    endif
            
		    return local10
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, System.Object& target)
		ulong local2 = 0
		target. = local2

		System.Boolean boolean = Epic.OnlineServices.Helper.TryFetch<Epic.OnlineServices.BoxedData>(source, local2) //(IntPtr source, T& target)

		if (boolean == False)
		    return boolean
		endif
        
		  = local2.
		target. = local2
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, System.String& target)
		ulong local4 = 0

		System.Boolean boolean = source.Equals(local4) //(Object obj)

		if (boolean == False)
		    ulong local6 = 0

		    System.Byte byte = System.Runtime.InteropServices.Marshal.ReadByte(source, local6) //(IntPtr ptr, Int32 ofs)

		    if (byte != constant20)
		        local6 += 1
		    endif
            
		    System.Byte[] local9 = new System.Byte[local6]
		    ulong local11 = 0

		    System.Runtime.InteropServices.Marshal.Copy(source, local9, local11, local6) //(IntPtr source, Byte[] destination, Int32 startIndex, Int32 length)
		    ulong local12 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.String string = uTF8.GetString(local9) //(Byte[] bytes)
		    target. = string
		    return True
		endif
        
		ulong local15 = 0
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(T source, T& target, TEnum currentEnum, TEnum comparisonEnum)
		target. = Int32

		if ( == 1)
		endif
        
		  = .

		if ( != 1)
            goto INSN_181E0A892
        endif

		INSN_181E0A892:
		ulong local4 = 0
		return local4
		target. = 0
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(Epic.OnlineServices.ISettable source, TTarget& target, TEnum currentEnum, TEnum comparisonEnum)
		target. = Int32

		if ( == 1)
		endif
        
		  = .

		if ( != 1)
            goto INSN_181E0DA7B
        endif

		INSN_181E0DA7B:
		ulong local4 = 0
		return local4
		  = local4.

		source.Set()
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.Int32 source, System.Nullable`1<System.Boolean>& target, TEnum currentEnum, TEnum comparisonEnum)

		System.Nullable`1<System.Boolean> default = Epic.OnlineServices.Helper.GetDefault<System.Nullable`1<System.Boolean>>()
		target.value = default
		//UNKNOWN CLASS OFFSET READ HERE
		local6 = default

		System.Boolean boolean = Epic.OnlineServices.Helper.TryConvert()

		if (boolean != False)
		    ulong local9 = 0

		    ..ctor(local4) //(T value)
		    target.value = local9
		    return True
		endif
        
		ulong local10 = 0
		return local10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(T source, System.Nullable`1<T>& target, TEnum currentEnum, TEnum comparisonEnum)
		target.value = 

		if ( == 1)
		endif
        
		  = .

		if ( != 1)
            goto INSN_181E09CF5
        endif

		INSN_181E09CF5:
		ulong local4 = 0
		return local4
		ulong local5 = 0

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, T& target, TEnum currentEnum, TEnum comparisonEnum)
		target. = Int32

		if ( == 1)
		endif
        
		  = .

		if ( != 1)
            goto INSN_181E0DC1B
        endif

		INSN_181E0DC1B:
		ulong local4 = 0
		return local4
		  = local4.

		source.GetObjectData()
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, System.Nullable`1<System.IntPtr>& target, TEnum currentEnum, TEnum comparisonEnum)

		System.Nullable`1<System.IntPtr> default = Epic.OnlineServices.Helper.GetDefault<System.Nullable`1<System.IntPtr>>()
		target.value = constant15
		//UNKNOWN CLASS OFFSET READ HERE
		local5 = default
		ulong local6 = 0
		return local6

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet<System.IntPtr>(source, target) //(IntPtr source, Nullable`1& target)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, System.String& target, TEnum currentEnum, TEnum comparisonEnum)

		System.String default = Epic.OnlineServices.Helper.GetDefault<System.String>()
		target. = default
		//UNKNOWN CLASS OFFSET READ HERE
		local5 = default
		ulong local6 = 0
		return local6

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalGet(source, target) //(IntPtr source, String& target)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr source, TPublic& target)
		ulong local2 = 0
		target. = local2
		  = local2.

		if (local2 != 0)

		    if ( != 0)
		          = local2.
		        target. = local2
		          = local2.

		        if ("{il2cpp array field il2cppMethodInfo->}" == 1)
		        endif
                
		        return True
		    endif
            
		    ulong local4 = 0
		    return local4
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalGet(System.IntPtr callbackInfoAddress, TCallbackInfo& callbackInfo, System.IntPtr& clientDataAddress)
		ulong local3 = 0
		callbackInfo. = local3
		clientDataAddress.m_value = local3

		if (local3 == 0)
		    return local3
		endif
        
		  = local3.
		callbackInfo. = local3
		  = local3.

		if ("{il2cpp array field il2cppMethodInfo->}" != 1)
            goto INSN_1826D0C66
        endif

		INSN_1826D0C66:
		clientDataAddress.m_value = local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(T& target, T source)
		target. = source
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(TTarget& target, System.Object source)

		[instruction error - managed method being called is null]
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, Epic.OnlineServices.Handle source)

		if (source != 0)
		    ulong local3 = 0

		    System.Boolean boolean = source.Equals(local3) //(Handle other)

		    if (boolean == False)
		        System.IntPtr InnerHandle = source.<InnerHandle>k__BackingField
		        target.m_value = InnerHandle
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, System.Nullable`1<T> source)

		target.GetObjectData()
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, T[] source, System.Boolean isElementAllocated)

		target.GetObjectData()
		return Helper



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, T[] source)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isValueType = typeFromHandle.IsValueType
		System.Boolean local6 = isValueType == False

		target.GetObjectData()
		return isValueType
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, T[] source, System.Int32& arrayLength, System.Boolean isElementAllocated)

		if (constant9 == 0)
		    return constant9
		endif
        
		System.Int32 length = source.Length
		arrayLength.m_value = length
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, T[] source, System.UInt32& arrayLength, System.Boolean isElementAllocated)
		ulong local4 = 0
		arrayLength.m_value = local4

		if (constant8 == 0)
		else
		    arrayLength.m_value = local4
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, T[] source, System.UInt32& arrayLength)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isValueType = typeFromHandle.IsValueType
		System.Boolean local7 = isValueType == False
		return isValueType
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.Int64& target, System.Nullable`1<System.DateTimeOffset> source)
		ulong local3 = 0
		ulong local4 = 0

		if ( != local3)

		    ..ctor()

		    T value = .Value

		    System.DateTime utcDateTime = .UtcDateTime

		    System.TimeSpan timeSpan = System.DateTime.op_Subtraction(utcDateTime, local4) //(DateTime d1, DateTime d2)
		     += timeSpan
		    //Looks like there should be an integer division here but the divisor couldn't be resolved.
		    local15 += local15
		    target.m_value = local15
		endif
        
		System.Int64 local16 = 1
		return local16



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.Int32& target, System.Boolean source)
		target.m_value = source
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.Byte[]& target, System.String source, System.Int32 length)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryConvert(source, target, length) //(String source, Byte[]& target, Int32 length)
		return boolean



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, System.String source)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(target) //(IntPtr& target)

		[instruction error - managed method being called is null]

		if (boolean == False)

		    if (source != 0)
		        System.Int32 m_stringLength = source.m_stringLength
		        System.Int32 local8 = m_stringLength + 1

		        System.Boolean boolean2 = Epic.OnlineServices.Helper.TryConvert()

		        if (boolean2 != False)

		            System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAllocate<System.Byte>()
		            return boolean3
		        endif
                
		        ulong local13 = 0
		        return local13
		    endif
            
		    throw new System.NullReferenceException()

		    System.Type type = source.GetType()
		    Epic.OnlineServices.ExternalAllocationException externalAllocationException = new Epic.OnlineServices.ExternalAllocationException()

		    externalAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(T& target, T source, TEnum& currentEnum, TEnum comparisonEnum, System.IDisposable disposable)

		if ( == 1)
		endif
        

		if (Helper == 0)
            goto INSN_181E22F5E
        endif

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<System.IDisposable>()
		  = boolean.

		if (boolean == False)
            goto INSN_181E22F5E
        endif
		currentEnum. = comparisonEnum

		INSN_181E22F5E:
		ulong local6 = 0
		return local6



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(TTarget& target, Epic.OnlineServices.ISettable source, TEnum& currentEnum, TEnum comparisonEnum, System.IDisposable disposable)

		if (source != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<System.IDisposable>()

		    if (constant13 != 0)
		        currentEnum. = comparisonEnum
		    else
		        ulong local6 = 0
		    endif
            
		    return local6



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(T& target, System.Nullable`1<T> source, TEnum& currentEnum, TEnum comparisonEnum, System.IDisposable disposable)

		if (constant1 == 0)
		endif
        

		if ( == 0)
            goto INSN_181E1A357
        endif

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<System.IDisposable>()
		  = boolean.

		[instruction error - managed method being called is null]
		  = boolean.

		System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose<System.IDisposable>()

		if (boolean2 == False)
            goto INSN_181E1A357
        endif
		currentEnum. = comparisonEnum

		INSN_181E1A357:
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, Epic.OnlineServices.Handle source, TEnum& currentEnum, TEnum comparisonEnum, System.IDisposable disposable)
		ulong local6 = 0

		System.Boolean boolean = Epic.OnlineServices.Handle.op_Inequality(source, local6) //(Handle lhs, Handle rhs)

		if (boolean != False)

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose<System.IDisposable>()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet(target, source) //(IntPtr& target, Handle source)

		    if (boolean3 != False)
		        currentEnum. = comparisonEnum
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, System.String source, TEnum& currentEnum, TEnum comparisonEnum, System.IDisposable disposable)

		if (source != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose(target) //(IntPtr& value)

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalDispose<System.IDisposable>()

		    System.Boolean boolean3 = Epic.OnlineServices.Helper.TryMarshalSet(target, source) //(IntPtr& target, String source)

		    if (boolean3 != False)
		        currentEnum. = comparisonEnum
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.Int32& target, System.Nullable`1<System.Boolean> source, TEnum& currentEnum, TEnum comparisonEnum, System.IDisposable disposable)

		if ( != 0)

		    System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalDispose<System.IDisposable>()

		    System.Boolean value = .Value

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalSet(target, value) //(Int32& target, Boolean source)

		    if (boolean2 != False)
		        currentEnum. = comparisonEnum
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, TPublic source)
		ulong local2 = 0

		if (source != 0)
		      = local2.
		      = local2.

		    .Set()
		      = local2.

		    if (local2 != 0)
		        return True
		    endif
            
		    ulong local5 = 0
		    return local5



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, TPublic[] source, System.Int32& arrayLength)
		ulong local3 = 0
		arrayLength.m_value = local3

		if (source != 0)

		    if ( == 1)
		    endif
            
		    System.Int32 length = source.Length
		    Epic.OnlineServices.Helper  = new [length]
		    System.Int32 length2 = source.Length

		    if (local3 >= length2)
                goto INSN_181E14BC2
            endif
		    System.Int32 2 = 2
		    TPublic tPublic = source[local3]
		     += Helper

		    .Set()
		    local3 += 1

		    INSN_181E14BC2:
		      = local3.

		    if (local3 == 0)
                goto INSN_181E14C02
            endif
		    System.Int32 length3 = source.Length
		    arrayLength.m_value = length3
		else
		    ulong local10 = 0
		endif
        
		return local10
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalSet(System.IntPtr& target, TPublic[] source, System.UInt32& arrayLength)
		ulong local3 = 0
		arrayLength.m_value = local3

		if (local3 == 0)
		else
		    arrayLength.m_value = local3
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalCopy(System.IntPtr target, System.Byte[] source)
		ulong local3 = 0

		System.Boolean boolean = System.IntPtr.op_Inequality(target, local3) //(IntPtr value1, IntPtr value2)

		if (boolean != False)

		    if (source != 0)
		        System.Int32 length = source.Length
		        ulong local6 = 0

		        System.Runtime.InteropServices.Marshal.Copy(source, local6, target, length) //(Byte[] source, Int32 startIndex, IntPtr destination, Int32 length)
		        return True
		    endif
            
		    ulong local8 = 0
		    return local8



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalAllocate(System.IntPtr& target, System.Int32 size, Epic.OnlineServices.Helper/Allocation& allocation)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(target) //(IntPtr& target)

		System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.AllocHGlobal(size) //(Int32 cb)
		target.m_value = intPtr
		ulong local8 = 0
		ulong local9 = 0

		System.Runtime.InteropServices.Marshal.WriteByte(intPtr, local9, local8) //(IntPtr ptr, Int32 ofs, Byte val)
		Epic.OnlineServices.Helper/Allocation allocation = new Epic.OnlineServices.Helper/Allocation()

		allocation..ctor(size) //(Int32 size)
		allocation. = allocation
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations = Epic.OnlineServices.Helper.s_Allocations
		throw new System.NullReferenceException()
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalAllocate(System.IntPtr& target, System.UInt32 size, Epic.OnlineServices.Helper/Allocation& allocation)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate(target, size, allocation) //(IntPtr& target, Int32 size, Allocation& allocation)
		return boolean



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalAllocate(System.IntPtr& target, System.Int32 size)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		return boolean



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalAllocate(System.IntPtr& target, System.UInt32 size)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryMarshalAllocate()
		return boolean



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalDispose(TDisposable& disposable)

		disposable.Dispose()
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalDispose(System.IntPtr& value)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(value) //(IntPtr& target)
		return boolean



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryMarshalDispose(System.IntPtr& member, TEnum currentEnum, TEnum comparisonEnum)

		if ( == 1)
		endif
        
		ulong local3 = 0
		return local3

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(member) //(IntPtr& target)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static T GetDefault()
		ulong local0 = 0
		il2cppMethodInfo. = local0
		return il2cppMethodInfo



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Void AddCallback(System.IntPtr& clientDataAddress, System.Object clientData, System.Delegate publicDelegate, System.Delegate privateDelegate, System.Delegate[] structDelegates)
		Epic.OnlineServices.BoxedData boxedData = new Epic.OnlineServices.BoxedData()

		boxedData..ctor(clientData) //(Object data)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryAllocateCacheOnly<Epic.OnlineServices.BoxedData>(clientDataAddress, boxedData) //(IntPtr& target, T source)
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks = Epic.OnlineServices.Helper.s_Callbacks
		Epic.OnlineServices.Helper/DelegateHolder delegateHolder = new Epic.OnlineServices.Helper/DelegateHolder()

		delegateHolder..ctor()

		s_Callbacks.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Void AddStaticCallback(System.String key, System.Delegate publicDelegate, System.Delegate privateDelegate)
		System.Collections.Generic.Dictionary`2<System.String,Epic.OnlineServices.Helper/DelegateHolder> s_StaticCallbacks = Epic.OnlineServices.Helper.s_StaticCallbacks

		System.Delegate[] delegateArray = System.Array.Empty<System.Delegate>()
		Epic.OnlineServices.Helper/DelegateHolder delegateHolder = new Epic.OnlineServices.Helper/DelegateHolder()

		delegateHolder..ctor(publicDelegate, privateDelegate, delegateArray) //(Delegate publicDelegate, Delegate privateDelegate, Delegate[] structDelegates)

		s_StaticCallbacks.set_Item(key, delegateHolder) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryAssignNotificationIdToCallback(System.IntPtr clientDataAddress, System.UInt64 notificationId)

		if (notificationId == 0)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks = Epic.OnlineServices.Helper.s_Callbacks

		    System.Boolean boolean = s_Callbacks.Remove()

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryRelease()
		    ulong local7 = 0
		    return local7
		endif
        
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks2 = Epic.OnlineServices.Helper.s_Callbacks

		System.Boolean boolean3 = s_Callbacks2.TryGetValue()

		if (boolean3 != False)
            goto INSN_1848760FC
        endif
		return boolean3

		INSN_1848760FC:
		ulong local10 = 0

		..ctor(notificationId) //(T value)
		local2. = local10
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryRemoveCallbackByNotificationId(System.UInt64 notificationId)
		Epic.OnlineServices.Helper/<>c__DisplayClass69_0 enumeratorInstance = new Epic.OnlineServices.Helper/<>c__DisplayClass69_0()

		enumeratorInstance..ctor()
		enumeratorInstance.notificationId = notificationId
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks = Epic.OnlineServices.Helper.s_Callbacks
		System.Func`2<System.Collections.Generic.KeyValuePair`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>,System.Boolean> func = new System.Func`2<System.Collections.Generic.KeyValuePair`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>,System.Boolean>()

		func..ctor(enumeratorInstance, {'<TryRemoveCallbackByNotificationId>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>> iEnumerable = System.Linq.Enumerable.Where<System.Collections.Generic.KeyValuePair`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>>(s_Callbacks, func) //(IEnumerable`1 source, Func`2 predicate)

		System.Boolean boolean = System.Linq.Enumerable.Any<System.Collections.Generic.KeyValuePair`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>>(iEnumerable) //(IEnumerable`1 source)

		if (boolean == False)
		    return boolean
		endif
        

		System.Collections.Generic.KeyValuePair`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> keyValuePair = System.Linq.Enumerable.First<System.Collections.Generic.KeyValuePair`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>>()
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks2 = Epic.OnlineServices.Helper.s_Callbacks

		System.Boolean boolean2 = s_Callbacks2.Remove()

		System.Boolean boolean3 = Epic.OnlineServices.Helper.TryRelease()
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryGetAndRemoveCallback(System.IntPtr callbackInfoAddress, TCallback& callback, TCallbackInfo& callbackInfo)
		ulong local3 = 0
		callback. = local3
		callbackInfo. = local3

		if (local3 != 0)
		      = local3.

		    if (local3 != 0)
		    else
		        ulong local4 = 0
		    endif
            
		    return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryGetStructCallback(System.IntPtr callbackInfoAddress, TDelegate& callback, TCallbackInfo& callbackInfo)
		ulong local3 = 0
		callback. = local3
		callbackInfo. = local3

		if (local3 != 0)
		      = local3.

		    if (local3 != 0)
		    else
		        ulong local4 = 0
		    endif
            
		    return local4



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryAllocate(System.IntPtr& target, T source)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(target) //(IntPtr& target)

		[instruction error - managed method being called is null]

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)

		    System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(target, int32, local2) //(IntPtr& target, Int32 size, Allocation& allocation)

		    if (boolean2 != False)
		          = .

		        local2.SetCachedData(boolean2, local2) //(Object data, Nullable`1 isCachedArrayElementAllocated)
		          = .
		          = boolean2.
		        return True
		    endif
            
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		throw new System.NullReferenceException()

		System.Type type = boolean.GetType()
		throw new System.NullReferenceException()
		source. = constant46
		System.String _className = local22._className
		source. = _className
		Epic.OnlineServices.ExternalAllocationException externalAllocationException = new Epic.OnlineServices.ExternalAllocationException()

		externalAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryAllocate(System.IntPtr& target, System.Nullable`1<T> source)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(target) //(IntPtr& target)

		[instruction error - managed method being called is null]

		if (boolean == False)

		    if ( != boolean)
		          = boolean.

		        [instruction error - managed method being called is null]
		        return boolean
		    endif
            
		    ulong local6 = 0
		    return local6
		endif
        
		//UNKNOWN CLASS OFFSET READ HERE
		throw new System.NullReferenceException()

		System.Type type = .GetType()
		Epic.OnlineServices.ExternalAllocationException externalAllocationException = new Epic.OnlineServices.ExternalAllocationException()

		externalAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryAllocate(System.IntPtr& target, System.String source)

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(target) //(IntPtr& target)

		[instruction error - managed method being called is null]

		if (boolean == False)

		    if (source != 0)
		        System.Int32 m_stringLength = source.m_stringLength
		        System.Int32 local8 = m_stringLength + 1

		        System.Boolean boolean2 = Epic.OnlineServices.Helper.TryConvert()

		        if (boolean2 != False)

		            System.Boolean boolean3 = Epic.OnlineServices.Helper.TryAllocate<System.Byte>()
		            return boolean3
		        endif
                
		        ulong local13 = 0
		        return local13
		    endif
            
		    throw new System.NullReferenceException()

		    System.Type type = source.GetType()
		    Epic.OnlineServices.ExternalAllocationException externalAllocationException = new Epic.OnlineServices.ExternalAllocationException()

		    externalAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryAllocate(System.IntPtr& target, T[] source, System.Boolean isElementAllocated)
		ulong local3 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(target) //(IntPtr& target)

		[instruction error - managed method being called is null]

		if (boolean == False)

		    if (source != 0)

		        if (isElementAllocated == False)
		        else
		        endif
                

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IntPtr' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)
		        System.Int32 length = source.Length
		        System.Int32 local13 = length * int32

		        System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(target, local13, local3) //(IntPtr& target, Int32 size, Allocation& allocation)

		        if (boolean2 == False)
                    goto INSN_182F7B2AD
                endif

		        ..ctor(isElementAllocated) //(T value)

		        local3.SetCachedData(source, local3) //(Object data, Nullable`1 isCachedArrayElementAllocated)

		        while (local3 < source.Length)

		            System.Object value = source.GetValue(local3) //(Int32 index)

		            if ( == 1)
		            endif
                    
		              = local3.
		            local19 = value

		            if (isElementAllocated != False)
                        goto INSN_182F7B044
                    endif

		            System.Int64 int64 = target.ToInt64()
		            System.Int32 local23 = int32 * local3
		            local23 += int64

		            Unity.Collections.xxHash3.Write64LE(local3, local23) //(Void* addr, UInt64 value)
		              = int64.
		            local3 += 1
		        endwhile
                
		        goto INSN_182F7B289
                

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle()

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'String' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = typeFromHandle2.Equals(typeFromHandle3) //(Object obj)

		        if (boolean3 != False)
                    goto INSN_182F7B1B9
                endif

		        System.Type typeFromHandle4 = System.Type.GetTypeFromHandle()

		        System.Type baseType = typeFromHandle4.BaseType

		        System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Handle' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean4 = baseType.Equals(typeFromHandle5) //(Object obj)

		        if (boolean4 != False)
                    goto INSN_182F7B14C
                endif
		          = boolean4.

		        INSN_182F7B14C:
		          = boolean4.

		        if ( != 1)
                    goto INSN_182F7B16A
                endif

		        INSN_182F7B16A:

		        System.Boolean boolean5 = Epic.OnlineServices.Helper.TryConvert()

		        INSN_182F7B1B9:
		          = boolean4.

		        if ( != 1)
                    goto INSN_182F7B1D3
                endif

		        INSN_182F7B1D3:
		        boolean4 = boolean5

		        System.Boolean boolean6 = Epic.OnlineServices.Helper.TryAllocate()

		        System.Int64 int642 = target.ToInt64()
		        System.Int32 local46 = int32 * local3
		        local46 += int642

		        Unity.Collections.xxHash3.Write64LE(local3, local46) //(Void* addr, UInt64 value)
		        ulong local47 = 0

		        System.Runtime.InteropServices.Marshal.StructureToPtr<System.IntPtr>(local25, local3, local47) //(T structure, IntPtr ptr, Boolean fDeleteOld)
		        local3 += 1

		        INSN_182F7B289:
		        System.Int64 local48 = 1
		        return local48
		    endif
            
		endif
        
		throw new System.NullReferenceException()

		System.Type type = source.GetType()
		Epic.OnlineServices.ExternalAllocationException externalAllocationException = new Epic.OnlineServices.ExternalAllocationException()

		externalAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryAllocateCacheOnly(System.IntPtr& target, T source)
		ulong local2 = 0

		System.Boolean boolean = Epic.OnlineServices.Helper.TryRelease(target) //(IntPtr& target)

		[instruction error - managed method being called is null]

		if (boolean == False)

		    if (source != 0)
		        System.Int32 1 = 1

		        System.Boolean boolean2 = Epic.OnlineServices.Helper.TryMarshalAllocate(target, 1, local2) //(IntPtr& target, Int32 size, Allocation& allocation)

		        if (boolean2 != False)

		            local2.SetCachedData()
		            return True
		        endif
                
		        ulong local10 = 0
		        return local10
		    endif
            
		    throw new System.NullReferenceException()

		    System.Type type = source.GetType()
		    Epic.OnlineServices.ExternalAllocationException externalAllocationException = new Epic.OnlineServices.ExternalAllocationException()

		    externalAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryRelease(System.IntPtr& target)
		ulong local1 = 0

		[instruction error - managed method being called is null]

		if (Type == 0)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations = Epic.OnlineServices.Helper.s_Allocations

		    System.Boolean boolean = s_Allocations.TryGetValue()

		    if (boolean != False)
		          = local1.

		        if (boolean != False)
		              = local1.

		            System.Boolean value = .Value

		            if (value == False)
		                  = local1.

		                System.Type type = .GetType()

		                System.Type elementType = type.GetElementType()
		            else

		                System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IntPtr' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		            endif
                    

		            System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle) //(Type t)
		              = local1.

		            [instruction error - managed method being called is null]

		            if (local1 >= int32)
                        goto INSN_184877B23
                    endif
		              = local1.

		            System.Boolean value2 = .Value

		            if (value2 != False)
                        goto INSN_184877A9C
                    endif

		            System.Object value3 = int32.GetValue(local1) //(Int32 index)

		            if (value3 == 0)
                        goto INSN_184877B1A
                    endif

		            if (value3 == 0)
                        goto INSN_184877B1A
                    endif
		            local1 += 1

		            INSN_184877A9C:

		            System.Int64 int64 = target.ToInt64()
		            System.Int32 local22 = int32 * local1
		            local22 += int64

		            [instruction error - managed method being called is null]

		            System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.ReadIntPtr(local1) //(IntPtr ptr)

		            System.Boolean boolean2 = Epic.OnlineServices.Helper.TryRelease(intPtr) //(IntPtr& target)

		            INSN_184877B1A:
		            local1 += 1

		            INSN_184877B23:
		        endif
                
		          = local1.

		        if (boolean == False)
                    goto INSN_184877B7A
                endif
		          = local1.

		        if (boolean == False)
                    goto INSN_184877B7A
                endif

		        INSN_184877B7A:

		        System.Runtime.InteropServices.Marshal.FreeHGlobal()
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations2 = Epic.OnlineServices.Helper.s_Allocations

		        System.Boolean boolean3 = s_Allocations2.Remove()
		        target.m_value = local1
		    else
		        ulong local32 = 0
		    endif
            
		    return local32
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryFetch(System.IntPtr source, T& target)
		ulong local3 = 0
		target. = 
		target. = 

		System.Boolean boolean = source.Equals(local3) //(Object obj)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations = Epic.OnlineServices.Helper.s_Allocations
		    throw new System.NullReferenceException()

		    if (local6 != 0)
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations2 = Epic.OnlineServices.Helper.s_Allocations

		        Epic.OnlineServices.Helper/Allocation item = s_Allocations2.Item
		        System.Object CachedData = item.<CachedData>k__BackingField

		        if (CachedData != 0)

		            System.Type type = CachedData.GetType()

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean2 = type.Equals(typeFromHandle) //(Object obj)
		            System.Object CachedData2 = item.<CachedData>k__BackingField

		            if (boolean2 == False)

		                if (CachedData2 == 0)
		                endif
                        
		                  = boolean2.

		                if ("{il2cpp array field il2cppMethodInfo->}" == 1)
		                endif
                        
		            else

		                System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(source, typeFromHandle2) //(IntPtr ptr, Type structureType)
		                  = source.

		                if ("{il2cpp array field il2cppMethodInfo->}" == 1)
		                endif
                        
		            endif
                    
		            local21 = object
		            target. = local21
		            local22 = object
		            target. = local22
		            return True
		        endif
                
		        ulong local23 = 0
		        return local23
		    endif
            

		    System.Type type2 = CachedData2.GetType()
		      = CachedData2.

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle()
		    Epic.OnlineServices.CachedTypeAllocationException cachedTypeAllocationException = new Epic.OnlineServices.CachedTypeAllocationException()

		    cachedTypeAllocationException..ctor(source, type2, typeFromHandle3) //(IntPtr address, Type foundType, Type expectedType)



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryFetch(System.IntPtr source, System.Nullable`1<T>& target)
		ulong local3 = 0
		target.value = 

		System.Boolean boolean = source.Equals(local3) //(Object obj)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations = Epic.OnlineServices.Helper.s_Allocations
		    throw new System.NullReferenceException()

		    if (local6 != 0)
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations2 = Epic.OnlineServices.Helper.s_Allocations

		        Epic.OnlineServices.Helper/Allocation item = s_Allocations2.Item
		        System.Object CachedData = item.<CachedData>k__BackingField

		        if (CachedData != 0)

		            System.Type type = CachedData.GetType()

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean2 = type.Equals(typeFromHandle) //(Object obj)
		            System.Object CachedData2 = item.<CachedData>k__BackingField

		            if (boolean2 == False)

		                if (CachedData2 == 0)
		                endif
                        

		                if (CachedData2 != 0)
		                else

		                    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Object object = System.Runtime.InteropServices.Marshal.PtrToStructure(source, typeFromHandle2) //(IntPtr ptr, Type structureType)

		                    if (object != 0)
		                    endif
                            
		                endif
                        
		                target.value = 
		            else
		                ulong local21 = 0
		            endif
                    
		            return local21
		        endif
                

		        System.Type type2 = CachedData2.GetType()

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		        Epic.OnlineServices.CachedTypeAllocationException cachedTypeAllocationException = new Epic.OnlineServices.CachedTypeAllocationException()

		        cachedTypeAllocationException..ctor(source, type2, typeFromHandle3) //(IntPtr address, Type foundType, Type expectedType)



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryFetchHandle(System.IntPtr source, THandle[]& target, System.Int32 arrayLength)
		ulong local3 = 0
		target. = local3

		[instruction error - managed method being called is null]

		if (Type == 0)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations = Epic.OnlineServices.Helper.s_Allocations
		    throw new System.NullReferenceException()

		    if (local8 != 0)
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations2 = Epic.OnlineServices.Helper.s_Allocations

		        Epic.OnlineServices.Helper/Allocation item = s_Allocations2.Item
		        System.Object CachedData = item.<CachedData>k__BackingField

		        System.Type type = CachedData.GetType()

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean = type.Equals(typeFromHandle) //(Object obj)
		        System.Object CachedData2 = item.<CachedData>k__BackingField

		        if (boolean == False)

		            if (CachedData2 != 0)
                        goto INSN_1826BC7E5
                    endif
		        endif
                

		        [instruction error - managed method being called is null]

		        if (boolean != arrayLength)
                    goto INSN_1826BC886
                endif
		          = boolean.

		        if ( != 1)
                    goto INSN_1826BC5E8
                endif

		        INSN_1826BC5E8:
		        target. = boolean
		          = boolean.

		        if ("{il2cpp array field il2cppMethodInfo->}" != 1)
                    goto INSN_1826BC610
                endif

		        INSN_1826BC610:
		        System.Int64 local20 = 1
		        return local20
		    endif
            

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'IntPtr' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle2) //(Type t)
		    System.RuntimeTypeHandle _impl = typeFromHandle2._impl

		    if ( != 1)
                goto INSN_1826BC6C1
            endif

		    INSN_1826BC6C1:
		      = new ()
		      = _impl.

		    System.Boolean boolean2 = int32.ContainsKey()

		    if (arrayLength <= 0)
                goto INSN_1826BC7B4
            endif

		    [instruction error - managed method being called is null]
		    local3 += boolean2

		    [instruction error - managed method being called is null]

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.ReadIntPtr(local3) //(IntPtr ptr)
		      = intPtr.
		    local3 += 1
		    local3 += int32

		    INSN_1826BC7B4:
		      = intPtr.
		    target. = intPtr
		endif
        
		ulong local32 = 0
		return local32

		INSN_1826BC7E5:

		System.Type type2 = .GetType()
		ulong local35 = 0

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		Epic.OnlineServices.CachedTypeAllocationException cachedTypeAllocationException = new Epic.OnlineServices.CachedTypeAllocationException()

		cachedTypeAllocationException..ctor(local35, type2, typeFromHandle3) //(IntPtr address, Type foundType, Type expectedType)

		INSN_1826BC886:
		throw new System.NullReferenceException()

		[instruction error - managed method being called is null]
		Epic.OnlineServices.CachedArrayAllocationException cachedArrayAllocationException = new Epic.OnlineServices.CachedArrayAllocationException()

		cachedArrayAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryFetch(System.IntPtr source, T[]& target, System.Int32 arrayLength, System.Boolean isElementAllocated)
		ulong local4 = 0
		target. = local4

		[instruction error - managed method being called is null]

		if (Type == 0)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations = Epic.OnlineServices.Helper.s_Allocations
		    throw new System.NullReferenceException()

		    if (local9 != 0)
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> s_Allocations2 = Epic.OnlineServices.Helper.s_Allocations

		        Epic.OnlineServices.Helper/Allocation item = s_Allocations2.Item
		        System.Object CachedData = item.<CachedData>k__BackingField

		        System.Type type = CachedData.GetType()

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean = type.Equals(typeFromHandle) //(Object obj)
		        System.Object CachedData2 = item.<CachedData>k__BackingField

		        if (boolean == False)

		            if (CachedData2 != 0)
                        goto INSN_1826BCD57
                    endif
		        endif
                

		        [instruction error - managed method being called is null]

		        if (boolean != arrayLength)
                    goto INSN_1826BCDF7
                endif
		          = boolean.

		        if ( != 1)
                    goto INSN_1826BCB45
                endif

		        INSN_1826BCB45:
		        target. = boolean
		          = boolean.

		        if ( != 1)
                    goto INSN_1826BCB6D
                endif

		        INSN_1826BCB6D:
		        System.Int64 local21 = 1
		        return local21
		    endif
            

		    if (isElementAllocated != False)
                goto INSN_1826BCBC6
            endif

		    INSN_1826BCBC6:

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'IntPtr' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Int32 int32 = System.Runtime.InteropServices.Marshal.SizeOf(typeFromHandle2) //(Type t)
		      = typeFromHandle2.

		    if ( != 1)
                goto INSN_1826BCC33
            endif

		    INSN_1826BCC33:
		      = new ()
		      = typeFromHandle2.

		    System.Boolean boolean2 = int32.ContainsKey()

		    if (arrayLength <= 0)
                goto INSN_1826BCD26
            endif

		    [instruction error - managed method being called is null]
		    System.Int32 local29 = int32 * local4
		    local29 += boolean2

		    [instruction error - managed method being called is null]

		    if (isElementAllocated == False)
                goto INSN_1826BCCC2
            endif

		    System.IntPtr intPtr = System.Runtime.InteropServices.Marshal.ReadIntPtr(local4) //(IntPtr ptr)

		    INSN_1826BCCC2:
		      = intPtr.
		      = intPtr.
		    local4 += 1

		    INSN_1826BCD26:
		      = intPtr.
		    target. = intPtr
		endif
        
		ulong local32 = 0
		return local32

		INSN_1826BCD57:

		System.Type type2 = .GetType()

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Type' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		Epic.OnlineServices.CachedTypeAllocationException cachedTypeAllocationException = new Epic.OnlineServices.CachedTypeAllocationException()

		cachedTypeAllocationException..ctor(arrayLength, type2, typeFromHandle3) //(IntPtr address, Type foundType, Type expectedType)

		INSN_1826BCDF7:
		throw new System.NullReferenceException()

		[instruction error - managed method being called is null]
		Epic.OnlineServices.CachedArrayAllocationException cachedArrayAllocationException = new Epic.OnlineServices.CachedArrayAllocationException()

		cachedArrayAllocationException..ctor()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryFetch(System.IntPtr source, System.String& target)
		ulong local4 = 0

		System.Boolean boolean = source.Equals(local4) //(Object obj)

		if (boolean == False)
		    ulong local6 = 0

		    System.Byte byte = System.Runtime.InteropServices.Marshal.ReadByte(source, local6) //(IntPtr ptr, Int32 ofs)

		    if (byte != constant12)
		        local6 += 1
		    endif
            
		    System.Byte[] local9 = new System.Byte[local6]
		    ulong local11 = 0

		    System.Runtime.InteropServices.Marshal.Copy(source, local9, local11, local6) //(IntPtr source, Byte[] destination, Int32 startIndex, Int32 length)
		    ulong local12 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		    System.String string = uTF8.GetString(local9) //(Byte[] bytes)
		    target. = string
		    return True
		endif
        
		ulong local15 = 0
		return local15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.IntPtr source, THandle& target)
		ulong local2 = 0
		ulong local4 = 0
		target. = local2

		System.Boolean boolean = System.IntPtr.op_Inequality(source, local4) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    target. = boolean
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(TSource source, TTarget& target)
		target. = ISettable
		target. = ISettable

		if ("{il2cpp array field il2cppMethodInfo->}" == 1)
		endif
        
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(Epic.OnlineServices.Handle source, System.IntPtr& target)

		if (source != 0)
		    ulong local3 = 0

		    System.Boolean boolean = source.Equals(local3) //(Handle other)

		    if (boolean == False)
		        System.IntPtr InnerHandle = source.<InnerHandle>k__BackingField
		        target.m_value = InnerHandle
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.Byte[] source, System.String& target)
		ulong local2 = 0
		target. = local2

		if (source != 0)
		    System.Int32 length = source.Length

		    while (local2 < length)

		        if ( != 0)
		            local2 += 1
		            local2 += 1
		        endwhile
                
		        ulong local5 = 0

		        System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		        System.Collections.Generic.IEnumerable`1<System.Byte> iEnumerable = System.Linq.Enumerable.Take<System.Byte>(source, local2) //(IEnumerable`1 source, Int32 count)

		        System.Byte[] byteArray = System.Linq.Enumerable.ToArray<System.Byte>(iEnumerable) //(IEnumerable`1 source)

		        System.String string = uTF8.GetString(byteArray) //(Byte[] bytes)
		        target. = string
		        return True
		    endif
            
		    ulong local10 = 0
		    return local10
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.String source, System.Byte[]& target, System.Int32 length)
		string  = source == 0 ? "" : ""
		ulong local3 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		System.Collections.Generic.IEnumerable`1<System.Char> iEnumerable = System.Linq.Enumerable.Take<System.Char>()

		System.Char[] charArray = System.Linq.Enumerable.ToArray<System.Char>(iEnumerable) //(IEnumerable`1 source)
		ulong local8 = 0

		System.String string = local8.CreateString(charArray) //(Char[] val)
		ulong local10 = 0

		System.String string2 = string.PadRight(length, local10) //(Int32 totalWidth, Char paddingChar)

		System.Byte[] bytes = uTF8.GetBytes(string2) //(String s)
		target.m_value = bytes
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.String source, System.Byte[]& target)
		System.Int32 m_stringLength = source.m_stringLength
		System.Int32 local3 = m_stringLength + 1

		System.Boolean boolean = Epic.OnlineServices.Helper.TryConvert(source, target, local3) //(String source, Byte[]& target, Int32 length)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(T[] source, System.Int32& target)

		if (source != 0)
		    System.Int32 length = source.Length
		    target.m_value = length
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(T[] source, System.UInt32& target)
		ulong local2 = 0
		target.m_value = local2

		if (local2 == 0)
		    return local2
		endif
        
		target.m_value = local2
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(TSource[] source, TTarget[]& target)
		target. = ISettable

		if (source != 0)

		    if ( == 1)
		    endif
            
		    System.Int32 length = source.Length
		      = new [0]
		    target. = ISettable
		    ulong local3 = 0
		    ulong local4 = 0

		    while (local4 < source.Length)
		          = local4.
		        System.Int32 0 = 0
		        TSource tSource = source[]
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local6 = 0

		        if (local6 < il2cppMethodInfo)
		            local4 = local6
		            local6 += local6

		            if ( == ISettable)
                        goto INSN_182F9C32A
                    endif
		            local6 += 1
		        endif
                
		        local3 += 1
		        local4 = local3
		    endwhile
            
		    goto INSN_182F9C341
            
		     += 0
		    local3 += 312
		    local3 += 
		endif
        
		System.Int64 local8 = 1
		return local8
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.Int32 source, System.Boolean& target)
		System.Boolean local2 = source != 0
		target.m_value = local2
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.Boolean source, System.Int32& target)
		target.m_value = source
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.Nullable`1<System.DateTimeOffset> source, System.Int64& target)
		ulong local2 = 0
		ulong local3 = 0

		if ( != local2)

		    ..ctor()

		    T value = .Value

		    System.DateTime utcDateTime = .UtcDateTime

		    System.TimeSpan timeSpan = System.DateTime.op_Subtraction(utcDateTime, local3) //(DateTime d1, DateTime d2)
		     += timeSpan
		    //Looks like there should be an integer division here but the divisor couldn't be resolved.
		    local14 += local14
		    target.m_value = local14
		endif
        
		System.Int64 local15 = 1
		return local15



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryConvert(System.Int64 source, System.Nullable`1<System.DateTimeOffset>& target)
		ulong local2 = 0
		ulong local3 = 0
		target.value = local2
		target. = local2
		target. = local2

		..ctor()
		ulong local5 = 0

		[instruction error - managed method being called is null]
		System.Int64 local6 = source * 0x989680
		ulong local7 = 0
		System.TimeSpan zero = System.TimeSpan.Zero

		..ctor(local5, zero) //(Int64 ticks, TimeSpan offset)
		ulong local10 = 0

		..ctor(local7) //(T value)
		target.value = local10
		return True



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean CanRemoveCallback(System.IntPtr clientDataAddress, TCallbackInfo callbackInfo)
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks = Epic.OnlineServices.Helper.s_Callbacks

		System.Boolean boolean = s_Callbacks.TryGetValue(clientDataAddress, local2) //(TKey key, TValue& value)

		if (boolean != False)
		      = local2.

		    if (local2 != 0)
		        ulong local5 = 0
		        return local5
		    endif
            

		    if (boolean != False)
                goto INSN_180E9EE07
            endif
		    return True

		    INSN_180E9EE07:

		    Epic.OnlineServices.Result value = .Value
		    System.Int32 local9 = value.value__

		    System.Boolean isOperationComplete = Epic.OnlineServices.Common.IsOperationComplete()
		    return isOperationComplete
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryGetAndRemoveCallback(System.IntPtr clientDataAddress, TCallbackInfo callbackInfo, TCallback& callback)
		ulong local3 = 0
		callback. = local3

		[instruction error - managed method being called is null]

		if (local3 != 0)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks = Epic.OnlineServices.Helper.s_Callbacks
		    throw new System.NullReferenceException()

		    if (local7 != 0)
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks2 = Epic.OnlineServices.Helper.s_Callbacks

		        Epic.OnlineServices.Helper/DelegateHolder item = s_Callbacks2.Item

		        if (item == 0)
		        else

		            if (item == 0)
                        goto INSN_1826CE387
                    endif
		        endif
                
		        callback. = item

		        if (item == 0)
                    goto INSN_1826CE2B2
                endif

		        if (item == 0)
                    goto INSN_1826CE37B
                endif

		        INSN_1826CE2B2:

		        if ( == 0)
                    goto INSN_1826CE35B
                endif
		          = item.

		        if (item == 0)
                    goto INSN_1826CE357
                endif
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks3 = Epic.OnlineServices.Helper.s_Callbacks

		        System.Boolean boolean = s_Callbacks3.Remove()

		        System.Boolean boolean2 = Epic.OnlineServices.Helper.TryRelease()

		        INSN_1826CE357:
		    else
		        ulong local16 = 0
		    endif
            
		    return local16

		    INSN_1826CE37B:

		    INSN_1826CE387:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryGetStaticCallback(System.String key, TCallback& callback)
		ulong local2 = 0
		callback. = local2
		System.Collections.Generic.Dictionary`2<System.String,Epic.OnlineServices.Helper/DelegateHolder> s_StaticCallbacks = Epic.OnlineServices.Helper.s_StaticCallbacks
		throw new System.NullReferenceException()

		if (local4 != 0)
		    System.Collections.Generic.Dictionary`2<System.String,Epic.OnlineServices.Helper/DelegateHolder> s_StaticCallbacks2 = Epic.OnlineServices.Helper.s_StaticCallbacks

		    Epic.OnlineServices.Helper/DelegateHolder item = s_StaticCallbacks2.Item

		    if (item == 0)
		    else

		        if (item == 0)
                    goto INSN_1826CFEF2
                endif
		    endif
            
		    callback. = item

		    if (item == 0)
                goto INSN_1826CFEB1
            endif

		    if (item == 0)
                goto INSN_1826CFEE6
            endif

		    INSN_1826CFEB1:

		    if ( == 0)
                goto INSN_1826CFEDC
            endif
		    return True
		endif
        
		throw new System.NullReferenceException()

		INSN_1826CFEF2:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Boolean TryGetStructCallback(System.IntPtr clientDataAddress, TCallback& structCallback)
		ulong local2 = 0
		ulong local4 = 0
		structCallback. = local2

		System.Boolean boolean = System.IntPtr.op_Inequality(clientDataAddress, local4) //(IntPtr value1, IntPtr value2)

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks = Epic.OnlineServices.Helper.s_Callbacks
		    throw new System.NullReferenceException()

		    if (local7 != 0)
		        System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> s_Callbacks2 = Epic.OnlineServices.Helper.s_Callbacks

		        Epic.OnlineServices.Helper/DelegateHolder item = s_Callbacks2.Item
		        System.Delegate[] StructDelegates = item.<StructDelegates>k__BackingField
		          = item.

		        if ( == 0)
		            System.Func`2<System.Delegate,System.Boolean> func = new System.Func`2<System.Delegate,System.Boolean>()

		            func..ctor()
		             += 8
		        endif
                

		        System.Delegate delegate = System.Linq.Enumerable.FirstOrDefault<System.Delegate>()

		        if ( != 1)
                    goto INSN_1826D06AA
                endif

		        INSN_1826D06AA:
		        ulong local13 = 0

		        if (delegate != 0)
                    goto INSN_1826D06C3
                endif

		        INSN_1826D06C3:

		        if (local13 == 0)
                    goto INSN_1826D076D
                endif
		        structCallback. = local13
		          = local13.
		          = local13.

		        if ("{il2cpp array field il2cppMethodInfo->}" != 1)
                    goto INSN_1826D070C
                endif

		        INSN_1826D070C:

		        if (local13 == 0)
                    goto INSN_1826D0732
                endif

		        if (local13 == 0)
                    goto INSN_1826D0761
                endif

		        INSN_1826D0732:

		        if ( == 0)
                    goto INSN_1826D0747
                endif
		    else
		        ulong local15 = 0
		    endif
            
		    return local15

		    INSN_1826D0761:

		    INSN_1826D076D:



	Generated Pseudocode:

	Declaring Type: Epic.OnlineServices.Helper
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation> dictionary = new System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/Allocation>()

		dictionary..ctor()
		Epic.OnlineServices.Helper.s_Allocations = dictionary
		System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder> dictionary2 = new System.Collections.Generic.Dictionary`2<System.IntPtr,Epic.OnlineServices.Helper/DelegateHolder>()

		dictionary2..ctor()
		 += 8
		Epic.OnlineServices.Helper.s_Allocations = dictionary2
		System.Collections.Generic.Dictionary`2<System.String,Epic.OnlineServices.Helper/DelegateHolder> dictionary3 = new System.Collections.Generic.Dictionary`2<System.String,Epic.OnlineServices.Helper/DelegateHolder>()

		dictionary3..ctor()
		 += 16
		Epic.OnlineServices.Helper.s_Allocations = dictionary3


