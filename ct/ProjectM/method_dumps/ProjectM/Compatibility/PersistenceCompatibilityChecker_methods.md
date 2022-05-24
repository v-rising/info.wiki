Type: PersistenceCompatibilityChecker


	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
	ProjectM.Compatibility.PersistenceCompatibilityResult GetResult()
		ProjectM.Compatibility.PersistenceCompatibilityResult _Result = this._Result
		return _Result



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
	System.Void CompatibilityIssue(ProjectM.Compatibility.PersistenceIssueType persistenceIssueType, System.String issue)
		. = 18446744073709551614
		ulong local3 = 0
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects = this._ActiveObjects

		System.Collections.Generic.Stack`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    System.Func`1<System.String> current = .Current

		    if (current != 0)

		        System.String string = current.Invoke()

		        [instruction error - managed method being called is null]

		        if (string == 0)

		            [instruction error - managed method being called is null]

		            if (string != 0)
                        goto INSN_182ACFC56
                    endif

		            System.String string2 = current.Invoke()

		            System.String string3 = System.String.Concat(string2, ".", "") //(String str0, String str1, String str2)

		            INSN_182ACFC56:

		            TResult tResult = string2.Invoke()

		            System.String string4 = System.String.Concat()
		        endif
                
		        ulong local21 = 0

		        .Dispose()

		        if (local20 != 0)
                    goto INSN_182ACFD32
                endif

		        System.String string5 = System.String.Concat()

		        .Add(string5) //(T item)
		        return
		        throw new System.NullReferenceException()

		        INSN_182ACFD32:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
	System.Void CheckCanLoadFromSave(T loaderVersion, T saveVersion)
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects = this._ActiveObjects
		System.Func`1<System.String> func = new System.Func`1<System.String>()

		func..ctor()

		_ActiveObjects.Push(func) //(T item)
		  = func.
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects2 = this._ActiveObjects

		System.Func`1<System.String> func2 = _ActiveObjects2.Pop()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
	System.Void CheckChildArrayCompatibility(System.String arrayName, TEntry[] children, TEntry[] otherChildren)

		if ( == 1)
		endif
        
		  = new ()

		if (children != 0)
            goto INSN_183C4711E
        endif

		if (otherChildren == 0)
            goto INSN_183C4738E
        endif

		INSN_183C4711E:
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects = this._ActiveObjects
		System.Func`1<System.String> func = new System.Func`1<System.String>()

		func..ctor()

		_ActiveObjects.Push(func) //(T item)
		ulong local6 = 0

		if (children == 0)
            goto INSN_183C47174
        endif
		System.Int32 length = children.Length

		INSN_183C47174:

		if (otherChildren == 0)
            goto INSN_183C47182
        endif
		System.Int32 length2 = otherChildren.Length

		INSN_183C47182:

		if (local6 != null)
            goto INSN_183C4734D
        endif

		if (local6 <= 0)
            goto INSN_183C47379
        endif
		TEntry tEntry = children[local6]
		TEntry tEntry2 = otherChildren[local6]
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects2 = this._ActiveObjects
		System.Func`1<System.String> func2 = new System.Func`1<System.String>()
		ulong local13 = 0

		if (local13 < local14)
		    local13 += local13
		    local13 += 1
		endif
        
		  = local13.

		func2..ctor()

		_ActiveObjects2.Push(func2) //(T item)
		  = local13.

		if ( != 1)
            goto INSN_183C47298
        endif

		INSN_183C47298:
		ulong local16 = 0

		if (local16 >= local17)
            goto INSN_183C472D7
        endif
		local16 += local16

		if (local16 == local17)
            goto INSN_183C47336
        endif
		local16 += 1

		INSN_183C472D7:
		  = local16.
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects3 = this._ActiveObjects

		System.Func`1<System.String> func3 = _ActiveObjects3.Pop()
		local6 += 1
		endwhile
    
		goto INSN_183C473AB
    
		 += Pop
		func3 += constant27

		INSN_183C47336:
		 += Pop
		func3 += constant34

		INSN_183C4734D:

		System.String string = System.String.Concat()
		System.Int32 2 = 2

		this.CompatibilityIssue(2, string) //(PersistenceIssueType persistenceIssueType, String issue)

		INSN_183C47379:
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects4 = this._ActiveObjects

		System.Func`1<System.String> func4 = _ActiveObjects4.Pop()

		INSN_183C4738E:
		return

		INSN_183C473AB:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
	System.Void CheckChildDictionaryCompatibility(System.String collectionName, System.Collections.Generic.Dictionary`2<TKey,TEntry> thisCollection, System.Collections.Generic.Dictionary`2<TKey,TEntry> previousCollection, ProjectM.Compatibility.PersistenceIssueType removedEntriesIssueType, ProjectM.Compatibility.PersistenceIssueType addedEntriesIssueType)
		ulong local7 = 0
		  = new ()
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 16 = 16

		if (constant23 != 0)
		      = local7.
		else
		endif
        

		if (constant25 == 0)
            goto INSN_183C4942F
        endif
		  = local7.

		INSN_183C4942F:

		if (local7 != 0)
            goto INSN_183C4943E
        endif

		if (local7 == 0)
            goto INSN_183C4A03F
        endif

		INSN_183C4943E:
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects = this._ActiveObjects
		System.Func`1<System.String> func = new System.Func`1<System.String>()

		func..ctor()

		_ActiveObjects.Push(func) //(T item)

		if (constant33 == 0)
            goto INSN_183C4988A
        endif
		  = func.

		.Push()

		.Push()

		func..ctor()
		  = func.

		if ( != 1)
            goto INSN_183C49518
        endif

		INSN_183C49518:

		if (constant37 != 0)

		    if ( == 1)
		    endif
            

		    if (local7 >= constant37)
                goto INSN_183C495A7
            endif
		    local7 += local7
		    local7 += 1

		    INSN_183C495A7:
		      = local7.

		    ..ctor()
		    System.Int64 local15 = 5
		    System.String[] local16 = new System.String[5]

		    if ("Previous version of " == 0)
                goto INSN_183C49636
            endif

		    if ("Previous version of " == 0)
                goto INSN_183C4A055
            endif
		     += constant51
		     += 312
		     += 

		    INSN_183C49636:
		    local16[0] = "Previous version of "

		    if (constant44 == 0)
                goto INSN_183C4966F
            endif

		    if ("Previous version of " == 0)
                goto INSN_183C4A074
            endif

		    INSN_183C4966F:
		    local16[1] = constant44

		    if (" has a new entry '" == 0)
                goto INSN_183C496B3
            endif

		    if (" has a new entry '" == 0)
                goto INSN_183C4A092
            endif

		    INSN_183C496B3:
		    local16[2] = " has a new entry '"

		    if (local7 >= local17)
                goto INSN_183C49717
            endif
		    local7 += local7
		    local7 += 1

		    INSN_183C49717:
		      = local7.

		    if (local7 == 0)
                goto INSN_183C49767
            endif

		    if (local7 == 0)
                goto INSN_183C4A0B0
            endif
		     += constant73
		    local7 += 312
		    local7 += constant70

		    INSN_183C49767:
		    local16[3] = local7

		    if ("' compared to the new version. We do not support adding new entries of this type between versions." == 0)
                goto INSN_183C497AB
            endif

		    if ("' compared to the new version. We do not support adding new entries of this type between versions." == 0)
                goto INSN_183C4A0CE
            endif

		    INSN_183C497AB:
		    local16[4] = "' compared to the new version. We do not support adding new entries of this type between versions."

		    System.String string = System.String.Concat(local16) //(String[] values)

		    .CompatibilityIssue()
		endwhile
        
		goto INSN_183C4A0F6
        
		local7 += 1
		ulong local23 = 0

		if (local12 == 0)
            goto INSN_183C49857
        endif

		INSN_183C49857:

		if (local7 != 0)
            goto INSN_183C4A0FC
        endif

		if (local7 == 0)
            goto INSN_183C4988D
        endif
		System.Int32 -1 = 4294967295

		INSN_183C4988A:

		INSN_183C4988D:

		if (constant93 == 0)
            goto INSN_183C49C84
        endif

		if (constant97 != 0)

		    if (local23 < constant97)
		        local23 += local23

		        if (constant108 == -1)
                    goto INSN_183C49A1A
                endif
		        local23 += 1
		    endif
            
		    System.Int64 local31 = 5
		    System.String[] local32 = new System.String[5]

		    if ("New version of " == 0)
                goto INSN_183C49A38
            endif

		    if ("New version of " == 0)
                goto INSN_183C4A119
            endif

		    INSN_183C49A1A:
		     += constant113
		     += 312
		     += IPersistenceCompatibilityData

		    INSN_183C49A38:
		    local32[0] = "New version of "

		    if (constant105 == 0)
                goto INSN_183C49A7C
            endif

		    if ("New version of " == 0)
                goto INSN_183C4A137
            endif

		    INSN_183C49A7C:
		    local32[1] = constant105

		    if (" has a removed entry '" == 0)
                goto INSN_183C49AC0
            endif

		    if (" has a removed entry '" == 0)
                goto INSN_183C4A155
            endif

		    INSN_183C49AC0:
		    local32[2] = " has a removed entry '"

		    if (local23 >= local33)
                goto INSN_183C49B27
            endif
		    local23 += local23
		    local23 += 1

		    INSN_183C49B27:
		      = local23.

		    if (local23 == 0)
                goto INSN_183C49B77
            endif

		    if (local23 == 0)
                goto INSN_183C4A173
            endif
		     += constant135
		    local23 += 312
		    local23 += constant70

		    INSN_183C49B77:
		    local32[3] = local23

		    if ("' compared to the previous version. We do not support removing entries of this type between versions." == 0)
                goto INSN_183C49BBB
            endif

		    if ("' compared to the previous version. We do not support removing entries of this type between versions." == 0)
                goto INSN_183C4A191
            endif

		    INSN_183C49BBB:
		    local32[4] = "' compared to the previous version. We do not support removing entries of this type between versions."

		    System.String string2 = System.String.Concat(local32) //(String[] values)

		    .CompatibilityIssue()
		endwhile
        
		goto INSN_183C4A1BE
        
		local26 += 1
		ulong local39 = 0

		if (local28 == 0)
            goto INSN_183C49C5F
        endif

		INSN_183C49C5F:

		if (local26 != 0)
            goto INSN_183C4A1C4
        endif

		if (local26 == 0)
            goto INSN_183C49C84
        endif
		System.Int32 local41 = local26 - 1

		INSN_183C49C84:
		  = local41.
		  = local41.

		if ( != 1)
            goto INSN_183C49D10
        endif

		INSN_183C49D10:

		if (local39 < local43)
		    local39 += local39
		    local39 += 1
		endif
        
		  = local41.

		if (local41 == 0)
            goto INSN_183C49FDB
        endif
		  = local41.

		if ( != 1)
            goto INSN_183C49DA5
        endif

		INSN_183C49DA5:

		if (local39 >= local45)
            goto INSN_183C49DDC
        endif
		local39 += local39

		if (local39 == local45)
            goto INSN_183C49E6D
        endif
		local39 += 1

		INSN_183C49DDC:
		  = local39.
		  = local39.
		  = local39.
		System.Func`1<System.String> func2 = new System.Func`1<System.String>()
		local39 += local39
		func2 += constant162

		INSN_183C49E6D:
		local39 += local39
		func2 += IPersistenceCompatibilityData

		if (local39 >= local48)
            goto INSN_183C49EBE
        endif
		local39 += local39
		local39 += 1

		INSN_183C49EBE:
		ulong local49 = 0
		  = local39.

		func2..ctor(local39, local49) //(Object object, IntPtr method)

		local39.Push(func2) //(T item)
		  = local39.

		if ( != 1)
            goto INSN_183C49F17
        endif

		INSN_183C49F17:

		if (local39 >= local50)
            goto INSN_183C49F57
        endif
		local39 += local39

		if (local39 == local50)
            goto INSN_183C49FC4
        endif
		local39 += 1

		INSN_183C49F57:
		  = local39.

		System.Func`1<System.String> func3 = local39.Pop()
		endwhile
    
		goto INSN_183C4A1F1
    
		 += Pop
		func3 += constant172

		INSN_183C49FC4:
		 += Pop
		func3 += constant178

		INSN_183C49FDB:

		if (local41 == 0)
        goto INSN_183C4A015
    endif
		ulong local54 = 0

		INSN_183C4A015:

		if (local41 != 0)
        goto INSN_183C4A1F7
    endif

		System.Func`1<System.String> func4 = local54.Pop()

		INSN_183C4A03F:
		return
		throw new System.NullReferenceException()

		INSN_183C4A055:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A074:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A092:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A0B0:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A0CE:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183C4A0F6:
		throw new System.NullReferenceException()

		INSN_183C4A0FC:

		INSN_183C4A119:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A137:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A155:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A173:
		throw new System.IndexOutOfRangeException()

		INSN_183C4A191:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183C4A1BE:
		throw new System.NullReferenceException()

		INSN_183C4A1C4:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183C4A1F7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
	System.Void CheckHashSetCompatibility(System.String collectionName, System.Collections.Generic.HashSet`1<TValue> thisCollection, System.Collections.Generic.HashSet`1<TValue> previousCollection, ProjectM.Compatibility.PersistenceIssueType removedEntriesIssueType, ProjectM.Compatibility.PersistenceIssueType addedEntriesIssueType)
		ulong local7 = 0
		  = new ()
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int32 16 = 16

		if (thisCollection != 0)
		      = local7.
		else
		endif
        

		if (previousCollection == 0)
            goto INSN_183C4B344
        endif
		  = local7.

		INSN_183C4B344:

		if (local7 != 0)
            goto INSN_183C4B353
        endif

		if (local7 == 0)
            goto INSN_183C4B7A1
        endif

		INSN_183C4B353:
		System.Func`1<System.String> func = new System.Func`1<System.String>()

		func..ctor()

		.Push(func) //(T item)

		if (constant26 == 0)
            goto INSN_183C4B5BD
        endif
		  = func.

		previousCollection..ctor()

		if ( != 1)
            goto INSN_183C4B3EF
        endif

		INSN_183C4B3EF:

		if (func == 0)
            goto INSN_183C4B51B
        endif
		  = func.

		if ( == 1)
		endif
        
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_183C4B47B
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_183C4B501
        endif
		local14 += 1

		INSN_183C4B47B:
		  = local14.
		  = local14.

		if ( != 1)
            goto INSN_183C4B4BF
        endif

		INSN_183C4B4BF:

		System.String string = System.String.Format()

		.CompatibilityIssue()
		endwhile
    
		goto INSN_183C4B7BA
    
		 += constant26
		string += constant34

		INSN_183C4B51B:
		local7 += 1

		if (func == 0)
        goto INSN_183C4B598
    endif

		INSN_183C4B598:

		if (local7 != 0)
        goto INSN_183C4B7C0
    endif

		if (local7 == 0)
        goto INSN_183C4B5BD
    endif
		System.Int32 -1 = 4294967295

		INSN_183C4B5BD:

		if (constant51 == 0)
        goto INSN_183C4B784
    endif

		if ( != 1)
        goto INSN_183C4B607
    endif

		INSN_183C4B607:

		if (-1 == 0)
        goto INSN_183C4B745
    endif

		if ( == 1)
		endif
    
		ulong local27 = 0

		if (local27 >= local28)
        goto INSN_183C4B69B
    endif
		local27 += local27

		if (local27 == local28)
        goto INSN_183C4B72B
    endif
		local27 += 1

		INSN_183C4B69B:
		  = local27.
		  = local7.
		  = local7.

		if ( != 1)
        goto INSN_183C4B6EE
    endif

		INSN_183C4B6EE:

		System.String string2 = System.String.Format()

		.CompatibilityIssue()
		endwhile

		goto INSN_183C4B7D6

		 += constant51
		string2 += constant34

		INSN_183C4B745:

		if (local25 == 0)
    goto INSN_183C4B77F
endif
		ulong local35 = 0

		INSN_183C4B77F:

		if (local23 != 0)
    goto INSN_183C4B7DC
endif

		INSN_183C4B784:

		System.Func`1<System.String> func2 = local35.Pop()

		INSN_183C4B7A1:
		return
		throw new System.NullReferenceException()

		INSN_183C4B7BA:
		throw new System.NullReferenceException()

		INSN_183C4B7C0:

		INSN_183C4B7DC:



	Generated Pseudocode:

	Declaring Type: ProjectM.Compatibility.PersistenceCompatibilityChecker
	System.Void .ctor()
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> stack = new System.Collections.Generic.Stack`1<System.Func`1<System.String>>()

		stack..ctor()
		this._ActiveObjects = stack
		ProjectM.Compatibility.PersistenceCompatibilityResult persistenceCompatibilityResult = new ProjectM.Compatibility.PersistenceCompatibilityResult()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		persistenceCompatibilityResult.Issues = list

		persistenceCompatibilityResult..ctor()
		this._Result = persistenceCompatibilityResult

		base..ctor()
		return


