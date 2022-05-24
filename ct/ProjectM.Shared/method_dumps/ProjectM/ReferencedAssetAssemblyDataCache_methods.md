Type: ReferencedAssetAssemblyDataCache


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache
	static System.Boolean TryGetReferenceData(System.Type type, ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData& coreTypeDefinition)
		ulong local2 = 0

		ProjectM.ReferencedAssetAssemblyDataCache.VerifyInitialized()
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData> _TypesWithReferences = ProjectM.ReferencedAssetAssemblyDataCache._TypesWithReferences

		System.Boolean boolean = _TypesWithReferences.TryGetValue()
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache
	static System.Void VerifyInitialized()
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData> dictionary = new System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData>()

		dictionary..ctor()

		System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> fieldsWithAttribute = ProjectM.ReferencedAssetAssemblyDataCache.GetFieldsWithAttribute<ProjectM.ReferencedAssetAttribute>()
		System.Func`2<System.Reflection.FieldInfo,System.Type> <>9__5_0 = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9__5_0

		if (<>9__5_0 == 0)
		    ProjectM.ReferencedAssetAssemblyDataCache/<>c <>c = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9
		    System.Func`2<System.Reflection.FieldInfo,System.Type> func = new System.Func`2<System.Reflection.FieldInfo,System.Type>()

		    func..ctor(<>c, {'<VerifyInitialized>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9 = func
		endif
        

		System.Collections.Generic.IEnumerable`1<System.Linq.IGrouping`2<TKey,TSource>> iEnumerable = System.Linq.Enumerable.GroupBy<System.Reflection.FieldInfo, System.Type>(fieldsWithAttribute, <>9__5_0) //(IEnumerable`1 source, Func`2 keySelector)

		if (iEnumerable != 0)

		    System.Boolean boolean = dictionary.TryGetValue()

		    if (boolean == False)
		        ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData typeReferenceData = new ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData()

		        typeReferenceData..ctor()
		        throw new System.NullReferenceException()
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.ReferencedAssetInternal/ReferencedAssetData> list = new System.Collections.Generic.List`1<ProjectM.ReferencedAssetInternal/ReferencedAssetData>()

		    list..ctor()

		    if (list == 0)
                goto INSN_182BDA40D
            endif

		    System.Int32 int32 = list.System.Collections.IList.Add()

		    System.Boolean isEnumerableNonAsset = ProjectM.UnityReflectionUtilities.IsEnumerableNonAsset()

		    System.Int32 int322 = list.System.Collections.IList.Add()

		    System.Boolean isAssetType = ProjectM.UnityReflectionUtilities.IsAssetType()

		    if (isAssetType == False)

		        if (isEnumerableNonAsset == False)
		            System.Int64 local36 = 5
		            System.String[] local37 = new System.String[5]
		            local37[0] = "[ReferencedAsset] on field "

		            list.RemoveAt()
		            local37[1] = constant126
		            local37[2] = " in type "

		            System.Int32 count = list.Count

		            System.Char char = count.System.IConvertible.ToChar()
		            local37[3] = char
		            local37[4] = " can only be put on fields of type UnityEngine.Object, WeakAssetReference or on IEnumerable collections of UnityEngine.Object"

		            System.String string = System.String.Concat(local37) //(String[] values)

		            UnityEngine.Debug.LogError(string) //(Object message)
		        endwhile
                
		        goto INSN_182BDB659
                

		        ProjectM.ReferencedAssetAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.ReferencedAssetAttribute>()

		        if (constant126 == 0)
                    goto INSN_182BDA229
                endif

		        INSN_182BDA229:

		        System.String string2 = char.ToString()

		        System.Boolean isWeakAssetReference = ProjectM.UnityReflectionUtilities.IsWeakAssetReference()

		        if (isWeakAssetReference == False)
                    goto INSN_182BDA3AA
                endif

		        if (customAttribute.ConvertToEntity != 0)
                    goto INSN_182BDA267
                endif

		        INSN_182BDA267:
		        System.Int64 local48 = 5
		        System.String[] local49 = new System.String[5]
		        local49[0] = "[ReferencedAsset] on field "

		        System.SByte sByte = char.System.IConvertible.ToSByte()
		        local49[1] = sByte
		        local49[2] = " in type "

		        System.Byte byte = char.System.IConvertible.ToByte()

		        System.Char char2 = byte.System.IConvertible.ToChar()
		        char = char2
		        local49[3] = char
		        char2 = char
		        local49[4] = " is put on a WeakAssetReference, and is also tagged to ConvertToEntity. That is not supported."

		        System.String string3 = System.String.Concat(local49) //(String[] values)

		        INSN_182BDA3AA:
		        System.Char m_firstChar = string3.m_firstChar
		        ProjectM.ReferencedAssetInternal/ReferencedAssetData referencedAssetData = new ProjectM.ReferencedAssetInternal/ReferencedAssetData()

		        referencedAssetData..ctor()

		        list.Add(referencedAssetData) //(T item)

		        INSN_182BDA40D:
		        local8 += 1

		        if (list == 0)
                    goto INSN_182BDA48C
                endif

		        INSN_182BDA48C:

		        if (local8 != 0)
                    goto INSN_182BDB65F
                endif

		        if (local8 == 0)
                    goto INSN_182BDA4BA
                endif
		        System.Int32 -1 = 4294967295

		        INSN_182BDA4BA:
		          = local1.

		        .AddRange(list) //(IEnumerable`1 collection)
		    endwhile
            
		    goto INSN_182BDB67D
            
		    local63 += 1

		    if (iEnumerable == 0)
                goto INSN_182BDA550
            endif

		    INSN_182BDA550:

		    if (local62 != 0)
                goto INSN_182BDB683
            endif

		    if (local63 == 0)
                goto INSN_182BDA57E
            endif
		    System.Int32 local66 = local63 - 1

		    INSN_182BDA57E:

		    System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> fieldsWithAttribute2 = ProjectM.ReferencedAssetAssemblyDataCache.GetFieldsWithAttribute<ProjectM.ReferenceInHierarchyAttribute>()
		    System.Func`2<System.Reflection.FieldInfo,System.Type> <>9__5_1 = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9__5_1

		    if (<>9__5_1 != 0)
                goto INSN_182BDA63C
            endif
		    ProjectM.ReferencedAssetAssemblyDataCache/<>c <>c2 = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9
		    System.Func`2<System.Reflection.FieldInfo,System.Type> func2 = new System.Func`2<System.Reflection.FieldInfo,System.Type>()

		    func2..ctor(<>c2, {'<VerifyInitialized>b__5_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 16
		    ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9 = func2

		    INSN_182BDA63C:

		    System.Collections.Generic.IEnumerable`1<System.Linq.IGrouping`2<TKey,TSource>> iEnumerable2 = System.Linq.Enumerable.GroupBy<System.Reflection.FieldInfo, System.Type>(fieldsWithAttribute2, func2) //(IEnumerable`1 source, Func`2 keySelector)

		    if (iEnumerable2 != 0)

		        System.Boolean boolean2 = dictionary.TryGetValue()

		        if (boolean2 == False)
		            ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData typeReferenceData2 = new ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData()

		            typeReferenceData2..ctor()
		            throw new System.NullReferenceException()
		        endif
                
		        System.Collections.Generic.List`1<ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData> list2 = new System.Collections.Generic.List`1<ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData>()

		        list2..ctor()

		        if (list2 == 0)
                    goto INSN_182BDAB53
                endif

		        System.Int32 int323 = list2.System.Collections.IList.Add()

		        System.Boolean isEnumerableNonAsset2 = ProjectM.UnityReflectionUtilities.IsEnumerableNonAsset()

		        System.Int32 int324 = list2.System.Collections.IList.Add()

		        System.Boolean isGameObjectOrComponentType = ProjectM.UnityReflectionUtilities.IsGameObjectOrComponentType()

		        if (isGameObjectOrComponentType == False)

		            if (isEnumerableNonAsset2 == False)
		                System.Int64 local93 = 5
		                System.String[] local94 = new System.String[5]
		                local94[0] = "[ReferenceInHierarchy] on field "

		                list2.RemoveAt()
		                local94[1] = constant257
		                local94[2] = " in type "

		                System.Int32 count2 = list2.Count

		                System.Char char3 = count2.System.IConvertible.ToChar()
		                local94[3] = char3
		                local94[4] = " can only be put on fields of types Component, MonoBehaviour, GameObject or on IEnumerable collections of previously mentioned types."

		                System.String string4 = System.String.Concat(local94) //(String[] values)

		                UnityEngine.Debug.LogError(string4) //(Object message)
		            endwhile
                    
		            goto INSN_182BDB74E
                    

		            if (string4 == 0)
                        goto INSN_182BDA992
                    endif
		        endif
                

		        INSN_182BDA992:

		        System.Int32 int325 = list2.System.Collections.IList.Add()

		        System.Boolean isWeakAssetReference2 = ProjectM.UnityReflectionUtilities.IsWeakAssetReference()

		        if (isWeakAssetReference2 != False)
                    goto INSN_182BDAA10
                endif

		        ProjectM.ReferenceInHierarchyAttribute customAttribute2 = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.ReferenceInHierarchyAttribute>()
		        ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData referenceInHierarchyAssetData = new ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData()

		        referenceInHierarchyAssetData..ctor()

		        list2.Add(referenceInHierarchyAssetData) //(T item)

		        INSN_182BDAA10:
		        System.Int64 local107 = 5
		        System.String[] local108 = new System.String[5]
		        local108[0] = "[ReferenceInHierarchy] on field "

		        list2.RemoveAt()
		        local108[1] = constant296
		        local108[2] = " in type "

		        System.Int32 count3 = list2.Count

		        System.Char char4 = count3.System.IConvertible.ToChar()
		        local108[3] = char4
		        local108[4] = " can not be put on WeakAssetReference-fields."

		        System.String string5 = System.String.Concat(local108) //(String[] values)

		        INSN_182BDAB53:
		        local66 += 1

		        if (list2 == 0)
                    goto INSN_182BDABC2
                endif

		        INSN_182BDABC2:

		        if (local62 != 0)
                    goto INSN_182BDB754
                endif

		        if (local66 == 0)
                    goto INSN_182BDABE8
                endif
		        System.Int32 local115 = local66 - 1
		        if ( == 846) local66 = local115

		        INSN_182BDABE8:
		          = local3.

		        local115.AddRange(list2) //(IEnumerable`1 collection)
		    endwhile
            
		    goto INSN_182BDB772
            
		    local66 += 1

		    if (iEnumerable2 == 0)
                goto INSN_182BDAC79
            endif

		    INSN_182BDAC79:

		    if (local62 != 0)
                goto INSN_182BDB778
            endif

		    if (local66 == 0)
                goto INSN_182BDAC9F
            endif
		    System.Int32 local118 = local66 - 1
		    local66 = local118
		    if ( == 883) local66 = local118

		    INSN_182BDAC9F:

		    System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> fieldsWithAttribute3 = ProjectM.ReferencedAssetAssemblyDataCache.GetFieldsWithAttribute<ProjectM.NestedReferencedAssetAttribute>()
		    System.Func`2<System.Reflection.FieldInfo,System.Type> <>9__5_2 = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9__5_2

		    if (<>9__5_2 != 0)
                goto INSN_182BDAD55
            endif
		    ProjectM.ReferencedAssetAssemblyDataCache/<>c <>c3 = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9
		    System.Func`2<System.Reflection.FieldInfo,System.Type> func3 = new System.Func`2<System.Reflection.FieldInfo,System.Type>()

		    func3..ctor(<>c3, {'<VerifyInitialized>b__5_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 24
		    ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9 = func3

		    INSN_182BDAD55:

		    System.Collections.Generic.IEnumerable`1<System.Linq.IGrouping`2<TKey,TSource>> iEnumerable3 = System.Linq.Enumerable.GroupBy<System.Reflection.FieldInfo, System.Type>(fieldsWithAttribute3, func3) //(IEnumerable`1 source, Func`2 keySelector)

		    if (iEnumerable3 == 0)
                goto INSN_182BDB005
            endif



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache
	static System.Void ExpandDerivedTypes(System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData> requiredPrefabLinks)
		ulong local2 = 0
		ulong local3 = 0

		System.Collections.Generic.Dictionary`2/ValueCollection<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData> values = requiredPrefabLinks.Values

		System.Collections.Generic.List`1<ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData> list = System.Linq.Enumerable.ToList<ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData>(values) //(IEnumerable`1 source)

		requiredPrefabLinks.Clear()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.

		    ProjectM.ReferencedAssetAssemblyDataCache.<ExpandDerivedTypes>g__GetOrAddReferences|6_0()
		      = local2.

		    System.Collections.Generic.IEnumerable`1<System.Type> typesDerivedFrom = SlowTypeLookupForBuilds.GetTypesDerivedFrom()

		    if (typesDerivedFrom != 0)

		        ProjectM.ReferencedAssetAssemblyDataCache.<ExpandDerivedTypes>g__GetOrAddReferences|6_0()
		    endwhile
            
		    goto INSN_182BD981E
            
		    local3 += 1

		    if (typesDerivedFrom == 0)
                goto INSN_182BD97BB
            endif

		    INSN_182BD97BB:

		    if (constant42 != 0)
                goto INSN_182BD9824
            endif

		    if (local3 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 98)
		        endif
                

		        .Dispose()

		        if (constant49 != 0)
                    goto INSN_182BD9839
                endif
		        return

		        INSN_182BD981E:
		        throw new System.NullReferenceException()

		        INSN_182BD9824:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182BD9839:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache
	static System.Collections.Generic.IEnumerable`1<System.Type> GetTypesDerivedFrom(System.Type type)

		System.Collections.Generic.IEnumerable`1<System.Type> typesDerivedFrom = SlowTypeLookupForBuilds.GetTypesDerivedFrom(type, True) //(Type type, Boolean cacheResult)
		return typesDerivedFrom



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache
	static System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> GetFieldsWithAttribute()

		[instruction error - managed method being called is null]
		return SlowTypeLookupForBuilds



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache
	static ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData BuildAndValidateReference(ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData reference)
		ulong local1 = 0

		if (reference != 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local2 = 0

		    if (reference == 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( == ReferenceInHierarchyAssetData)
		        else
		            ulong local3 = 0
		        endif
                

		        if (reference != 0)
                    goto INSN_182BD93AF
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != NestedReferencedAssetData)
                    goto INSN_182BD9112
                endif

		        INSN_182BD9112:
		        ulong local4 = 0

		        if (reference == 0)
                    goto INSN_182BD9478
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( != NestedReferencedAssetData)
                    goto INSN_182BD913F
                endif

		        INSN_182BD913F:
		        ulong local5 = 0
		          = reference.
		          = local5.
		        ulong local7 = 0

		        System.Boolean isEnumerableNonAsset = ProjectM.UnityReflectionUtilities.IsEnumerableNonAsset(local5, local7, local1) //(Type type, Boolean allowOnlyAssetEnumerable, Type& enumerableType)

		        if (isEnumerableNonAsset != False)
                    goto INSN_182BD91A1
                endif
		          = isEnumerableNonAsset.

		        INSN_182BD91A1:

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Object' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(local1) //(Type c)

		        if (isAssignableFrom != False)
                    goto INSN_182BD9241
                endif
		          = reference.
		          = reference.
		        ProjectM.ReferencedAssetInternal/NestedReferencedAssetData nestedReferencedAssetData = new ProjectM.ReferencedAssetInternal/NestedReferencedAssetData()

		        nestedReferencedAssetData..ctor()
		        return nestedReferencedAssetData

		        INSN_182BD9241:
		        System.String[] local13 = new System.String[5]
		        local13[0] = "[NestedReferencedAsset] on field "
		        System.String local14 = local13[52]
		        local13[1] = local13
		        local13[2] = " in type "
		        System.String local15 = local13[54]

		        System.Char char = local13.System.IConvertible.ToChar()
		        local13[3] = char
		        local13[4] = " can not reference anything inheriting from UnityEngine.Object. They will handle their own references, if they hold any. Did you intend to use [ReferencedAsset]?"

		        System.String string = System.String.Concat(local13) //(String[] values)
		        ulong local19 = 0

		        UnityEngine.Debug.LogError(string) //(Object message)

		        INSN_182BD93AF:
		          = local19.

		        if ( != Object)
                    goto INSN_182BD93C6
                endif

		        INSN_182BD93C6:
		        ulong local21 = 0
		          = string.
		        UnityEngine.Object object = new UnityEngine.Object()

		        [instruction error - managed method being called is null]
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != ReferencedAssetData)
                goto INSN_182BD941C
            endif

		    INSN_182BD941C:
		    ulong local25 = 0
		      = reference.
		      = reference.
		      = reference.
		      = reference.
		    ProjectM.ReferencedAssetInternal/ReferencedAssetData referencedAssetData = new ProjectM.ReferencedAssetInternal/ReferencedAssetData()

		    referencedAssetData..ctor()
		    throw new System.NullReferenceException()
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor(local1) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache
	static System.Void <ExpandDerivedTypes>g__GetOrAddReferences|6_0(System.Type type, ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData originalTypeData, System.Collections.Generic.Dictionary`2<System.Type,ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData> target)

		System.Boolean boolean = target.TryGetValue()

		if (boolean == False)
		    ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData typeReferenceData = new ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData()

		    typeReferenceData..ctor(type) //(Type type)
		    throw new System.NullReferenceException()
		endif
        
		  = local3.
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData> references = originalTypeData.References

		target.AddRange(references) //(IEnumerable`1 collection)
		return
		throw new System.NullReferenceException()


