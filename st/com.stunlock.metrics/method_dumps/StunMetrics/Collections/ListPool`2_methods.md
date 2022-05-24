Type: ListPool`2


	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	System.Void .ctor(StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> listSystem, StunMetrics.Collections.DictionaryPool`2<TKey,TValue> data)

		base..ctor()
		this._ListSystem = listSystem
		this._Data = data
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	StunMetrics.DataId GetOrAdd(StunMetrics.Collections.ListNodeId& listStartNode, TKey key, System.Boolean& added)
		  = listStartNode.
		  = listStartNode.

		StunMetrics.Collections.ListNodeId listNodeId = .Add()
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	System.Void ForEach(StunMetrics.Collections.ListNodeId listStartNode, StunMetrics.Collections.RefActionDelegate`1<TValue> doRef)
		. = 18446744073709551614
		ulong local3 = 0
		StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> _ListSystem = this._ListSystem

		StunMetrics.Collections.SafeEnumerator`2<T,StunMetrics.Collections.ListSystem`1/Enumerator<T>> enumerator = .GetEnumerator()
		  = enumerator.
		  = enumerator.
		System.Threading.ReaderWriterLockSlim _ReadWriteLock = enumerator._ReadWriteLock

		StunMetrics.Collections.SafeEnumerator`2<TValue,TEnumerator> enumerator2 = .GetEnumerator()
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    TValue current = .Current
		    StunMetrics.Collections.DictionaryPool`2<TKey,TValue> _Data = this._Data
		      = .

		    _Data.Do()
		endif
        
		ulong local17 = 0

		if (local17 >= MoveNext)
            goto INSN_184E3B756
        endif
		local17 += local17
		local17 += 1

		INSN_184E3B756:
		  = local17.

		if (local16 != 0)
            goto INSN_184E3B7BA
        endif
		 += constant32
		local17 += 312
		local17 += SafeEnumerator`2
		return
		throw new System.NullReferenceException()

		INSN_184E3B7BA:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	StunMetrics.Collections.SafeEnumerator`2<StunMetrics.DataId,StunMetrics.Collections.ListSystem`1/Enumerator<StunMetrics.DataId>> GetListEnumerator(StunMetrics.Collections.ListNodeId startNode)
		  = startNode.

		StunMetrics.Collections.SafeEnumerator`2<T,StunMetrics.Collections.ListSystem`1/Enumerator<T>> enumerator = .GetEnumerator(startNode) //(ListNodeId list)
		  = enumerator.
		this. = constant9
		  = enumerator.
		this._ListSystem = 
		System.Threading.ReaderWriterLockSlim _ReadWriteLock = enumerator._ReadWriteLock
		this. = constant9
		this. = _ReadWriteLock
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	System.Void ReturnList(StunMetrics.Collections.ListNodeId& listNode)
		ulong local3 = 0
		StunMetrics.Collections.SafeListSystem`1<StunMetrics.DataId> _ListSystem = this._ListSystem

		StunMetrics.Collections.SafeEnumerator`2<T,StunMetrics.Collections.ListSystem`1/Enumerator<T>> enumerator = .GetEnumerator()
		  = enumerator.
		  = enumerator.
		System.Threading.ReaderWriterLockSlim _ReadWriteLock = enumerator._ReadWriteLock

		StunMetrics.Collections.SafeEnumerator`2<TValue,TEnumerator> enumerator2 = .GetEnumerator()
		  = enumerator2.
		  = enumerator2.
		  = enumerator2.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    TValue current = .Current
		    StunMetrics.Collections.DictionaryPool`2<TKey,TValue> _Data = this._Data
		      = .

		    _Data.Return()
		endif
        
		ulong local17 = 0

		if (local17 >= MoveNext)
            goto INSN_184E3C066
        endif
		local17 += local17
		local17 += 1

		INSN_184E3C066:
		  = local17.

		if (local16 != 0)
            goto INSN_184E3C0D9
        endif
		 += constant36
		local17 += 312
		local17 += SafeEnumerator`2

		System.Boolean boolean2 = .RemoveList()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184E3C0D9:



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	System.Void Do(StunMetrics.DataId key, StunMetrics.Collections.RefActionDelegate`2<TValue,T1> doRef, T1 param1)
		StunMetrics.Collections.DictionaryPool`2<TKey,TValue> _Data = this._Data
		System.Byte generation = key.Generation
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`3<TValue,T1,TResult> refFunc, T1 param1)
		  = key.
		  = refFunc.
		this. = 
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunMetrics.Collections.ListPool`2
	TResult Get(StunMetrics.DataId key, StunMetrics.Collections.RefFuncDelegate`5<TValue,T1,T2,T3,TResult> refFunc, T1 param1, T2 param2, T3 param3)
		  = key.
		  = refFunc.
		this. = 
		this._ListSystem = 
		this. = 
		return this
		throw new System.NullReferenceException()


