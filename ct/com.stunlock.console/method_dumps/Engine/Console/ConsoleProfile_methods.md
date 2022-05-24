Type: ConsoleProfile


	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding> GetTemporaryKeybindingsEnumerator()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		this. = constant8
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Collections.Generic.List`1/Enumerator<Engine.Console.GameEngineImplementation.IKeybinding> GetLocalAndInheritedKeybindingEnumerator()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		this. = constant8
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.String get_ProfileName()
		System.String _ProfileName = this._ProfileName
		return _ProfileName



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias> get_Aliases()
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAndInheritedAliasCollection = this._LocalAndInheritedAliasCollection
		return _LocalAndInheritedAliasCollection



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	Engine.Console.KeybindingEnumerator get_Keybindings()
		ulong local1 = 0
		this. = local1
		this. = local1
		this._ProfileToExtend = local1
		this._ProfileName = local1
		this._ProfileFolder = local1

		this..ctor()
		return this



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Collections.Generic.IEnumerable`1<Engine.Console.ConsoleAlias> get_LocalAliases()
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases = this._LocalAliases
		return _LocalAliases



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Collections.Generic.IEnumerable`1<Engine.Console.GameEngineImplementation.IKeybinding> get_LocalKeybindings()
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings = this._LocalKeybindings
		return _LocalKeybindings



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void add_ActiveAliasesUpdated(System.Action value)
		System.Action activeAliasesUpdated = this.ActiveAliasesUpdated

		System.Delegate delegate = System.Delegate.Combine(activeAliasesUpdated, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1840B3213
            endif
		endif
        

		if (delegate == activeAliasesUpdated)
		    return

		    INSN_1840B3213:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void remove_ActiveAliasesUpdated(System.Action value)
		System.Action activeAliasesUpdated = this.ActiveAliasesUpdated

		System.Delegate delegate = System.Delegate.Remove(activeAliasesUpdated, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1840B3443
            endif
		endif
        

		if (delegate == activeAliasesUpdated)
		    return

		    INSN_1840B3443:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	Engine.Console.ConsoleProfile get_ExtendedProfile()
		Engine.Console.ConsoleProfile _ProfileToExtend = this._ProfileToExtend
		return _ProfileToExtend



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void .ctor(System.String profileName, System.String profileFolder)
		. = 18446744073709551614
		ulong local3 = 0
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> list = new System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		list..ctor()
		this._TemporaryKeybindings = list
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> list2 = new System.Collections.Generic.List`1<Engine.Console.ConsoleAlias>()

		list2..ctor()
		this._LocalAliases = list2
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> list3 = new System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		list3..ctor()
		this._LocalKeybindings = list3
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> list4 = new System.Collections.Generic.List`1<Engine.Console.ConsoleAlias>()

		list4..ctor()
		this._LocalAndInheritedAliasCollection = list4
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> list5 = new System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		list5..ctor()
		this._LocalAndInheritedKeybindingCollection = list5

		base..ctor()
		this._ProfileFolder = profileFolder
		this._ProfileName = profileName
		System.String _ProfileFolder = this._ProfileFolder
		System.String _ProfileName = this._ProfileName

		System.String string = System.String.Concat(_ProfileName, ".prof") //(String str0, String str1)

		System.String string2 = System.IO.Path.Combine(_ProfileFolder, string) //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string2) //(String path)

		if (boolean == False)

		    System.IO.StreamWriter streamWriter = System.IO.File.CreateText(string2) //(String path)

		    streamWriter.Close()
		    System.StringComparer _ordinalIgnoreCase = System.StringComparer._ordinalIgnoreCase

		    System.Boolean boolean2 = _ordinalIgnoreCase.Equals(profileName, "CommonProfileBase") //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1840B30F8
            endif

		    this.SetProfileToExtend("CommonProfileBase") //(String otherProfileName)
		else
		    System.IO.StreamReader streamReader = new System.IO.StreamReader()

		    streamReader..ctor(string2) //(String path)

		    System.Boolean endOfStream = streamReader.EndOfStream

		    if (endOfStream != False)
                goto INSN_1840B30EA
            endif

		    System.String string3 = streamReader.ReadLine()

		    [instruction error - managed method being called is null]

		    if (string3 == 0)
		    endwhile
            
		    goto INSN_1840B3174
            

		    [instruction error - managed method being called is null]

		    if (string3 != 0)
                goto INSN_1840B30E3
            endif

		    if (local3 == 0)
                goto INSN_1840B30D0
            endif

		    if (local3 == 1)
                goto INSN_1840B302B
            endif

		    if (local3 == 2)
		        System.Int32 constant76 = 30

		        System.Int32 int32 = string3.IndexOf({'constant76' (constant value of type System.Char)}) //(Char value)

		        if (int32 != -1)
		            ulong local33 = 0

		            System.String string4 = string3.Substring(local33, int32) //(Int32 startIndex, Int32 length)
		            System.Int32 local35 = int32 + 1

		            System.String string5 = string3.Substring(local35) //(Int32 startIndex)
		            System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases = this._LocalAliases
		            Engine.Console.ConsoleAlias consoleAlias = new Engine.Console.ConsoleAlias()

		            consoleAlias..ctor(string4, string5) //(String alias, String fullCommandString)

		            _LocalAliases.Add(consoleAlias) //(T item)

		            INSN_1840B302B:

		            System.Int32 int322 = _LocalAliases.IndexOf({'32' (constant value of type System.Char)}) //(Char value)

		            if (int322 != -1)
		                ulong local44 = 0

		                System.String string6 = _LocalAliases.Substring(local44, int322) //(Int32 startIndex, Int32 length)
		                System.Int32 local46 = int322 + 1

		                System.String string7 = _LocalAliases.Substring(local46) //(Int32 startIndex)

		                Engine.Console.GameEngineImplementation.IKeybinding iKeybinding = string7.TryCreateKeybinding(string6, string7) //(String keybindingString, String scriptToRun)

		                if (iKeybinding != 0)

		                    this.RegisterKeybinding(iKeybinding) //(IKeybinding binding)

		                    INSN_1840B30D0:

		                    this.LoadExtendedProfile(string7) //(String otherProfileName)

		                    INSN_1840B30E3:
		                    local3 += 1

		                    INSN_1840B30EA:
		                      = iKeybinding.
		                endif
                        

		                string7.Clear()

		                .UpdateKeybindingList()

		                .UpdateAliasList()
		                return
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()

		                INSN_1840B3174:
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void Save()
		ulong local2 = 0
		ulong local3 = 0
		System.String _ProfileFolder = this._ProfileFolder

		System.Boolean boolean = System.IO.Directory.Exists(_ProfileFolder) //(String path)

		if (boolean == False)
		    System.String _ProfileFolder2 = this._ProfileFolder

		    System.IO.DirectoryInfo directoryInfo = System.IO.Directory.CreateDirectory(_ProfileFolder2) //(String path)
		endif
        
		System.String _ProfileFolder3 = this._ProfileFolder
		System.String _ProfileName = this._ProfileName

		System.String string = System.String.Concat(_ProfileName, ".prof") //(String str0, String str1)

		System.String string2 = System.IO.Path.Combine(_ProfileFolder3, string) //(String path1, String path2)
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()
		ulong local18 = 0

		streamWriter..ctor(string2, local18) //(String path, Boolean append)
		Engine.Console.ConsoleProfile _ProfileToExtend = this._ProfileToExtend

		if (_ProfileToExtend == 0)
            goto INSN_1840B117A
        endif
		System.String _ProfileName2 = _ProfileToExtend._ProfileName

		streamWriter.WriteLine(_ProfileName2) //(String value)

		INSN_1840B117A:

		streamWriter.WriteLine("#") //(String value)
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings = this._LocalKeybindings

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1840B1310
        endif

		if (local3 >= local25)
            goto INSN_1840B123B
        endif
		local3 += local3
		local3 += 1

		INSN_1840B123B:
		  = local3.

		if (local3 >= local27)
            goto INSN_1840B1297
        endif
		local3 += local3
		local3 += 1

		INSN_1840B1297:
		  = local3.

		System.String string3 = System.String.Concat(local3, " ", local3) //(String str0, String str1, String str2)

		streamWriter.WriteLine(string3) //(String value)
		string3 += string3
		//UNKNOWN CLASS OFFSET READ HERE
		string3 += constant45
		string3 += string3
		//UNKNOWN CLASS OFFSET READ HERE
		string3 += constant45

		INSN_1840B1310:
		local3 += 1

		.Dispose()

		if (constant51 != 0)
            goto INSN_1840B149F
        endif

		if (local3 == 0)
            goto INSN_1840B1372
        endif
		System.Int32 -1 = 4294967295

		INSN_1840B1372:

		streamWriter.WriteLine("#") //(String value)

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_1840B1423
        endif
		  = local2.
		  = local2.

		System.String string4 = System.String.Concat()

		streamWriter.WriteLine(string4) //(String value)

		INSN_1840B1423:

		.Dispose()

		if (constant73 != 0)
            goto INSN_1840B14B0
        endif

		streamWriter.Flush()

		streamWriter.Close()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1840B149F:
		throw new System.NullReferenceException()

		INSN_1840B14B0:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void SetProfileToExtend(System.String otherProfileName)
		System.StringComparer _ordinalIgnoreCase = System.StringComparer._ordinalIgnoreCase
		System.String _ProfileName = this._ProfileName

		System.Boolean boolean = _ordinalIgnoreCase.Equals(_ProfileName, otherProfileName) //(Object x, Object y)

		if (boolean == False)

		    this.LoadExtendedProfile(otherProfileName) //(String otherProfileName)

		    this.Save()
		    return
		endif
        
		System.String _ProfileName2 = this._ProfileName

		System.String string = System.String.Concat("^rERROR>^0 Tried to extend Console Profile '", _ProfileName2, "' with itself.") //(String str0, String str1, String str2)

		Engine.Console.StunConsole.Write(string) //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void LoadExtendedProfile(System.String otherProfileName)
		System.String _ProfileFolder = this._ProfileFolder

		System.String string = System.String.Concat(otherProfileName, ".prof") //(String str0, String str1)

		System.String string2 = System.IO.Path.Combine(_ProfileFolder, string) //(String path1, String path2)

		System.Boolean boolean = System.IO.File.Exists(string2) //(String path)

		if (boolean != False)
		    System.String _ProfileFolder2 = this._ProfileFolder
		    Engine.Console.ConsoleProfile consoleProfile = new Engine.Console.ConsoleProfile()

		    consoleProfile..ctor(otherProfileName, _ProfileFolder2) //(String profileName, String profileFolder)
		    this._ProfileToExtend = consoleProfile

		    this.UpdateKeybindingList()

		    this.UpdateAliasList()
		    return
		endif
        
		System.String[] local15 = new System.String[5]

		if ("^rERROR>^0 Console Profile '" == 0)
            goto INSN_1840B0741
        endif

		if ("^rERROR>^0 Console Profile '" == 0)
            goto INSN_1840B0892
        endif

		INSN_1840B0741:
		local15[0] = "^rERROR>^0 Console Profile '"
		System.String _ProfileName = this._ProfileName

		if (_ProfileName == 0)
            goto INSN_1840B077B
        endif

		if ("^rERROR>^0 Console Profile '" == 0)
            goto INSN_1840B08B2
        endif

		INSN_1840B077B:
		local15[1] = _ProfileName

		if ("' requested to extend '" == 0)
            goto INSN_1840B07BF
        endif

		if ("' requested to extend '" == 0)
            goto INSN_1840B08D2
        endif

		INSN_1840B07BF:
		local15[2] = "' requested to extend '"

		if (otherProfileName == 0)
            goto INSN_1840B07F5
        endif

		if ("' requested to extend '" == 0)
            goto INSN_1840B08F2
        endif

		INSN_1840B07F5:
		local15[3] = otherProfileName

		if ("' which does not exist." == 0)
            goto INSN_1840B0839
        endif

		if ("' which does not exist." == 0)
            goto INSN_1840B0912
        endif

		INSN_1840B0839:
		local15[4] = "' which does not exist."

		System.String string3 = System.String.Concat(local15) //(String[] values)

		Engine.Console.StunConsole.Write(string3) //(String message)
		throw new System.NullReferenceException()

		INSN_1840B0892:

		INSN_1840B08B2:

		INSN_1840B08D2:

		INSN_1840B08F2:

		INSN_1840B0912:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void UpdateAliasList()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAndInheritedAliasCollection = this._LocalAndInheritedAliasCollection

		_LocalAndInheritedAliasCollection.Clear()
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAndInheritedAliasCollection2 = this._LocalAndInheritedAliasCollection
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases = this._LocalAliases

		_LocalAndInheritedAliasCollection2.AddRange(_LocalAliases) //(IEnumerable`1 collection)
		Engine.Console.ConsoleProfile _ProfileToExtend = this._ProfileToExtend

		if (_ProfileToExtend != 0)
		    System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAndInheritedAliasCollection3 = _ProfileToExtend._LocalAndInheritedAliasCollection

		    if (local2 == 0)
                goto INSN_1840B27BE
            endif
		    ulong local12 = 0
		    System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases2 = this._LocalAliases

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = local2.

		        System.String string = .ToLowerInvariant()
		          = local2.

		        System.String string2 = .ToLowerInvariant()

		        System.Boolean boolean2 = System.String.Equals(string, string2) //(String a, String b)

		        if (boolean2 != False)
		            local3 += 1
		        else
		            local3 += 1
		        endif
                

		        .Dispose()

		        if (local3 != 0)
                    goto INSN_1840B283A
                endif

		        if (local3 == 0)
                    goto INSN_1840B2794
                endif
		        System.Int32 -1 = 4294967295

		        INSN_1840B2794:

		        if (local12 == 0)
		        endwhile
                
		        goto INSN_1840B284E
                

		        .Add(local2) //(T item)

		        INSN_1840B27BE:

		        if (local2 == 0)
                    goto INSN_1840B27F6
                endif

		        INSN_1840B27F6:

		        if (local3 != 0)
                    goto INSN_1840B2854
                endif
		    endif
            
		    System.Action activeAliasesUpdated = this.ActiveAliasesUpdated

		    if (activeAliasesUpdated == 0)
                goto INSN_1840B280B
            endif

		    activeAliasesUpdated.Invoke()

		    INSN_1840B280B:
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1840B283A:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1840B284E:
		    throw new System.NullReferenceException()

		    INSN_1840B2854:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	Engine.Console.ConsoleAlias TryCreateAlias(System.String alias, System.String command)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField
		System.Collections.Generic.SortedDictionary`2<System.String,Engine.Console.ConsoleCommand> fullCommands = Commands.FullCommands

		System.String string = alias.ToLowerInvariant()

		System.Boolean boolean = fullCommands.ContainsKey(string) //(TKey key)

		if (boolean == False)
		    Engine.Console.ConsoleAlias consoleAlias = new Engine.Console.ConsoleAlias()

		    consoleAlias..ctor()
		    consoleAlias.Alias = alias
		    consoleAlias.FullCommandString = command
		    System.String fullCommandString = consoleAlias.FullCommandString

		    System.String[] stringArray = Engine.Console.ConsoleAlias.SplitCommandString(fullCommandString) //(String fullCommandString)
		    consoleAlias.Commands = stringArray
		    System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases = this._LocalAliases

		    _LocalAliases.Add(consoleAlias) //(T item)

		    this.UpdateAliasList()

		    this.Save()
		    return consoleAlias
		endif
        

		System.String string2 = System.String.Concat("^rERROR>^0 Requested alias to create '", alias, "' already exists as a command.") //(String str0, String str1, String str2)

		Engine.Console.StunConsole.Write(string2) //(String message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void TryRemoveAlias(System.String aliasString)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.String string = aliasString.ToLowerInvariant()
		System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases = this._LocalAliases

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    System.String string2 = .ToLowerInvariant()

		    System.Boolean boolean2 = System.String.Equals(string, string2) //(String a, String b)

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<Engine.Console.ConsoleAlias> _LocalAliases2 = this._LocalAliases

		        System.Boolean boolean3 = _LocalAliases2.Remove(local2) //(T item)

		        this.UpdateAliasList()

		        this.Save()
		        System.String[] local18 = new System.String[5]
		        local18[0] = "Removed Alias: '"
		          = local2.
		        local18[1] = string
		        local18[2] = "' => '"
		          = local2.
		        local18[3] = local2
		        local18[4] = "'."

		        System.String string3 = System.String.Concat(local18) //(String[] values)

		        Engine.Console.StunConsole.Write(string3) //(String message)
		        local3 += 1
		    else
		        local3 += 1
		    endif
            

		    .Dispose()

		    if (constant54 != 0)
                goto INSN_1840B2252
            endif

		    if (local3 == 0)
                goto INSN_1840B218C
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 179)
                goto INSN_1840B21D0
            endif

		    INSN_1840B218C:

		    System.String string4 = System.String.Concat()

		    Engine.Console.StunConsole.Write(string4) //(String message)

		    INSN_1840B21D0:
		    return
		    throw new System.NullReferenceException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.IndexOutOfRangeException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1840B2252:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void UpdateKeybindingList()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalAndInheritedKeybindingCollection = this._LocalAndInheritedKeybindingCollection

		_LocalAndInheritedKeybindingCollection.Clear()
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalAndInheritedKeybindingCollection2 = this._LocalAndInheritedKeybindingCollection
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings = this._LocalKeybindings

		_LocalAndInheritedKeybindingCollection2.AddRange(_LocalKeybindings) //(IEnumerable`1 collection)
		Engine.Console.ConsoleProfile _ProfileToExtend = this._ProfileToExtend

		if (_ProfileToExtend != 0)
		    ulong local8 = 0

		    ..ctor(_ProfileToExtend) //(ConsoleProfile profile)

		    [instruction error - managed method being called is null]
		      = local8.

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        [instruction error - managed method being called is null]
		        ulong local15 = 0
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings2 = this._LocalKeybindings

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean2 = .MoveNext()

		        if (boolean2 != False)

		            if (boolean2 != False)
		                local3 += 1
		            else
		                local3 += 1
		            endif
                    

		            .Dispose()

		            if (constant36 != 0)
                        goto INSN_1840B2BC0
                    endif

		            if (local3 == 0)
                        goto INSN_1840B2B5F
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_1840B2B5F:

		            if (local15 == 0)

		                .Add(boolean) //(T item)
		            endif
                    

		            .Dispose()

		            if (constant46 != 0)
                        goto INSN_1840B2BD5
                    endif
		        endif
                
		        return
		        throw new System.NullReferenceException()

		        INSN_1840B2BC0:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1840B2BD5:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	Engine.Console.GameEngineImplementation.IKeybinding TryCreateKeybinding(System.String keybindingString, System.String scriptToRun, System.Boolean temporary, System.Boolean overrideExisting)
		Engine.Console.ConsoleProfile/<>c__DisplayClass33_0 enumeratorInstance = new Engine.Console.ConsoleProfile/<>c__DisplayClass33_0()

		enumeratorInstance..ctor()
		Engine.Console.PublicInterface.ConsoleUIHandler UI = Engine.Console.StunConsole.<UI>k__BackingField

		Engine.Console.GameEngineImplementation.IKeybinding iKeybinding = UI.TryCreateKeybinding(keybindingString, scriptToRun) //(String keybindingString, String scriptToRun)
		enumeratorInstance.newBinding = iKeybinding

		if (temporary == False)

		    if ( == temporary)

		        System.Boolean boolean = this.TryGetKeybinding()

		        if (boolean == False)
                    goto INSN_1840B1A83
                endif

		        System.String string = System.String.Concat("^rERROR>^0 A keybinding with key combination ", keybindingString, " already exists.") //(String str0, String str1, String str2)
		    else

		        System.Boolean boolean2 = this.TryUnregisterKeybinding()

		        INSN_1840B1A83:

		        this.RegisterKeybinding()

		        this.Save()

		        this.UpdateKeybindingList()
		    else
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _TemporaryKeybindings = this._TemporaryKeybindings
		        System.Predicate`1<Engine.Console.GameEngineImplementation.IKeybinding> predicate = new System.Predicate`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		        predicate..ctor(enumeratorInstance, {'<TryCreateKeybinding>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		        System.Int32 int32 = _TemporaryKeybindings.RemoveAll(predicate) //(Predicate`1 match)

		        if (int32 != 0)

		            Engine.Console.StunConsole.Write("Unbound an existing temporary binding bound to the same key combination.") //(String message)
		        endif
                
		        System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _TemporaryKeybindings2 = this._TemporaryKeybindings

		        _TemporaryKeybindings2.Add()
		        System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> action = new System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		        action..ctor(this, {'binding_OnExecuteKeybinding' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		    endif
            
		    return action

		    System.String string2 = System.String.Concat()
		endif
        

		Engine.Console.StunConsole.Write(string2) //(String message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void RegisterKeybinding(Engine.Console.GameEngineImplementation.IKeybinding binding)
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings = this._LocalKeybindings

		_LocalKeybindings.Add(binding) //(T item)
		System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> action = new System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		action..ctor(this, {'binding_OnExecuteKeybinding' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Boolean TryUnregisterKeybinding(System.String keybindingString, Engine.Console.GameEngineImplementation.IKeybinding& binding)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetKeybinding(keybindingString, local4, binding) //(String keybindingString, Boolean includeParentKeybinds, IKeybinding& keybinding)

		if (boolean == False)
		    return boolean
		endif
        
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings = this._LocalKeybindings

		System.Boolean boolean2 = _LocalKeybindings.Remove()
		System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> action = new System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		action..ctor(this, {'binding_OnExecuteKeybinding' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		return True
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void binding_OnExecuteKeybinding(Engine.Console.GameEngineImplementation.IKeybinding obj)

		System.String string = System.String.Concat("Keybind Pressed: ", "Keybind Pressed: ", ", Running Script: ", "Keybind Pressed: ") //(String str0, String str1, String str2, String str3)

		Engine.Console.StunConsole.Write(string) //(String message)
		Engine.Console.PublicInterface.ConsoleCommandHandler Commands = Engine.Console.StunConsole.<Commands>k__BackingField

		Commands.TryCommand()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void ClearTemporaryKeybindings()
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _TemporaryKeybindings = this._TemporaryKeybindings

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding> action = new System.Action`1<Engine.Console.GameEngineImplementation.IKeybinding>()

		    action..ctor(this, {'binding_OnExecuteKeybinding' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    if (local3 < local9)
		        local3 += local3
		        local3 += 1
		    endif
            
		      = action.
		    action += action
		    action += constant24
		endif
        

		.Dispose()

		if (local11 != 0)
            goto INSN_1840B04AA
        endif

		.Clear()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1840B04AA:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void TryRemoveKeybinding(System.String keybindingString)

		System.Boolean boolean = this.TryUnregisterKeybinding()

		if (boolean == False)

		    System.String string = System.String.Concat("The keybinding ", keybindingString, " could not be found. Please verify and try again.") //(String str0, String str1, String str2)
		else

		    this.UpdateKeybindingList()

		    this.Save()

		    System.String string2 = System.String.Concat()
		endif
        

		Engine.Console.StunConsole.Write(string2) //(String message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void PrintProfileInfo()
		System.String _ProfileName = this._ProfileName

		System.String string = System.String.Concat("^yProfile Name: ^0", _ProfileName) //(String str0, String str1)

		Engine.Console.StunConsole.Write(string) //(String message)

		this.PrintProfileContentsInfo()
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Void PrintProfileContentsInfo()
		ulong local2 = 0
		ulong local3 = 0

		Engine.Console.StunConsole.Write("") //(String message)
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings = this._LocalKeybindings

		System.Int32 int32 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.IKeybinding>(_LocalKeybindings) //(IEnumerable`1 source)

		System.String string = .ToString()

		System.String string2 = System.String.Concat("^yKEYBINDINGS^0 (", string, " entries)") //(String str0, String str1, String str2)

		Engine.Console.StunConsole.Write(string2) //(String message)
		System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings2 = this._LocalKeybindings

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.String string3 = System.String.Concat()

		    Engine.Console.StunConsole.Write(string3) //(String message)
		endif
        
		local2 += 1

		.Dispose()

		if (constant48 != 0)
            goto INSN_1840B0E25
        endif

		if (local2 == 0)
            goto INSN_1840B0C09
        endif
		System.Int32 -1 = 4294967295

		INSN_1840B0C09:

		System.Int32 int322 = System.Linq.Enumerable.Count<Engine.Console.GameEngineImplementation.IKeybinding>()

		if (int322 <= 0)
            goto INSN_1840B0C49
        endif

		Engine.Console.StunConsole.Write("") //(String message)

		INSN_1840B0C49:

		System.Int32 int323 = System.Linq.Enumerable.Count<Engine.Console.ConsoleAlias>()

		System.String string4 = .ToString()

		System.String string5 = System.String.Concat("^yALIASES^0 (", string4, " entries)") //(String str0, String str1, String str2)
		ulong local28 = 0

		Engine.Console.StunConsole.Write(string5) //(String message)

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 == False)
            goto INSN_1840B0D4B
        endif
		  = local3.
		  = local3.

		System.String string6 = System.String.Concat()

		Engine.Console.StunConsole.Write(string6) //(String message)

		INSN_1840B0D4B:

		.Dispose()

		if (constant87 != 0)
            goto INSN_1840B0E36
        endif
		ulong local36 = 0

		Engine.Console.StunConsole.Write("") //(String message)

		if (local36 == 0)
            goto INSN_1840B0E05
        endif
		  = local36.

		System.String string7 = System.String.Concat("^yExtends Profile:^0 ", local36) //(String str0, String str1)

		Engine.Console.StunConsole.Write(string7) //(String message)

		string7.PrintProfileContentsInfo()

		INSN_1840B0E05:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1840B0E25:
		throw new System.NullReferenceException()

		INSN_1840B0E36:



	Generated Pseudocode:

	Declaring Type: Engine.Console.ConsoleProfile
	System.Boolean TryGetKeybinding(System.String keybindingString, System.Boolean includeParentKeybinds, Engine.Console.GameEngineImplementation.IKeybinding& keybinding)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		System.String string = keybindingString.ToLowerInvariant()

		if (includeParentKeybinds != False)
		else
		    System.Collections.Generic.List`1<Engine.Console.GameEngineImplementation.IKeybinding> _LocalKeybindings = this._LocalKeybindings
		endif
        

		if (string == 0)
            goto INSN_1840B1D78
        endif

		System.String string2 = string.ToLowerInvariant()

		[instruction error - managed method being called is null]

		if (string2 != 0)
		endwhile
        
		goto INSN_1840B1E1D
        
		keybinding. = string
		local5 += 1

		INSN_1840B1D78:
		local5 += 1

		if (string == 0)
            goto INSN_1840B1DC7
        endif

		INSN_1840B1DC7:

		if (string != 0)
            goto INSN_1840B1E23
        endif

		if (local5 == 0)
            goto INSN_1840B1DFB
        endif
		System.Int32 -1 = 4294967295

		if ( != 90)
            goto INSN_1840B1DFB
        endif
		return local16

		INSN_1840B1DFB:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1840B1E1D:
		throw new System.NullReferenceException()

		INSN_1840B1E23:


