Type: SystemMemoryDumper


	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Void GetFieldsIncludeBaseTypes(System.Type type, System.Collections.Generic.List`1<System.Reflection.FieldInfo> fields)
		ulong local3 = 0

		System.Boolean boolean = type.Equals(local3) //(Object obj)

		if (boolean != False)
            goto INSN_184BBA77E
        endif
		System.Type[] uNITY_SYSTEM_TYPES = ProjectM.SystemMemoryDumper.UNITY_SYSTEM_TYPES

		System.Boolean boolean2 = System.Linq.Enumerable.Contains<System.Type>(uNITY_SYSTEM_TYPES, type) //(IEnumerable`1 source, TSource value)

		if (boolean2 != False)
            goto INSN_184BBA77E
        endif

		System.Reflection.FieldInfo[] fields = type.GetFields(54) //(BindingFlags bindingAttr)

		fields.AddRange(fields) //(IEnumerable`1 collection)

		System.Type baseType = type.BaseType
		endwhile
    
		goto INSN_184BBA690
    

		INSN_184BBA77E:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Void Dump(Unity.Entities.World world, System.Boolean alsoLogToConsole)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item> list = new System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item>()

		list..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		System.Type type = local3.GetType()
		System.Collections.Generic.List`1<System.Reflection.FieldInfo> list2 = new System.Collections.Generic.List`1<System.Reflection.FieldInfo>()

		list2..ctor()

		ProjectM.SystemMemoryDumper.GetFieldsIncludeBaseTypes(type, list2) //(Type type, List`1 fields)

		System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)
		    ulong local17 = 0

		    System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item> list3 = ProjectM.SystemMemoryDumper.AnalyzeField(local3, local3, local17) //(FieldInfo field, Object parentInstance, Int32 depth)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 != False)

		        System.String string = type.ToString()

		        local3.AddToPath(string) //(String s)

		        list.Add(local3) //(T item)
		    endif
            
		    local4 += 1

		    .Dispose()

		    if (constant79 != 0)
                goto INSN_184BBA5E1
            endif

		    if (local4 != 0)
		        System.Int32 -1 = 4294967295

		        if ( == 153)
		        endif
                
		        local4 += 1

		        .Dispose()

		        if (constant86 != 0)
                    goto INSN_184BBA5F1
                endif

		        if (local4 != 0)
		            System.Int32 -1 = 4294967295

		            if ( == 178)
		                local29 += 1
		                ulong local31 = 0

		                .Dispose()

		                if (constant93 != 0)
                            goto INSN_184BBA606
                        endif

		                if (local29 == 0)
                            goto INSN_184BBA2B9
                        endif
		                System.Int32 local32 = local29 - 1

		                INSN_184BBA2B9:
		                System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		                stringBuilder..ctor()
		                System.Func`2<ProjectM.SystemMemoryDumper/Item,System.Int32> <>9__8_0 = ProjectM.SystemMemoryDumper/<>c.<>9__8_0

		                if (<>9__8_0 != 0)
                            goto INSN_184BBA379
                        endif
		                ProjectM.SystemMemoryDumper/<>c <>c = ProjectM.SystemMemoryDumper/<>c.<>9
		                System.Func`2<ProjectM.SystemMemoryDumper/Item,System.Int32> func = new System.Func`2<ProjectM.SystemMemoryDumper/Item,System.Int32>()

		                func..ctor(<>c, {'<Dump>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		                 += 8
		                ProjectM.SystemMemoryDumper/<>c.<>9 = func

		                INSN_184BBA379:

		                System.Linq.IOrderedEnumerable`1<ProjectM.SystemMemoryDumper/Item> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<ProjectM.SystemMemoryDumper/Item, System.Int32>(list, func) //(IEnumerable`1 source, Func`2 keySelector)

		                if (iOrderedEnumerable == 0)
                            goto INSN_184BBA47D
                        endif

		                if (local31 < local41)
		                    local31 += local31

		                    if (local31 == local41)
                                goto INSN_184BBA466
                            endif
		                    local31 += 1
		                endif
                        
		                  = iOrderedEnumerable.

		                [instruction error - managed method being called is null]

		                System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine()
		            endwhile
                    
		            goto INSN_184BBA61B
                    
		             += constant128
		            stringBuilder2 += constant125

		            INSN_184BBA47D:

		            if (iOrderedEnumerable == 0)
                        goto INSN_184BBA4B2
                    endif

		            INSN_184BBA4B2:

		            if (constant130 != 0)
                        goto INSN_184BBA621
                    endif

		            System.String string2 = stringBuilder.ToString()

		            System.String string3 = System.String.Concat()

		            System.String dumpFilePath = ProjectM.DebugUtilities.GetDumpFilePath(string3) //(String name)

		            System.IO.File.WriteAllText(dumpFilePath, string2) //(String path, String contents)

		            if ( == 0)
                        goto INSN_184BBA54B
                    endif

		            UnityEngine.Debug.Log(string2) //(Object message)

		            INSN_184BBA54B:

		            System.String string4 = System.String.Concat("System memory analysis written to: ", dumpFilePath) //(String str0, String str1)

		            UnityEngine.Debug.Log(string4) //(Object message)
		            ulong local57 = 0

		            System.String tempPath = System.IO.Path.GetTempPath()

		            UnityEngine.Application.OpenURL(tempPath) //(String url)
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184BBA5E1:
		            throw new System.NullReferenceException()

		            INSN_184BBA5F1:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184BBA606:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184BBA61B:
		            throw new System.NullReferenceException()

		            INSN_184BBA621:



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item> AnalyzeField(System.Reflection.FieldInfo field, System.Object parentInstance, System.Int32 depth)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ComponentSystemBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Type fieldType = field.FieldType

		System.Boolean isAssignableFrom = typeFromHandle.IsAssignableFrom(fieldType) //(Type c)

		if (isAssignableFrom == False)

		    System.Type fieldType2 = field.FieldType

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'EntityQuery' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean = fieldType2.Equals(typeFromHandle2) //(Type o)

		    if (boolean == False)

		        System.Type fieldType3 = field.FieldType

		        System.Boolean isPrimitive = fieldType3.IsPrimitive

		        if (isPrimitive == False)
		            System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item> list = new System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item>()

		            list..ctor()

		            System.Object value = field.GetValue(parentInstance) //(Object obj)

		            if (value != 0)

		                System.Type fieldType4 = field.FieldType

		                System.Boolean isGenericType = fieldType4.IsGenericType

		                if (isGenericType != False)

		                    ProjectM.SystemMemoryDumper/Item item = ProjectM.SystemMemoryDumper.AnalyzeGenericField(field, value) //(FieldInfo field, Object fieldInstance)

		                    if (item == 0)
		                    else

		                        list.Add(item) //(T item)

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        System.String string = System.String.Concat()
		                        ProjectM.SystemMemoryDumper/Item item2 = new ProjectM.SystemMemoryDumper/Item()
		                        ulong local26 = 0

		                        item2..ctor()

		                        list.Add(item2) //(T item)
		                    else

		                        System.Type fieldType5 = field.FieldType

		                        System.String fullName = fieldType5.FullName

		                        System.Boolean boolean2 = fullName.StartsWith("ProjectM") //(String value)

		                        if (boolean2 != False)

		                            System.Type fieldType6 = field.FieldType

		                            System.Reflection.FieldInfo[] fields = fieldType6.GetFields(52) //(BindingFlags bindingAttr)

		                            if (local4 < fields.Length)
		                                System.Reflection.FieldInfo fieldInfo = fields[local4]
		                                 += 1

		                                System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item> list2 = ProjectM.SystemMemoryDumper.AnalyzeField()

		                                System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		                                System.Boolean boolean3 = .MoveNext()

		                                if (boolean3 == False)
                                            goto INSN_184BB8CEA
                                        endif

		                                System.String name = field.Name

		                                local3.AddToPath(name) //(String s)

		                                list.Add(local3) //(T item)

		                                INSN_184BB8CEA:
		                                local4 += 1

		                                .Dispose()

		                                if (constant106 != 0)
                                            goto INSN_184BB8E02
                                        endif

		                                if (local4 == 0)
                                            goto INSN_184BB8D5A
                                        endif
		                                System.Int32 -1 = 4294967295

		                                INSN_184BB8D5A:
		                                local4 += 1
		                            endif
                                    
		                        else
		                        endif
                                
		                        System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item> eMPTY_ITEM_LIST = ProjectM.SystemMemoryDumper.EMPTY_ITEM_LIST
		                    endif
                            
		                    return eMPTY_ITEM_LIST
		                    throw new System.NullReferenceException()
		                    throw new System.NullReferenceException()

		                    INSN_184BB8E02:



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static ProjectM.SystemMemoryDumper/Item AnalyzeGenericField(System.Reflection.FieldInfo field, System.Object fieldInstance)

		System.Type fieldType = field.FieldType

		System.Type genericTypeDefinition = fieldType.GetGenericTypeDefinition()

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'NativeQueue`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = genericTypeDefinition.Equals(typeFromHandle) //(Object obj)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'NativeArray`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean2 = genericTypeDefinition.Equals(typeFromHandle2) //(Object obj)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'NativeList`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean3 = genericTypeDefinition.Equals(typeFromHandle3) //(Object obj)

		if (boolean3 == False)

		    System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'NativeMultiHashMap`2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isOfType = ProjectM.SystemMemoryDumper.IsOfType(genericTypeDefinition, typeFromHandle4) //(Type a, Type b)

		    System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'NativeHashSet`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isOfType2 = ProjectM.SystemMemoryDumper.IsOfType(genericTypeDefinition, typeFromHandle5) //(Type a, Type b)

		    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'NativeHashMap`2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean isOfType3 = ProjectM.SystemMemoryDumper.IsOfType(genericTypeDefinition, typeFromHandle6) //(Type a, Type b)

		    System.Type fieldType2 = field.FieldType
		    System.String cAPACITY_STRING = ProjectM.SystemMemoryDumper.CAPACITY_STRING

		    System.Reflection.PropertyInfo property = fieldType2.GetProperty(cAPACITY_STRING) //(String name)

		    System.Object value = property.GetValue(fieldInstance) //(Object obj)
		    local35 = value

		    System.Type fieldType3 = field.FieldType

		    System.Type[] genericArguments = fieldType3.GetGenericArguments()
		    System.Int32 length = genericArguments.Length
		    System.Type local39 = genericArguments[0]

		    if (isOfType2 != False)

		        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Boolean' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    else
		        System.Type local42 = genericArguments[1]
		    endif
            

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(local39) //(Type type)

		    System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(local42) //(Type type)

		    System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Int32>()
		    System.Int32 local49 = int32 * local35
		    System.Int32 64 = 64

		    System.Int32 int324 = Unity.Collections.CollectionHelper.Align(local49, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		    System.Int32 64 = 64
		    local49 = int322

		    System.Int32 int325 = Unity.Collections.CollectionHelper.Align(local49, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		    int322 = int325
		    System.Int32 64 = 64
		    local49 = int323

		    System.Int32 int326 = Unity.Collections.CollectionHelper.Align(local49, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		    local49 = int326
		    System.Int32 64 = 64

		    System.Int32 int327 = Unity.Collections.CollectionHelper.Align(local49, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		    int327 += int324
		    int327 += local49
		    int327 += int322

		    System.Int32 int328 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf()
		    int324 = int328

		    System.Int32 int329 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf()
		    int323 = int329

		    if ( != 0)
                goto INSN_184BB94A1
            endif
		    ulong local64 = 0

		    if (isOfType2 != False)
                goto INSN_184BB947A
            endif

		    System.String string = System.String.Format("capacity: {0}, key size: {1}, value size: {2}", local61, local62, local63) //(String format, Object arg0, Object arg1, Object arg2)
		    ProjectM.SystemMemoryDumper/Item item = new ProjectM.SystemMemoryDumper/Item()

		    INSN_184BB947A:

		    System.String string2 = System.String.Format("capacity: {0}, key size: {1}, value size: {2} (always bool for hash sets)", local61, local62, local63) //(String format, Object arg0, Object arg1, Object arg2)
		    ProjectM.SystemMemoryDumper/Item item2 = new ProjectM.SystemMemoryDumper/Item()

		    INSN_184BB94A1:

		    System.Type fieldType4 = field.FieldType
		    System.String cOUNT_STRING = ProjectM.SystemMemoryDumper.COUNT_STRING

		    System.Reflection.MethodInfo method = fieldType4.GetMethod(cOUNT_STRING) //(String name)

		    System.Object object = method.Invoke()
		    System.Int64 local76 = 4
		    local77 = object
		    System.Object[] local78 = new System.Object[4]
		    local78[0] = local79
		    local78[1] = local80
		    local78[2] = local81
		    local78[3] = local82

		    System.String string3 = System.String.Format("capacity: {0}, key size: {1}, value size: {2}, count: {3}", local78) //(String format, Object[] args)
		    ProjectM.SystemMemoryDumper/Item item3 = new ProjectM.SystemMemoryDumper/Item()
		else

		    System.Type fieldType5 = field.FieldType
		    System.String lENGTH_STRING = ProjectM.SystemMemoryDumper.LENGTH_STRING

		    System.Reflection.PropertyInfo property2 = fieldType5.GetProperty(lENGTH_STRING) //(String name)

		    System.Object value2 = property2.GetValue(fieldInstance) //(Object obj)
		    local93 = value2

		    System.Type fieldType6 = field.FieldType
		    System.String cAPACITY_STRING2 = ProjectM.SystemMemoryDumper.CAPACITY_STRING

		    System.Reflection.PropertyInfo property3 = fieldType6.GetProperty(cAPACITY_STRING2) //(String name)

		    System.Object value3 = property3.GetValue(fieldInstance) //(Object obj)
		    local100 = value3

		    System.Type fieldType7 = field.FieldType
		    ulong local103 = 0

		    System.Int32 int3210 = ProjectM.SystemMemoryDumper.SizeOfGenericArgument(fieldType7, local103) //(Type type, Int32 index)
		    System.Int64 local105 = 4
		    System.Object[] local106 = new System.Object[4]

		    if (local107 != 0)

		        if (local107 == 0)
                    goto INSN_184BB9BB3
                endif
		    endif
            
		    local106[0] = local107

		    if (local108 == 0)
                goto INSN_184BB98A6
            endif

		    if (local108 == 0)
                goto INSN_184BB9BD3
            endif

		    INSN_184BB98A6:
		    local106[1] = local108

		    if (local109 == 0)
                goto INSN_184BB98F2
            endif

		    if (local109 == 0)
                goto INSN_184BB9BF3
            endif

		    INSN_184BB98F2:
		    local106[2] = local109
		    System.Int32 local110 = int3210 * local93

		    if (local111 == 0)
                goto INSN_184BB9944
            endif

		    if (local111 == 0)
                goto INSN_184BB9C13
            endif

		    INSN_184BB9944:
		    local106[3] = local111

		    System.String string4 = System.String.Format("capacity: {0}, length: {1}, size per element: {2}, used size: {3}", local106) //(String format, Object[] args)
		    ProjectM.SystemMemoryDumper/Item item4 = new ProjectM.SystemMemoryDumper/Item()
		    System.Int32 local115 = int3210 * local100
		    ulong local116 = 0
		endif
        

		item4..ctor(field, local115, string4) //(FieldInfo rootField, Int32 size, String info)
		return item4

		if (constant243 == 0)
            goto INSN_184BB9A00
        endif
		 += 8

		INSN_184BB9A00:
		System.String lENGTH_STRING2 = ProjectM.SystemMemoryDumper.LENGTH_STRING

		System.Type fieldType8 = field.FieldType

		System.Reflection.PropertyInfo property4 = fieldType8.GetProperty(lENGTH_STRING2) //(String name)

		System.Object value4 = property4.GetValue(local100) //(Object obj)
		local123 = value4

		System.Type fieldType9 = field.FieldType
		ulong local126 = 0

		System.Int32 int3211 = ProjectM.SystemMemoryDumper.SizeOfGenericArgument(fieldType9, local126) //(Type type, Int32 index)

		System.String string5 = System.String.Format("length: {0}, size per element: {1}", local128, local129) //(String format, Object arg0, Object arg1)
		ProjectM.SystemMemoryDumper/Item item5 = new ProjectM.SystemMemoryDumper/Item()
		System.Int32 local133 = int3211 * local123
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Int32 InvokeCountMethod(System.Type type, System.Object instance)
		System.String cOUNT_STRING = ProjectM.SystemMemoryDumper.COUNT_STRING

		System.Reflection.MethodInfo method = type.GetMethod(cOUNT_STRING) //(String name)

		System.Object object = method.Invoke()
		local8 = object
		return local8
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Int32 CalculateHashMapSize(System.Int32 length, System.Type keyType, System.Type valueType)

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(keyType) //(Type type)

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(valueType) //(Type type)

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<System.Int32>()
		System.Int32 local9 = int32 * length
		System.Int32 64 = 64

		System.Int32 int324 = Unity.Collections.CollectionHelper.Align(local9, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		System.Int32 local12 = int322 * length
		System.Int32 64 = 64
		local9 = local12

		System.Int32 int325 = Unity.Collections.CollectionHelper.Align(local9, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		System.Int32 local15 = int323 * length
		local12 = int325
		System.Int32 64 = 64
		local9 = local15

		System.Int32 int326 = Unity.Collections.CollectionHelper.Align(local9, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		local9 = int326
		System.Int32 64 = 64

		System.Int32 int327 = Unity.Collections.CollectionHelper.Align(local9, 64) //(Int32 size, Int32 alignmentPowerOfTwo)
		int327 += int324
		int327 += local9
		int327 += local12
		return int327



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Boolean IsOfType(System.Type a, System.Type b)

		System.Boolean boolean = a.Equals(b) //(Object obj)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Int32 SizeOfGenericArgument(System.Type type, System.Int32 index)

		System.Type[] genericArguments = type.GetGenericArguments()
		System.Type type = genericArguments[index]

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(type) //(Type type)
		return int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Int32 SizeOf(System.Type type)

		System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(type) //(Type type)
		return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemMemoryDumper
	static System.Void .cctor()
		ProjectM.SystemMemoryDumper.LENGTH_STRING = "Length"
		 += 8
		ProjectM.SystemMemoryDumper.LENGTH_STRING = "Count"
		 += 16
		ProjectM.SystemMemoryDumper.LENGTH_STRING = "Capacity"
		System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item> list = new System.Collections.Generic.List`1<ProjectM.SystemMemoryDumper/Item>()

		list..ctor()
		 += 24
		ProjectM.SystemMemoryDumper.LENGTH_STRING = list
		System.Int64 local1 = 2
		System.Type[] local2 = new System.Type[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SystemBase' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		if (typeFromHandle != 0)

		    if (typeFromHandle == 0)
                goto INSN_184BBAB9D
            endif
		endif
        
		local2[0] = typeFromHandle

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'ComponentSystem' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		if (typeFromHandle2 == 0)
            goto INSN_184BBAB5B
        endif

		if (typeFromHandle2 == 0)
            goto INSN_184BBABBD
        endif

		INSN_184BBAB5B:
		local2[1] = typeFromHandle2
		 += 32
		ProjectM.SystemMemoryDumper.LENGTH_STRING = local2
		throw new System.NullReferenceException()

		INSN_184BBAB9D:

		INSN_184BBABBD:


