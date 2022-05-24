Type: EntityDebuggingUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static System.Void DumpEntity(Unity.Entities.World world, Unity.Entities.Entity entity, System.Boolean fullDump)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = world.EntityManager

		System.Boolean boolean = .Exists(entity) //(Entity entity)

		if (boolean != False)
		    System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		    stringBuilder..ctor()

		    Unity.Entities.EntityManager entityManager2 = world.EntityManager
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = .GetComponentTypes()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        Unity.Entities.ComponentType current = .Current

		        System.Type managedType = .GetManagedType()
		        ulong local22 = 0

		        System.Boolean boolean3 = managedType.Equals(local22) //(Object obj)

		        if (boolean3 == False)

		            System.String fullName = managedType.FullName

		            System.String string = System.String.Concat("[", fullName, "]") //(String str0, String str1, String str2)

		            System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)

		            System.Boolean isValueType = managedType.IsValueType

		            if (isValueType != False)

		                [instruction error - managed method being called is null]

		                if (isValueType == False)

		                    [instruction error - managed method being called is null]

		                    if (isValueType == False)

		                        [instruction error - managed method being called is null]

		                        if (isValueType == False)

		                            DumpToStringSettings customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<DumpToStringSettings>(managedType) //(MemberInfo element)

		                            if (customAttribute == 0)
                                        goto INSN_18116D9E9
                                    endif

		                            if (customAttribute.ExcludeByDefault == False)
                                        goto INSN_18116D9E9
                                    endif

		                            if (fullDump != False)
                                        goto INSN_18116D9E9
                                    endif

		                            INSN_18116D9E9:

		                            [instruction error - managed method being called is null]

		                            if (customAttribute != 0)
                                        goto INSN_18116DA86
                                    endif

		                            Unity.Entities.EntityManager entityManager3 = world.EntityManager

		                            System.Void* componentDataRawRO = UnsafeEntityManagerUtility.GetComponentDataRawRO()
		                            System.Collections.Generic.HashSet`1<System.Type> hashSet = new System.Collections.Generic.HashSet`1<System.Type>()

		                            hashSet..ctor()
		                            ulong local41 = 0

		                            ProjectM.EntityDebuggingUtility.PrintFields()

		                            System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(" ") //(String value)

		                            INSN_18116DA86:

		                            [instruction error - managed method being called is null]

		                            System.Byte* bufferDataRaw = UnsafeEntityManagerUtility.GetBufferDataRaw()

		                            System.String string2 = .ToString()

		                            System.String string3 = System.String.Concat("- Length ", string2) //(String str0, String str1)

		                            System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)

		                            while (local4 < )

		                                System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(managedType) //(Type type)
		                                int32 += bufferDataRaw

		                                System.String string4 = .ToString()

		                                System.String string5 = System.String.Concat("- Element ", string4) //(String str0, String str1)

		                                System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string5) //(String value)
		                                System.Collections.Generic.HashSet`1<System.Type> hashSet2 = new System.Collections.Generic.HashSet`1<System.Type>()

		                                hashSet2..ctor()
		                                System.Int64 local61 = 1

		                                ProjectM.EntityDebuggingUtility.PrintFields()
		                                local4 += 1
		                            endwhile
                                    
		                            goto INSN_18116DA5E
                                    
		                        else
		                        else
		                        else

		                            System.String string6 = System.String.Format("[FAILED COMPONENT {0}]", current) //(String format, Object arg0)
		                        endif
                                

		                        System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string6) //(String value)

		                        System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(" ") //(String value)
		                    endif
                            

		                    .Dispose()

		                    if (local68 != 0)
                                goto INSN_18116DCCE
                            endif
		                    throw new System.MissingMethodException()

		                    System.String string7 = stringBuilder.ToString()

		                    UnityEngine.Debug.Log(string7) //(Object message)
		                endif
                        
		                return
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()
		                throw new System.NullReferenceException()

		                INSN_18116DCCE:



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static System.Void PrintFields(System.Int32 indent, System.Text.StringBuilder sb, System.Byte* dataPtr, System.Collections.Generic.HashSet`1<System.Type> alreadyVisitedTypes, System.Type type)
		ulong local6 = 0

		System.Boolean boolean = alreadyVisitedTypes.Contains()

		if (boolean == False)

		    System.Boolean boolean2 = alreadyVisitedTypes.Add()

		    System.Boolean isValueType = .IsValueType

		    if (isValueType != False)
		          = isValueType.
		        System.Int32 52 = 52

		        if (local6 >= )
                    goto INSN_18116E2C0
                endif

		        if (indent > 0)
		            System.Int64 local11 = 32
		            ulong local13 = 0

		            System.String string = local13.CreateString(local11, indent) //(Char c, Int32 count)

		            System.Text.StringBuilder stringBuilder = sb.Append(string) //(String value)
		        endif
                

		        System.Char char = local6.System.IConvertible.ToChar()

		        System.String string2 = System.String.Concat()

		        System.Text.StringBuilder stringBuilder2 = sb.Append(string2) //(String value)

		        System.Int32 fieldOffset = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.GetFieldOffset(local6) //(FieldInfo field)

		        System.DateTime dateTime = local6.System.IConvertible.ToDateTime()

		        System.Boolean isPrimitive = dateTime.IsPrimitive

		        if (isPrimitive != False)
                    goto INSN_18116E29A
                endif

		        System.DateTime dateTime2 = local6.System.IConvertible.ToDateTime()

		        [instruction error - managed method being called is null]

		        if (constant39 != 0)
                    goto INSN_18116E276
                endif

		        System.DateTime dateTime3 = local6.System.IConvertible.ToDateTime()

		        [instruction error - managed method being called is null]

		        if (constant44 == 0)
                    goto INSN_18116E02C
                endif

		        System.DateTime dateTime4 = local6.System.IConvertible.ToDateTime()

		        [instruction error - managed method being called is null]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BlobAssetReference`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        [instruction error - managed method being called is null]

		        if (typeFromHandle == 0)
                    goto INSN_18116E02C
                endif

		        ProjectM.EntityDebuggingUtility.DumpBlobAsset()
		        ulong local34 = 0
		        local6 += 1
		    endwhile
            
		    goto INSN_18116E3F7
            

		    System.DateTime dateTime5 = local34.System.IConvertible.ToDateTime()

		    [instruction error - managed method being called is null]

		    if (constant61 == 0)
                goto INSN_18116E10B
            endif

		    System.DateTime dateTime6 = local34.System.IConvertible.ToDateTime()

		    [instruction error - managed method being called is null]

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'BlobArray`1' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    [instruction error - managed method being called is null]

		    if (typeFromHandle2 == 0)
                goto INSN_18116E10B
            endif

		    ProjectM.EntityDebuggingUtility.DumpBlobArray()
		    ulong local41 = 0
		    local6 += 1

		    INSN_18116E10B:

		    System.DateTime dateTime7 = local41.System.IConvertible.ToDateTime()

		    System.Boolean isPointer = dateTime7.IsPointer

		    if (isPointer != False)
                goto INSN_18116E23E
            endif

		    System.Boolean boolean3 = ProjectM.EntityDebuggingUtility.TrySpecialTypeHandling()

		    if (boolean3 != False)
                goto INSN_18116E1D2
            endif

		    System.DateTime dateTime8 = local41.System.IConvertible.ToDateTime()

		    System.Boolean isValueType2 = dateTime8.IsValueType

		    if (isValueType2 != False)
                goto INSN_18116E1E8
            endif

		    System.DateTime dateTime9 = local41.System.IConvertible.ToDateTime()

		    System.Char char2 = dateTime9.System.IConvertible.ToChar()

		    System.String string3 = System.String.Concat()

		    System.Text.StringBuilder stringBuilder3 = sb.AppendLine(string3) //(String value)

		    INSN_18116E1D2:
		    ulong local56 = 0
		    local6 += 1

		    INSN_18116E1E8:

		    System.Text.StringBuilder stringBuilder4 = sb.AppendLine(" ") //(String value)

		    System.DateTime dateTime10 = local56.System.IConvertible.ToDateTime()
		    ulong local60 = 0

		    ProjectM.EntityDebuggingUtility.PrintFields()
		    local6 += 1

		    INSN_18116E23E:

		    System.DateTime dateTime11 = isValueType.System.IConvertible.ToDateTime()

		    System.Char char3 = dateTime11.System.IConvertible.ToChar()

		    INSN_18116E276:

		    [instruction error - managed method being called is null]

		    INSN_18116E29A:

		    System.String string4 = char3.ToString()

		    ProjectM.EntityDebuggingUtility.PrintPrimitiveValue()
		    local6 += 1

		    INSN_18116E2C0:
		else
		endif
        

		System.Boolean boolean4 = .Remove()

		if (constant106 != 0)
            goto INSN_18116E402
        endif
		else

		if (indent > 0)
		    System.Int64 local68 = 32
		    ulong local70 = 0

		    System.String string5 = local70.CreateString(local68, indent) //(Char c, Int32 count)

		    System.Text.StringBuilder stringBuilder5 = sb.Append(string5) //(String value)
		endif
        
		  = boolean.

		System.String string6 = System.String.Concat()

		System.Text.StringBuilder stringBuilder6 = sb.AppendLine(string6) //(String value)
		endif
    
		return
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18116E3F7:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_18116E402:



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static System.Void AppendIndent(System.Int32 indent, System.Text.StringBuilder sb)

		if (indent > 0)
		    ulong local2 = 0

		    System.String string = local2.CreateString({'32' (constant value of type System.Char)}, indent) //(Char c, Int32 count)

		    System.Text.StringBuilder stringBuilder = sb.Append(string) //(String value)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static System.Boolean TrySpecialTypeHandling(System.Reflection.FieldInfo field, System.Byte* fieldPtr, System.Text.StringBuilder sb)
		ulong local3 = 0
		ulong local8 = 0

		System.Type fieldType = field.FieldType

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'FixedString32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = fieldType.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)

		    System.Type fieldType2 = field.FieldType

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'FixedString64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = fieldType2.Equals(typeFromHandle2) //(Object obj)

		    if (boolean2 == False)

		        System.Type fieldType3 = field.FieldType

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'FixedString128' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = fieldType3.Equals(typeFromHandle3) //(Object obj)

		        if (boolean3 == False)

		            System.Type fieldType4 = field.FieldType

		            System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'FixedString512' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean4 = fieldType4.Equals(typeFromHandle4) //(Object obj)

		            if (boolean4 == False)

		                System.Type fieldType5 = field.FieldType

		                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Entity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean5 = fieldType5.Equals(typeFromHandle5) //(Object obj)

		                if (boolean5 == False)

		                    System.Type fieldType6 = field.FieldType

		                    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'float2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean6 = fieldType6.Equals(typeFromHandle6) //(Object obj)

		                    if (boolean6 == False)

		                        System.Type fieldType7 = field.FieldType

		                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'float3' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        System.Boolean boolean7 = fieldType7.Equals(typeFromHandle7) //(Object obj)

		                        if (boolean7 == False)

		                            System.Type fieldType8 = field.FieldType

		                            System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'float4' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                            System.Boolean boolean8 = fieldType8.Equals(typeFromHandle8) //(Object obj)

		                            if (boolean8 == False)

		                                System.Type fieldType9 = field.FieldType

		                                System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'int2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                System.Boolean boolean9 = fieldType9.Equals(typeFromHandle9) //(Object obj)

		                                if (boolean9 == False)

		                                    System.Type fieldType10 = field.FieldType

		                                    System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'int3' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                    System.Boolean boolean10 = fieldType10.Equals(typeFromHandle10) //(Object obj)

		                                    if (boolean10 == False)

		                                        System.Type fieldType11 = field.FieldType

		                                        System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'int4' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                        System.Boolean boolean11 = fieldType11.Equals(typeFromHandle11) //(Object obj)

		                                        if (boolean11 == False)

		                                            System.Type fieldType12 = field.FieldType

		                                            System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'uint2' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                            System.Boolean boolean12 = fieldType12.Equals(typeFromHandle12) //(Object obj)

		                                            if (boolean12 == False)

		                                                System.Type fieldType13 = field.FieldType

		                                                System.Type typeFromHandle13 = System.Type.GetTypeFromHandle({'uint3' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                                System.Boolean boolean13 = fieldType13.Equals(typeFromHandle13) //(Object obj)

		                                                if (boolean13 == False)

		                                                    System.Type fieldType14 = field.FieldType

		                                                    System.Type typeFromHandle14 = System.Type.GetTypeFromHandle({'uint4' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                                    System.Boolean boolean14 = fieldType14.Equals(typeFromHandle14) //(Object obj)

		                                                    if (boolean14 == False)

		                                                        System.Type fieldType15 = field.FieldType

		                                                        System.Type typeFromHandle15 = System.Type.GetTypeFromHandle({'quaternion' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                                        System.Boolean boolean15 = fieldType15.Equals(typeFromHandle15) //(Object obj)

		                                                        if (boolean15 == False)
		                                                            return boolean15
		                                                        endif
                                                                

		                                                        Unity.Mathematics.quaternion quaternion = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.quaternion>()
		                                                    else

		                                                        Unity.Mathematics.uint4 uint4 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.uint4>()
		                                                    else

		                                                        Unity.Mathematics.uint3 uint3 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.uint3>()
		                                                        System.UInt32 uInt32 = uint3.z

		                                                        System.String string = System.String.Format()
		                                                    else

		                                                        Unity.Mathematics.uint2 uint2 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.uint2>(fieldPtr) //(Byte* dataPtr)

		                                                        System.String string2 = System.String.Format("uint2({0}, {1})", "uint2({0}, {1})", "uint2({0}, {1})") //(String format, Object arg0, Object arg1)
		                                                    else

		                                                        Unity.Mathematics.int4 int4 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.int4>()
		                                                    else

		                                                        Unity.Mathematics.int3 int3 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.int3>()
		                                                        System.Int32 int32 = int3.z

		                                                        System.String string3 = System.String.Format()
		                                                    else

		                                                        Unity.Mathematics.int2 int2 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.int2>(fieldPtr) //(Byte* dataPtr)

		                                                        System.String string4 = System.String.Format("int2({0}, {1})", "int2({0}, {1})", "int2({0}, {1})") //(String format, Object arg0, Object arg1)
		                                                    else

		                                                        Unity.Mathematics.float4 float4 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.float4>()
		                                                    else

		                                                        Unity.Mathematics.float3 float3 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.float3>()
		                                                        System.Single single = float3.z

		                                                        System.String string5 = System.String.Format("float3({0}f, {1}f, {2}f)", "float3({0}f, {1}f, {2}f)", "float3({0}f, {1}f, {2}f)", "float3({0}f, {1}f, {2}f)") //(String format, Object arg0, Object arg1, Object arg2)
		                                                    else

		                                                        Unity.Mathematics.float2 float2 = ProjectM.EntityDebuggingUtility.Read<Unity.Mathematics.float2>(fieldPtr) //(Byte* dataPtr)

		                                                        System.String string6 = System.String.Format("float2({0}f, {1}f)", "float2({0}f, {1}f)", "float2({0}f, {1}f)") //(String format, Object arg0, Object arg1)
		                                                    else

		                                                        Unity.Entities.Entity entity = ProjectM.EntityDebuggingUtility.Read<Unity.Entities.Entity>(fieldPtr) //(Byte* dataPtr)

		                                                        System.String string7 = .ToString()
		                                                    else

		                                                        Unity.Collections.FixedString512 fixedString512 = ProjectM.EntityDebuggingUtility.Read<Unity.Collections.FixedString512>()
		                                                        fieldType4. = constant244
		                                                        fieldType4. = 
		                                                        fieldType4. = constant244
		                                                        fieldType4. = 
		                                                        fieldType4. = constant244
		                                                        fieldType4. = 
		                                                        fieldType4. = constant244
		                                                        fieldType4. = 

		                                                        System.String string8 = fieldType4.ToString()
		                                                    else

		                                                        Unity.Collections.FixedString128 fixedString128 = ProjectM.EntityDebuggingUtility.Read<Unity.Collections.FixedString128>()
		                                                          = fixedString128.

		                                                        System.String string9 = .ToString()
		                                                    else

		                                                        Unity.Collections.FixedString64 fixedString64 = ProjectM.EntityDebuggingUtility.Read<Unity.Collections.FixedString64>()
		                                                          = fixedString64.

		                                                        System.String string10 = .ToString()
		                                                    else

		                                                        Unity.Collections.FixedString32 fixedString32 = ProjectM.EntityDebuggingUtility.Read<Unity.Collections.FixedString32>()
		                                                          = fixedString32.

		                                                        System.String string11 = .ToString()
		                                                    endif
                                                            

		                                                    System.String string12 = System.String.Concat(" ", string11) //(String str0, String str1)

		                                                    System.Text.StringBuilder stringBuilder = sb.AppendLine(string12) //(String value)
		                                                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static System.Void DumpBlobAsset(System.Int32 indent, System.Text.StringBuilder sb, System.Reflection.FieldInfo blobField, System.Collections.Generic.HashSet`1<System.Type> alreadyVisitedTypes, System.Byte* fieldPtr)

		System.Type fieldType = blobField.FieldType

		System.Type[] genericArguments = fieldType.GetGenericArguments()
		System.Type local7 = genericArguments[0]

		if (blobField != 0)

		    System.Text.StringBuilder stringBuilder = sb.AppendLine(" (BLobAssetReference)") //(String value)

		    ProjectM.EntityDebuggingUtility.PrintFields()
		    return
		endif
        

		System.Text.StringBuilder stringBuilder2 = sb.AppendLine(" (Null BLobAssetReference)") //(String value)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static System.Void DumpBlobArray(System.Int32 indent, System.Text.StringBuilder sb, System.Reflection.FieldInfo blobArrayField, System.Collections.Generic.HashSet`1<System.Type> alreadyVisitedTypes, System.Byte* blobArrayFieldPtr)
		ulong local5 = 0

		System.Text.StringBuilder stringBuilder = sb.AppendLine(" (BlobArray)") //(String value)
		indent += 1

		System.Type fieldType = blobArrayField.FieldType

		System.Type[] genericArguments = fieldType.GetGenericArguments()
		System.Type local10 = genericArguments[0]

		System.Type fieldType2 = blobArrayField.FieldType
		System.Int32 52 = 52

		System.Reflection.FieldInfo field = fieldType2.GetField("m_OffsetPtr", 52) //(String name, BindingFlags bindingAttr)

		System.Type fieldType3 = blobArrayField.FieldType
		System.Int32 52 = 52

		System.Reflection.FieldInfo field2 = fieldType3.GetField("m_Length", 52) //(String name, BindingFlags bindingAttr)

		System.Int32 int32 = ProjectM.EntityDebuggingUtility.ReadField<System.Int32>()

		System.Int32 int322 = ProjectM.EntityDebuggingUtility.ReadField<System.Int32>()

		if (indent > 0)
		    System.Int32 constant39 = 32
		    ulong local18 = 0

		    System.String string = local18.CreateString({'constant39' (constant value of type System.Char)}, indent) //(Char c, Int32 count)

		    System.Text.StringBuilder stringBuilder2 = sb.Append(string) //(String value)
		endif
        

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat("- Length ", string2) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder3 = sb.AppendLine(string3) //(String value)

		if ( <= local5)
            goto INSN_18116D524
        endif

		System.Int32 int323 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(local10) //(Type type)
		int323 += int32

		if (indent <= 0)
            goto INSN_18116D4AC
        endif
		System.Int64 local30 = 32
		ulong local32 = 0

		System.String string4 = local32.CreateString(local30, indent) //(Char c, Int32 count)

		System.Text.StringBuilder stringBuilder4 = sb.Append(string4) //(String value)

		INSN_18116D4AC:

		System.String string5 = .ToString()

		System.String string6 = System.String.Concat("- Element ", string5) //(String str0, String str1)

		System.Text.StringBuilder stringBuilder5 = sb.AppendLine(string6) //(String value)
		System.Collections.Generic.HashSet`1<System.Type> hashSet = new System.Collections.Generic.HashSet`1<System.Type>()

		hashSet..ctor()

		ProjectM.EntityDebuggingUtility.PrintFields()
		local5 += 1

		INSN_18116D524:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static T ReadField(System.Reflection.FieldInfo field, System.Byte* parentPtr)

		System.Int32 fieldOffset = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.GetFieldOffset(field) //(FieldInfo field)
		fieldOffset += parentPtr

		System.ComponentModel.IContainer container = fieldOffset.Container
		return container



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static System.Void PrintPrimitiveValue(System.Text.StringBuilder sb, System.Type type, System.Byte* fieldPtr)

		System.Text.StringBuilder stringBuilder = sb.Append(" ") //(String value)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Boolean' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		System.Boolean boolean = type.Equals(typeFromHandle) //(Object obj)

		if (boolean == False)

		    System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Byte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    System.Boolean boolean2 = type.Equals(typeFromHandle2) //(Object obj)

		    if (boolean2 == False)

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'SByte' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        System.Boolean boolean3 = type.Equals(typeFromHandle3) //(Object obj)

		        if (boolean3 == False)

		            System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'Char' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		            System.Boolean boolean4 = type.Equals(typeFromHandle4) //(Object obj)

		            if (boolean4 == False)

		                System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'Int16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                System.Boolean boolean5 = type.Equals(typeFromHandle5) //(Object obj)

		                if (boolean5 == False)

		                    System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'UInt16' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                    System.Boolean boolean6 = type.Equals(typeFromHandle6) //(Object obj)

		                    if (boolean6 == False)

		                        System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'Int32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                        System.Boolean boolean7 = type.Equals(typeFromHandle7) //(Object obj)

		                        if (boolean7 == False)

		                            System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'UInt32' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                            System.Boolean boolean8 = type.Equals(typeFromHandle8) //(Object obj)

		                            if (boolean8 == False)

		                                System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'Int64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                System.Boolean boolean9 = type.Equals(typeFromHandle9) //(Object obj)

		                                if (boolean9 == False)

		                                    System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'UInt64' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                    System.Boolean boolean10 = type.Equals(typeFromHandle10) //(Object obj)

		                                    if (boolean10 == False)

		                                        System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'Single' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                        System.Boolean boolean11 = type.Equals(typeFromHandle11) //(Object obj)

		                                        if (boolean11 == False)

		                                            System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'Double' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		                                            System.Boolean boolean12 = type.Equals(typeFromHandle12) //(Object obj)

		                                            if (boolean12 == False)

		                                                System.String fullName = type.FullName

		                                                System.String string = System.String.Concat("Unhandled primitive ", fullName) //(String str0, String str1)

		                                                System.Text.StringBuilder stringBuilder2 = sb.AppendLine(string) //(String value)
		                                                return
		                                            endif
                                                    

		                                            System.Double double = ProjectM.EntityDebuggingUtility.Read<System.Double>(fieldPtr) //(Byte* dataPtr)

		                                            System.String string2 = fieldPtr.ToString()
		                                        endif
                                                

		                                        System.Single single = ProjectM.EntityDebuggingUtility.Read<System.Single>(fieldPtr) //(Byte* dataPtr)

		                                        System.String string3 = fieldPtr.ToString()
		                                    endif
                                            

		                                    System.UInt64 uInt64 = ProjectM.EntityDebuggingUtility.Read<System.UInt64>(fieldPtr) //(Byte* dataPtr)

		                                    System.String string4 = fieldPtr.ToString()
		                                endif
                                        

		                                System.Int64 int64 = ProjectM.EntityDebuggingUtility.Read<System.Int64>(fieldPtr) //(Byte* dataPtr)

		                                System.String string5 = fieldPtr.ToString()
		                            endif
                                    

		                            System.UInt32 uInt32 = ProjectM.EntityDebuggingUtility.Read<System.UInt32>(fieldPtr) //(Byte* dataPtr)

		                            System.String string6 = fieldPtr.ToString()
		                        endif
                                

		                        System.Int32 int32 = ProjectM.EntityDebuggingUtility.Read<System.Int32>(fieldPtr) //(Byte* dataPtr)

		                        System.String string7 = fieldPtr.ToString()
		                    endif
                            

		                    System.UInt16 uInt16 = ProjectM.EntityDebuggingUtility.Read<System.UInt16>(fieldPtr) //(Byte* dataPtr)

		                    System.String string8 = fieldPtr.ToString()
		                endif
                        

		                System.Int16 int16 = ProjectM.EntityDebuggingUtility.Read<System.Int16>(fieldPtr) //(Byte* dataPtr)

		                System.String string9 = fieldPtr.ToString()
		            endif
                    

		            System.Char char = ProjectM.EntityDebuggingUtility.Read<System.Char>(fieldPtr) //(Byte* dataPtr)

		            System.String string10 = fieldPtr.ToString()
		        endif
                

		        System.SByte sByte = ProjectM.EntityDebuggingUtility.Read<System.SByte>(fieldPtr) //(Byte* dataPtr)

		        System.String string11 = fieldPtr.ToString()
		    endif
            

		    System.Byte byte = ProjectM.EntityDebuggingUtility.Read<System.Byte>(fieldPtr) //(Byte* dataPtr)

		    System.String string12 = fieldPtr.ToString()
		endif
        

		System.Boolean boolean13 = ProjectM.EntityDebuggingUtility.Read<System.Boolean>(fieldPtr) //(Byte* dataPtr)

		System.String string13 = fieldPtr.ToString()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityDebuggingUtility
	static T Read(System.Byte* dataPtr)
		return constant1


