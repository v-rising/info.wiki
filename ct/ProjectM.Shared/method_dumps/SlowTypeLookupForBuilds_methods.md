Type: SlowTypeLookupForBuilds


	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Void VerifyInitialized()
		ulong local1 = 0
		. = 1
		ulong local2 = 0

		System.AppDomain curDomain = System.AppDomain.getCurDomain()

		System.Reflection.Assembly[] assemblies = curDomain.GetAssemblies()
		System.Collections.Generic.List`1<System.Type> list = new System.Collections.Generic.List`1<System.Type>()

		list..ctor()
		SlowTypeLookupForBuilds._AllDomainTypes = list

		if (local1 < assemblies.Length)
		    System.Reflection.Assembly assembly = assemblies[local1]

		    System.String fullName = assembly.FullName

		    System.Boolean boolean = fullName.Contains("ProjectM") //(String value)

		    if (boolean != False)
		        System.Collections.Generic.List`1<System.Type> _AllDomainTypes = SlowTypeLookupForBuilds._AllDomainTypes

		        System.Type[] types = assembly.GetTypes()

		        _AllDomainTypes.AddRange(types) //(IEnumerable`1 collection)

		        System.String fullName2 = assembly.FullName

		        _AllDomainTypes.set_Item()
		        ulong local14 = 0

		        System.String string = System.String.Concat("Assebly GetTypes ReflectionTypeoadException for ", fullName2, ": ", fullName2) //(String str0, String str1, String str2, String str3)

		        UnityEngine.Debug.LogWarning(string) //(Object message)
		        System.Collections.Generic.List`1<System.Type> _AllDomainTypes2 = SlowTypeLookupForBuilds._AllDomainTypes
		          = _AllDomainTypes.

		        _AllDomainTypes2.AddRange()
		    endif
            
		    local1 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Type> GetTypesWithAttribute(System.Boolean cacheResult)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute = SlowTypeLookupForBuilds.GetTypesWithAttribute(typeFromHandle, cacheResult) //(Type attributeType, Boolean cacheResult)
		return typesWithAttribute



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Type> GetTypesWithAttribute(System.Type attributeType, System.Boolean cacheResult)
		ulong local3 = 0

		SlowTypeLookupForBuilds.VerifyInitialized()
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>> _CachedTypesWithAttribute = SlowTypeLookupForBuilds._CachedTypesWithAttribute

		System.Boolean boolean = _CachedTypesWithAttribute.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.List`1<System.Type> _AllDomainTypes = SlowTypeLookupForBuilds._AllDomainTypes

		    System.Collections.Generic.IEnumerable`1<System.Type> valuesWithAttribute = SlowTypeLookupForBuilds.GetValuesWithAttribute<System.Type>(attributeType, _AllDomainTypes) //(Type attributeType, IEnumerable`1 allValues)

		    if (cacheResult != False)
		        System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>> _CachedTypesWithAttribute2 = SlowTypeLookupForBuilds._CachedTypesWithAttribute

		        System.Collections.Generic.List`1<System.Type> list = System.Linq.Enumerable.ToList<System.Type>(valuesWithAttribute) //(IEnumerable`1 source)
		        throw new System.NullReferenceException()
		    endif
            
		    return valuesWithAttribute
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo> GetMethodsWithAttribute(System.Boolean cacheResult)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo> methodsWithAttribute = SlowTypeLookupForBuilds.GetMethodsWithAttribute(typeFromHandle, cacheResult) //(Type attributeType, Boolean cacheResult)
		return methodsWithAttribute



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo> GetMethodsWithAttribute(System.Type attributeType, System.Boolean cacheResult)
		ulong local3 = 0

		SlowTypeLookupForBuilds.VerifyInitialized()
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.MethodInfo>> _CachedMethodsWithAttribute = SlowTypeLookupForBuilds._CachedMethodsWithAttribute

		System.Boolean boolean = _CachedMethodsWithAttribute.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.List`1<System.Type> _AllDomainTypes = SlowTypeLookupForBuilds._AllDomainTypes
		    System.Func`2<System.Type,System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo>> <>9__10_0 = SlowTypeLookupForBuilds/<>c.<>9__10_0

		    if (<>9__10_0 == 0)
		        SlowTypeLookupForBuilds/<>c <>c = SlowTypeLookupForBuilds/<>c.<>9
		        System.Func`2<System.Type,System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo>> func = new System.Func`2<System.Type,System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo>>()

		        func..ctor(<>c, {'<GetMethodsWithAttribute>b__10_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        SlowTypeLookupForBuilds/<>c.<>9 = func
		    endif
            

		    System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable = System.Linq.Enumerable.SelectMany<System.Type, System.Reflection.MethodInfo>(_AllDomainTypes, <>9__10_0) //(IEnumerable`1 source, Func`2 selector)

		    System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo> valuesWithAttribute = SlowTypeLookupForBuilds.GetValuesWithAttribute<System.Reflection.MethodInfo>(attributeType, iEnumerable) //(Type attributeType, IEnumerable`1 allValues)

		    if (cacheResult == False)
                goto INSN_1822B692C
            endif
		    System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.MethodInfo>> _CachedMethodsWithAttribute2 = SlowTypeLookupForBuilds._CachedMethodsWithAttribute

		    System.Collections.Generic.List`1<System.Reflection.MethodInfo> list = System.Linq.Enumerable.ToList<System.Reflection.MethodInfo>(valuesWithAttribute) //(IEnumerable`1 source)
		    throw new System.NullReferenceException()

		    INSN_1822B692C:
		    return valuesWithAttribute
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> GetFieldsWithAttribute(System.Boolean cacheResult)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> fieldsWithAttribute = SlowTypeLookupForBuilds.GetFieldsWithAttribute(typeFromHandle, cacheResult) //(Type attributeType, Boolean cacheResult)
		return fieldsWithAttribute



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> GetFieldsWithAttribute(System.Type attributeType, System.Boolean cacheResult)
		ulong local3 = 0

		SlowTypeLookupForBuilds.VerifyInitialized()
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.FieldInfo>> _CachedFieldsWithAttribute = SlowTypeLookupForBuilds._CachedFieldsWithAttribute

		System.Boolean boolean = _CachedFieldsWithAttribute.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.List`1<System.Type> _AllDomainTypes = SlowTypeLookupForBuilds._AllDomainTypes
		    System.Func`2<System.Type,System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo>> <>9__12_0 = SlowTypeLookupForBuilds/<>c.<>9__12_0

		    if (<>9__12_0 == 0)
		        SlowTypeLookupForBuilds/<>c <>c = SlowTypeLookupForBuilds/<>c.<>9
		        System.Func`2<System.Type,System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo>> func = new System.Func`2<System.Type,System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo>>()

		        func..ctor(<>c, {'<GetFieldsWithAttribute>b__12_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        SlowTypeLookupForBuilds/<>c.<>9 = func
		    endif
            

		    System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable = System.Linq.Enumerable.SelectMany<System.Type, System.Reflection.FieldInfo>(_AllDomainTypes, <>9__12_0) //(IEnumerable`1 source, Func`2 selector)

		    System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> valuesWithAttribute = SlowTypeLookupForBuilds.GetValuesWithAttribute<System.Reflection.FieldInfo>(attributeType, iEnumerable) //(Type attributeType, IEnumerable`1 allValues)

		    if (cacheResult == False)
                goto INSN_1822B666C
            endif
		    System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.FieldInfo>> _CachedFieldsWithAttribute2 = SlowTypeLookupForBuilds._CachedFieldsWithAttribute

		    System.Collections.Generic.List`1<System.Reflection.FieldInfo> list = System.Linq.Enumerable.ToList<System.Reflection.FieldInfo>(valuesWithAttribute) //(IEnumerable`1 source)
		    throw new System.NullReferenceException()

		    INSN_1822B666C:
		    return valuesWithAttribute
		endif
        
		return local2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Type> GetTypesDerivedFrom(System.Boolean cacheResult)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		System.Collections.Generic.IEnumerable`1<System.Type> typesDerivedFrom = SlowTypeLookupForBuilds.GetTypesDerivedFrom(typeFromHandle, cacheResult) //(Type type, Boolean cacheResult)
		return typesDerivedFrom



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<System.Type> GetTypesDerivedFrom(System.Type type, System.Boolean cacheResult)
		SlowTypeLookupForBuilds/<>c__DisplayClass14_0 enumeratorInstance = new SlowTypeLookupForBuilds/<>c__DisplayClass14_0()

		enumeratorInstance..ctor()
		enumeratorInstance.type = type
		ulong local5 = 0

		SlowTypeLookupForBuilds.VerifyInitialized()
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>> _CachedDerivedLookup = SlowTypeLookupForBuilds._CachedDerivedLookup

		System.Boolean boolean = _CachedDerivedLookup.TryGetValue()

		if (boolean == False)
		    System.Collections.Generic.List`1<System.Type> _AllDomainTypes = SlowTypeLookupForBuilds._AllDomainTypes
		    System.Func`2<System.Type,System.Boolean> func = new System.Func`2<System.Type,System.Boolean>()

		    func..ctor(enumeratorInstance, {'<GetTypesDerivedFrom>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    System.Collections.Generic.IEnumerable`1<System.Type> iEnumerable = System.Linq.Enumerable.Where<System.Type>(_AllDomainTypes, func) //(IEnumerable`1 source, Func`2 predicate)

		    if (cacheResult != False)
		        System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>> _CachedDerivedLookup2 = SlowTypeLookupForBuilds._CachedDerivedLookup

		        System.Collections.Generic.List`1<System.Type> list = System.Linq.Enumerable.ToList<System.Type>(iEnumerable) //(IEnumerable`1 source)
		        throw new System.NullReferenceException()
		    endif
            
		    return iEnumerable
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Collections.Generic.IEnumerable`1<TValue> GetValuesWithAttribute(System.Type attributeType, System.Collections.Generic.IEnumerable`1<TValue> allValues)

		if ( == 1)
		endif
        
		  = new ()
		  = attributeType.
		attributeType. = attributeType
		  = attributeType.

		if ( != 1)
            goto INSN_181951304
        endif

		INSN_181951304:
		  = new ()
		  = attributeType.

		System.Collections.Generic.IEnumerator`1<TValue> enumerator = allValues.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: SlowTypeLookupForBuilds
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>> dictionary = new System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>>()

		dictionary..ctor()
		 += 8
		SlowTypeLookupForBuilds._AllDomainTypes = dictionary
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>>()

		dictionary2..ctor()
		 += 16
		SlowTypeLookupForBuilds._AllDomainTypes = dictionary2
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.FieldInfo>> dictionary3 = new System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.FieldInfo>>()

		dictionary3..ctor()
		 += 24
		SlowTypeLookupForBuilds._AllDomainTypes = dictionary3
		System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.MethodInfo>> dictionary4 = new System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.MethodInfo>>()

		dictionary4..ctor()
		 += 32
		SlowTypeLookupForBuilds._AllDomainTypes = dictionary4


