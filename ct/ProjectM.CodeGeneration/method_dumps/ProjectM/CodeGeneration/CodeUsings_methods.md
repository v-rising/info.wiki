Type: CodeUsings


	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeUsings
	System.Void .ctor(ProjectM.CodeGeneration.CodeDetect baseUsings, ProjectM.CodeGeneration.CodeInject additionalUsings)

		base..ctor()
		this._Inject = additionalUsings
		ProjectM.CodeGeneration.CodeInject _Inject = this._Inject
		ProjectM.CodeGeneration.Indent indent = _Inject.Indent
		ProjectM.CodeGeneration.CodeSegment codeSegment = new ProjectM.CodeGeneration.CodeSegment()

		codeSegment..ctor(indent) //(Indent indent)
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = _Inject._Rows

		_Rows.Add(codeSegment) //(T item)
		this._InjectSegment = codeSegment
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor()
		this._InjectedUsings = hashSet
		ulong local10 = 0

		if (baseUsings != 0)
		    System.String contents = baseUsings.Contents
		    System.Char[] local12 = new System.Char[hashSet]
		    local12[0] = 10

		    System.String[] stringArray = contents.Split(local12) //(Char[] separator)
		    System.Int32 length = stringArray.Length

		    if (local10 < length)
		        System.String string = stringArray[local10]
		        System.Char[] local17 = new System.Char[1]
		        local17[0] = baseUsings

		        System.String string2 = string.Trim(local17) //(Char[] trimChars)

		        if (string2 != 0)

		            if (string2 == 0)
                        goto INSN_185E729B1
                    endif
		        endif
                
		        local10 += 1
		    endif
            
		    System.Collections.Generic.HashSet`1<System.String> hashSet2 = new System.Collections.Generic.HashSet`1<System.String>()

		    hashSet2..ctor(stringArray) //(IEnumerable`1 collection)
		else
		    System.Collections.Generic.HashSet`1<System.String> hashSet3 = new System.Collections.Generic.HashSet`1<System.String>()

		    hashSet3..ctor()
		endif
        
		this._BaseUsings = hashSet3
		ProjectM.CodeGeneration.CodeInject _Inject2 = this._Inject
		System.String originalContents = _Inject2.OriginalContents
		System.Char[] local24 = new System.Char[1]
		local24[0] = 10

		System.String[] stringArray2 = originalContents.Split(local24) //(Char[] separator)
		System.Int32 length2 = stringArray2.Length

		if (local10 >= length2)
            goto INSN_185E72951
        endif
		System.String string3 = stringArray2[local10]
		System.Char[] local29 = new System.Char[1]
		local29[0] = 

		System.String string4 = string3.Trim(local29) //(Char[] trimChars)

		if (string4 == 0)
            goto INSN_185E7292F
        endif

		if (string4 == 0)
            goto INSN_185E72A01
        endif

		INSN_185E7292F:
		local10 += 1

		INSN_185E72951:
		System.Collections.Generic.HashSet`1<System.String> hashSet4 = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet4..ctor(stringArray2) //(IEnumerable`1 collection)
		this.OldInjectedUsings = hashSet4
		throw new System.NullReferenceException()

		INSN_185E729B1:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeUsings
	System.Void RegisterType(System.Type type, System.Boolean registerNestedTypesAsStaticAlias)
		ulong local4 = 0

		System.Boolean boolean = type.Equals(local4) //(Object obj)

		if (boolean == False)

		    System.String namespace = type.Namespace

		    [instruction error - managed method being called is null]

		    if (";" == 0)

		        System.String string = System.String.Concat("using ", namespace, ";") //(String str0, String str1, String str2)
		        System.Collections.Generic.HashSet`1<System.String> _BaseUsings = this._BaseUsings

		        System.Boolean boolean2 = _BaseUsings.Contains(string) //(T item)

		        if (boolean2 == False)
		            System.Collections.Generic.HashSet`1<System.String> _InjectedUsings = this._InjectedUsings

		            System.Boolean boolean3 = _InjectedUsings.Add(string) //(T item)
		        endif
                

		        if (registerNestedTypesAsStaticAlias == False)
                    goto INSN_185E72452
                endif

		        System.String fullName = type.FullName

		        System.Boolean boolean4 = System.Linq.Enumerable.Contains<System.Char>(fullName, {'43' (constant value of type System.Char)}) //(IEnumerable`1 source, TSource value)

		        if (boolean4 == False)
                    goto INSN_185E72452
                endif

		        System.String name = type.Name

		        System.String fullName2 = type.FullName

		        System.String string2 = fullName2.Replace()

		        this.RegisterStaticUsing(name, string2) //(String alias, String fullTypeName)

		        INSN_185E72452:
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeUsings
	System.Void RegisterStaticUsing(System.String alias, System.String fullTypeName)

		[instruction error - managed method being called is null]

		if (";" == 0)
		    System.String[] local4 = new System.String[5]

		    if ("using " != 0)

		        if ("using " == 0)
                    goto INSN_185E721E8
                endif
		    endif
            
		    local4[0] = "using "

		    if (alias == 0)
                goto INSN_185E720B5
            endif

		    if ("using " == 0)
                goto INSN_185E72208
            endif

		    INSN_185E720B5:
		    local4[1] = alias

		    if (" = " == 0)
                goto INSN_185E720F9
            endif

		    if (" = " == 0)
                goto INSN_185E72228
            endif

		    INSN_185E720F9:
		    local4[2] = " = "

		    if (fullTypeName == 0)
                goto INSN_185E7212F
            endif

		    if (" = " == 0)
                goto INSN_185E72248
            endif

		    INSN_185E7212F:
		    local4[3] = fullTypeName

		    if (";" == 0)
                goto INSN_185E72173
            endif

		    if (";" == 0)
                goto INSN_185E72268
            endif

		    INSN_185E72173:
		    local4[4] = ";"

		    System.String string = System.String.Concat(local4) //(String[] values)
		    System.Collections.Generic.HashSet`1<System.String> _BaseUsings = this._BaseUsings

		    System.Boolean boolean = _BaseUsings.Contains(string) //(T item)

		    if (boolean != False)
                goto INSN_185E721CD
            endif
		    System.Collections.Generic.HashSet`1<System.String> _InjectedUsings = this._InjectedUsings

		    System.Boolean boolean2 = _InjectedUsings.Add(string) //(T item)

		    INSN_185E721CD:
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_185E721E8:

		INSN_185E72208:

		INSN_185E72228:

		INSN_185E72248:

		INSN_185E72268:



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeUsings
	System.Void RegisterNamespace(System.String namespace)

		[instruction error - managed method being called is null]

		if (";" == 0)

		    System.String string = System.String.Concat("using ", namespace, ";") //(String str0, String str1, String str2)
		    System.Collections.Generic.HashSet`1<System.String> _BaseUsings = this._BaseUsings

		    System.Boolean boolean = _BaseUsings.Contains(string) //(T item)

		    if (boolean == False)
		        System.Collections.Generic.HashSet`1<System.String> _InjectedUsings = this._InjectedUsings

		        System.Boolean boolean2 = _InjectedUsings.Add(string) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CodeGeneration.CodeUsings
	System.String ToString()
		ProjectM.CodeGeneration.CodeSegment _InjectSegment = this._InjectSegment
		System.Collections.Generic.List`1<ProjectM.CodeGeneration.ICodePart> _Rows = _InjectSegment._Rows

		_Rows.Clear()
		System.Collections.Generic.HashSet`1<System.String> _InjectedUsings = this._InjectedUsings

		System.Collections.Generic.List`1<System.String> list = System.Linq.Enumerable.ToList<System.String>(_InjectedUsings) //(IEnumerable`1 source)

		list.Sort()
		ProjectM.CodeGeneration.CodeSegment _InjectSegment2 = this._InjectSegment
		  = .

		System.String string = System.String.Join()

		_InjectSegment2.Row(string) //(String row)
		ProjectM.CodeGeneration.CodeInject _Inject = this._Inject

		_Inject..ctor()
		return constant24
		throw new System.NullReferenceException()


