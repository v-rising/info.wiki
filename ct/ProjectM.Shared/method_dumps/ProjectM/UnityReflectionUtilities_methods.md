Type: UnityReflectionUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Boolean IsGameObjectOrComponentType(System.Type type)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'GameObject' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(type) //(Type c)

		if (isAssignableFrom != False)
		    return True
		endif
        

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Component' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.Module module = typeFromHandle2.Module
		return module
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Boolean IsWeakAssetReference(System.Type type)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'WeakAssetReferenceBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.Module module = typeFromHandle.Module
		return module
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Boolean IsAssetType(System.Type type)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(type) //(Type c)

		if (isAssignableFrom != False)
		    return True
		endif
        

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'WeakAssetReferenceBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Reflection.Module module = typeFromHandle2.Module
		return module
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Boolean TryGetEnumerableType(System.Type enumerableOuterType, System.Type& enumerableInnerType)

		System.Type[] interfaces = enumerableOuterType.GetInterfaces()
		System.Func`2<System.Type,System.Boolean> <>9__3_0 = ProjectM.UnityReflectionUtilities/<>c.<>9__3_0

		if (<>9__3_0 == 0)
		    ProjectM.UnityReflectionUtilities/<>c <>c = ProjectM.UnityReflectionUtilities/<>c.<>9
		    System.Func`2<System.Type,System.Boolean> func = new System.Func`2<System.Type,System.Boolean>()

		    func..ctor(<>c, {'<TryGetEnumerableType>b__3_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.UnityReflectionUtilities/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable = System.Linq.Enumerable.Where<System.Type>(interfaces, <>9__3_0) //(IEnumerable`1 source, Func`2 predicate)
		System.Func`2<System.Type,System.Type> <>9__3_1 = ProjectM.UnityReflectionUtilities/<>c.<>9__3_1

		if (<>9__3_1 != 0)
            goto INSN_1827E2C90
        endif
		ProjectM.UnityReflectionUtilities/<>c <>c2 = ProjectM.UnityReflectionUtilities/<>c.<>9
		System.Func`2<System.Type,System.Type> func2 = new System.Func`2<System.Type,System.Type>()

		func2..ctor(<>c2, {'<TryGetEnumerableType>b__3_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.UnityReflectionUtilities/<>c.<>9 = func2

		INSN_1827E2C90:

		System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable2 = System.Linq.Enumerable.Select<System.Type, System.Type>(iEnumerable, func2) //(IEnumerable`1 source, Func`2 selector)

		System.Type type = System.Linq.Enumerable.FirstOrDefault<System.Type>(iEnumerable2) //(IEnumerable`1 source)
		enumerableInnerType. = type

		[instruction error - managed method being called is null]

		if (type == 0)
            goto INSN_1827E2F8D
        endif
		System.Func`2<System.Type,System.Boolean> <>9__3_2 = ProjectM.UnityReflectionUtilities/<>c.<>9__3_2

		if (<>9__3_2 != 0)
            goto INSN_1827E2D9B
        endif
		ProjectM.UnityReflectionUtilities/<>c <>c3 = ProjectM.UnityReflectionUtilities/<>c.<>9
		System.Func`2<System.Type,System.Boolean> func3 = new System.Func`2<System.Type,System.Boolean>()

		func3..ctor(<>c3, {'<TryGetEnumerableType>b__3_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 24
		ProjectM.UnityReflectionUtilities/<>c.<>9 = func3

		INSN_1827E2D9B:

		System.Boolean boolean = System.Linq.Enumerable.Any<System.Type>(interfaces, func3) //(IEnumerable`1 source, Func`2 predicate)

		if (boolean != False)
            goto INSN_1827E2F8D
        endif
		System.Int64 local18 = 5
		System.String[] local19 = new System.String[5]

		if ("Type " == 0)
            goto INSN_1827E2DFD
        endif

		if ("Type " == 0)
            goto INSN_1827E2FC3
        endif

		INSN_1827E2DFD:
		local19[0] = "Type "

		System.String name = enumerableOuterType.Name

		if (name == 0)
            goto INSN_1827E2E49
        endif

		if (name == 0)
            goto INSN_1827E2FE3
        endif

		INSN_1827E2E49:
		local19[1] = name

		if (" supports IEnumerable<" == 0)
            goto INSN_1827E2E8D
        endif

		if (" supports IEnumerable<" == 0)
            goto INSN_1827E3003
        endif

		INSN_1827E2E8D:
		local19[2] = " supports IEnumerable<"
		//UNKNOWN CLASS OFFSET READ HERE

		if (" supports IEnumerable<" == 0)
            goto INSN_1827E2EE2
        endif

		if (" supports IEnumerable<" == 0)
            goto INSN_1827E3023
        endif

		INSN_1827E2EE2:
		local19[3] = " supports IEnumerable<"

		if ("> but isn't IEnumerable." == 0)
            goto INSN_1827E2F26
        endif

		if ("> but isn't IEnumerable." == 0)
            goto INSN_1827E3043
        endif

		INSN_1827E2F26:
		local19[4] = "> but isn't IEnumerable."

		System.String string = System.String.Concat(local19) //(String[] values)

		UnityEngine.Debug.LogWarning(string) //(Object message)
		ulong local24 = 0
		return local24

		INSN_1827E2F8D:

		[instruction error - managed method being called is null]
		throw new System.NullReferenceException()

		INSN_1827E2FC3:

		INSN_1827E2FE3:

		INSN_1827E3003:

		INSN_1827E3023:

		INSN_1827E3043:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Boolean TypeOrEnumeratedTypeIsAssignableFrom(System.Type typeToTest, System.Type baseType, System.Type& assignableType)

		System.Boolean isAssignableFrom = baseType.IsAssignableFrom(typeToTest) //(Type c)

		if (isAssignableFrom == False)

		    System.Boolean boolean = ProjectM.UnityReflectionUtilities.TryGetEnumerableType()

		    if (boolean != False)

		        System.Boolean isAssignableFrom2 = baseType.IsAssignableFrom()

		        if (isAssignableFrom2 != False)
		            assignableType. = local3
		            return True
		        endif
                
		        ulong local9 = 0
		        return local9
		    endif
            
		    assignableType. = typeToTest
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Boolean IsEnumerableNonAsset(System.Type type, System.Boolean allowOnlyAssetEnumerable, System.Type& enumerableType)

		System.Boolean isAssetType = ProjectM.UnityReflectionUtilities.IsAssetType(type) //(Type type)

		if (isAssetType == False)

		    System.Boolean boolean = ProjectM.UnityReflectionUtilities.TryGetEnumerableType(type, enumerableType) //(Type enumerableOuterType, Type& enumerableInnerType)

		    if (boolean == False)
                goto INSN_1827E275B
            endif

		    if (allowOnlyAssetEnumerable != False)

		        System.Boolean isAssetType2 = ProjectM.UnityReflectionUtilities.IsAssetType()

		        if (isAssetType2 == False)
                    goto INSN_1827E275B
                endif
		    endif
            
		    return True
		endif
        

		INSN_1827E275B:
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Boolean IsUnityValueNull(System.Object value)

		if (value != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local1 = 0
		    ulong local2 = 0

		    if (value != 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == Object)
		        else
		            ulong local3 = 0
		        endif
                

		        if (value == 0)
                    goto INSN_1827E2960
                endif

		        System.Boolean boolean = UnityEngine.Object.op_Equality()
		        return boolean
		    endif
            
		endif
        
		System.Boolean local7 = value == 0
		return local7

		INSN_1827E2960:



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Reflection.FieldInfo GetFieldIncludeBaseTypes(System.Type type, System.String field, System.Reflection.BindingFlags flags)
		System.Int32 local3 = flags.value__
		ulong local5 = 0

		System.Boolean boolean = type.Equals(local5) //(Object obj)

		if (boolean == False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = type.Equals(typeFromHandle) //(Object obj)

		    if (boolean2 == False)

		        System.Reflection.FieldInfo field = type.GetField()

		        [instruction error - managed method being called is null]

		        if (field == 0)

		            System.Type baseType = type.BaseType

		            System.Reflection.FieldInfo fieldIncludeBaseTypes = ProjectM.UnityReflectionUtilities.GetFieldIncludeBaseTypes()
		        else
		        else
		            ulong local17 = 0
		        endif
                
		        return local17
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Collections.Generic.List`1<System.Reflection.FieldInfo> GetFieldsIncludeBaseTypes(System.Type type, System.Reflection.BindingFlags flags)
		System.Int32 local2 = flags.value__
		System.Collections.Generic.List`1<System.Reflection.FieldInfo> list = new System.Collections.Generic.List`1<System.Reflection.FieldInfo>()

		list..ctor()

		ProjectM.UnityReflectionUtilities.GetFieldsIncludeBaseTypes()
		return list



	Generated Pseudocode:

	Declaring Type: ProjectM.UnityReflectionUtilities
	static System.Void GetFieldsIncludeBaseTypes(System.Type type, System.Reflection.BindingFlags flags, System.Collections.Generic.List`1<System.Reflection.FieldInfo> fields)
		System.Int32 local3 = flags.value__
		ulong local5 = 0

		System.Boolean boolean = type.Equals(local5) //(Object obj)

		if (boolean == False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = type.Equals(typeFromHandle) //(Object obj)

		    if (boolean2 == False)

		        System.Reflection.FieldInfo[] fields = type.GetFields()

		        fields.AddRange(fields) //(IEnumerable`1 collection)

		        System.Type baseType = type.BaseType
		    endwhile
            
		    goto INSN_1827E2484
            
		    return
		    throw new System.NullReferenceException()


