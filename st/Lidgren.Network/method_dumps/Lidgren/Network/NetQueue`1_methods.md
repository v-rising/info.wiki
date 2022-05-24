Type: NetQueue`1


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetQueue`1
	System.Int32 get_Count()
		System.Threading.ReaderWriterLockSlim m_lock = this.m_lock

		m_lock.EnterReadLock()
		System.Threading.ReaderWriterLockSlim m_lock2 = this.m_lock
		System.Int32 m_size = this.m_size

		m_lock2.ExitReadLock()
		return m_size
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetQueue`1
	System.Void .ctor(System.Int32 initialCapacity)
		System.Threading.ReaderWriterLockSlim readerWriterLockSlim = new System.Threading.ReaderWriterLockSlim()

		readerWriterLockSlim..ctor()
		this.m_lock = readerWriterLockSlim

		base..ctor()
		T[] local5 = new T[initialCapacity]
		this.m_items = local5



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetQueue`1
	System.Void Enqueue(T item)
		System.Threading.ReaderWriterLockSlim m_lock = this.m_lock

		m_lock.EnterWriteLock()
		T[] m_items = this.m_items
		System.Int32 length = m_items.Length

		if ( == length)
		    length += 8

		    this.SetCapacity(length) //(Int32 )
		endif
        
		System.Int32 m_head = this.m_head
		System.Int32 m_size = this.m_size
		T[] m_items2 = this.m_items
		m_head += m_size
		m_head = m_size
		m_items2[0] = item

		m_lock.ExitWriteLock()

		if (constant9 != 0)
            goto INSN_184D24D49
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184D24D49:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetQueue`1
	System.Void SetCapacity(System.Int32 newCapacity)

		if ( != 0)
		    T[] local2 = new T[newCapacity]
		    T[] m_items = this.m_items
		    System.Int32 m_head = this.m_head
		    System.Int32 m_size = this.m_size
		    System.Int32 length = m_items.Length

		    if (constant4 > length)
		        length -= m_head
		        ulong local7 = 0
		        ulong local8 = 0
		        m_size = m_head

		        System.Array.Copy(m_items, m_size, local2, local8, length) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		        T[] m_items2 = this.m_items
		        System.Int32 m_head2 = this.m_head
		        System.Int32 length2 = m_items2.Length
		        length2 -= m_head2
		    else
		        ulong local12 = 0
		    endif
            
		    m_size = m_head

		    System.Array.Copy(m_items, m_size, local2, local12, m_size) //(Array sourceArray, Int32 sourceIndex, Array destinationArray, Int32 destinationIndex, Int32 length)
		    this.m_items = local2
		    this.m_head = local12
		    return
		endif
        
		T[] local13 = new T[newCapacity]
		this.m_items = local13
		ulong local14 = 0
		this.m_head = local14
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetQueue`1
	System.Boolean TryDequeue(T& item)
		ulong local4 = 0

		if ( != local4)
		    System.Threading.ReaderWriterLockSlim m_lock = this.m_lock
		    ulong local6 = 0

		    m_lock.EnterWriteLock()

		    if ( != local4)
		        T[] m_items = this.m_items
		        System.Int32 m_head = this.m_head
		        T t = m_items[m_head]
		        item. = t
		        T[] m_items2 = this.m_items
		        System.Int32 m_head2 = this.m_head
		        m_items2[0] = local4
		        System.Int32 m_head3 = this.m_head
		        T[] m_items3 = this.m_items
		        m_head3 += 1
		        this.m_head = local6
		        System.Int32 m_size = this.m_size
		        this.m_size = m_size
		    else
		        ulong local17 = 0
		        item. = local17
		        ulong local18 = 0
		        ulong local20 = 0
		        ulong local21 = 0
		    endif
            

		    local20.ExitWriteLock()

		    if (local4 != 0)
                goto INSN_184D2514D
            endif
		    return local21
		endif
        
		ulong local24 = 0
		item. = local24
		return local24
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184D2514D:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetQueue`1
	System.Int32 TryDrain(System.Collections.Generic.IList`1<T> addTo)
		. = 18446744073709551614
		ulong local2 = 0

		if ( != local2)
		    System.Threading.ReaderWriterLockSlim m_lock = this.m_lock

		    m_lock.EnterWriteLock()
		    System.Int32 m_size = this.m_size

		    while (m_size > 0)
		        T[] m_items = this.m_items
		        System.Int32 m_head = this.m_head
		        T t = m_items[m_head]

		        if (local2 < local9)
		            local2 += local2

		            if (local2 == local9)
                        goto INSN_184D25AA0
                    endif
		            local2 += 1
		        endif
                
		        //UNKNOWN CLASS OFFSET READ HERE
		        T[] m_items2 = this.m_items
		        System.Int32 m_head2 = this.m_head

		        INSN_184D25AA0:
		        t += t
		        m_items2 += constant10
		        m_items2[0] = local2
		        System.Int32 m_head3 = this.m_head
		        T[] m_items3 = this.m_items
		        m_head3 += 1
		        this.m_head = t
		    endwhile
            

		    m_items3.ExitWriteLock()

		    if (local16 != 0)
                goto INSN_184D25B72
            endif
		else
		    ulong local18 = 0
		endif
        
		return local18
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184D25B72:



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetQueue`1
	System.Void Clear()
		ulong local2 = 0
		System.Threading.ReaderWriterLockSlim m_lock = this.m_lock

		m_lock.EnterWriteLock()
		T[] m_items = this.m_items
		System.Int32 length = m_items.Length

		if (local2 < length)
		    m_items[0] = local2
		    local2 += 1
		endif
        
		this.m_size = local2

		local2.ExitWriteLock()

		if (local7 != 0)
            goto INSN_184D24B1F
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184D24B1F:


