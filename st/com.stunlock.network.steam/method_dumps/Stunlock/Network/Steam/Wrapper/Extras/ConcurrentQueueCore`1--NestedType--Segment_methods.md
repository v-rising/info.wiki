Type: Segment


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment
	System.Void .ctor(System.Int32 boundedLength)

		base..ctor()
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] local3 = new Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[boundedLength]
		this._slots = local3
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots = this._slots
		System.Int32 local5 = boundedLength - 1
		this._slotsMask = local5
		ulong local6 = 0

		while (local6 < _slots.Length)
		    local6 += local6
		    _slots[1] = local6
		    local6 += 1
		    Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots2 = this._slots
		endwhile
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment
	System.Int32 get_Capacity()
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots = this._slots
		System.Int32 length = _slots.Length
		return length
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment
	System.Int32 get_FreezeOffset()
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots = this._slots
		System.Int32 length = _slots.Length
		length += length
		return length
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment
	System.Void EnsureFrozenForEnqueues()

		if ( == 0)
		    this. = 1
		      = this.

		    System.Int32 freezeOffset = this.get_FreezeOffset()

		    System.Int32 int32 = System.Threading.Interlocked.CompareExchange()

		    if (int32 != )

		        .SpinOnce()
		          = this.
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment
	System.Boolean TryDequeue(T& item)
		  = this.
		System.Int32 _slotsMask = this._slotsMask
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots = this._slots
		_slotsMask += _slotsMask

		if ( != item)

		    if ( >= item)
                goto INSN_184DD9AE4
            endif
		      = this.
		      = this.
		     -= 

		    if ( > 0)

		        if (_slotsMask != 0)

		            System.Int32 freezeOffset = this.get_FreezeOffset()
		             -= freezeOffset
		        endif
                
		        ulong local6 = 0
		        item. = local6
		        return local6
		    endif
            

		    System.Int32 int32 = System.Threading.Interlocked.CompareExchange()

		    if (int32 == )
                goto INSN_184DD9B0F
            endif
		endif
        

		.SpinOnce()
		  = this.
		System.Int32 _slotsMask2 = this._slotsMask
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots2 = this._slots

		INSN_184DD9B0F:
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots3 = this._slots
		 += 
		item. = _slots3
		  = this.

		if ( != 0)
            goto INSN_184DD9B7D
        endif
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots4 = this._slots
		ulong local14 = 0
		_slots4.Item = local14
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots5 = this._slots
		System.Int32 length = _slots5.Length
		_slotsMask += _slotsMask
		_slots5[1] = _slots4

		INSN_184DD9B7D:
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment
	System.Boolean TryEnqueue(T item)
		  = this.
		System.Int32 _slotsMask = this._slotsMask
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots = this._slots
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot local5 = _slots[_slotsMask]

		if (local5 != )

		    if (local5 >= )
                goto INSN_184DDAA78
            endif
		    ulong local6 = 0
		    return local6
		endif
        

		System.Int32 int32 = System.Threading.Interlocked.CompareExchange()

		if (int32 == )
            goto INSN_184DDAAA1
        endif

		INSN_184DDAA78:

		.SpinOnce()
		  = this.
		System.Int32 _slotsMask2 = this._slotsMask
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots2 = this._slots

		INSN_184DDAAA1:
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots3 = this._slots
		_slots3 += int32
		_slots3.Item = item
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment/Slot<T>[] _slots4 = this._slots
		_slotsMask += _slotsMask
		_slots4[1] = int32
		throw new System.IndexOutOfRangeException()


