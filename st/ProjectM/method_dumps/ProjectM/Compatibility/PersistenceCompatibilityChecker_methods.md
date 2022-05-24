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
                        goto INSN_184B6FE16
                    endif

		            System.String string2 = current.Invoke()

		            System.String string3 = System.String.Concat(string2, ".", "") //(String str0, String str1, String str2)

		            INSN_184B6FE16:

		            TResult tResult = string2.Invoke()

		            System.String string4 = System.String.Concat()
		        endif
                
		        ulong local21 = 0

		        .Dispose()

		        if (local20 != 0)
                    goto INSN_184B6FEF2
                endif

		        System.String string5 = System.String.Concat()

		        .Add(string5) //(T item)
		        return
		        throw new System.NullReferenceException()

		        INSN_184B6FEF2:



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
            goto INSN_181F249AE
        endif

		if (otherChildren == 0)
            goto INSN_181F24C1E
        endif

		INSN_181F249AE:
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects = this._ActiveObjects
		System.Func`1<System.String> func = new System.Func`1<System.String>()

		func..ctor()

		_ActiveObjects.Push(func) //(T item)
		ulong local6 = 0

		if (children == 0)
            goto INSN_181F24A04
        endif
		System.Int32 length = children.Length

		INSN_181F24A04:

		if (otherChildren == 0)
            goto INSN_181F24A12
        endif
		System.Int32 length2 = otherChildren.Length

		INSN_181F24A12:

		if (local6 != null)
            goto INSN_181F24BDD
        endif

		if (local6 <= 0)
            goto INSN_181F24C09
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
            goto INSN_181F24B28
        endif

		INSN_181F24B28:
		ulong local16 = 0

		if (local16 >= local17)
            goto INSN_181F24B67
        endif
		local16 += local16

		if (local16 == local17)
            goto INSN_181F24BC6
        endif
		local16 += 1

		INSN_181F24B67:
		  = local16.
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects3 = this._ActiveObjects

		System.Func`1<System.String> func3 = _ActiveObjects3.Pop()
		local6 += 1
		endwhile
    
		goto INSN_181F24C3B
    
		 += Pop
		func3 += constant27

		INSN_181F24BC6:
		 += Pop
		func3 += constant34

		INSN_181F24BDD:

		System.String string = System.String.Concat()
		System.Int32 2 = 2

		this.CompatibilityIssue(2, string) //(PersistenceIssueType persistenceIssueType, String issue)

		INSN_181F24C09:
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects4 = this._ActiveObjects

		System.Func`1<System.String> func4 = _ActiveObjects4.Pop()

		INSN_181F24C1E:
		return

		INSN_181F24C3B:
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
            goto INSN_181F26CBF
        endif
		  = local7.

		INSN_181F26CBF:

		if (local7 != 0)
            goto INSN_181F26CCE
        endif

		if (local7 == 0)
            goto INSN_181F278CF
        endif

		INSN_181F26CCE:
		System.Collections.Generic.Stack`1<System.Func`1<System.String>> _ActiveObjects = this._ActiveObjects
		System.Func`1<System.String> func = new System.Func`1<System.String>()

		func..ctor()

		_ActiveObjects.Push(func) //(T item)

		if (constant33 == 0)
            goto INSN_181F2711A
        endif
		  = func.

		.Push()

		.Push()

		func..ctor()
		  = func.

		if ( != 1)
            goto INSN_181F26DA8
        endif

		INSN_181F26DA8:

		if (constant37 != 0)

		    if ( == 1)
		    endif
            

		    if (local7 >= constant37)
                goto INSN_181F26E37
            endif
		    local7 += local7
		    local7 += 1

		    INSN_181F26E37:
		      = local7.

		    ..ctor()
		    System.Int64 local15 = 5
		    System.String[] local16 = new System.String[5]

		    if ("Previous version of " == 0)
                goto INSN_181F26EC6
            endif

		    if ("Previous version of " == 0)
                goto INSN_181F278E5
            endif
		     += constant51
		     += 312
		     += 

		    INSN_181F26EC6:
		    local16[0] = "Previous version of "

		    if (constant44 == 0)
                goto INSN_181F26EFF
            endif

		    if ("Previous version of " == 0)
                goto INSN_181F27904
            endif

		    INSN_181F26EFF:
		    local16[1] = constant44

		    if (" has a new entry '" == 0)
                goto INSN_181F26F43
            endif

		    if (" has a new entry '" == 0)
                goto INSN_181F27922
            endif

		    INSN_181F26F43:
		    local16[2] = " has a new entry '"

		    if (local7 >= local17)
                goto INSN_181F26FA7
            endif
		    local7 += local7
		    local7 += 1

		    INSN_181F26FA7:
		      = local7.

		    if (local7 == 0)
                goto INSN_181F26FF7
            endif

		    if (local7 == 0)
                goto INSN_181F27940
            endif
		     += constant73
		    local7 += 312
		    local7 += constant70

		    INSN_181F26FF7:
		    local16[3] = local7

		    if ("' compared to the new version. We do not support adding new entries of this type between versions." == 0)
                goto INSN_181F2703B
            endif

		    if ("' compared to the new version. We do not support adding new entries of this type between versions." == 0)
                goto INSN_181F2795E
            endif

		    INSN_181F2703B:
		    local16[4] = "' compared to the new version. We do not support adding new entries of this type between versions."

		    System.String string = System.String.Concat(local16) //(String[] values)

		    .CompatibilityIssue()
		endwhile
        
		goto INSN_181F27986
        
		local7 += 1
		ulong local23 = 0

		if (local12 == 0)
            goto INSN_181F270E7
        endif

		INSN_181F270E7:

		if (local7 != 0)
            goto INSN_181F2798C
        endif

		if (local7 == 0)
            goto INSN_181F2711D
        endif
		System.Int32 -1 = 4294967295

		INSN_181F2711A:

		INSN_181F2711D:

		if (constant93 == 0)
            goto INSN_181F27514
        endif

		if (constant97 != 0)

		    if (local23 < constant97)
		        local23 += local23

		        if (constant108 == -1)
                    goto INSN_181F272AA
                endif
		        local23 += 1
		    endif
            
		    System.Int64 local31 = 5
		    System.String[] local32 = new System.String[5]

		    if ("New version of " == 0)
                goto INSN_181F272C8
            endif

		    if ("New version of " == 0)
                goto INSN_181F279A9
            endif

		    INSN_181F272AA:
		     += constant113
		     += 312
		     += IPersistenceCompatibilityData

		    INSN_181F272C8:
		    local32[0] = "New version of "

		    if (constant105 == 0)
                goto INSN_181F2730C
            endif

		    if ("New version of " == 0)
                goto INSN_181F279C7
            endif

		    INSN_181F2730C:
		    local32[1] = constant105

		    if (" has a removed entry '" == 0)
                goto INSN_181F27350
            endif

		    if (" has a removed entry '" == 0)
                goto INSN_181F279E5
            endif

		    INSN_181F27350:
		    local32[2] = " has a removed entry '"

		    if (local23 >= local33)
                goto INSN_181F273B7
            endif
		    local23 += local23
		    local23 += 1

		    INSN_181F273B7:
		      = local23.

		    if (local23 == 0)
                goto INSN_181F27407
            endif

		    if (local23 == 0)
                goto INSN_181F27A03
            endif
		     += constant135
		    local23 += 312
		    local23 += constant70

		    INSN_181F27407:
		    local32[3] = local23

		    if ("' compared to the previous version. We do not support removing entries of this type between versions." == 0)
                goto INSN_181F2744B
            endif

		    if ("' compared to the previous version. We do not support removing entries of this type between versions." == 0)
                goto INSN_181F27A21
            endif

		    INSN_181F2744B:
		    local32[4] = "' compared to the previous version. We do not support removing entries of this type between versions."

		    System.String string2 = System.String.Concat(local32) //(String[] values)

		    .CompatibilityIssue()
		endwhile
        
		goto INSN_181F27A4E
        
		local26 += 1
		ulong local39 = 0

		if (local28 == 0)
            goto INSN_181F274EF
        endif

		INSN_181F274EF:

		if (local26 != 0)
            goto INSN_181F27A54
        endif

		if (local26 == 0)
            goto INSN_181F27514
        endif
		System.Int32 local41 = local26 - 1

		INSN_181F27514:
		  = local41.
		  = local41.

		if ( != 1)
            goto INSN_181F275A0
        endif

		INSN_181F275A0:

		if (local39 < local43)
		    local39 += local39
		    local39 += 1
		endif
        
		  = local41.

		if (local41 == 0)
            goto INSN_181F2786B
        endif
		  = local41.

		if ( != 1)
            goto INSN_181F27635
        endif

		INSN_181F27635:

		if (local39 >= local45)
            goto INSN_181F2766C
        endif
		local39 += local39

		if (local39 == local45)
            goto INSN_181F276FD
        endif
		local39 += 1

		INSN_181F2766C:
		  = local39.
		  = local39.
		  = local39.
		System.Func`1<System.String> func2 = new System.Func`1<System.String>()
		local39 += local39
		func2 += constant162

		INSN_181F276FD:
		local39 += local39
		func2 += IPersistenceCompatibilityData

		if (local39 >= local48)
            goto INSN_181F2774E
        endif
		local39 += local39
		local39 += 1

		INSN_181F2774E:
		ulong local49 = 0
		  = local39.

		func2..ctor(local39, local49) //(Object object, IntPtr method)

		local39.Push(func2) //(T item)
		  = local39.

		if ( != 1)
            goto INSN_181F277A7
        endif

		INSN_181F277A7:

		if (local39 >= local50)
            goto INSN_181F277E7
        endif
		local39 += local39

		if (local39 == local50)
            goto INSN_181F27854
        endif
		local39 += 1

		INSN_181F277E7:
		  = local39.

		System.Func`1<System.String> func3 = local39.Pop()
		endwhile
    
		goto INSN_181F27A81
    
		 += Pop
		func3 += constant172

		INSN_181F27854:
		 += Pop
		func3 += constant178

		INSN_181F2786B:

		if (local41 == 0)
        goto INSN_181F278A5
    endif
		ulong local54 = 0

		INSN_181F278A5:

		if (local41 != 0)
        goto INSN_181F27A87
    endif

		System.Func`1<System.String> func4 = local54.Pop()

		INSN_181F278CF:
		return
		throw new System.NullReferenceException()

		INSN_181F278E5:
		throw new System.IndexOutOfRangeException()

		INSN_181F27904:
		throw new System.IndexOutOfRangeException()

		INSN_181F27922:
		throw new System.IndexOutOfRangeException()

		INSN_181F27940:
		throw new System.IndexOutOfRangeException()

		INSN_181F2795E:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181F27986:
		throw new System.NullReferenceException()

		INSN_181F2798C:

		INSN_181F279A9:
		throw new System.IndexOutOfRangeException()

		INSN_181F279C7:
		throw new System.IndexOutOfRangeException()

		INSN_181F279E5:
		throw new System.IndexOutOfRangeException()

		INSN_181F27A03:
		throw new System.IndexOutOfRangeException()

		INSN_181F27A21:
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181F27A4E:
		throw new System.NullReferenceException()

		INSN_181F27A54:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181F27A87:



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
            goto INSN_181F28BD4
        endif
		  = local7.

		INSN_181F28BD4:

		if (local7 != 0)
            goto INSN_181F28BE3
        endif

		if (local7 == 0)
            goto INSN_181F29031
        endif

		INSN_181F28BE3:
		System.Func`1<System.String> func = new System.Func`1<System.String>()

		func..ctor()

		.Push(func) //(T item)

		if (constant26 == 0)
            goto INSN_181F28E4D
        endif
		  = func.

		previousCollection..ctor()

		if ( != 1)
            goto INSN_181F28C7F
        endif

		INSN_181F28C7F:

		if (func == 0)
            goto INSN_181F28DAB
        endif
		  = func.

		if ( == 1)
		endif
        
		ulong local14 = 0

		if (local14 >= local15)
            goto INSN_181F28D0B
        endif
		local14 += local14

		if (local14 == local15)
            goto INSN_181F28D91
        endif
		local14 += 1

		INSN_181F28D0B:
		  = local14.
		  = local14.

		if ( != 1)
            goto INSN_181F28D4F
        endif

		INSN_181F28D4F:

		System.String string = System.String.Format()

		.CompatibilityIssue()
		endwhile
    
		goto INSN_181F2904A
    
		 += constant26
		string += constant34

		INSN_181F28DAB:
		local7 += 1

		if (func == 0)
        goto INSN_181F28E28
    endif

		INSN_181F28E28:

		if (local7 != 0)
        goto INSN_181F29050
    endif

		if (local7 == 0)
        goto INSN_181F28E4D
    endif
		System.Int32 -1 = 4294967295

		INSN_181F28E4D:

		if (constant51 == 0)
        goto INSN_181F29014
    endif

		if ( != 1)
        goto INSN_181F28E97
    endif

		INSN_181F28E97:

		if (-1 == 0)
        goto INSN_181F28FD5
    endif

		if ( == 1)
		endif
    
		ulong local27 = 0

		if (local27 >= local28)
        goto INSN_181F28F2B
    endif
		local27 += local27

		if (local27 == local28)
        goto INSN_181F28FBB
    endif
		local27 += 1

		INSN_181F28F2B:
		  = local27.
		  = local7.
		  = local7.

		if ( != 1)
        goto INSN_181F28F7E
    endif

		INSN_181F28F7E:

		System.String string2 = System.String.Format()

		.CompatibilityIssue()
		endwhile

		goto INSN_181F29066

		 += constant51
		string2 += constant34

		INSN_181F28FD5:

		if (local25 == 0)
    goto INSN_181F2900F
endif
		ulong local35 = 0

		INSN_181F2900F:

		if (local23 != 0)
    goto INSN_181F2906C
endif

		INSN_181F29014:

		System.Func`1<System.String> func2 = local35.Pop()

		INSN_181F29031:
		return
		throw new System.NullReferenceException()

		INSN_181F2904A:
		throw new System.NullReferenceException()

		INSN_181F29050:

		INSN_181F2906C:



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


