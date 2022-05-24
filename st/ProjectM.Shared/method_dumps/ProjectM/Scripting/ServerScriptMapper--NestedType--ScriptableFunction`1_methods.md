Type: ScriptableFunction`1


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1
	System.Void .ctor()

		base..ctor()
		System.Collections.Generic.Dictionary`2<System.Int32,T> dictionary = new System.Collections.Generic.Dictionary`2<System.Int32,T>()

		dictionary..ctor()
		this._Functions = dictionary
		System.Collections.Generic.Dictionary`2<T,System.Int32> dictionary2 = new System.Collections.Generic.Dictionary`2<T,System.Int32>()

		dictionary2..ctor()
		this._FunctionsCache = dictionary2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1
	System.Void RegisterFunction(System.Reflection.MethodInfo method)

		System.Type reflectedType = method.ReflectedType

		System.String fullName = reflectedType.FullName

		System.String name = method.Name

		System.String string = System.String.Concat(fullName, ".", name) //(String str0, String str1, String str2)

		System.Int32 hashCode = string.GetHashCode()
		System.Collections.Generic.Dictionary`2<System.Int32,T> _Functions = this._Functions

		System.Boolean boolean = _Functions.ContainsKey(hashCode) //(TKey )

		if (boolean == False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		    System.Delegate delegate = System.Delegate.CreateDelegate(typeFromHandle, method) //(Type type, MethodInfo method)

		    if (constant35 == 0)
		    else

		        if (constant35 == 0)
                    goto INSN_184DD9784
                endif
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.Int32,T> _Functions2 = this._Functions

		    _Functions2.set_Item()

		    System.String string2 = System.String.Concat(string, " delegate is of wrong type!") //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184DD9784:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1
	System.Int32 GetFunctionHash(T function)
		System.Collections.Generic.Dictionary`2<T,System.Int32> _FunctionsCache = this._FunctionsCache

		System.Boolean boolean = _FunctionsCache.TryGetValue()

		if (boolean == False)

		    System.Reflection.MethodInfo methodInfo = System.Reflection.RuntimeReflectionExtensions.GetMethodInfo()

		    System.Type reflectedType = methodInfo.ReflectedType

		    System.String fullName = reflectedType.FullName

		    System.String name = methodInfo.Name

		    System.String string = System.String.Concat(fullName, ".", name) //(String str0, String str1, String str2)

		    System.Int32 hashCode = string.GetHashCode()
		    System.Collections.Generic.Dictionary`2<T,System.Int32> _FunctionsCache2 = this._FunctionsCache

		    _FunctionsCache2.Add(function, hashCode) //(TKey , TValue )
		endif
        
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1
	System.Boolean TryGetFunction(System.Int32 functionHash, T& function)
		System.Collections.Generic.Dictionary`2<System.Int32,T> _Functions = this._Functions

		System.Collections.Generic.ICollection`1<System.Int32> keys = _Functions.Keys
		return keys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1
	System.Void Clear()
		System.Collections.Generic.Dictionary`2<System.Int32,T> _Functions = this._Functions

		_Functions.Clear()
		System.Collections.Generic.Dictionary`2<T,System.Int32> _FunctionsCache = this._FunctionsCache

		System.Collections.Generic.ICollection`1<T> keys = _FunctionsCache.Keys
		return
		throw new System.NullReferenceException()


