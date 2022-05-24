Type: GameObjectPool`1


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	System.Void .ctor(System.Func`2<TKey,UnityEngine.GameObject> instantiateFunc)
		System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> dictionary = new System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>>()

		dictionary..ctor()
		this._FreeObjectsPerPrefab = dictionary

		base..ctor()
		this._InstantiatePrefabFunc = instantiateFunc



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	System.Void Preallocate(TKey key, System.Int32 count)

		if (count > 0)
		    ulong local3 = 0
		    System.Func`2<TKey,UnityEngine.GameObject> _InstantiatePrefabFunc = this._InstantiatePrefabFunc

		    UnityEngine.GameObject gameObject = _InstantiatePrefabFunc.Invoke(key) //(T )

		    this.ReturnInstance(key, gameObject) //(TKey , GameObject )
		    local3 += 1
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	UnityEngine.GameObject GetInstance(TKey key)
		System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab = this._FreeObjectsPerPrefab
		ulong local3 = 0

		System.Boolean boolean = _FreeObjectsPerPrefab.TryGetValue(key, local3) //(TKey , TValue& )

		if (boolean != False)

		    if ( > local3)

		        UnityEngine.GameObject gameObject = local3.Dequeue()
		    endif
            
		    ulong local7 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(local3, local7) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1842E5BC5
            endif
		    System.Func`2<TKey,UnityEngine.GameObject> _InstantiatePrefabFunc = this._InstantiatePrefabFunc

		    UnityEngine.GameObject gameObject2 = _InstantiatePrefabFunc.Invoke(key) //(T )

		    INSN_1842E5BC5:
		    return gameObject2
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	System.Void ReturnInstance(TKey key, UnityEngine.GameObject instance)
		System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab = this._FreeObjectsPerPrefab

		System.Boolean boolean = _FreeObjectsPerPrefab.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.Queue`1<UnityEngine.GameObject> queue = new System.Collections.Generic.Queue`1<UnityEngine.GameObject>()

		    queue..ctor()
		    System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab2 = this._FreeObjectsPerPrefab

		    _FreeObjectsPerPrefab2.Add(key, queue) //(TKey , TValue )
		endif
        

		local4.Enqueue(instance) //(T item)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	System.Collections.Generic.IEnumerable`1<TKey> Keys()
		System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab = this._FreeObjectsPerPrefab

		System.Collections.Generic.ICollection`1<TKey> keys = _FreeObjectsPerPrefab.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	System.Collections.Generic.IEnumerable`1<UnityEngine.GameObject> InstancesForKey(TKey key)
		System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab = this._FreeObjectsPerPrefab

		System.Collections.Generic.ICollection`1<TKey> keys = _FreeObjectsPerPrefab.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	System.Void DestroyInstancesForKey(TKey key)
		System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab = this._FreeObjectsPerPrefab

		System.Boolean boolean = _FreeObjectsPerPrefab.TryGetValue()

		if (boolean != False)

		    while ( > 0)

		        UnityEngine.GameObject gameObject = local3.Dequeue()

		        UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    endwhile
            
		    System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab2 = this._FreeObjectsPerPrefab

		    System.Boolean boolean2 = _FreeObjectsPerPrefab2.Remove(key) //(TKey )
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.Trails.GameObjectPool`1
	System.Void DestroyInstances()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab = this._FreeObjectsPerPrefab

		System.Collections.Generic.Dictionary`2/KeyCollection<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> keys = _FreeObjectsPerPrefab.get_Keys()

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> enumerator = .GetEnumerator()

		[instruction error - managed method being called is null]

		if (constant17 != 0)
		    System.Collections.Generic.Dictionary`2<TKey,System.Collections.Generic.Queue`1<UnityEngine.GameObject>> _FreeObjectsPerPrefab2 = this._FreeObjectsPerPrefab

		    System.Collections.Generic.Queue`1<UnityEngine.GameObject> item = _FreeObjectsPerPrefab2.get_Item(local1) //(TKey )

		    if ( > 0)

		        UnityEngine.GameObject gameObject = item.Dequeue()
		        ulong local10 = 0

		        UnityEngine.Object.Destroy(gameObject) //(Object obj)
		    endwhile
            
		    goto INSN_1842E581B
            
		    ulong local12 = 0
		      = local2.
		      = gameObject.

		    if ( != 1)
                goto INSN_1842E576B
            endif

		    INSN_1842E576B:
		      = item.

		    if (local12 >= local10)
                goto INSN_1842E57A6
            endif
		      = item.
		    local12 += local12
		    local12 += 1

		    INSN_1842E57A6:
		      = local12.

		    if (local11 != 0)
                goto INSN_1842E5827
            endif
		     += constant40
		    local12 += 312
		    local12 += item
		      = local12.
		    return
		    throw new System.NullReferenceException()

		    INSN_1842E581B:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1842E5827:


