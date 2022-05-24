Type: ReferencePool`1


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Int32 get_Capacity()

		[instruction error - managed method being called is null]
		return 



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void .ctor(System.Int32 capacity, System.Boolean resizeable, System.Boolean individualReferenceLocks)

		base..ctor()
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this._ResizeLock = readerWriterLockSlim
		  = this.
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0

		..ctor(capacity, resizeable, local9) //(Int32 capacity, Boolean resizable, Int32 minFreeIndices)
		this._IdCollection = local7
		this._IdCollection = local7
		this._IdCollection = local7
		  = local7.

		if ( == 1)
		endif
        
		  = new [capacity]
		this. = local7

		if (individualReferenceLocks == False)
            goto INSN_18576F308
        endif
		StunShared.SpinLock[] local11 = new StunShared.SpinLock[capacity]

		INSN_18576F308:
		  = this.

		while (local8 < local11.Length)
		      = this.

		    if (local11 != 0)
		        ulong local12 = 0
		        local11[0] = local12
		          = this.
		    endif
            
		    StunShared.SpinLock local13 = local11[20]
		      = local13.
		    System.Int32 2 = 2
		     += 2
		    local11.lockObj = constant18
		     += local8
		      = this.
		    local8 += 1
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Boolean IsValid(StunMetrics.DataId id)
		ulong local3 = 0

		if ( != local3)
		    System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeLock) //(ReaderWriterLockSlim lock)
		    System.Byte generation = id.Generation

		    System.Boolean boolean = this.Internal_IsValid()

		    .Dispose()

		    if (constant9 != 0)
                goto INSN_18576ADC1
            endif

		    if (local10 != 0)
		        System.UInt32 local12 = local10 - 1

		        if ( == 52)
		            return boolean
		        endif
                
		        System.Byte generation2 = id.Generation

		        System.Boolean boolean2 = this.Internal_IsValid()
		        return boolean2

		        INSN_18576ADC1:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Boolean Internal_IsValid(StunMetrics.DataId id)
		System.Byte generation = id.Generation

		System.Boolean isValid = .IsValid()
		return isValid



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	StunMetrics.DataId New()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	StunMetrics.DataId New(TValue value)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		if ( != local3)
		    ulong local4 = 0
		      = .

		    StunMetrics.Utils.LockUtil/RWSlim/UpgradeableReadLock local5 = StunMetrics.Utils.LockUtil/RWSlim.EnterUpgradeableReadLock()
		      = local5.



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	StunMetrics.DataId Internal_New(TValue& value)
		ulong local3 = 0
		ulong local4 = 0

		StunMetrics.DataId dataId = StunMetrics.DataId.GetDataId()
		System.Byte generation = dataId.Generation

		if ( != local4)
		      = dataId.
		endif
        

		if ( == local4)
            goto INSN_18576667C
        endif
		  = .

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		  = .
		spinLockArrayLock += spinLockArrayLock
		value. = constant13
		 += value

		.Dispose()

		if (constant15 != 0)
            goto INSN_185766753
        endif

		INSN_18576667C:
		System.Action`1<System.String> logWarning = StunMetrics.MetricsLogger.LogWarning
		  = .

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.String name = typeFromHandle.Name

		System.String string = System.String.Concat("ReferencePool<", name, "> at maximum Capacity. Failed to add more objects.") //(String str0, String str1, String str2)

		logWarning.Invoke(string) //(T obj)
		return constant14
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_185766753:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Internal_VerifySize()
		ulong local2 = 0
		System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		StunMetrics.Utils.LockUtil/RWSlim/WriteLock writeLock = StunMetrics.Utils.LockUtil/RWSlim.EnterWriteLock(_ResizeLock) //(ReaderWriterLockSlim lock)

		[instruction error - managed method being called is null]
		  = this.
		System.Action`1<System.String> logWarning = StunMetrics.MetricsLogger.LogWarning
		System.Int32 6 = 6
		System.String[] local8 = new System.String[0]

		if ("ReferencePool<" != 0)

		    if ("ReferencePool<" == 0)
                goto INSN_185769286
            endif
		endif
        
		local8[0] = "ReferencePool<"

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.String name = typeFromHandle.Name

		if (name == 0)
            goto INSN_185769091
        endif

		if (name == 0)
            goto INSN_1857692A5
        endif

		INSN_185769091:
		local8[1] = name

		if ("> reached maximum Capacity. Resizing " == 0)
            goto INSN_1857690D5
        endif

		if ("> reached maximum Capacity. Resizing " == 0)
            goto INSN_1857692C3
        endif

		INSN_1857690D5:
		local8[2] = "> reached maximum Capacity. Resizing "
		  = this.

		System.String string = .ToString()

		if (string == 0)
            goto INSN_18576912E
        endif

		if (string == 0)
            goto INSN_1857692E1
        endif

		INSN_18576912E:
		local8[3] = string

		if (" => " == 0)
            goto INSN_185769172
        endif

		if (" => " == 0)
            goto INSN_1857692FF
        endif

		INSN_185769172:
		local8[4] = " => "

		[instruction error - managed method being called is null]

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_1857691C6
        endif

		if (string2 == 0)
            goto INSN_18576931D
        endif

		INSN_1857691C6:
		local8[5] = string2

		System.String string3 = System.String.Concat(local8) //(String[] values)

		logWarning.Invoke(string3) //(T obj)

		if ( == 0)
            goto INSN_185769228
        endif

		[instruction error - managed method being called is null]

		System.Array.Resize<StunShared.SpinLock>()

		INSN_185769228:

		[instruction error - managed method being called is null]

		.Dispose()

		if (constant77 != 0)
            goto INSN_185769355
        endif
		return

		INSN_185769286:
		throw new System.IndexOutOfRangeException()

		INSN_1857692A5:
		throw new System.IndexOutOfRangeException()

		INSN_1857692C3:
		throw new System.IndexOutOfRangeException()

		INSN_1857692E1:
		throw new System.IndexOutOfRangeException()

		INSN_1857692FF:
		throw new System.IndexOutOfRangeException()

		INSN_18576931D:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_185769355:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Return(StunMetrics.DataId dataId)
		. = 18446744073709551614
		ulong local2 = 0
		  = this.
		  = dataId.

		if (this < )

		    if ( != local2)
		        System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		        StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeLock) //(ReaderWriterLockSlim lock)

		        this.Internal_Return(dataId) //(DataId& )

		        .Dispose()

		        if (constant9 != 0)
                    goto INSN_18576CF81
                endif

		        if (local7 != 0)
		            System.UInt32 local9 = local7 - 1

		            if ( == 71)
                        goto INSN_18576CF6F
                    endif
		        endif
                

		        this.Internal_Return(dataId) //(DataId& )
		    endif
            
		    return
		    throw new System.NullReferenceException()

		    INSN_18576CF81:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Internal_Return(StunMetrics.DataId& dataId)
		  = this.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		System.Byte generation = dataId.Generation

		System.Boolean boolean = this.Internal_IsValid()

		if (boolean != False)
		    System.Byte generation2 = dataId.Generation
		    System.UInt32 index = dataId.Index

		    System.Boolean boolean2 = .Return(index, generation2) //(UInt32 index, Byte generation)

		    if (boolean2 != False)
		          = this.
		        System.UInt32 index2 = dataId.Index
		        index2 += 2
		        index2 += index2
		        ulong local15 = 0
		        this._IdCollection = local15
		        this._IdCollection = local15
		    endif
            
		else
		endif
        

		.Dispose()

		if (constant12 != 0)
            goto INSN_185766F73
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_185766F73:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TValue GetCopy(StunMetrics.DataId id)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		if ( != local3)
		      = id.

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock()
		      = readLock.
		      = this.

		    .Dispose()

		    if (constant9 != 0)
                goto INSN_1857624FC
            endif

		    if (local9 != 0)
		        System.UInt32 local11 = local9 - 1

		        if ( == 52)
		        else
		              = local3.
		              = this.
		        endif
                
		        this. = constant16
		        return this

		        INSN_1857624FC:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TValue Internal_GetCopy(StunMetrics.DataId id)
		. = 18446744073709551614
		ulong local2 = 0
		  = id.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		  = spinLockArrayLock.
		System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		if (_ResizeLock != 0)
		      = id.
		     += 2
		     += constant5
		else
		endif
        

		.Dispose()

		if (constant7 != 0)
            goto INSN_1857641B9
        endif
		return constant6
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_1857641B9:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`1<TValue> doRef)
		. = 18446744073709551614
		ulong local3 = 0

		if ( != local3)
		    System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeLock) //(ReaderWriterLockSlim lock)
		    System.Byte generation = key.Generation

		    this.Internal_Do()

		    .Dispose()

		    if (constant10 != 0)
                goto INSN_1857619F7
            endif

		    if (local9 != 0)
		        System.UInt32 local11 = local9 - 1

		        if ( == 52)
                    goto INSN_1857619E9
                endif
		    endif
            
		    System.Byte generation2 = key.Generation

		    this.Internal_Do()

		    INSN_1857619E9:
		    return

		    INSN_1857619F7:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`2<TValue,T1> doRef, T1 param1)
		. = 18446744073709551614
		ulong local4 = 0

		if ( != local4)
		    System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeLock) //(ReaderWriterLockSlim lock)
		    System.Byte generation = key.Generation

		    .Dispose()

		    if (constant9 != 0)
                goto INSN_183D2B941
            endif

		    if (local11 != 0)
		        System.UInt32 local13 = local11 - 1

		        if ( == 54)
                    goto INSN_183D2B933
                endif
		    endif
            
		    System.Byte generation2 = key.Generation

		    INSN_183D2B933:
		    return

		    INSN_183D2B941:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`3<TValue,T1,T2> doRef, T1 param1, T2 param2)
		. = 18446744073709551614
		ulong local5 = 0

		if ( != local5)
		    System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeLock) //(ReaderWriterLockSlim lock)
		    System.Byte generation = key.Generation

		    .Dispose()

		    if (constant10 != 0)
                goto INSN_183D2A5AD
            endif

		    if (local13 != 0)
		        System.UInt32 local15 = local13 - 1

		        if ( == 58)
                    goto INSN_183D2A59F
                endif
		    endif
            
		    System.Byte generation2 = key.Generation

		    INSN_183D2A59F:
		    return

		    INSN_183D2A5AD:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`4<TValue,T1,T2,T3> doRef, T1 param1, T2 param2, T3 param3)
		. = 18446744073709551614
		ulong local6 = 0

		if ( != local6)
		    System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeLock) //(ReaderWriterLockSlim lock)
		      = .
		    System.Byte generation = key.Generation

		    .Dispose()

		    if (constant14 != 0)
                goto INSN_183D2A23C
            endif

		    if (local17 != 0)
		        System.UInt32 local19 = local17 - 1

		        if ( == 62)
                    goto INSN_183D2A22B
                endif
		    endif
            
		      = .
		    System.Byte generation2 = key.Generation

		    INSN_183D2A22B:
		    return

		    INSN_183D2A23C:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Internal_Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`1<TValue> doRef)
		. = 18446744073709551614
		System.Byte generation = key.Generation
		  = this.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		System.Byte generation2 = key.Generation

		System.Boolean boolean = this.Internal_IsValid()

		if (boolean != False)
		      = this.
		     += this

		    doRef.Invoke()
		endif
        

		.Dispose()

		if (constant13 != 0)
            goto INSN_1857637E9
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_1857637E9:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Internal_Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`2<TValue,T1> doRef, T1 param1)
		. = 18446744073709551614
		System.Byte generation = key.Generation
		  = this.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		System.Byte generation2 = key.Generation
		  = generation2.
		System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		if (_ResizeLock != 0)
		      = this.
		     += this
		endif
        

		.Dispose()

		if (constant8 != 0)
            goto INSN_183D2FD96
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_183D2FD96:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Internal_Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`3<TValue,T1,T2> doRef, T1 param1, T2 param2)
		. = 18446744073709551614
		System.Byte generation = key.Generation
		  = this.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		System.Byte generation2 = key.Generation
		  = generation2.
		System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		if (_ResizeLock != 0)
		      = this.
		     += this
		endif
        

		.Dispose()

		if (constant9 != 0)
            goto INSN_183D2EB67
        endif
		return
		throw new System.IndexOutOfRangeException()

		INSN_183D2EB67:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	System.Void Internal_Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`4<TValue,T1,T2,T3> doRef, T1 param1, T2 param2, T3 param3)
		. = 18446744073709551614
		ulong local6 = 0
		System.Byte local7 = key.Generation
		ulong local8 = 0
		  = this.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock local9 = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		System.Byte local11 = key.Generation
		  = local11.
		System.Threading.ReaderWriterLockSlim local12 = this._ResizeLock

		if (local12 != 0)
		      = this.
		      = .
		    System.Int64 local15 = constant10 * 56



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`2<TValue,TResult> refFunc)
		. = 18446744073709551614
		ulong local3 = 0

		if ( != local3)
		    System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock(_ResizeLock) //(ReaderWriterLockSlim lock)
		    System.Threading.ReaderWriterLockSlim local7 = readLock._Lock

		    .Dispose()

		    if (constant7 != 0)
                goto INSN_183D2DC35
            endif

		    if (local9 != 0)
		        System.UInt32 local11 = local9 - 1

		        if ( == 56)
		            System.Threading.ReaderWriterLockSlim local12 = readLock._Lock
		            return local12
		        endif
                
		        return 

		        INSN_183D2DC35:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`3<TValue,T1,TResult> refFunc, T1 param1)
		ulong local5 = 0
		ulong local6 = 0

		if ( != local6)
		      = key.

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock()

		    .Dispose()

		    if (constant10 != 0)
                goto INSN_183D2C6BC
            endif

		    if (local12 != 0)
		        System.UInt32 local14 = local12 - 1

		        if ( == 58)
		        else
		            this. = 
		        endif
                
		        return this

		        INSN_183D2C6BC:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`4<TValue,T1,T2,TResult> refFunc, T1 param1, T2 param2)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		if ( != local6)
		      = key.

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock readLock = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock()

		    .Dispose()

		    if (constant11 != 0)
                goto INSN_183D2D0A3
            endif

		    if (local13 != 0)
		        System.UInt32 local15 = local13 - 1

		        if ( == 62)
		        else
		            this. = 
		        endif
                
		        return this

		        INSN_183D2D0A3:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`5<TValue,T1,T2,T3,TResult> refFunc, T1 param1, T2 param2, T3 param3)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0

		if ( != local7)
		    ulong local8 = 0
		      = key.

		    StunMetrics.Utils.LockUtil/RWSlim/ReadLock local9 = StunMetrics.Utils.LockUtil/RWSlim.EnterReadLock()
		    ulong local18 = 0

		    .Dispose()

		    if (constant14 != 0)
                goto INSN_183D2CC23
            endif

		    if (local16 != 0)
		        System.UInt32 local19 = local16 - 1

		        if ( == 66)
		        else
		            this. = 
		            this._ResizeLock = 



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Internal_Get(StunMetrics.DataId& key, StunMetrics.Collections.RefFuncDelegate`2<TValue,TResult> refFunc)
		. = 18446744073709551614
		ulong local3 = 0
		  = this.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		System.Byte generation = key.Generation

		System.Boolean boolean = this.Internal_IsValid()

		if (boolean == False)
		else
		      = this.
		    System.UInt32 index = key.Index
		    index += 2
		    index += this
		endif
        

		.Dispose()

		if (constant10 != 0)
            goto INSN_183D3231B
        endif
		return index
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183D3231B:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Internal_Get(StunMetrics.DataId& key, StunMetrics.Collections.RefFuncDelegate`3<TValue,T1,TResult> refFunc, T1 param1)
		. = 18446744073709551614
		  = refFunc.
		  = key.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		  = refFunc.
		  = spinLockArrayLock.

		if (spinLockArrayLock == 0)
		    ulong local9 = 0
		else
		      = key.
		      = refFunc.
		    spinLockArrayLock += key
		endif
        

		.Dispose()

		if (constant13 != 0)
            goto INSN_183D30D29
        endif
		return constant12
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183D30D29:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Internal_Get(StunMetrics.DataId& key, StunMetrics.Collections.RefFuncDelegate`4<TValue,T1,T2,TResult> refFunc, T1 param1, T2 param2)
		. = 18446744073709551614
		  = refFunc.
		  = key.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		  = refFunc.
		  = spinLockArrayLock.

		if (spinLockArrayLock == 0)
		    ulong local10 = 0
		else
		      = key.
		      = refFunc.
		    System.UInt32 local11 = spinLockArrayLock._ArrayIndex
		    System.Int64 local12 = local11 * 56
		    spinLockArrayLock += local12
		endif
        

		.Dispose()

		if (constant14 != 0)
            goto INSN_183D317B8
        endif
		return constant13
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183D317B8:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ReferencePool`1
	TResult Internal_Get(StunMetrics.DataId& key, StunMetrics.Collections.RefFuncDelegate`5<TValue,T1,T2,T3,TResult> refFunc, T1 param1, T2 param2, T3 param3)
		. = 18446744073709551614
		ulong local6 = 0
		  = refFunc.
		  = key.

		StunMetrics.Utils.LockUtil/SpinLockArray/SpinLockArrayLock spinLockArrayLock = StunMetrics.Utils.LockUtil/SpinLockArray.EnterLock()
		  = refFunc.
		  = spinLockArrayLock.
		System.Threading.ReaderWriterLockSlim _ResizeLock = this._ResizeLock

		if (_ResizeLock == 0)
		    ulong local12 = 0
		else
		      = key.
		      = refFunc.
		    _ResizeLock += constant3
		endif
        

		.Dispose()

		if (constant13 != 0)
            goto INSN_183D31012
        endif
		return constant12
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183D31012:


