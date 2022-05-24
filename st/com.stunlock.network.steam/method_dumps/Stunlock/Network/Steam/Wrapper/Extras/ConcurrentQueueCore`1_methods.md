Type: ConcurrentQueueCore`1


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void .ctor()

		base..ctor()
		System.Object object = new System.Object()

		object..ctor()
		this._crossSegmentLock = object
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> segment = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>()

		segment..ctor(32) //(Int32 )
		this._head = segment
		this._tail = segment
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void OnSerializing(System.Runtime.Serialization.StreamingContext context)

		T[] tArray = this.ToArray()
		this._serializationArray = tArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void OnSerialized(System.Runtime.Serialization.StreamingContext context)



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void OnDeserialized(System.Runtime.Serialization.StreamingContext context)

		this.InitializeFromCollection()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void InitializeFromCollection(System.Collections.Generic.IEnumerable`1<T> collection)
		ulong local3 = 0
		System.Object object = new System.Object()

		object..ctor()
		this._crossSegmentLock = object
		System.Int32 32 = 32

		if (constant9 != 0)

		    if (constant9 > 32)

		        System.Int32 int32 = Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<T>.RoundUpToPowerOf2()
		    endif
            
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> segment = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>()

		    segment..ctor(32) //(Int32 )
		    this._head = segment
		    this._tail = segment

		    if (constant34 == 0)
                goto INSN_181C3EAC5
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    if (local3 < constant34)
		        local3 += local3
		        local3 += 1
		    endif
            
		      = local3.

		    this.Enqueue(local3) //(T )
		endwhile
        
		goto INSN_181C3EB0F
        
		local3 += local3
		local3 += 312
		local3 += 

		INSN_181C3EAC5:

		if (local10 == 0)
            goto INSN_181C3EAF2
        endif

		INSN_181C3EAF2:

		if (local13 != 0)
            goto INSN_181C3EB15
        endif
		return

		INSN_181C3EB0F:
		throw new System.NullReferenceException()

		INSN_181C3EB15:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void System.Collections.ICollection.CopyTo(System.Array array, System.Int32 index)

		if (constant1 == 0)

		    if (array != 0)

		        T[] tArray = this.ToArray()

		        tArray.CopyTo(array, index) //(Array array, Int32 index)
		        return
		    endif
            

		    this.CopyTo()
		    throw new System.NullReferenceException()
		endif
        
		System.ArgumentNullException argumentNullException = new System.ArgumentNullException()

		argumentNullException..ctor("array") //(String paramName)



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Boolean System.Collections.ICollection.get_IsSynchronized()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Object System.Collections.ICollection.get_SyncRoot()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	T[] ToArray()
		ulong local2 = 0

		this.SnapForObservation()

		System.Int64 count = Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<T>.GetCount(local2, local2, local2, local2) //(Segment , Int32 , Segment , Int32 )
		T[] local7 = new T[count]

		System.Collections.Generic.IEnumerator`1<T> iEnumerator = this.Enumerate(local2, local2, local2, local2) //(Segment , Int32 , Segment , Int32 )
		ulong local10 = 0

		if (iEnumerator != 0)
		    local2 += 1
		      = local10.

		    if ( == 1)
		    endif
            

		    if (local2 >= local11)
                goto INSN_181C3FA37
            endif
		    local2 += local2

		    if (local2 == local11)
                goto INSN_181C3FA66
            endif
		    local2 += 1

		    INSN_181C3FA37:
		      = local2.

		    INSN_181C3FA66:
		    this += this
		    local2 += 312
		    local2 += constant30
		    local2 += 4
		    local2.m_value = local2
		endif
        

		if (iEnumerator == 0)
            goto INSN_181C3FAC7
        endif

		INSN_181C3FAC7:

		if (local13 != 0)
            goto INSN_181C3FB00
        endif
		return local7
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181C3FB00:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Int32 get_Count()
		ulong local1 = 0

		this.SnapForObservation()

		System.Int64 count = Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<T>.GetCount()
		return count
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	static System.Int64 GetCount(Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> head, System.Int32 headHead, Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> tail, System.Int32 tailTail)
		ulong local4 = 0

		if (head == tail)
		else
		      = head.
		endif
        

		if ( != 1)
            goto INSN_181C3E3C4
        endif

		INSN_181C3E3C4:

		if ( != 1)
            goto INSN_181C3E3D6
        endif

		INSN_181C3E3D6:
		  = headHead.
		 -= 

		if (headHead >= )
            goto INSN_181C3E428
        endif

		if (headHead >= )
            goto INSN_181C3E411
        endif
		 -= headHead

		INSN_181C3E411:
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots = head._slots
		System.Int32 length = _slots.Length
		length -= headHead
		 += length

		INSN_181C3E428:

		if (head == tail)
            goto INSN_181C3E514
        endif
		  = head.

		if (head == tail)
            goto INSN_181C3E4B4
        endif
		  = head.

		if ( == 1)
		endif
        

		if ( != 1)
            goto INSN_181C3E47D
        endif

		INSN_181C3E47D:
		  = headHead.
		  = headHead.
		  = length.
		  = headHead.
		  = head.
		 -= length
		local4 += length

		if (head == tail)
		endwhile
        
		goto INSN_181C3E52E
        

		if ( != 1)
            goto INSN_181C3E4D5
        endif

		INSN_181C3E4D5:

		if ( != 1)
            goto INSN_181C3E4E6
        endif

		INSN_181C3E4E6:
		  = head.
		  = head.
		  = head.
		  = headHead.
		 -= length
		local4 += constant14

		INSN_181C3E514:
		return local4

		INSN_181C3E52E:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void CopyTo(T[] array, System.Int32 index)
		. = 18446744073709551614
		ulong local3 = 0

		if (array != 0)

		    this.SnapForObservation()

		    System.Int64 count = Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1<T>.GetCount(local3, local3, local3, local3) //(Segment , Int32 , Segment , Int32 )
		    System.Int32 length = array.Length
		    length -= count

		    System.Collections.Generic.IEnumerator`1<T> iEnumerator = this.Enumerate(local3, local3, local3, local3) //(Segment , Int32 , Segment , Int32 )

		    if (iEnumerator != 0)
		        index += 1
		        index += 4
		        index.m_value = constant24
		    endif
            

		    if (iEnumerator == 0)
                goto INSN_181C3DA06
            endif

		    INSN_181C3DA06:

		    if (local13 != 0)
                goto INSN_181C3DA3B
            endif
		    return
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()

		    INSN_181C3DA3B:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Collections.Generic.IEnumerator`1<T> GetEnumerator()
		ulong local1 = 0

		this.SnapForObservation()

		System.Collections.Generic.IEnumerator`1<T> iEnumerator = this.Enumerate()
		return iEnumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void SnapForObservation(Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>& head, System.Int32& headHead, Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>& tail, System.Int32& tailTail)
		. = 18446744073709551614
		System.Object _crossSegmentLock = this._crossSegmentLock

		System.Threading.Monitor.Enter()
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> _head = this._head
		head._slots = _head
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> _tail = this._tail
		tail._slots = _tail
		. = 1

		if (constant1 == constant3)
		      = _tail.
		    //UNKNOWN CLASS OFFSET READ HERE
		    headHead.m_value = head
		    //UNKNOWN CLASS OFFSET READ HERE
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		endwhile
        
		goto INSN_181C3F07A
        
		endif
    

		if ( == 0)
        goto INSN_181C3F04A
    endif

		System.Threading.Monitor.Exit(_crossSegmentLock) //(Object obj)

		INSN_181C3F04A:

		if (constant11 != 0)
        goto INSN_181C3F080
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181C3F07A:
		throw new System.NullReferenceException()

		INSN_181C3F080:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	T GetItemWhenAvailable(Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> segment, System.Int32 i)
		System.Int32 local5 = i + 1
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots = segment._slots
		i += i

		if (_slots != local5)
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots2 = segment._slots
		    System.Int32 _slotsMask = segment._slotsMask

		    if (_slotsMask != local5)

		        .SpinOnce()
		    endif
            
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots3 = segment._slots
		    _slots += _slots
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot local11 = _slots[_slots3]
		    return local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Collections.Generic.IEnumerator`1<T> Enumerate(Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> head, System.Int32 headHead, Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> tail, System.Int32 tailTail)

		if ( == 1)
		endif
        
		  = new ()
		  = this.
		  = head.
		this. = this
		this. = head
		this. = tail
		return constant4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	static System.Int32 RoundUpToPowerOf2(System.Int32 i)
		i += 1
		return i



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void Enqueue(T item)
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> _tail = this._tail

		System.Boolean boolean = _tail.TryEnqueue(item) //(T )

		if (boolean == False)

		    this.EnqueueSlow(item) //(T )
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Void EnqueueSlow(T item)
		. = 18446744073709551614
		. = 0
		ulong local3 = 0

		System.Boolean boolean = .TryEnqueue(item) //(T )

		if (boolean == False)
		    System.Object _crossSegmentLock = this._crossSegmentLock

		    System.Threading.Monitor.Enter(_crossSegmentLock, boolean) //(Object obj, Boolean& lockTaken)

		    if ( == this)

		        .EnsureFrozenForEnqueues()

		        if ( != 0)
		        else

		            System.Int32 capacity = .get_Capacity()
		        endif
                
		        Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> segment = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>()

		        segment..ctor()
		        segment. = segment
		        this._tail = segment
		    endif
            
		    local3 += 1

		    if ( == 0)
                goto INSN_181C3DCDF
            endif

		    System.Threading.Monitor.Exit(_crossSegmentLock) //(Object obj)

		    INSN_181C3DCDF:

		    if (local2 != 0)
                goto INSN_181C3DD1B
            endif

		    if (local3 == 0)
                goto INSN_181C3DD0B
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 0)
                goto INSN_181C3DD0B
            endif
		endif
        
		return

		INSN_181C3DD1B:



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Boolean TryDequeue(T& result)
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> _head = this._head

		if (constant2 != 0)
		    return True
		endif
        

		System.Boolean boolean = this.TryDequeueSlow()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1
	System.Boolean TryDequeueSlow(T& item)
		. = 18446744073709551614
		. = 0
		ulong local3 = 0
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> _head = this._head

		if (constant2 == 0)

		    if ( != 0)

		        if (constant6 != 0)
                    goto INSN_181C3FC9D
                endif
		        System.Object _crossSegmentLock = this._crossSegmentLock

		        System.Threading.Monitor.Enter()
		        Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T> _head2 = this._head

		        if (_head == _head2)
		              = _head.
		            this._head = _head
		        endif
                
		        local3 += 1

		        if ( == 0)
                    goto INSN_181C3FC4A
                endif

		        System.Threading.Monitor.Exit(_crossSegmentLock) //(Object obj)

		        INSN_181C3FC4A:

		        if (constant12 != 0)
                    goto INSN_181C3FCB5
                endif

		        if (local3 == 0)
                    goto INSN_181C3FC76
                endif
		        System.Int32 -1 = 4294967295

		        if ( != 0)
                    goto INSN_181C3FC76
                endif

		        INSN_181C3FC76:
		        ulong local11 = 0
		        return local11
		    endif
            
		    ulong local12 = 0
		    item. = local12
		    return local12
		endif
        
		return True
		throw new System.NullReferenceException()

		INSN_181C3FCB5:


