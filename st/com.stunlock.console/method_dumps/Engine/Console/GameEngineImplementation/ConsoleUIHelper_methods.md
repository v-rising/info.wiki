Type: ConsoleUIHelper


	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.String get_WrittenText()
		System.String _WrittenText = this._WrittenText
		return _WrittenText



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void add_SuggestionChanged(System.Action value)
		System.Action suggestionChanged = this.SuggestionChanged

		System.Delegate delegate = System.Delegate.Combine(suggestionChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287BEF3
            endif
		endif
        

		if (delegate == suggestionChanged)
		    return

		    INSN_18287BEF3:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void remove_SuggestionChanged(System.Action value)
		System.Action suggestionChanged = this.SuggestionChanged

		System.Delegate delegate = System.Delegate.Remove(suggestionChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287C133
            endif
		endif
        

		if (delegate == suggestionChanged)
		    return

		    INSN_18287C133:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void add_TextChanged(System.Action`1<Engine.Console.GameEngineImplementation.CaretAction> value)
		System.Action`1<Engine.Console.GameEngineImplementation.CaretAction> textChanged = this.TextChanged

		System.Delegate delegate = System.Delegate.Combine(textChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287BF93
            endif
		endif
        

		if (delegate == textChanged)
		    return

		    INSN_18287BF93:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void remove_TextChanged(System.Action`1<Engine.Console.GameEngineImplementation.CaretAction> value)
		System.Action`1<Engine.Console.GameEngineImplementation.CaretAction> textChanged = this.TextChanged

		System.Delegate delegate = System.Delegate.Remove(textChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287C1D3
            endif
		endif
        

		if (delegate == textChanged)
		    return

		    INSN_18287C1D3:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void add_RunCommand(System.Action`2<System.String,System.Boolean> value)
		System.Action`2<System.String,System.Boolean> runCommand = this.RunCommand

		System.Delegate delegate = System.Delegate.Combine(runCommand, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287BE53
            endif
		endif
        

		if (delegate == runCommand)
		    return

		    INSN_18287BE53:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void remove_RunCommand(System.Action`2<System.String,System.Boolean> value)
		System.Action`2<System.String,System.Boolean> runCommand = this.RunCommand

		System.Delegate delegate = System.Delegate.Remove(runCommand, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_18287C093
            endif
		endif
        

		if (delegate == runCommand)
		    return

		    INSN_18287C093:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	Engine.Console.GameEngineImplementation.MatchingSuggestion get_CurrentSuggestion()
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = this._CurrentSuggestion
		return _CurrentSuggestion



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> get_ConsoleSuggestions()
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions
		return _ConsoleSuggestions



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Int32 get_CurrentSuggestionIndex()
		System.Int32 _CurrentSuggestionIndex = this._CurrentSuggestionIndex
		return _CurrentSuggestionIndex



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Boolean get_SuggestionBoxActive()

		if (this._ShowSuggestionBox != False)
		    System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions

		    if (_ConsoleSuggestions != 0)

		        System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions) //(IEnumerable`1 source)
		        System.Boolean local3 = int32 <= 1
		        return local3
		    endif
            
		    ulong local4 = 0
		    return local4



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void .ctor()
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> list = new System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion>()

		list..ctor()
		this._ConsoleSuggestions = list
		this._WrittenText = ""
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		this._TypedCommands = list2

		base..ctor()

		this.LoadHistory()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void LoadHistory()
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		System.String string = System.IO.Path.Combine(ConsoleDataFolder, "ConsoleHistory") //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean != False)
		    System.IO.StreamReader streamReader = new System.IO.StreamReader()

		    streamReader..ctor(string) //(String path)

		    System.Boolean endOfStream = streamReader.EndOfStream

		    if (endOfStream == False)
		        System.Collections.Generic.List`1<System.String> _TypedCommands = this._TypedCommands

		        System.String string2 = streamReader.ReadLine()

		        _TypedCommands.Add(string2) //(T item)
		    endwhile
            
		    goto INSN_18287B3A7
            
		      = string2.
		endif
        
		return

		INSN_18287B3A7:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void SaveHistory()
		System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField

		System.String string = System.IO.Path.Combine(ConsoleDataFolder, "ConsoleHistory") //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string) //(String path)

		if (boolean == False)

		    System.IO.FileStream fileStream = System.IO.File.Create(string) //(String path)
		endif
        
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()
		ulong local12 = 0

		streamWriter..ctor(string, local12) //(String path, Boolean append)
		System.Collections.Generic.List`1<System.String> _TypedCommands = this._TypedCommands
		System.Int32 _size = _TypedCommands._size
		ulong local16 = 0

		System.Int32 int32 = System.Math.Max()
		_size = int32
		System.Collections.Generic.List`1<System.String> _TypedCommands2 = this._TypedCommands
		System.Int32 _size2 = _TypedCommands2._size

		if (_size >= _size2)
            goto INSN_18287B5EC
        endif
		ulong local20 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = _TypedCommands2._items
		_size2 = _size
		T t = _items[_size2]

		streamWriter.WriteLine()
		_size += 1

		INSN_18287B5EC:

		streamWriter.Flush()

		streamWriter.Close()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void EnterPressed()
		System.String _WrittenText = this._WrittenText

		System.Boolean boolean = System.String.op_Inequality(_WrittenText, "") //(String a, String b)

		if (boolean != False)
		    Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = this._CurrentSuggestion
		    System.String _WrittenText2 = this._WrittenText

		    if (_CurrentSuggestion != 0)
		        System.String _ExtraSuggestionText = _CurrentSuggestion._ExtraSuggestionText

		        System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_ExtraSuggestionText) //(String value)

		        if (isNullOrEmpty == False)
		            Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion2 = this._CurrentSuggestion
		            System.String _ExtraSuggestionText2 = _CurrentSuggestion2._ExtraSuggestionText

		            System.String string = System.String.Concat(_WrittenText2, _ExtraSuggestionText2) //(String str0, String str1)
		        endif
                
		        System.Collections.Generic.List`1<System.String> _TypedCommands = this._TypedCommands

		        System.Boolean boolean2 = _TypedCommands.Remove(_WrittenText2) //(T item)
		        System.Collections.Generic.List`1<System.String> _TypedCommands2 = this._TypedCommands

		        _TypedCommands2.Add(_WrittenText2) //(T item)

		        this.SaveHistory()
		        System.Collections.Generic.List`1<System.String> _TypedCommands3 = this._TypedCommands
		        System.Action`2<System.String,System.Boolean> runCommand = this.RunCommand
		        System.Int32 _size = _TypedCommands3._size
		        this._TypeCommandPosition = _size

		        if (runCommand == 0)
                    goto INSN_18287A498
                endif

		        runCommand.Invoke(_WrittenText2, True) //(T1 arg1, T2 arg2)
		    endif
            
		    ulong local20 = 0

		    this.SetWrittenText("", local20, True) //(String text, CaretAction reason, Boolean getSuggestion)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.String GetActiveDescription()
		Engine.Console.ConsoleCommand _SelectedCommand = this._SelectedCommand

		if (_SelectedCommand == 0)
		    Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = this._CurrentSuggestion

		    if (_CurrentSuggestion == 0)
                goto INSN_18287AABC
            endif

		    Engine.Console.ConsoleCommand boundCommand = _CurrentSuggestion.BoundCommand
		endif
        

		INSN_18287AABC:

		if (_SelectedCommand == 0)
            goto INSN_18287ACA0
        endif
		System.String _ForcedDescription = this._ForcedDescription

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(_ForcedDescription) //(String value)

		if (isNullOrEmpty != False)
            goto INSN_18287AAE9
        endif
		System.String _ForcedDescription2 = this._ForcedDescription

		INSN_18287AAE9:
		System.Int32 _ArgumentCount = _SelectedCommand._ArgumentCount
		System.String command = _SelectedCommand.Command

		System.String string = System.String.Format("^b{0} ^1({1} arguments)^1", command, _ArgumentCount) //(String format, Object arg0, Object arg1)

		if (this._SelectedArgument == 0)
            goto INSN_18287ABB0
        endif

		[instruction error - managed method being called is null]

		if (string == 0)
            goto INSN_18287AB4C
        endif
		Engine.Console.ConsoleCommand/Argument _SelectedArgument = this._SelectedArgument
		System.String argumentDescription = _SelectedArgument.ArgumentDescription

		INSN_18287AB4C:
		Engine.Console.ConsoleCommand/Argument _SelectedArgument2 = this._SelectedArgument
		System.Int32 argumentID = _SelectedArgument2.ArgumentID
		argumentID += 1
		Engine.Console.ConsoleCommand/Argument _SelectedArgument3 = this._SelectedArgument
		System.String argumentName = _SelectedArgument3.ArgumentName

		System.String string2 = System.String.Format("
        <^bArg {0}: {1}^1> {2}", argumentID, argumentName, argumentDescription) //(String format, Object arg0, Object arg1, Object arg2)

		System.String string3 = System.String.Concat(string, string2) //(String str0, String str1)

		INSN_18287ABB0:
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion2 = this._CurrentSuggestion

		if (_CurrentSuggestion2 == 0)
            goto INSN_18287AC87
        endif

		if (this._SelectedCommand == 0)
            goto INSN_18287AC68
        endif
		System.Int32 _CurrentSuggestionIndex = this._CurrentSuggestionIndex
		_CurrentSuggestionIndex += 1
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion3 = this._CurrentSuggestion

		System.String suggestionText = _CurrentSuggestion3.SuggestionText
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion4 = this._CurrentSuggestion

		System.String suggestionDescription = _CurrentSuggestion4.SuggestionDescription

		[instruction error - managed method being called is null]

		if (suggestionDescription == 0)
            goto INSN_18287AC2E
        endif

		INSN_18287AC2E:
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion5 = this._CurrentSuggestion

		System.String suggestionDescription2 = _CurrentSuggestion5.SuggestionDescription

		System.String string4 = System.String.Format("
        ^b<Suggestion {0}: {1}>^1 {2}", _CurrentSuggestionIndex, suggestionText, suggestionDescription2) //(String format, Object arg0, Object arg1, Object arg2)

		System.String string5 = System.String.Concat(string3, string4) //(String str0, String str1)

		INSN_18287AC68:

		System.String suggestionDescription3 = string3.SuggestionDescription

		System.String string6 = System.String.Concat(string3, "
        ", suggestionDescription3) //(String str0, String str1, String str2)

		INSN_18287AC87:
		return string6

		INSN_18287ACA0:
		System.String _ForcedDescription3 = this._ForcedDescription
		return _ForcedDescription3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void SetWrittenText(System.String text, Engine.Console.GameEngineImplementation.CaretAction reason, System.Boolean getSuggestion)
		. = 18446744073709551614
		ulong local4 = 0
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = this._CurrentSuggestion

		if (_CurrentSuggestion == 0)
		else
		    System.String fullSuggestionText = _CurrentSuggestion.FullSuggestionText

		    System.String string = fullSuggestionText.ToLowerInvariant()
		endif
        
		this._WrittenText = text
		this._CurrentSuggestionIndex = local4
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions

		_ConsoleSuggestions.Clear()
		this._CurrentSuggestion = local4
		this._SelectedCommand = local4
		this._SelectedArgument = local4
		this._ForcedDescription = local4
		this._ShowSuggestionBox = True
		this._CurrentSuggestionLongestCommonDenominator = local4

		[instruction error - managed method being called is null]

		if (string != 0)
            goto INSN_18287BA64
        endif

		if (getSuggestion == False)
            goto INSN_18287BA76
        endif

		Engine.Console.ISuggestionCollection autoCompletionSuggestion = Engine.Console.GameEngineImplementation.ConsoleUIHelper.GetAutoCompletionSuggestion()

		if (autoCompletionSuggestion == 0)
            goto INSN_18287B9D9
        endif

		if (autoCompletionSuggestion != 0)
		    System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions2 = this._ConsoleSuggestions
		    Engine.Console.GameEngineImplementation.MatchingSuggestion matchingSuggestion = new Engine.Console.GameEngineImplementation.MatchingSuggestion()

		    matchingSuggestion..ctor()

		    _ConsoleSuggestions2.Add(matchingSuggestion) //(T item)
		endwhile
        
		goto INSN_18287BAC9
        
		ulong local25 = 0

		if (autoCompletionSuggestion == 0)
            goto INSN_18287B9CE
        endif

		INSN_18287B9CE:

		if (string != 0)
            goto INSN_18287BACF
        endif

		INSN_18287B9D9:

		System.String string2 = .FindLongestCommonSuggestion()

		if (string == 0)
            goto INSN_18287BA79
        endif

		while (local25 < )

		    Engine.Console.GameEngineImplementation.MatchingSuggestion matchingSuggestion2 = System.Linq.Enumerable.ElementAt<Engine.Console.GameEngineImplementation.MatchingSuggestion>(string2, local25) //(IEnumerable`1 source, Int32 index)
		    System.String fullSuggestionText2 = matchingSuggestion2.FullSuggestionText

		    System.String string3 = fullSuggestionText2.ToLowerInvariant()

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_18287BA76
            endif
		    local25 += 1
		endwhile
        
		goto INSN_18287BA79
        
		autoCompletionSuggestion. = "Welcome to the Console. If you're new to this tool, type ^bList^1 to find out what commands you can use."

		INSN_18287BA76:

		INSN_18287BA79:

		.SetSuggestionIndex(local25) //(Int32 suggestionIndex)

		if (constant42 == 0)
            goto INSN_18287BAA3
        endif

		.Invoke()

		INSN_18287BAA3:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18287BAC9:
		throw new System.NullReferenceException()

		INSN_18287BACF:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	static Engine.Console.ISuggestionCollection GetAutoCompletionSuggestion(System.String text, Engine.Console.ConsoleCommand& selectedCommand, Engine.Console.ConsoleCommand/Argument& activeArgument, System.Int32& suggestionOffset, System.String& forcedDescription)
		ulong local5 = 0
		activeArgument. = local5
		selectedCommand. = local5
		suggestionOffset.m_value = local5

		[instruction error - managed method being called is null]

		if ("" == 0)
		    System.Int64 local10 = 32
		    ulong local12 = 0

		    System.Boolean boolean = System.Linq.Enumerable.Contains<System.Char>(text, local10) //(IEnumerable`1 source, TSource value)

		    if (boolean != False)
		        System.Int64 local15 = 32

		        System.Int32 int32 = text.IndexOf(local15) //(Char value)
		        ulong local19 = 0

		        System.String string = text.Substring(local19, int32) //(Int32 startIndex, Int32 length)
		        System.Int64 local21 = 32

		        System.Int32 int322 = text.IndexOf(local21) //(Char value)
		        System.Int32 local25 = int322 + 1

		        System.String string2 = text.Substring(local25) //(Int32 startIndex)
		    endif
            

		    System.String string3 = text.ToLowerInvariant()

		    System.String string4 = text.ToLowerInvariant()

		    if (local12 != 0)
                goto INSN_18287B01C
            endif
		    ulong local32 = 0
		    System.Int32 1 = 1

		    Engine.Console.SuggestionCollection suggestionCollection = Engine.Console.SuggestionCollection.CreateWithFilter(string4, 1, local32) //(String filterString, SuggestionFilter filterType, SuggestionSorter sortType)
		    System.Collections.Generic.IDictionary`2<System.String,Engine.Console.IConsoleSuggestion> _Suggestions = suggestionCollection._Suggestions

		    System.Collections.Generic.SortedDictionary`2/ValueCollection<System.String,Engine.Console.IConsoleSuggestion> values = _Suggestions.Values
		    System.Func`2<Engine.Console.ConsoleCommand,System.Boolean> <>9__36_0 = Engine.Console.GameEngineImplementation.ConsoleUIHelper/<>c.<>9__36_0

		    if (<>9__36_0 != 0)
                goto INSN_18287AF9F
            endif
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper/<>c <>c = Engine.Console.GameEngineImplementation.ConsoleUIHelper/<>c.<>9
		    System.Func`2<Engine.Console.ConsoleCommand,System.Boolean> func = new System.Func`2<Engine.Console.ConsoleCommand,System.Boolean>()

		    func..ctor(<>c, {'<GetAutoCompletionSuggestion>b__36_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    Engine.Console.GameEngineImplementation.ConsoleUIHelper/<>c.<>9 = func

		    INSN_18287AF9F:

		    System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleCommand> iEnumerable = System.Linq.Enumerable.Where<Engine.Console.ConsoleCommand>(values, func) //(IEnumerable`1 source, Func`2 predicate)

		    System.Collections.Generic.IEnumerable`1<Engine.Console.IConsoleSuggestion> iEnumerable2 = System.Linq.Enumerable.Cast<Engine.Console.IConsoleSuggestion>(iEnumerable) //(IEnumerable source)

		    suggestionCollection.AddSuggestions(iEnumerable2) //(IEnumerable`1 suggestions)

		    System.Int32 count = suggestionCollection.Count

		    if (count != 0)
                goto INSN_18287AFFE
            endif

		    INSN_18287AFFE:
		    return suggestionCollection

		    INSN_18287B01C:

		    System.String string5 = .ToLowerInvariant()
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		    System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = Commands.FullCommands

		    System.Boolean boolean2 = fullCommands.TryGetValue()

		    if (boolean2 == False)
                goto INSN_18287B1BB
            endif

		    if (local46 == 0)
                goto INSN_18287B1BB
            endif
		    selectedCommand. = local46

		    System.Char char = local46.System.IConvertible.ToChar()

		    if (local5 == 0)
                goto INSN_18287B176
            endif

		    INSN_18287B176:

		    if (char == constant91)
                goto INSN_18287B1B3
            endif

		    System.Int32 int323 = System.Linq.Enumerable.Count<Engine.Console.IConsoleSuggestion>()

		    if (int323 <= 0)
                goto INSN_18287B1B3
            endif
		      = func.
		    local5 += 1
		    char += local5
		    suggestionOffset.m_value = char

		    INSN_18287B1B3:

		    INSN_18287B1BB:
		endif
        
		ulong local57 = 0
		return local57
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	static Engine.Console.ConsoleCommand FindPerfectMatchingCommand(System.String commandString)
		ulong local1 = 0

		System.String string = commandString.ToLowerInvariant()
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = Commands.FullCommands

		System.Boolean boolean = fullCommands.TryGetValue(string, local1) //(TKey key, TValue& value)
		return local1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void ConsoleOpened()
		System.Collections.Generic.List`1<System.String> _TypedCommands = this._TypedCommands
		System.Int32 _size = _TypedCommands._size
		this._TypeCommandPosition = _size
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void SetSuggestionIndex(System.Int32 suggestionIndex)
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions

		if (_ConsoleSuggestions != 0)

		    System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions) //(IEnumerable`1 source)

		    if (int32 > 0)

		        System.Int32 int322 = this.WrapSuggestionIndex(suggestionIndex) //(Int32 suggestionIndex)
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions2 = this._ConsoleSuggestions
		        suggestionIndex = int322
		        this._CurrentSuggestionIndex = int322

		        Engine.Console.GameEngineImplementation.MatchingSuggestion matchingSuggestion = System.Linq.Enumerable.ElementAt<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions2, suggestionIndex) //(IEnumerable`1 source, Int32 index)
		    else
		        ulong local8 = 0
		        this._CurrentSuggestionIndex = local8
		    endif
            
		    this._CurrentSuggestion = local8
		    System.Action suggestionChanged = this.SuggestionChanged

		    if (suggestionChanged == 0)
                goto INSN_18287B6E8
            endif

		    suggestionChanged.Invoke()

		    INSN_18287B6E8:
		    return



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.String FindLongestCommonSuggestion()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions

		if ( != local2)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        if ( != 0)

		            if (1 == 0)
		                  = local2.

		                System.String string = .ToLowerInvariant()

		                if (local3 < string.m_stringLength)

		                    if ( <= local3)
                                goto INSN_18287A6A1
                            endif

		                    System.Char chars = local3.Chars

		                    System.Char chars2 = string.Chars

		                    if (chars == chars2)
                                goto INSN_18287A6A1
                            endif
		                    ulong local15 = 0

		                    System.String string2 = local3.Substring(local15, local3) //(Int32 startIndex, Int32 length)
		                    ulong local18 = 0

		                    System.String string3 = local3.Substring(local18, local3) //(Int32 startIndex, Int32 length)

		                    INSN_18287A6A1:
		                    local3 += 1
		                endwhile
                        
		                goto INSN_18287A8C5
                        
		                  = string3.

		                System.String string4 = string2.ToLowerInvariant()
		            endif
                    
		            local3 += 1

		            .Dispose()

		            if (constant27 != 0)
                        goto INSN_18287A8DA
                    endif

		            if (local3 == 0)
                        goto INSN_18287A745
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_18287A745:

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean2 = .MoveNext()

		            if (boolean2 == False)
                        goto INSN_18287A845
                    endif

		            if ( == 0)
                        goto INSN_18287A780
                    endif

		            System.String suggestionText = local2.SuggestionText

		            if (suggestionText == 0)
                        goto INSN_18287A780
                    endif

		            System.String suggestionText2 = local2.SuggestionText

		            System.String string5 = suggestionText2.ToLowerInvariant()

		            System.Boolean boolean3 = System.String.Equals(string5, local3) //(String a, String b)

		            if (boolean3 == False)
                        goto INSN_18287A780
                    endif

		            System.Boolean boolean4 = string5.Remove(local2) //(T item)
		            ulong local37 = 0

		            string5.Insert(local37, local2) //(Int32 index, T item)
		              = local2.
		            local24 += 1

		            INSN_18287A845:
		            local24 += 1

		            .Dispose()

		            if (constant51 != 0)
                        goto INSN_18287A8FA
                    endif

		            if (local24 == 0)
                        goto INSN_18287A8AF
                    endif
		            System.Int32 local40 = local24 - 1

		            if ( != 315)
                        goto INSN_18287A8AF
                    endif
		        endif
                
		        return local2

		        INSN_18287A8AF:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18287A8C5:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18287A8DA:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_18287A8FA:



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Int32 WrapSuggestionIndex(System.Int32 suggestionIndex)
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions

		if (_ConsoleSuggestions != 0)

		    System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions) //(IEnumerable`1 source)

		    if (int32 > 0)
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions2 = this._ConsoleSuggestions

		        System.Int32 int322 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions2) //(IEnumerable`1 source)
		        suggestionIndex += int322
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions3 = this._ConsoleSuggestions

		        System.Int32 int323 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions3) //(IEnumerable`1 source)
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions4 = this._ConsoleSuggestions

		        System.Int32 int324 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions4) //(IEnumerable`1 source)
		        suggestionIndex -= int324
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions5 = this._ConsoleSuggestions

		        System.Int32 int325 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions5) //(IEnumerable`1 source)

		        if (suggestionIndex < int325)
		            int325 = suggestionIndex
		            return int325
		        endif
                
		        ulong local12 = 0
		        return local12



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void TryMoveTypeCommandPosition(System.Int32 delta)
		System.Collections.Generic.List`1<System.String> _TypedCommands = this._TypedCommands

		if ( != 0)
		    System.Int32 _TypeCommandPosition = this._TypeCommandPosition
		    System.Int32 _size = _TypedCommands._size

		    if (_TypeCommandPosition >= _size)
                goto INSN_18287BBB9
            endif
		    ulong local5 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = _TypedCommands._items
		    _size = _TypeCommandPosition
		    ulong local7 = 0
		    T t = _items[_size]

		    this.SetWrittenText()
		endif
        
		return

		INSN_18287BBB9:
		ulong local11 = 0
		this._TypeCommandPosition = ""
		ulong local14 = 0
		this._TypeCommandPosition = local14
		ulong local15 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void RemoveActiveSuggestions()
		this._ShowSuggestionBox = False

		if (this._CurrentSuggestion != 0)
		    System.String _WrittenText = this._WrittenText
		    ulong local2 = 0
		    ulong local3 = 0

		    this.SetWrittenText(_WrittenText, local3, local2) //(String text, CaretAction reason, Boolean getSuggestion)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void BackspacePressed()
		System.String _WrittenText = this._WrittenText
		System.Int32 m_stringLength = _WrittenText.m_stringLength
		ulong local3 = 0
		System.Int32 1 = 1

		this.SetWrittenText("", 1, local3) //(String text, CaretAction reason, Boolean getSuggestion)
		return
		ulong local6 = 0

		System.String string = this.Substring(local6, 1) //(Int32 startIndex, Int32 length)
		ulong local8 = 0
		System.Int32 1 = 1

		this.SetWrittenText(string, 1, local8) //(String text, CaretAction reason, Boolean getSuggestion)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void AutoComplete(Engine.Console.GameEngineImplementation.AutoCompleteType autoComplete, System.Boolean& modificationsWereMade)

		if (autoComplete != 0)

		    if (autoComplete != 1)

		        if (autoComplete == 2)

		            if (this._ShowSuggestionBox == False)
                        goto INSN_18287A0F1
                    endif
		            System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions

		            if (_ConsoleSuggestions == 0)
                        goto INSN_18287A0F1
                    endif

		            System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions) //(IEnumerable`1 source)
		            Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = this._CurrentSuggestion

		            if (_CurrentSuggestion._SuggestionStartMatches != False)
		                System.String _CurrentSuggestionLongestCommonDenominator = this._CurrentSuggestionLongestCommonDenominator

		                if (_CurrentSuggestionLongestCommonDenominator != 0)

		                    System.String string = _CurrentSuggestionLongestCommonDenominator.ToLowerInvariant()
		                    System.String _WrittenText = this._WrittenText

		                    System.String string2 = _WrittenText.ToLowerInvariant()

		                    System.Boolean boolean = System.String.op_Inequality(string, string2) //(String a, String b)

		                    if (boolean != False)
		                        System.String _CurrentSuggestionLongestCommonDenominator2 = this._CurrentSuggestionLongestCommonDenominator
		                        ulong local15 = 0

		                        this.SetWrittenText(_CurrentSuggestionLongestCommonDenominator2, local15, True) //(String text, CaretAction reason, Boolean getSuggestion)
		                    endif
                            
		                endif
                        
		                return

		                INSN_18287A0F1:

		                .SetWrittenText()
		                return
		            endif
                    
		            Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion2 = this._CurrentSuggestion

		            if (_CurrentSuggestion2 != 0)
                        goto INSN_18287A14F
                    endif

		            INSN_18287A14F:
		            System.String fullSuggestionText = _CurrentSuggestion2.FullSuggestionText

		            System.String string3 = System.String.Concat(fullSuggestionText, " ") //(String str0, String str1)
		            ulong local23 = 0

		            this.SetWrittenText(string3, local23, True) //(String text, CaretAction reason, Boolean getSuggestion)
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void AutoCompleteFullWord(System.Boolean& modificationsWereMade)
		Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = this._CurrentSuggestion

		if (_CurrentSuggestion == 0)
		else
		    System.String fullSuggestionText = _CurrentSuggestion.FullSuggestionText

		    System.String string = System.String.Concat(fullSuggestionText, " ") //(String str0, String str1)
		    ulong local7 = 0
		endif
        

		this.SetWrittenText(string, local7, True) //(String text, CaretAction reason, Boolean getSuggestion)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.GameEngineImplementation.ConsoleUIHelper
	System.Void AutofillLongestCommonDenominator(System.Boolean& modificationsWereMade)

		if (this._ShowSuggestionBox != False)
		    System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.MatchingSuggestion> _ConsoleSuggestions = this._ConsoleSuggestions

		    if (_ConsoleSuggestions != 0)

		        System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.MatchingSuggestion>(_ConsoleSuggestions) //(IEnumerable`1 source)
		        Engine.Console.GameEngineImplementation.MatchingSuggestion _CurrentSuggestion = this._CurrentSuggestion

		        if (_CurrentSuggestion._SuggestionStartMatches != False)
		            System.String _CurrentSuggestionLongestCommonDenominator = this._CurrentSuggestionLongestCommonDenominator

		            if (_CurrentSuggestionLongestCommonDenominator != 0)

		                System.String string = _CurrentSuggestionLongestCommonDenominator.ToLowerInvariant()
		                System.String _WrittenText = this._WrittenText

		                System.String string2 = _WrittenText.ToLowerInvariant()

		                System.Boolean boolean = System.String.op_Inequality(string, string2) //(String a, String b)

		                if (boolean != False)
		                    System.String _CurrentSuggestionLongestCommonDenominator2 = this._CurrentSuggestionLongestCommonDenominator
		                    ulong local14 = 0

		                    this.SetWrittenText(_CurrentSuggestionLongestCommonDenominator2, local14, True) //(String text, CaretAction reason, Boolean getSuggestion)
		                endif
                        
		                return
		            endif
                    
		            System.String _WrittenText2 = this._WrittenText

		            this.SetWrittenText(_WrittenText2, 1, True) //(String text, CaretAction reason, Boolean getSuggestion)
		            return
		            throw new System.NullReferenceException()


