Type: GenericGameFunction`1


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericGameFunction`1
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>>()

		dictionary..ctor()
		this._GameFunctions = dictionary
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericGameFunction`1
	System.Void CreateSortedFunctionsLists(System.Int32 typeId, System.Collections.Generic.List`1<System.String> baseTypes)
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>> _GameFunctions = this._GameFunctions

		System.Collections.Generic.Dictionary`2/KeyCollection<System.Int32,ProjectM.Scripting.GameFunction`1<T>> keys = _GameFunctions.get_Keys()

		System.Collections.Generic.Dictionary`2/KeyCollection/Enumerator<System.Int32,ProjectM.Scripting.GameFunction`1<T>> enumerator = .GetEnumerator()

		[instruction error - managed method being called is null]

		if (constant14 != 0)
		    System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>> _GameFunctions2 = this._GameFunctions

		    ProjectM.Scripting.GameFunction`1<T> item = _GameFunctions2.get_Item(local4) //(TKey )

		    item.CreateSortedFunctionsLists(typeId, baseTypes) //(Int32 , List`1 )
		endif
        
		ulong local13 = 0
		  = local5.

		if (local13 >= constant16)
            goto INSN_184BCF0A6
        endif
		local13 += local13
		local13 += 1

		INSN_184BCF0A6:
		  = local13.

		if (local12 != 0)
            goto INSN_184BCF104
        endif
		 += constant33
		local13 += 312
		local13 += constant27
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184BCF104:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericGameFunction`1
	System.Void SetFunction(System.String typeName, System.Reflection.MethodInfo method, System.String methodName, System.Type type)
		ulong local5 = 0
		  = local5.

		if ( == 1)
		endif
        

		if ( == 4)
            goto INSN_184BCF302
        endif
		  = local5.
		  = this.

		if ( != 1)
            goto INSN_184BCF2D1
        endif

		INSN_184BCF2D1:

		if ( != 0)
            goto INSN_184BCF302
        endif
		  = local5.
		  = this.

		if ( != 1)
            goto INSN_184BCF2FA
        endif

		INSN_184BCF2FA:

		INSN_184BCF302:
		  = local5.
		  = this.

		if (local5 == 0)
            goto INSN_184BCF427
        endif
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>> _GameFunctions = this._GameFunctions

		System.Int32 hashCode = methodName.GetHashCode()
		  = local5.

		if (hashCode != 0)
            goto INSN_184BCF3F9
        endif
		  = hashCode.
		  = _GameFunctions.

		if ( != 1)
            goto INSN_184BCF396
        endif

		INSN_184BCF396:
		  = new ()
		  = _GameFunctions.
		  = hashCode.
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>> _GameFunctions2 = this._GameFunctions

		System.Int32 hashCode2 = methodName.GetHashCode()

		INSN_184BCF3F9:
		  = hashCode2.
		  = hashCode2.

		INSN_184BCF427:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericGameFunction`1
	static System.Boolean TrySetFunction(System.Reflection.MethodInfo methodInfo, T& function)

		System.Boolean isMethodCompatibleWithDelegate = ProjectM.Scripting.GameFunction`1<T>.IsMethodCompatibleWithDelegate(methodInfo) //(MethodInfo )

		if (isMethodCompatibleWithDelegate != False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.Delegate delegate = System.Delegate.CreateDelegate(typeFromHandle, methodInfo) //(Type type, MethodInfo method)

		    if (constant66 == 0)
		    else

		        if (constant66 == 0)
                    goto INSN_184BCFA45
                endif
		    endif
            
		    function. = constant66

		    if (constant82 == 0)
                goto INSN_184BCF768
            endif

		    if (constant82 == 0)
                goto INSN_184BCFA39
            endif

		    INSN_184BCF768:
		    return True
		endif
        
		ulong local8 = 0
		function. = local8

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle()

		System.Reflection.MethodInfo method = typeFromHandle2.GetMethod("Invoke") //(String name)
		System.String[] local13 = new System.String[6]

		if ("GameFunction.TrySetFunction(): IsMethodCompatibleWithDelegate returned false for type: " == 0)
            goto INSN_184BCF844
        endif

		if (local13 == 0)
            goto INSN_184BCFA51
        endif

		INSN_184BCF844:
		local13[0] = "GameFunction.TrySetFunction(): IsMethodCompatibleWithDelegate returned false for type: "

		System.Type declaringType = methodInfo.DeclaringType

		if (declaringType == 0)
            goto INSN_184BCF8B6
        endif

		System.String string = declaringType.ToString()

		if (string == 0)
            goto INSN_184BCF8B9
        endif

		if (string == 0)
            goto INSN_184BCFA71
        endif

		INSN_184BCF8B6:

		INSN_184BCF8B9:
		local13[1] = local15

		if (", methodInfo: " == 0)
            goto INSN_184BCF8FD
        endif

		if (", methodInfo: " == 0)
            goto INSN_184BCFA91
        endif

		INSN_184BCF8FD:
		local13[2] = ", methodInfo: "

		System.String string2 = methodInfo.ToString()

		if (string2 == 0)
            goto INSN_184BCF949
        endif

		if (string2 == 0)
            goto INSN_184BCFAB1
        endif

		INSN_184BCF949:
		local13[3] = string2

		if (", delegate: " == 0)
            goto INSN_184BCF98D
        endif

		if (", delegate: " == 0)
            goto INSN_184BCFAD1
        endif

		INSN_184BCF98D:
		local13[4] = ", delegate: "

		if (method == 0)
            goto INSN_184BCF9DE
        endif

		System.String string3 = method.ToString()

		if (string3 == 0)
            goto INSN_184BCF9DE
        endif

		if (string3 == 0)
            goto INSN_184BCFAF1
        endif

		INSN_184BCF9DE:
		local13[5] = string3

		System.String string4 = System.String.Concat(local13) //(String[] values)

		UnityEngine.Debug.LogError(string4) //(Object message)
		throw new System.NullReferenceException()

		INSN_184BCFA45:

		INSN_184BCFA51:

		INSN_184BCFA71:

		INSN_184BCFA91:

		INSN_184BCFAB1:

		INSN_184BCFAD1:

		INSN_184BCFAF1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericGameFunction`1
	ProjectM.Scripting.DelegateAndComponentType`1<T>[] GetSortedFunctions(System.Int32 functionHash, System.Int32 gameObjectTypeId)
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>> _GameFunctions = this._GameFunctions

		System.Boolean boolean = _GameFunctions.TryGetValue()

		if (boolean == False)
		    ProjectM.Scripting.DelegateAndComponentType`1<T>[] eMPTY_ARRAY = ProjectM.Scripting.GenericGameFunction`1.EMPTY_ARRAY
		    return eMPTY_ARRAY
		endif
        

		ProjectM.Scripting.DelegateAndComponentType`1<T>[] sortedFunctions = local4.GetSortedFunctions(gameObjectTypeId) //(Int32 )
		return sortedFunctions
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericGameFunction`1
	System.Void Clear()
		System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Scripting.GameFunction`1<T>> _GameFunctions = this._GameFunctions

		System.Collections.Generic.ICollection`1<System.Int32> keys = _GameFunctions.Keys
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.GenericGameFunction`1
	static System.Void .cctor()
		ulong local0 = 0
		ProjectM.Scripting.DelegateAndComponentType`1<T>[] local1 = new ProjectM.Scripting.DelegateAndComponentType`1<T>[local0]
		ProjectM.Scripting.GenericGameFunction`1.EMPTY_ARRAY = local1


