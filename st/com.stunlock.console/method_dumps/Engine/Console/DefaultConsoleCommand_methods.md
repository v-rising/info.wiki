Type: DefaultConsoleCommand


	Generated Pseudocode:

	Declaring Type: Engine.Console.DefaultConsoleCommand
	System.Void .ctor(System.String command, System.String commandDescription, System.Delegate commandDelegate)
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()
		this._DelegateArgumentTypes = list
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		this._DelegateArgumentTypeNames = list2
		System.Collections.Generic.Dictionary`2<System.Int32,System.Object> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,System.Object>()

		dictionary..ctor()
		this._OptionalArguments = dictionary
		ulong local7 = 0

		base..ctor(command, "", local7) //(String command, String description, Int32 argumentCount)
		this.<Description>k__BackingField = commandDescription
		this._CommandDelegate = commandDelegate
		this._ProperDelegate = False

		this.InitializeDelegate(command) //(String command)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.DefaultConsoleCommand
	System.Void InitializeDelegate(System.String command)
		System.Delegate _CommandDelegate = this._CommandDelegate

		if (_CommandDelegate != 0)

		    System.Reflection.MethodInfo method = _CommandDelegate.Method

		    System.Reflection.ParameterInfo[] parameters = method.GetParameters()
		    ulong local6 = 0

		    if (parameters != 0)

		        if (parameters.Length != local6)
		            System.Int32 length = parameters.Length

		            if (local6 >= length)
                        goto INSN_182881CA1
                    endif
		            System.Reflection.ParameterInfo parameterInfo = parameters[local6]

		            System.Type parameterType = parameterInfo.ParameterType

		            System.Boolean isParseableType = Engine.Console.StringParsing.IsParseableType(parameterType) //(Type type)

		            if (isParseableType == False)
                        goto INSN_182881D49
                    endif
		            System.Collections.Generic.List`1<System.Type> _DelegateArgumentTypes = this._DelegateArgumentTypes

		            _DelegateArgumentTypes.Add(parameterType) //(T item)

		            System.Type underlyingType = System.Nullable.GetUnderlyingType(parameterType) //(Type nullableType)
		            ulong local16 = 0

		            System.Boolean boolean = underlyingType.Equals(local16) //(Object obj)
		            System.Collections.Generic.List`1<System.String> _DelegateArgumentTypeNames = this._DelegateArgumentTypeNames

		            if (boolean == False)

		                System.String name = underlyingType.Name

		                System.String string = System.String.Concat(name, "?") //(String str0, String str1)

		                _DelegateArgumentTypeNames.Add(string) //(T item)
		                System.Collections.Generic.Dictionary`2<System.Int32,System.Object> _OptionalArguments = this._OptionalArguments
		                throw new System.NullReferenceException()
		                local6 += 1
		            endif
                    

		            System.String name2 = parameterType.Name

		            _DelegateArgumentTypeNames.Add(name2) //(T item)
		            local6 += 1
		        endif
                
		        ulong local27 = 0

		        base.ArgumentCount = local27

		        INSN_182881CA1:
		        System.Collections.Generic.List`1<System.Type> _DelegateArgumentTypes2 = this._DelegateArgumentTypes
		        System.Int32 _size = _DelegateArgumentTypes2._size

		        base.ArgumentCount = _size
		        System.Int32 _ArgumentCount = this._ArgumentCount

		        if (_ArgumentCount <= 0)
                    goto INSN_182881D06
                endif
		        System.Collections.Generic.Dictionary`2<System.Int32,System.Object> _OptionalArguments2 = this._OptionalArguments
		        _size = _ArgumentCount
		        throw new System.NullReferenceException()

		        if (local33 == 0)
                    goto INSN_182881D06
                endif

		        INSN_182881D06:
		        System.Int32 local34 = _ArgumentCount + 1
		        this._RequiredArgumentCount = local34
		        this._ProperDelegate = True
		        return
		    endif
            
		    this._ProperDelegate = False
		    return

		    INSN_182881D49:
		    System.String[] local36 = new System.String[5]
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()

		    System.String string2 = System.String.Concat(local36) //(String[] values)
		    System.Exception exception = new System.Exception()

		    exception..ctor(string2) //(String message)



	Generated Pseudocode:

	Declaring Type: Engine.Console.DefaultConsoleCommand
	System.Void SetArgumentInfo(System.Int32 argumentID, System.String argumentName, System.String argumentDescription, T defaultValue, System.Boolean autoAdjustArgumentCase, Engine.Console.SuggestionFilter suggestionFiltering, Engine.Console.SuggestionSorter suggestionSorting)

		base.SetArgumentInfo()

		if (this._ProperDelegate != False)

		    if ( <= constant20)
                goto INSN_180F4E8AB
            endif

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()
		    System.Collections.Generic.List`1<System.Type> _DelegateArgumentTypes = this._DelegateArgumentTypes
		    ulong local15 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _DelegateArgumentTypes._items
		    T t = _items[]

		    [instruction error - managed method being called is null]

		    if (constant31 == 0)
                goto INSN_180F4E620
            endif
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Object> _OptionalArguments = this._OptionalArguments

		    if ( == 1)
		    endif
            
		    throw new System.NullReferenceException()

		    this.UpdateRequiredArgumentCount()
		endif
        
		return

		INSN_180F4E620:
		System.String[] local22 = new System.String[9]

		if ("^rERROR>^0 Setting optional parameter with index " == 0)
            goto INSN_180F4E668
        endif

		if ("^rERROR>^0 Setting optional parameter with index " == 0)
            goto INSN_180F4EA59
        endif

		INSN_180F4E668:
		local22[0] = "^rERROR>^0 Setting optional parameter with index "

		System.String string = .ToString()

		if (string == 0)
            goto INSN_180F4E6AD
        endif

		if (string == 0)
            goto INSN_180F4EA79
        endif

		INSN_180F4E6AD:
		local22[1] = string

		if (" failed on command " == 0)
            goto INSN_180F4E6F1
        endif

		if (" failed on command " == 0)
            goto INSN_180F4EA99
        endif

		INSN_180F4E6F1:
		local22[2] = " failed on command "
		System.String command = this.Command

		if (command == 0)
            goto INSN_180F4E72B
        endif

		if (" failed on command " == 0)
            goto INSN_180F4EAB9
        endif

		INSN_180F4E72B:
		local22[3] = command

		if (". Supplied default value type '" == 0)
            goto INSN_180F4E76F
        endif

		if (". Supplied default value type '" == 0)
            goto INSN_180F4EAD9
        endif

		INSN_180F4E76F:
		local22[4] = ". Supplied default value type '"

		if (". Supplied default value type '" == 0)
            goto INSN_180F4E7C4
        endif

		if (". Supplied default value type '" == 0)
            goto INSN_180F4EAF9
        endif

		INSN_180F4E7C4:
		local22[5] = ". Supplied default value type '"

		if ("' can't be converted to argument type '" == 0)
            goto INSN_180F4E808
        endif

		if ("' can't be converted to argument type '" == 0)
            goto INSN_180F4EB19
        endif

		INSN_180F4E808:
		local22[6] = "' can't be converted to argument type '"

		if ("' can't be converted to argument type '" == 0)
            goto INSN_180F4E854
        endif

		if ("' can't be converted to argument type '" == 0)
            goto INSN_180F4EB39
        endif

		INSN_180F4E854:
		local22[7] = "' can't be converted to argument type '"

		if ("'." == 0)
            goto INSN_180F4E898
        endif

		if ("'." == 0)
            goto INSN_180F4EB59
        endif

		INSN_180F4E898:

		INSN_180F4E8AB:
		System.String[] local26 = new System.String[5]

		if ("^rERROR>^0 Setting optional parameter with index " == 0)
            goto INSN_180F4E8F3
        endif

		if ("^rERROR>^0 Setting optional parameter with index " == 0)
            goto INSN_180F4EB79
        endif

		INSN_180F4E8F3:
		local26[0] = "^rERROR>^0 Setting optional parameter with index "

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_180F4E938
        endif

		if (string2 == 0)
            goto INSN_180F4EB99
        endif

		INSN_180F4E938:
		local26[1] = string2

		if (" failed on command " == 0)
            goto INSN_180F4E97C
        endif

		if (" failed on command " == 0)
            goto INSN_180F4EBB9
        endif

		INSN_180F4E97C:
		local26[2] = " failed on command "

		if ("' can't be converted to argument type '" == 0)
            goto INSN_180F4E9B6
        endif

		if (" failed on command " == 0)
            goto INSN_180F4EBD9
        endif

		INSN_180F4E9B6:
		local26[3] = "' can't be converted to argument type '"

		if (". Index goes beyond the parameter count of the supplied delegate." == 0)
            goto INSN_180F4E9FA
        endif

		if (". Index goes beyond the parameter count of the supplied delegate." == 0)
            goto INSN_180F4EBF9
        endif

		INSN_180F4E9FA:
		local26[4] = ". Index goes beyond the parameter count of the supplied delegate."

		System.String string3 = System.String.Concat(local26) //(String[] values)

		Engine.Console.StunConsole.Write(string3) //(String message)
		throw new System.NullReferenceException()

		INSN_180F4EA59:

		INSN_180F4EA79:

		INSN_180F4EA99:

		INSN_180F4EAB9:

		INSN_180F4EAD9:

		INSN_180F4EAF9:

		INSN_180F4EB19:

		INSN_180F4EB39:

		INSN_180F4EB59:

		INSN_180F4EB79:

		INSN_180F4EB99:

		INSN_180F4EBB9:

		INSN_180F4EBD9:

		INSN_180F4EBF9:



	Generated Pseudocode:

	Declaring Type: Engine.Console.DefaultConsoleCommand
	System.Void UpdateRequiredArgumentCount()
		System.Int32 _ArgumentCount = this._ArgumentCount

		if (_ArgumentCount > 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Object> _OptionalArguments = this._OptionalArguments
		    throw new System.NullReferenceException()

		    if (local3 != 0)
		    endif
            
		    System.Int32 local5 = _ArgumentCount + 1
		    this._RequiredArgumentCount = local5
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.DefaultConsoleCommand
	System.Boolean TryGetDefaultValue(System.Int32 argIndex, System.Object& defaultValue)
		System.Collections.Generic.List`1<System.Type> _DelegateArgumentTypes = this._DelegateArgumentTypes

		if ( > argIndex)
		    System.Collections.Generic.Dictionary`2<System.Int32,System.Object> _OptionalArguments = this._OptionalArguments

		    System.Boolean boolean = _OptionalArguments.TryGetValue()
		    return boolean
		endif
        
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.DefaultConsoleCommand
	System.Boolean IsParseableType(System.Type type)

		System.Boolean isParseableType = Engine.Console.StringParsing.IsParseableType(type) //(Type type)
		return isParseableType



	Generated Pseudocode:

	Declaring Type: Engine.Console.DefaultConsoleCommand
	System.Void ExecuteCommand(System.String fullCommand, System.String argumentString)
		. = 18446744073709551614
		ulong local3 = 0

		if (this._ProperDelegate != local3)

		    Engine.Console.ConsoleCommand/UserTextInput userTextInput = .ParseUserTextInput()
		    System.Collections.Generic.List`1<System.Type> _DelegateArgumentTypes = this._DelegateArgumentTypes
		    System.Int32 _size = _DelegateArgumentTypes._size

		    if (_size > 0)
		        System.Object[] local7 = new System.Object[_size]
		        System.Collections.Generic.List`1<System.Type> _DelegateArgumentTypes2 = this._DelegateArgumentTypes

		        if (local3 < )
		            System.Collections.Generic.List`1<System.Type> _DelegateArgumentTypes3 = this._DelegateArgumentTypes

		            if ( > local3)
		                System.Collections.Generic.Dictionary`2<System.Int32,System.Object> _OptionalArguments = this._OptionalArguments

		                System.Boolean boolean = _OptionalArguments.TryGetValue(local3, local3) //(TKey key, TValue& value)
		            else
		                ulong local13 = 0
		            endif
                    

		            System.Collections.Generic.Dictionary`2/ValueCollection<TKey,TValue> values = .Values

		            System.String string = System.Linq.Enumerable.ElementAtOrDefault<System.String>(values, local3) //(IEnumerable`1 source, Int32 index)

		            [instruction error - managed method being called is null]

		            if (string != 0)
                        goto INSN_1828812AA
                    endif

		            System.String string2 = System.String.Concat("", " ", string) //(String str0, String str1, String str2)

		            INSN_1828812AA:

		            [instruction error - managed method being called is null]

		            if (string2 == 0)
                        goto INSN_182881323
                    endif

		            if (local13 != 0)
                        goto INSN_182881314
                    endif

		            System.String string3 = .ToString()

		            System.String string4 = System.String.Concat("^rERROR>^0 Not enough arguments supplied, this command requires at least ", string3, " valid arguments.") //(String str0, String str1, String str2)

		            INSN_182881314:

		            INSN_182881323:
		            System.Collections.Generic.Dictionary`2<System.Int32,Engine.Console.ConsoleCommand/Argument> arguments = this.Arguments

		            System.Boolean boolean2 = arguments.TryGetValue(local3, local3) //(TKey key, TValue& value)

		            if (boolean2 == False)
                        goto INSN_182881566
                    endif

		            if (local3 == 0)
                        goto INSN_182881566
                    endif

		            if ( == 0)
                        goto INSN_182881566
                    endif

		            Engine.Console.ConsoleCommand/UserTextInput userTextInput2 = .ParseUserTextInput()
		            System.String currentArgumentInput = userTextInput2.CurrentArgumentInput

		            Engine.Console.ISuggestionCollection argumentSuggestions = local3.GetArgumentSuggestions()

		            if (argumentSuggestions == 0)
                        goto INSN_1828814DC
                    endif
		            local34 = argumentSuggestions
		            local35 = argumentSuggestions

		            System.String string5 = string.ToLowerInvariant()

		            [instruction error - managed method being called is null]

		            if (string5 != 0)
		            endwhile
                    
		            goto INSN_182881963
                    
		            local3 += 1

		            INSN_1828814DC:
		            local3 += 1

		            if (argumentSuggestions == 0)
                        goto INSN_18288153F
                    endif

		            INSN_18288153F:

		            if (local3 != 0)
                        goto INSN_182881969
                    endif

		            if (local3 == 0)
                        goto INSN_182881566
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_182881566:

		            System.Boolean boolean3 = Engine.Console.StringParsing.TryParse()

		            if (boolean3 == False)
                        goto INSN_1828815F1
                    endif
		            throw new System.IndexOutOfRangeException()
		            local3 += 1

		            INSN_1828815F1:

		            if (local7 != 0)
                        goto INSN_1828815FF
                    endif

		            INSN_1828815FF:

		            System.String string6 = local7.ToString()
		            System.String[] local49 = new System.String[7]
		            local49[0] = "^rERROR>^0 Could not parse argument "
		            System.Int32 1 = 1

		            System.String string7 = .ToString()
		            local49[1] = string7
		            local49[2] = " from data ^y'"
		            local49[3] = string6
		            local49[4] = "'^0 to the ^y"
		            local49[5] = string7
		            local49[6] = "^0 type."

		            System.String string8 = System.String.Concat(local49) //(String[] values)
		        endif
                
		        System.Delegate _CommandDelegate = this._CommandDelegate

		        System.Object object = _CommandDelegate.DynamicInvoke()

		        System.String string9 = this.ToString()
		        ulong local59 = 0

		        System.String string10 = System.String.Concat()

		        Engine.Console.StunConsole.Write(string10) //(String message)

		        System.String string11 = this.ToString()

		        System.String string12 = System.String.Concat()

		        UnityEngine.Debug.LogError(string12) //(Object message)
		    else

		        Engine.Console.StunConsole.Write("^rERROR>^0 This command was not properly initialized.") //(String message)
		    endif
            
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182881963:
		    throw new System.NullReferenceException()

		    INSN_182881969:


