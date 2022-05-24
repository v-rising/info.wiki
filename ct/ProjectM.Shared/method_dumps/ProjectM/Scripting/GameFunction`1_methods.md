Type: GameFunction`1


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Scripting.DelegateAndComponentType`1<T>> list = new System.Collections.Generic.List`1<ProjectM.Scripting.DelegateAndComponentType`1<T>>()

		list..ctor()
		this._LoadList = list

		base..ctor()
		System.Collections.Generic.Dictionary`2<System.String,T> dictionary = new System.Collections.Generic.Dictionary`2<System.String,T>()

		dictionary..ctor()
		this._FunctionDict = dictionary
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.DelegateAndComponentType`1<T>[]> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.DelegateAndComponentType`1<T>[]>()

		dictionary2..ctor()
		this._SortedFunctions = dictionary2



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	System.Void CreateSortedFunctionsLists(System.Int32 typeId, System.Collections.Generic.List`1<System.String> baseTypes)
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.Scripting.DelegateAndComponentType`1<T>> _LoadList = this._LoadList

		_LoadList.Clear()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.String,T> _FunctionDict = this._FunctionDict

		    System.Boolean boolean2 = _FunctionDict.TryGetValue(local4, local5) //(TKey , TValue& )

		    if (boolean2 != False)
		        System.Collections.Generic.List`1<ProjectM.Scripting.DelegateAndComponentType`1<T>> _LoadList2 = this._LoadList

		        _LoadList2.Add(local5) //(T )
		    endif
            
		    ulong local14 = 0

		    if (local14 >= MoveNext)
                goto INSN_1842E3FF8
            endif
		    local14 += local14
		    local14 += 1

		    INSN_1842E3FF8:
		    ulong local16 = 0
		      = local14.

		    if (local13 != 0)
                goto INSN_1842E40C7
            endif
		     += constant39
		    local14 += 312
		    local14 += Enumerator
		      = local14.

		    if (local14 <= 0)
                goto INSN_1842E40A2
            endif
		      = local14.
		      = local14.
		      = local14.
		      = local16.

		    INSN_1842E40A2:
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1842E40C7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	System.Boolean HasFunctions(System.Int32 gameObjectTypeId)
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.DelegateAndComponentType`1<T>[]> _SortedFunctions = this._SortedFunctions

		System.Boolean boolean = _SortedFunctions.TryGetValue()

		if (boolean == False)
		    return boolean
		endif
        
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	ProjectM.Scripting.DelegateAndComponentType`1<T>[] GetSortedFunctions(System.Int32 gameObjectTypeId)
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.DelegateAndComponentType`1<T>[]> _SortedFunctions = this._SortedFunctions

		System.Boolean boolean = _SortedFunctions.TryGetValue()

		if (boolean == False)
		    ProjectM.Scripting.DelegateAndComponentType`1<T>[] eMPTY_ARRAY = ProjectM.Scripting.GameFunction`1.EMPTY_ARRAY
		    return eMPTY_ARRAY
		endif
        
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	System.Boolean SetFunction(System.String typeName, System.Reflection.MethodInfo method, System.Type type)
		  = type.

		if ( == 1)
		endif
        

		if ( == 4)
            goto INSN_1842E47E3
        endif
		  = this.

		if ( != 1)
            goto INSN_1842E47B2
        endif

		INSN_1842E47B2:

		if ( != 0)
            goto INSN_1842E47E3
        endif
		  = this.

		if ( != 1)
            goto INSN_1842E47DB
        endif

		INSN_1842E47DB:

		INSN_1842E47E3:
		  = this.

		if ( != 0)
            goto INSN_1842E4816
        endif
		return 

		INSN_1842E4816:
		System.Collections.Generic.Dictionary`2<System.String,T> _FunctionDict = this._FunctionDict
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	System.Void Clear()
		System.Collections.Generic.Dictionary`2<System.String,T> _FunctionDict = this._FunctionDict

		_FunctionDict.Clear()
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.DelegateAndComponentType`1<T>[]> _SortedFunctions = this._SortedFunctions

		_SortedFunctions.Clear()
		System.Collections.Generic.List`1<ProjectM.Scripting.DelegateAndComponentType`1<T>> _LoadList = this._LoadList

		System.Collections.Generic.IEnumerator`1<ProjectM.Scripting.DelegateAndComponentType`1<T>> enumerator = _LoadList.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	static System.Boolean TrySetFunction(System.Reflection.MethodInfo methodInfo, T& function)

		System.Boolean isMethodCompatibleWithDelegate = ProjectM.Scripting.GameFunction`1<T>.IsMethodCompatibleWithDelegate(methodInfo) //(MethodInfo )

		if (isMethodCompatibleWithDelegate != False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.Delegate delegate = System.Delegate.CreateDelegate(typeFromHandle, methodInfo) //(Type type, MethodInfo method)

		    if (constant67 != 0)

		        if (constant67 == 0)
                    goto INSN_1842E5001
                endif
		        function. = constant67
		        return True
		    endif
            
		    function. = constant67

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle()

		    System.Reflection.MethodInfo method = typeFromHandle2.GetMethod("Invoke") //(String name)
		    System.String[] local11 = new System.String[6]

		    if ("Delegate.CreateDelegate returned null. Type: " == 0)
                goto INSN_1842E4BAD
            endif

		    if (local11 == 0)
                goto INSN_1842E500D
            endif

		    INSN_1842E4BAD:
		    local11[0] = "Delegate.CreateDelegate returned null. Type: "

		    System.Type declaringType = methodInfo.DeclaringType

		    if (declaringType == 0)
                goto INSN_1842E4C1F
            endif

		    System.String string = declaringType.ToString()

		    if (string == 0)
                goto INSN_1842E4C22
            endif

		    if (string == 0)
                goto INSN_1842E502D
            endif

		    INSN_1842E4C1F:

		    INSN_1842E4C22:
		    local11[1] = local13

		    if (", Method: " == 0)
                goto INSN_1842E4C66
            endif

		    if (", Method: " == 0)
                goto INSN_1842E504D
            endif

		    INSN_1842E4C66:
		    local11[2] = ", Method: "

		    System.String string2 = methodInfo.ToString()

		    if (string2 == 0)
                goto INSN_1842E4CB2
            endif

		    if (string2 == 0)
                goto INSN_1842E506D
            endif

		    INSN_1842E4CB2:
		    local11[3] = string2

		    if (", delegate: " == 0)
                goto INSN_1842E4CF6
            endif

		    if (", delegate: " == 0)
                goto INSN_1842E508D
            endif

		    INSN_1842E4CF6:
		    local11[4] = ", delegate: "

		    if (method == 0)
                goto INSN_1842E4D47
            endif

		    System.String string3 = method.ToString()

		    if (string3 == 0)
                goto INSN_1842E4D47
            endif

		    if (string3 == 0)
                goto INSN_1842E50AD
            endif

		    INSN_1842E4D47:
		else
		    ulong local17 = 0
		    function. = local17

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle()

		    System.Reflection.MethodInfo method2 = typeFromHandle3.GetMethod("Invoke") //(String name)
		    System.String[] local22 = new System.String[6]

		    if ("Scripting function does not have the correct signature and/or return type. Type: " != 0)

		        if (local22 == 0)
                    goto INSN_1842E50CD
                endif
		    endif
            
		    local22[0] = "Scripting function does not have the correct signature and/or return type. Type: "

		    System.Type declaringType2 = methodInfo.DeclaringType

		    if (declaringType2 == 0)
                goto INSN_1842E4E7E
            endif

		    System.String string4 = declaringType2.ToString()

		    if (string4 == 0)
                goto INSN_1842E4E81
            endif

		    if (string4 == 0)
                goto INSN_1842E50ED
            endif

		    INSN_1842E4E7E:

		    INSN_1842E4E81:
		    local22[1] = local24

		    if (", Method: " == 0)
                goto INSN_1842E4EC5
            endif

		    if (", Method: " == 0)
                goto INSN_1842E510D
            endif

		    INSN_1842E4EC5:
		    local22[2] = ", Method: "

		    System.String string5 = methodInfo.ToString()

		    if (string5 == 0)
                goto INSN_1842E4F11
            endif

		    if (string5 == 0)
                goto INSN_1842E512D
            endif

		    INSN_1842E4F11:
		    local22[3] = string5

		    if (", delegate: " == 0)
                goto INSN_1842E4F55
            endif

		    if (", delegate: " == 0)
                goto INSN_1842E514D
            endif

		    INSN_1842E4F55:
		    local22[4] = ", delegate: "

		    if (method2 == 0)
                goto INSN_1842E4FA6
            endif

		    System.String string6 = method2.ToString()

		    if (string6 == 0)
                goto INSN_1842E4FA6
            endif

		    if (string6 == 0)
                goto INSN_1842E516D
            endif

		    INSN_1842E4FA6:
		endif
        
		local22[5] = string6

		System.String string7 = System.String.Concat(local22) //(String[] values)

		UnityEngine.Debug.LogError(string7) //(Object message)
		throw new System.NullReferenceException()

		INSN_1842E5001:

		INSN_1842E500D:

		INSN_1842E502D:

		INSN_1842E504D:

		INSN_1842E506D:

		INSN_1842E508D:

		INSN_1842E50AD:

		INSN_1842E50CD:

		INSN_1842E50ED:

		INSN_1842E510D:

		INSN_1842E512D:

		INSN_1842E514D:

		INSN_1842E516D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	static System.Boolean IsMethodCompatibleWithDelegate(System.Reflection.MethodInfo method)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Reflection.MethodInfo method = typeFromHandle.GetMethod("Invoke") //(String name)

		System.Boolean isStatic = method.IsStatic

		if (isStatic != False)

		    System.Boolean isPublic = method.IsPublic

		    if (isPublic == False)

		        System.Type returnType = method.ReturnType

		        System.Type returnType2 = method.ReturnType

		        System.Boolean boolean = returnType.Equals(returnType2) //(Object obj)

		        if (boolean != False)

		            System.Reflection.ParameterInfo[] parameters = method.GetParameters()

		            System.Reflection.ParameterInfo[] parameters2 = method.GetParameters()

		            System.Boolean boolean2 = ProjectM.Scripting.GameFunction`1<T>.ParametersEqual(parameters, parameters2) //(ParameterInfo[] , ParameterInfo[] )
		            return boolean2
		        endif
                
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	static System.Boolean ParametersEqual(System.Reflection.ParameterInfo[] a, System.Reflection.ParameterInfo[] b)
		System.Int32 length = b.Length

		if (a.Length == length)
		    ulong local3 = 0
		    System.Int32 length2 = a.Length

		    if (local3 < length2)
		        System.Reflection.ParameterInfo parameterInfo = b[local3]
		        System.Reflection.ParameterInfo parameterInfo2 = a[local3]

		        System.Type parameterType = parameterInfo2.ParameterType

		        System.Type parameterType2 = parameterInfo.ParameterType

		        System.Boolean boolean = System.Type.op_Inequality(parameterType, parameterType2) //(Type left, Type right)

		        if (boolean != False)
                    goto INSN_1842E4712
                endif

		        System.Type parameterType3 = parameterInfo2.ParameterType

		        System.Boolean isByRef = parameterType3.IsByRef

		        System.Type parameterType4 = parameterInfo.ParameterType

		        System.Boolean isByRef2 = parameterType4.IsByRef

		        if (isByRef != isByRef2)
                    goto INSN_1842E4712
                endif

		        System.Boolean isIn = parameterInfo2.IsIn
		        isByRef = isIn

		        System.Boolean isIn2 = parameterInfo.IsIn

		        if (isByRef != isIn2)
                    goto INSN_1842E4712
                endif

		        System.Boolean hasDefaultValue = parameterInfo2.HasDefaultValue
		        isByRef = hasDefaultValue

		        System.Boolean hasDefaultValue2 = parameterInfo.HasDefaultValue

		        if (isByRef != hasDefaultValue2)
                    goto INSN_1842E4712
                endif

		        System.Boolean isOut = parameterInfo2.IsOut
		        isByRef = isOut

		        System.Boolean isOut2 = parameterInfo.IsOut

		        if (isByRef != isOut2)
                    goto INSN_1842E4712
                endif

		        System.Boolean isRetval = parameterInfo2.IsRetval
		        isByRef = isRetval

		        System.Boolean isRetval2 = parameterInfo.IsRetval

		        if (isByRef != isRetval2)
                    goto INSN_1842E4712
                endif
		        local3 += 1
		    endif
            
		    return True
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GameFunction`1
	static System.Void .cctor()
		ulong local0 = 0
		ProjectM.Scripting.DelegateAndComponentType`1<T>[] local1 = new ProjectM.Scripting.DelegateAndComponentType`1<T>[local0]
		ProjectM.Scripting.GameFunction`1.EMPTY_ARRAY = local1


