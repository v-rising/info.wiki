Type: ReadWriteDictionary`3


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	TI get_Item(TK key)
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Collections.Generic.ICollection`1<TK> keys = _items.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Void set_Item(TK key, TI value)
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Boolean boolean = _items.ContainsKey()

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<TK,TI> _items2 = this._items
		    ulong local6 = 0

		    if (value != 0)

		        if (constant18 == 0)
                    goto INSN_1841CC3BE
                endif

		        if (constant18 == 0)
                    goto INSN_1841CC3B2
                endif
		    else
		    endif
            

		    System.Boolean boolean2 = _items2.ContainsValue(local6) //(TValue )

		    if (boolean2 != False)
                goto INSN_1841CC38A
            endif
		    System.Collections.Generic.Dictionary`2<TK,TI> _items3 = this._items

		    if (value == 0)
                goto INSN_1841CC2B2
            endif

		    if (constant36 == 0)
                goto INSN_1841CC3D6
            endif

		    if (constant36 == 0)
                goto INSN_1841CC3CA
            endif

		    INSN_1841CC2B2:

		    _items3.set_Item()
		    System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		    propertyChangedEventHandler..ctor()
		    System.EventHandler`1<VivoxUnity.KeyEventArg`1<TK>> afterKeyAdded = this.AfterKeyAdded

		    if (afterKeyAdded == 0)
                goto INSN_1841CC38A
            endif
		    VivoxUnity.KeyEventArg`1<TK> keyEventArg = new VivoxUnity.KeyEventArg`1<TK>()

		    keyEventArg..ctor()

		    afterKeyAdded.Invoke(this, keyEventArg) //(Object , TEventArgs )
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1841CC3BE:

		INSN_1841CC3D6:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Void Value_PropertyChanged(System.Object sender, System.ComponentModel.PropertyChangedEventArgs e)

		if (sender == 0)
		else

		    if (constant1 == 0)
                goto INSN_1841CBFE3
            endif
		endif
        
		System.EventHandler`1<VivoxUnity.ValueEventArg`2<TK,TI>> afterValueUpdated = this.AfterValueUpdated

		if (afterValueUpdated == 0)
            goto INSN_1841CBFD2
        endif

		System.String propertyName = e.PropertyName
		VivoxUnity.ValueEventArg`2<TK,TI> valueEventArg = new VivoxUnity.ValueEventArg`2<TK,TI>()

		if (valueEventArg == 0)
            goto INSN_1841CBFEF
        endif

		valueEventArg..ctor()

		afterValueUpdated.Invoke(this, valueEventArg) //(Object , TEventArgs )

		INSN_1841CBFD2:
		return

		INSN_1841CBFE3:

		INSN_1841CBFEF:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Collections.Generic.ICollection`1<TK> get_Keys()
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Collections.Generic.ICollection`1<TK> keys = _items.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Void Clear()
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Collections.Generic.ICollection`1<TK> keys = _items.Keys
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Boolean ContainsKey(TK key)
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Collections.Generic.ICollection`1<TK> keys = _items.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Boolean Remove(TK key)
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Boolean boolean = _items.ContainsKey(key) //(TKey )

		if (boolean == False)
		    return boolean
		endif
        
		System.EventHandler`1<VivoxUnity.KeyEventArg`1<TK>> beforeKeyRemoved = this.BeforeKeyRemoved

		if (beforeKeyRemoved == 0)
            goto INSN_1841CBD04
        endif
		VivoxUnity.KeyEventArg`1<TK> keyEventArg = new VivoxUnity.KeyEventArg`1<TK>()

		keyEventArg..ctor(key) //(TK )

		beforeKeyRemoved.Invoke(this, keyEventArg) //(Object , TEventArgs )

		INSN_1841CBD04:
		System.Collections.Generic.Dictionary`2<TK,TI> _items2 = this._items

		TI item = _items2.get_Item(key) //(TKey )
		System.Collections.Generic.Dictionary`2<TK,TI> _items3 = this._items

		System.Boolean boolean2 = _items3.Remove(key) //(TKey )
		System.ComponentModel.PropertyChangedEventHandler propertyChangedEventHandler = new System.ComponentModel.PropertyChangedEventHandler()

		propertyChangedEventHandler..ctor()

		if (propertyChangedEventHandler == 0)
            goto INSN_1841CBE18
        endif

		if (constant45 == 0)
            goto INSN_1841CBE0C
        endif
		throw new System.NullReferenceException()

		INSN_1841CBE18:



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Int32 get_Count()
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Collections.Generic.ICollection`1<TK> keys = _items.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Collections.Generic.IEnumerator`1<TI> GetEnumerator()
		System.Collections.Generic.Dictionary`2<TK,TI> _items = this._items

		System.Collections.Generic.Dictionary`2/ValueCollection<TK,TI> values = _items.get_Values()

		System.Collections.Generic.Dictionary`2/ValueCollection/Enumerator<TK,TI> enumerator = .GetEnumerator()
		return constant11
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		System.Collections.IEnumerator enumerator = base.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteDictionary`3
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<TK,TI> dictionary = new System.Collections.Generic.Dictionary`2<TK,TI>()
		this._items = dictionary

		base..ctor()
		return


