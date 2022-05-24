Type: <GetProfileNameSuggestions>d__34


	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		ulong local3 = 0
		this.<>1__state = <>1__state

		System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId
		this.<>l__initialThreadId = currentManagedThreadId
		return



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    System.String ConsoleDataFolder = Engine.Console.StunConsole.<ConsoleDataFolder>k__BackingField
		    System.IO.DirectoryInfo directoryInfo = new System.IO.DirectoryInfo()

		    directoryInfo..ctor(ConsoleDataFolder) //(String path)
		    ulong local6 = 0

		    System.IO.FileInfo[] files = directoryInfo.GetFiles("*.prof", local6) //(String searchPattern, SearchOption searchOption)
		    this.<>7__wrap1 = files
		    this.<>7__wrap2 = 0
		else

		    if (<>1__state == 1)
		        System.Int32 <>7__wrap2 = this.<>7__wrap2
		        this.<>1__state = 4294967295
		    endif
            
		    System.IO.FileInfo[] <>7__wrap1 = this.<>7__wrap1
		    System.Int32 length = <>7__wrap1.Length

		    if (<>7__wrap2 < length)
		        System.IO.FileInfo fileInfo = <>7__wrap1[<>7__wrap2]

		        System.String name = fileInfo.Name

		        System.String fileNameWithoutExtension = System.IO.Path.GetFileNameWithoutExtension(name) //(String path)
		        this.<>2__current = fileNameWithoutExtension
		        this.<>1__state = 1
		        return True
		    endif
            
		endif
        
		ulong local17 = 0
		return local17
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.String System.Collections.Generic.IEnumerator<System.String>.get_Current()
		System.String <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.Object System.Collections.IEnumerator.get_Current()
		System.String <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.Collections.Generic.IEnumerator`1<System.String> System.Collections.Generic.IEnumerable<System.String>.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		        return this
		    endif
            
		    Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34 enumeratorInstance = new Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34()

		    enumeratorInstance.System.IDisposable.Dispose()
		    ulong local6 = 0
		    enumeratorInstance.<>1__state = 0

		    System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		    enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    return enumeratorInstance



	Generated Pseudocode:

	Declaring Type: Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		        return this
		    endif
            
		    Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34 enumeratorInstance = new Engine.Console.PublicInterface.ConsoleProfileHandler/<GetProfileNameSuggestions>d__34()

		    enumeratorInstance.System.IDisposable.Dispose()
		    ulong local6 = 0
		    enumeratorInstance.<>1__state = 0

		    System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		    enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    return enumeratorInstance


