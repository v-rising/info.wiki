Type: FormattedForcedString


	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.String get_Text()

		if (this.<IsDirty>k__BackingField != False)

		    this.RebuildText()
		    System.String _Text = this._Text
		    return _Text
		endif
        
		System.String _Text2 = this._Text
		return _Text2



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.String get_FormatString()
		System.String _FormatString = this._FormatString
		return _FormatString



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Void set_FormatString(System.String value)
		System.String _FormatString = this._FormatString

		System.Boolean boolean = System.String.Equals(_FormatString, value) //(String a, String b)

		if (boolean == False)
		    this._FormatString = value
		    this.<IsDirty>k__BackingField = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Boolean get_IsDirty()
		System.Boolean IsDirty = this.<IsDirty>k__BackingField
		return IsDirty



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Void set_IsDirty(System.Boolean value)
		this.<IsDirty>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Void .ctor()

		base..ctor()
		System.String _FormatString = this._FormatString
		ulong local4 = 0

		System.Boolean boolean = System.String.Equals(_FormatString, local4) //(String a, String b)

		if (boolean == False)
		    this._FormatString = 0
		    this.<IsDirty>k__BackingField = True
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> dictionary = new System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue>()

		dictionary..ctor()
		this._Keys = dictionary
		this.<IsDirty>k__BackingField = True
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Void .ctor(System.String formatString)

		base..ctor()
		System.String _FormatString = this._FormatString

		System.Boolean boolean = System.String.Equals(_FormatString, formatString) //(String a, String b)

		if (boolean == False)
		    this._FormatString = formatString
		    this.<IsDirty>k__BackingField = True
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> dictionary = new System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue>()

		dictionary..ctor()
		this._Keys = dictionary
		this.<IsDirty>k__BackingField = True
		return



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Void RebuildText()
		. = 18446744073709551614
		System.Int32 96 = 96
		ulong local2 = 0
		ulong local3 = 0
		System.String _FormatString = this._FormatString
		this._Text = _FormatString

		if (this._Keys != local3)
		    System.String _Text = this._Text

		    [instruction error - managed method being called is null]

		    if (local2 == 0)
		        System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys = this._Keys

		        System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		        System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		        System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType
		          = enumerator.
		          = enumerator.
		          = enumerator.

		        System.Boolean boolean = .MoveNext()

		        if (boolean != False)
		            System.String _Text2 = this._Text

		            System.String string = System.String.Concat()

		            System.String valueString = .GetValueString()

		            System.String string2 = _Text2.Replace(string, valueString) //(String oldValue, String newValue)
		            this._Text = string2
		        endif
                

		        .Dispose()

		        if (local24 != 0)
                    goto INSN_184B1970D
                endif
		    endif
            
		    this.<IsDirty>k__BackingField = False
		    return
		    throw new System.NullReferenceException()

		    INSN_184B1970D:



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Void RemoveValue(System.String key)
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys = this._Keys

		System.Boolean boolean = _Keys.Remove(key) //(TKey key)

		if (boolean != False)
		    this.<IsDirty>k__BackingField = True
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Boolean UpdateValue(System.String key, System.String& newValue)
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys = this._Keys

		System.Boolean boolean = _Keys.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys2 = this._Keys

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		else
		    ulong local12 = 0

		    System.Boolean boolean2 = _Keys.UpdateValue(newValue) //(String& newValue)

		    if (boolean2 == False)
                goto INSN_184B19B5C
            endif
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys3 = this._Keys
		endif
        

		_Keys3.set_Item(key, local12) //(TKey key, TValue value)
		this.<IsDirty>k__BackingField = True
		return True

		INSN_184B19B5C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Boolean UpdateValue(System.String key, System.Int32 newValue)
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys = this._Keys

		System.Boolean boolean = _Keys.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys2 = this._Keys

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		else
		    ulong local12 = 0

		    System.Boolean boolean2 = _Keys.UpdateValue(newValue) //(Int32 newValue)

		    if (boolean2 == False)
                goto INSN_184B19CBB
            endif
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys3 = this._Keys
		endif
        

		_Keys3.set_Item(key, local12) //(TKey key, TValue value)
		this.<IsDirty>k__BackingField = True
		return True

		INSN_184B19CBB:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Boolean UpdateValue(System.String key, System.Single newValue)
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys = this._Keys

		System.Boolean boolean = _Keys.TryGetValue(key, null) //(TKey key, TValue& value)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys2 = this._Keys

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		else
		    ulong local12 = 0

		    System.Boolean boolean2 = _Keys.UpdateValue(newValue) //(Single newValue)

		    if (boolean2 == False)
                goto INSN_184B199FC
            endif
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys3 = this._Keys
		endif
        

		_Keys3.set_Item(key, local12) //(TKey key, TValue value)
		this.<IsDirty>k__BackingField = True
		return True

		INSN_184B199FC:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Boolean UpdateValue(System.String key, T newValue)
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys = this._Keys

		System.Boolean boolean = _Keys.TryGetValue()

		if (boolean == False)
		      = boolean.
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys2 = this._Keys
		      = boolean.
		      = boolean.
		      = boolean.
		else

		    System.Boolean boolean2 = _Keys.UpdateValue()

		    if (boolean2 == False)
                goto INSN_181A4B502
            endif
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys3 = this._Keys
		endif
        

		_Keys3.set_Item()
		this.<IsDirty>k__BackingField = True
		return True

		INSN_181A4B502:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: StunLocalization.FormattedForcedString
	System.Boolean UpdateValue(StunLocalization.LocalizedKeyValue& newValue)
		System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys = this._Keys

		System.Boolean boolean = _Keys.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys2 = this._Keys
		else
		    ulong local10 = 0

		    System.Boolean boolean2 = _Keys.UpdateValue(newValue) //(LocalizedKeyValue& newValue)

		    if (boolean2 == False)
                goto INSN_184B1989D
            endif
		    System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue> _Keys3 = this._Keys
		endif
        
		System.String string = newValue.Key

		_Keys3.set_Item(string, local10) //(TKey key, TValue value)
		this.<IsDirty>k__BackingField = True
		return True

		INSN_184B1989D:
		throw new System.NullReferenceException()


