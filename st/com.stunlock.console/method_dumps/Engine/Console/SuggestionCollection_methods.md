Type: SuggestionCollection


	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion> get_Suggestions()
		System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion> _Suggestions = this._Suggestions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Int32 get_Count()
		System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion> _Suggestions = this._Suggestions
		ulong local2 = 0

		if (local2 < local3)
		    local2 += local2

		    if (local2 == local3)
                goto INSN_183DEA9F4
            endif
		    local2 += 1
		endif
        

		System.Collections.Generic.ICollection`1<System.String> keys = _Suggestions.Keys
		return keys

		INSN_183DEA9F4:
		 += ICollection`1
		keys += constant5
		  = keys.

		System.Collections.Generic.ICollection`1<System.String> keys2 = _Suggestions.Keys
		return keys2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	static Engine.Console.SuggestionCollection Create()
		Engine.Console.SuggestionCollection suggestionCollection = new Engine.Console.SuggestionCollection()
		ulong local2 = 0
		ulong local3 = 0

		suggestionCollection..ctor(local3, local2, 1) //(String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		return suggestionCollection



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	static Engine.Console.SuggestionCollection CreateWithFilter(System.String filterString, Engine.Console.SuggestionFilter filterType, Engine.Console.SuggestionSorter sortType)
		System.Int32 local3 = sortType.value__
		System.Int32 local4 = filterType.value__
		Engine.Console.SuggestionCollection suggestionCollection = new Engine.Console.SuggestionCollection()

		suggestionCollection..ctor()
		return suggestionCollection



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void .ctor(System.String filterString, Engine.Console.SuggestionFilter filterType, Engine.Console.SuggestionSorter sortType)
		System.Int32 local4 = sortType.value__
		System.Int32 local5 = filterType.value__

		base..ctor()
		System.Collections.Generic.Dictionary`2<System.String,System.Int32> dictionary = new System.Collections.Generic.Dictionary`2<System.String,System.Int32>()

		dictionary..ctor()
		this._AddOrderTracker = dictionary
		ulong local8 = 0
		this._FilterString = filterString
		this._SuggestionsAdded = local8
		this._SortType = local4
		this._FilterType = local5

		if (filterString != 0)

		    System.String string = filterString.ToLowerInvariant()
		endif
        
		this._FilterStringLower = local8
		Engine.Console.SuggestionSorter _SortType = this._SortType

		if (_SortType == 0)
            goto INSN_183DEA886
        endif

		if (_SortType != 1)
            goto INSN_183DEA919
        endif
		System.Comparison`1<System.String> comparison = new System.Comparison`1<System.String>()

		INSN_183DEA886:
		System.Comparison`1<System.String> comparison2 = new System.Comparison`1<System.String>()

		comparison2..ctor(this, {'<.ctor>b__13_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		Engine.Console.GenericComparer`1<System.String> genericComparer = new Engine.Console.GenericComparer`1<System.String>()

		genericComparer..ctor(comparison2) //(Comparison`1 comparison)
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.IConsoleSuggestion> sortedDictionary = new System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.IConsoleSuggestion>()

		sortedDictionary..ctor(genericComparer) //(IComparer`1 comparer)
		this._Suggestions = sortedDictionary

		INSN_183DEA919:
		System.Exception exception = new System.Exception()

		exception..ctor("Unimplemented suggestion sort type") //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void AddSuggestion(Engine.Console.IConsoleSuggestion suggestion)

		if (this._FilterType == 1)
		    System.String _FilterStringLower = this._FilterStringLower

		    System.Boolean boolean = .StartsWith(_FilterStringLower) //(String value)

		    if (boolean == False)
		        System.String _FilterStringLower2 = this._FilterStringLower

		        System.Boolean boolean2 = boolean.Contains(_FilterStringLower2) //(String value)

		        if (boolean2 == False)
                    goto INSN_183DE9E67
                endif
		    endif
            

		    if (this._FilterType != 2)
                goto INSN_183DE9D9F
            endif
		    System.String _FilterStringLower3 = this._FilterStringLower

		    System.Boolean boolean3 = .StartsWith(_FilterStringLower3) //(String value)

		    if (boolean3 == False)
                goto INSN_183DE9E67
            endif

		    INSN_183DE9D9F:

		    System.String string = boolean3.ToLowerInvariant()
		    System.Int32 _SuggestionsAdded = this._SuggestionsAdded
		    System.Collections.Generic.Dictionary`2<System.String,System.Int32> _AddOrderTracker = this._AddOrderTracker
		    System.Int32 local19 = _SuggestionsAdded + 1
		    this._SuggestionsAdded = local19
		    throw new System.NullReferenceException()
		    System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion> _Suggestions = this._Suggestions
		    ulong local22 = 0

		    if (local22 >= local23)
                goto INSN_183DE9E47
            endif
		    local22 += local22

		    if (local22 == local23)
                goto INSN_183DE9E77
            endif
		    local22 += 1

		    INSN_183DE9E47:
		      = local22.

		    INSN_183DE9E67:
		    return

		    INSN_183DE9E77:
		    string += string
		    local22 += 328
		    local22 += constant25
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void AddSuggestion(Engine.Console.ConsoleCommand boundCommand, System.String suggestion)
		ulong local3 = 0

		..ctor(boundCommand, suggestion) //(ConsoleCommand boundCommand, String suggestion)

		this.AddSuggestion(local3) //(IConsoleSuggestion suggestion)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void AddSuggestion(Engine.Console.ConsoleCommand boundCommand, System.String suggestion, System.String customDescription)
		ulong local4 = 0

		..ctor(boundCommand, suggestion, customDescription) //(ConsoleCommand boundCommand, String suggestion, String customDescription)

		this.AddSuggestion(local4) //(IConsoleSuggestion suggestion)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void AddSuggestions(System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion> suggestions)
		ulong local3 = 0

		if (IEnumerator == 0)
            goto INSN_183DEA338
        endif

		if (local3 < IEnumerator)
		    local3 += local3

		    if ( == IEnumerator`1)
                goto INSN_183DEA321
            endif
		    local3 += 1
		endif
        
		  = local3.

		this.AddSuggestion(local3) //(IConsoleSuggestion suggestion)
		endwhile
    
		goto INSN_183DEA37A
    
		local3 += local3
		local3 += 312
		local3 += 

		INSN_183DEA338:

		if (local5 == 0)
        goto INSN_183DEA365
    endif

		INSN_183DEA365:

		if (local9 != 0)
        goto INSN_183DEA380
    endif
		return

		INSN_183DEA37A:
		throw new System.NullReferenceException()

		INSN_183DEA380:



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void AddSuggestions(Engine.Console.ConsoleCommand boundCommand, System.Collections.Generic.IEnumerable`1<System.String> suggestions)
		. = 18446744073709551614
		ulong local3 = 0

		if (IEnumerator == 0)
            goto INSN_183DEA1A0
        endif

		if (local3 < IEnumerator)
		    local3 += local3

		    if ("{il2cpp array field il2cppMethodInfo->}" == IEnumerator`1)
                goto INSN_183DEA186
            endif
		    local3 += 1
		endif
        
		ulong local8 = 0

		..ctor()

		this.AddSuggestion(local8) //(IConsoleSuggestion suggestion)
		endwhile
    
		goto INSN_183DEA1EE
    
		local8 += local8
		local8 += 312
		local8 += 

		INSN_183DEA1A0:

		if (local5 == 0)
        goto INSN_183DEA1D0
    endif

		INSN_183DEA1D0:

		if (local11 != 0)
        goto INSN_183DEA1F4
    endif
		return

		INSN_183DEA1EE:
		throw new System.NullReferenceException()

		INSN_183DEA1F4:



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Boolean Contains(System.String suggestion)
		System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion> _Suggestions = this._Suggestions

		System.String string = suggestion.ToLowerInvariant()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void RemoveSuggestion(System.String suggestion)
		System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion> _Suggestions = this._Suggestions

		System.String string = suggestion.ToLowerInvariant()
		System.Collections.Generic.Dictionary`2<System.String,System.Int32> _AddOrderTracker = this._AddOrderTracker

		System.String string2 = suggestion.ToLowerInvariant()

		System.Boolean boolean = _AddOrderTracker.Remove(string2) //(TKey key)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Void ClearSuggestions()
		System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion> _Suggestions = this._Suggestions
		System.Collections.Generic.Dictionary`2<System.String,System.Int32> _AddOrderTracker = this._AddOrderTracker

		_AddOrderTracker.Clear()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Int32 <.ctor>b__13_0(System.String s1, System.String s2)
		System.String _FilterStringLower = this._FilterStringLower

		System.Boolean boolean = s1.StartsWith(_FilterStringLower) //(String value)
		System.String _FilterStringLower2 = this._FilterStringLower

		System.Boolean boolean2 = s2.StartsWith(_FilterStringLower2) //(String value)

		if (boolean != boolean2)

		    if (boolean == False)
		        System.Boolean local10 = boolean2 != False
		        return local10
		    endif
            
		endif
        

		System.Int32 int32 = s1.CompareTo(s2) //(String strB)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.SuggestionCollection
	System.Int32 <.ctor>b__13_1(System.String s1, System.String s2)
		System.Collections.Generic.Dictionary`2<System.String,System.Int32> _AddOrderTracker = this._AddOrderTracker

		System.Int32 item = _AddOrderTracker.Item
		System.Collections.Generic.Dictionary`2<System.String,System.Int32> _AddOrderTracker2 = this._AddOrderTracker

		System.Int32 item2 = _AddOrderTracker2.Item

		System.Int32 int32 = .CompareTo(item2) //(Int32 value)
		return int32
		throw new System.NullReferenceException()


