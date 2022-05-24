Type: ConsoleUIHandler


	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Boolean get_EnableKeybindingUpdates()
		System.Boolean _EnableKeybindingUpdates = this._EnableKeybindingUpdates
		return _EnableKeybindingUpdates



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void set_EnableKeybindingUpdates(System.Boolean value)
		this._EnableKeybindingUpdates = value
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Boolean get_IsVisible()
		System.Boolean _IsVisible = this._IsVisible
		return _IsVisible



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void set_IsVisible(System.Boolean value)
		Engine.Console.IConsoleUI iConsoleUI = this._UI
		System.Boolean _IsVisible = this._IsVisible

		if (iConsoleUI != 0)
		    this._IsVisible = value

		    if (value == False)
		    else
		    else
		        this._IsVisible = False
		    endif
            

		    if (this._IsVisible == _IsVisible)
                goto INSN_182879A90
            endif
		    System.Action consoleVisibilityChanged = this.ConsoleVisibilityChanged

		    if (consoleVisibilityChanged == 0)
                goto INSN_182879A90
            endif

		    consoleVisibilityChanged.Invoke()

		    INSN_182879A90:
		    return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void add_ConsoleVisibilityChanged(System.Action value)
		System.Action consoleVisibilityChanged = this.ConsoleVisibilityChanged

		System.Delegate delegate = System.Delegate.Combine(consoleVisibilityChanged, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_182879D83
            endif
		endif
        

		if (delegate == consoleVisibilityChanged)
		    return

		    INSN_182879D83:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void remove_ConsoleVisibilityChanged(System.Action value)
		System.Action consoleVisibilityChanged = this.ConsoleVisibilityChanged

		System.Delegate delegate = System.Delegate.Remove(consoleVisibilityChanged, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_182879EC3
            endif
		endif
        

		if (delegate == consoleVisibilityChanged)
		    return

		    INSN_182879EC3:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void add_OnConsoleLineWritten(Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate value)
		Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate onConsoleLineWritten = this.OnConsoleLineWritten

		System.Delegate delegate = System.Delegate.Combine(onConsoleLineWritten, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_182879E23
            endif
		endif
        

		if (delegate == onConsoleLineWritten)
		    return

		    INSN_182879E23:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void remove_OnConsoleLineWritten(Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate value)
		Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate onConsoleLineWritten = this.OnConsoleLineWritten

		System.Delegate delegate = System.Delegate.Remove(onConsoleLineWritten, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_182879F63
            endif
		endif
        

		if (delegate == onConsoleLineWritten)
		    return

		    INSN_182879F63:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void .ctor()
		System.Collections.Generic.List`1<System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>> list = new System.Collections.Generic.List`1<System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>>()

		list..ctor()
		this._WrittenText = list
		this._EnableKeybindingUpdates = True
		System.Collections.Generic.Dictionary`2<System.Char,Engine.Console.GameEngineImplementation.StunConsoleColor> dictionary = new System.Collections.Generic.Dictionary`2<System.Char,Engine.Console.GameEngineImplementation.StunConsoleColor>()

		dictionary..ctor()
		this._ConsoleColors = dictionary

		base..ctor()

		this.InitializeDefaultColors()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void InitializeDefaultColors()

		this.RegisterConsoleColor({'48' (constant value of type System.Char)}, "FFFFFFFF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'49' (constant value of type System.Char)}, "000000FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'114' (constant value of type System.Char)}, "FF0000FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'82' (constant value of type System.Char)}, "800000FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'103' (constant value of type System.Char)}, "008000FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'71' (constant value of type System.Char)}, "00FF00FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'98' (constant value of type System.Char)}, "0000FFFF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'66' (constant value of type System.Char)}, "ADD8E6FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'121' (constant value of type System.Char)}, "FFFF00FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'109' (constant value of type System.Char)}, "FF00FFFF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'112' (constant value of type System.Char)}, "800080FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'111' (constant value of type System.Char)}, "FFA500FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'115' (constant value of type System.Char)}, "C0C0C0FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'99' (constant value of type System.Char)}, "00FFFFFF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'119' (constant value of type System.Char)}, "A52A2AFF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'118' (constant value of type System.Char)}, "808000FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'110' (constant value of type System.Char)}, "000080FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'116' (constant value of type System.Char)}, "008080FF") //(Char colorID, String hexColorRGBA)

		this.RegisterConsoleColor({'101' (constant value of type System.Char)}, "808080FF") //(Char colorID, String hexColorRGBA)
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	Engine.Console.GameEngineImplementation.IKeybinding TryCreateKeybinding(System.String keybindingString, System.String scriptToRun)
		Engine.Console.IConsoleUI iConsoleUI = this._UI

		if (iConsoleUI == 0)

		    Engine.Console.StunConsole.Write("^rERROR>^0 No UI registered to handle keybindings.") //(String message)
		    ulong local5 = 0
		    return local5
		endif
        
		return "^rERROR>^0 No UI registered to handle keybindings."



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void RegisterUI(Engine.Console.IConsoleUI consoleUI)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		Engine.Console.IConsoleUI iConsoleUI = this._UI

		if (iConsoleUI != 0)
		    Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		    System.Action`2<System.String,System.Boolean> action = new System.Action`2<System.String,System.Boolean>()

		    action..ctor(Commands, {'TryCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		endif
        
		this._UI = consoleUI
		Engine.Console.IConsoleUI iConsoleUI2 = this._UI
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands2 = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Action`2<System.String,System.Boolean> action2 = new System.Action`2<System.String,System.Boolean>()

		action2..ctor(Commands2, {'TryCommand' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Collections.Generic.List`1<System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>> _WrittenText = this._WrittenText

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean == False)
            goto INSN_1828799A0
        endif
		Engine.Console.IConsoleUI iConsoleUI3 = this._UI

		if (local3 >= local17)
            goto INSN_182879967
        endif
		local3 += local3
		local3 += 1

		INSN_182879967:
		  = local3.
		local2 += local2
		local3 += 408
		local3 += constant59

		INSN_1828799A0:

		.Dispose()

		if (local19 != 0)
            goto INSN_1828799F4
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1828799F4:



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void RegisterConsoleColor(System.Char colorID, System.String hexColorRGBA)
		ulong local3 = 0

		..ctor(colorID, hexColorRGBA) //(Char colorIdentifier, String hexColorRGBA)
		System.Collections.Generic.Dictionary`2<System.Char,Engine.Console.GameEngineImplementation.StunConsoleColor> _ConsoleColors = this._ConsoleColors

		_ConsoleColors.set_Item(colorID, local3) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void RegisterConsoleColor(System.Char colorID, System.Byte r, System.Byte g, System.Byte b, System.Byte a)
		ulong local6 = 0

		..ctor()
		System.Collections.Generic.Dictionary`2<System.Char,Engine.Console.GameEngineImplementation.StunConsoleColor> _ConsoleColors = this._ConsoleColors

		_ConsoleColors.set_Item(colorID, local6) //(TKey key, TValue value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	Engine.Console.GameEngineImplementation.StunConsoleColor GetConsoleColor(System.Char colorID)
		  = colorID.
		ulong local2 = 0

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
		      = colorID.

		    TValue item = .Item
		    this. = constant13
		    return this
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void ClearConsole()
		System.Collections.Generic.List`1<System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>> _WrittenText = this._WrittenText

		_WrittenText.Clear()
		Engine.Console.IConsoleUI iConsoleUI = this._UI

		if (iConsoleUI != 0)
		endif
        

		Engine.Console.StunConsole.Write("Console has been Cleared.") //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> FormatText(System.String text, System.String& unformatted)
		unformatted. = ""
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> list = new System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>()

		list..ctor()

		System.Boolean boolean = System.Linq.Enumerable.Contains<System.Char>()

		if (boolean != False)
		    System.Int64 local6 = 94

		    System.Int32 int32 = text.IndexOf(local6) //(Char value)
		    ulong local10 = 0

		    System.String string = text.Substring(local10, int32) //(Int32 startIndex, Int32 length)

		    [instruction error - managed method being called is null]

		    if (string == 0)

		        Engine.Console.GameEngineImplementation.StunConsoleColor consoleColor = .GetConsoleColor()

		        list.Add()

		        System.String string2 = System.String.Concat()
		        unformatted. = string2
		    endif
            
		    System.Int32 local20 = int32 + 1

		    System.Char chars = text.Chars
		    System.Int32 m_stringLength = text.m_stringLength
		    m_stringLength -= int32

		    System.String string3 = text.Substring(local20, m_stringLength) //(Int32 startIndex, Int32 length)
		    System.Int64 local26 = 94

		    System.Boolean boolean2 = System.Linq.Enumerable.Contains<System.Char>(string3, local26) //(IEnumerable`1 source, TSource value)

		    if (boolean2 == False)
		    endwhile
            
		    goto INSN_18287917C
            

		    [instruction error - managed method being called is null]

		    if (boolean2 != False)
                goto INSN_18287913B
            endif

		    Engine.Console.GameEngineImplementation.StunConsoleColor consoleColor2 = .GetConsoleColor()

		    list.Add()

		    System.String string4 = System.String.Concat()
		    unformatted. = string4

		    INSN_18287913B:
		    return list
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void Write(System.String message)

		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk> list = this.FormatText()
		System.Collections.Generic.List`1<System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.ColorizedTextChunk>> _WrittenText = this._WrittenText

		_WrittenText.Add(list) //(T item)
		Engine.Console.IConsoleUI iConsoleUI = this._UI

		if (iConsoleUI != 0)
		endif
        
		Engine.Console.PublicInterface.ConsoleUIHandler/ConsoleLineWrittenDelegate onConsoleLineWritten = this.OnConsoleLineWritten

		if (onConsoleLineWritten == 0)
            goto INSN_182879C0A
        endif

		onConsoleLineWritten.Invoke()

		INSN_182879C0A:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleUIHandler
	System.Void SetVisibility(System.Boolean visible)
		Engine.Console.IConsoleUI iConsoleUI = this._UI
		System.Boolean _IsVisible = this._IsVisible

		if (iConsoleUI != 0)
		    this._IsVisible = visible

		    if (visible == False)
		    else
		    else
		        this._IsVisible = False
		    endif
            

		    if (this._IsVisible == _IsVisible)
                goto INSN_182879A90
            endif
		    System.Action consoleVisibilityChanged = this.ConsoleVisibilityChanged

		    if (consoleVisibilityChanged == 0)
                goto INSN_182879A90
            endif

		    consoleVisibilityChanged.Invoke()

		    INSN_182879A90:
		    return


