Type: PersistenceV2Utility


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static Unity.Collections.NativeBitArray GetExcludedComponentTypes(Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Collections.NativeBitArray componentTypesThatExcludeArchetypes = ProjectM.Shared.PersistenceV2Utility.GetComponentTypesThatExcludeArchetypes()
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local1 != 0)

		        ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()
		    endif
            
		    local2 += 1

		    .Dispose()

		    if (constant42 != 0)
                goto INSN_1838748EA
            endif

		    if (local2 == 0)
                goto INSN_183874556
            endif
		    System.Int32 -1 = 4294967295

		    INSN_183874556:
		    ulong local16 = 0

		    System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute = SlowTypeLookupForBuilds.GetTypesWithAttribute<ProjectM.PersistenceV2/ExcludeComponentAttribute>(local16) //(Boolean cacheResult)

		    if (typesWithAttribute != 0)

		        ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()
		    endwhile
            
		    goto INSN_1838748F5
            
		    local15 += 1
		    ulong local23 = 0

		    if (typesWithAttribute == 0)
                goto INSN_183874659
            endif

		    INSN_183874659:

		    if (local5 != 0)
                goto INSN_1838748FB
            endif

		    if (local15 == 0)
                goto INSN_183874677
            endif
		    System.Int32 local25 = local15 - 1

		    INSN_183874677:

		    Unity.Collections.NativeBitArray typesToLogErrorFor = ProjectM.Shared.PersistenceV2Utility.GetTypesToLogErrorFor()

		    TValue value = .Value

		    if (local23 >= value)
                goto INSN_1838746F0
            endif

		    [instruction error - managed method being called is null]

		    if (value == 0)
                goto INSN_1838746E5
            endif

		    [instruction error - managed method being called is null]

		    INSN_1838746E5:
		    local23 += 1

		    INSN_1838746F0:

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local23) //(Int32 typeIndex)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex()

		    [instruction error - managed method being called is null]

		    if (componentType == 0)
                goto INSN_1838747AD
            endif

		    INSN_1838747AD:

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (componentType != 0)
                goto INSN_18387480C
            endif

		    System.Boolean isManagedComponent = .IsManagedComponent

		    if (isManagedComponent != False)
                goto INSN_18387480C
            endif

		    [instruction error - managed method being called is null]

		    if (isManagedComponent != False)
                goto INSN_18387480C
            endif

		    System.Boolean isSystemStateSharedComponent = .IsSystemStateSharedComponent

		    INSN_18387480C:

		    if (isManagedComponent == False)
                goto INSN_18387482A
            endif

		    [instruction error - managed method being called is null]

		    INSN_18387482A:

		    System.Type managedType = .GetManagedType()

		    System.Boolean isFromExcludedAssembly = ProjectM.Shared.PersistenceV2Utility.IsFromExcludedAssembly(managedType) //(Type type)

		    if (isFromExcludedAssembly == False)
                goto INSN_18387487A
            endif

		    [instruction error - managed method being called is null]

		    INSN_18387487A:
		    local23 += 1

		    [instruction error - managed method being called is null]

		    if (local5 != 0)
                goto INSN_183874906
            endif
		    return constant132
		    throw new System.NullReferenceException()

		    INSN_1838748EA:

		    INSN_1838748F5:
		    throw new System.NullReferenceException()

		    INSN_1838748FB:

		    INSN_183874906:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static Unity.Collections.NativeBitArray GetComponentsToRemoveFromArchetype(Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 s_TypeCount = Unity.Entities.TypeManager.s_TypeCount

		[instruction error - managed method being called is null]
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local1 != 0)
		        System.Boolean local10 = local1 == 1

		        if (local1 != local10)

		            ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()
		        endif
                
		        local2 += 1

		        .Dispose()

		        if (constant58 != 0)
                    goto INSN_183874297
                endif

		        if (local2 == 0)
                    goto INSN_18387403C
                endif
		        System.Int32 -1 = 4294967295

		        INSN_18387403C:
		        ulong local14 = 0

		        System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute = SlowTypeLookupForBuilds.GetTypesWithAttribute<ProjectM.PersistenceV2/ExcludeComponentAttribute>(local14) //(Boolean cacheResult)

		        if (typesWithAttribute == 0)
                    goto INSN_183874121
                endif

		        ProjectM.PersistenceV2/ExcludeComponentAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.PersistenceV2/ExcludeComponentAttribute>()

		        if (customAttribute.Options == 1)
		        endwhile
                
		        goto INSN_1838742A8
                

		        ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()

		        INSN_183874121:
		        ulong local22 = 0

		        if (typesWithAttribute == 0)
                    goto INSN_18387415B
                endif

		        INSN_18387415B:

		        if (constant88 != 0)
                    goto INSN_1838742AE
                endif

		        if (local22 >= -1)
                    goto INSN_183874264
                endif

		        Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local22) //(Int32 typeIndex)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex()

		        [instruction error - managed method being called is null]

		        if (componentType != 0)
                    goto INSN_1838741FB
                endif

		        System.Boolean isSystemStateSharedComponent = .IsSystemStateSharedComponent

		        if (isSystemStateSharedComponent == False)
                    goto INSN_18387420D
                endif

		        INSN_1838741FB:

		        [instruction error - managed method being called is null]

		        INSN_18387420D:

		        System.Type managedType = .GetManagedType()

		        System.Boolean isFromExcludedAssembly = ProjectM.Shared.PersistenceV2Utility.IsFromExcludedAssembly(managedType) //(Type type)

		        if (isFromExcludedAssembly == False)
                    goto INSN_18387425D
                endif

		        [instruction error - managed method being called is null]

		        INSN_18387425D:
		        local22 += 1

		        INSN_183874264:
		        return constant87
		        throw new System.NullReferenceException()

		        INSN_183874297:
		        throw new System.NullReferenceException()

		        INSN_1838742A8:
		        throw new System.NullReferenceException()

		        INSN_1838742AE:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static Unity.Collections.NativeBitArray GetComponentTypesThatExcludeArchetypes(Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 s_TypeCount = Unity.Entities.TypeManager.s_TypeCount

		[instruction error - managed method being called is null]
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if ( != 0)

		        ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()
		    endif
            
		    local2 += 1

		    .Dispose()

		    if (constant54 != 0)
                goto INSN_183873CF0
            endif

		    if (local2 == 0)
                goto INSN_183873BBC
            endif
		    System.Int32 -1 = 4294967295

		    INSN_183873BBC:
		    ulong local12 = 0

		    System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute = SlowTypeLookupForBuilds.GetTypesWithAttribute<ProjectM.PersistenceV2/ComponentExcludesEntityAttribute>(local12) //(Boolean cacheResult)

		    if (typesWithAttribute != 0)

		        ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()
		    endwhile
            
		    goto INSN_183873CFB
            

		    if (typesWithAttribute == 0)
                goto INSN_183873CBB
            endif

		    INSN_183873CBB:

		    if (constant81 != 0)
                goto INSN_183873D01
            endif
		    return constant80
		    throw new System.NullReferenceException()

		    INSN_183873CF0:

		    INSN_183873CFB:
		    throw new System.NullReferenceException()

		    INSN_183873D01:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static Unity.Collections.NativeBitArray GetTypesToLogErrorFor(Unity.Collections.Allocator allocator)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 s_TypeCount = Unity.Entities.TypeManager.s_TypeCount

		[instruction error - managed method being called is null]
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator = .GetEnumerator()
		System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator.current
		System.Int32 getEnumeratorRetType = enumerator.getEnumeratorRetType

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (getEnumeratorRetType != 0)

		        ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()
		    endif
            
		    local2 += 1

		    .Dispose()

		    if (constant56 != 0)
                goto INSN_183874F7C
            endif

		    if (local2 == 0)
                goto INSN_183874C22
            endif
		    System.Int32 -1 = 4294967295

		    INSN_183874C22:
		    ulong local14 = 0

		    System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute = SlowTypeLookupForBuilds.GetTypesWithAttribute<ProjectM.PersistenceV2/ExcludeComponentAttribute>(local14) //(Boolean cacheResult)
		    ulong local16 = 0

		    System.Collections.Generic.IEnumerable`1<System.Type> typesWithAttribute2 = SlowTypeLookupForBuilds.GetTypesWithAttribute<ProjectM.ComponentInWorldAttribute>(local16) //(Boolean cacheResult)

		    if (typesWithAttribute2 == 0)
                goto INSN_183874D27
            endif

		    ProjectM.PersistenceV2/ExcludeComponentAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.PersistenceV2/ExcludeComponentAttribute>()

		    if (customAttribute.Options == 2)
		    endwhile
            
		    goto INSN_183874F8D
            

		    ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()

		    INSN_183874D27:
		    local13 += 1

		    if (typesWithAttribute2 == 0)
                goto INSN_183874D73
            endif

		    INSN_183874D73:

		    if (constant86 != 0)
                goto INSN_183874F93
            endif

		    if (local13 == 0)
                goto INSN_183874D94
            endif
		    System.Int32 local26 = local13 - 1

		    INSN_183874D94:

		    if (local26 == 0)
                goto INSN_183874E4D
            endif

		    ProjectM.ComponentInWorldAttribute customAttribute2 = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.ComponentInWorldAttribute>()

		    if (customAttribute2.WorldTypes == 2)
		    endwhile
            
		    goto INSN_183874FA3
            

		    ProjectM.Shared.PersistenceV2Utility.SetTypeFlag()

		    INSN_183874E4D:
		    ulong local33 = 0

		    if (local26 == 0)
                goto INSN_183874E7F
            endif

		    INSN_183874E7F:

		    if (constant108 != 0)
                goto INSN_183874FA9
            endif

		    if (local33 >= local26)
                goto INSN_183874F46
            endif

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo(local33) //(Int32 typeIndex)

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.FromTypeIndex()

		    System.Type managedType = .GetManagedType()

		    System.Boolean isFromExcludedAssembly = ProjectM.Shared.PersistenceV2Utility.IsFromExcludedAssembly(managedType) //(Type type)

		    if (isFromExcludedAssembly == False)
                goto INSN_183874F3F
            endif

		    [instruction error - managed method being called is null]

		    INSN_183874F3F:
		    local33 += 1

		    INSN_183874F46:
		    return constant132
		    throw new System.NullReferenceException()

		    INSN_183874F7C:
		    throw new System.NullReferenceException()

		    INSN_183874F8D:
		    throw new System.NullReferenceException()

		    INSN_183874F93:
		    throw new System.NullReferenceException()

		    INSN_183874FA3:
		    throw new System.NullReferenceException()

		    INSN_183874FA9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void SetTypeFlag(System.Type type, Unity.Collections.NativeBitArray excludedTypes, System.Boolean exclude)

		System.Int32 typeIndex = Unity.Entities.TypeManager.GetTypeIndex(type) //(Type type)

		if (typeIndex != -1)

		    excludedTypes.Set(typeIndex, exclude) //(Int32 pos, Boolean value)
		    return
		endif
        

		if (type == 0)
            goto INSN_1838758D1
        endif

		System.String name = type.Name

		INSN_1838758D1:
		ulong local7 = 0

		System.String string = System.String.Concat("SetExcludeType - Error with Type ", local7) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void .cctor()
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> dictionary = new System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData>()

		dictionary..ctor()
		ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData = dictionary
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor()
		 += 8
		ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData = hashSet

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.TestComponents") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Scenes.Hybrid.Tests.Playmode") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Scenes.Hybrid.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Scenes.Editor.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.Hybrid.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.Hybrid.CodeGen.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.CodeGen.Tests.TestTypes") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.CodeGen.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.PerformanceTests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Entities.Editor.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.DOTS.Editor.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Transforms.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("Unity.Transforms.PerformanceTests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("DocCodeSamples") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("ProjectM.Tests") //(String assemblyName)

		ProjectM.Shared.PersistenceV2Utility.ExcludeAssembly("ProjectM.CodeGenSample") //(String assemblyName)

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_RenderingLayer_Shared' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local23 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle, local23) //(Type type, Boolean logError)

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_WorldTransformParams_Shared' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local27 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle2, local27) //(Type type, Boolean logError)

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_MotionVectorsParams_Shared' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local31 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle3, local31) //(Type type, Boolean logError)

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_RenderingLayer_Shared' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local35 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle4, local35) //(Type type, Boolean logError)

		System.Type typeFromHandle5 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_WorldTransformParams_Shared' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local39 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle5, local39) //(Type type, Boolean logError)

		System.Type typeFromHandle6 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_DynamicLightmapST' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local43 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle6, local43) //(Type type, Boolean logError)

		System.Type typeFromHandle7 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_LightIndices' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local47 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle7, local47) //(Type type, Boolean logError)

		System.Type typeFromHandle8 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_LODFade' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local51 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle8, local51) //(Type type, Boolean logError)

		System.Type typeFromHandle9 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_ProbeVolumeMin' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local55 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle9, local55) //(Type type, Boolean logError)

		System.Type typeFromHandle10 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_ProbeVolumeParams' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local59 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle10, local59) //(Type type, Boolean logError)

		System.Type typeFromHandle11 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_ProbeVolumeSizeInv' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local63 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle11, local63) //(Type type, Boolean logError)

		System.Type typeFromHandle12 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_ProbeVolumeWorldToObject' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local67 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle12, local67) //(Type type, Boolean logError)

		System.Type typeFromHandle13 = System.Type.GetTypeFromHandle({'BuiltinMaterialPropertyUnity_SpecCube0_HDR' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local71 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle13, local71) //(Type type, Boolean logError)

		System.Type typeFromHandle14 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyAlphaCutoff' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local75 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle14, local75) //(Type type, Boolean logError)

		System.Type typeFromHandle15 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyAORemapMax' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local79 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle15, local79) //(Type type, Boolean logError)

		System.Type typeFromHandle16 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyAORemapMin' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local83 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle16, local83) //(Type type, Boolean logError)

		System.Type typeFromHandle17 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyBaseColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local87 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle17, local87) //(Type type, Boolean logError)

		System.Type typeFromHandle18 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyDetailAlbedoScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local91 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle18, local91) //(Type type, Boolean logError)

		System.Type typeFromHandle19 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyDetailNormalScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local95 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle19, local95) //(Type type, Boolean logError)

		System.Type typeFromHandle20 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyDetailSmoothnessScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local99 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle20, local99) //(Type type, Boolean logError)

		System.Type typeFromHandle21 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyDiffusionProfileHash' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local103 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle21, local103) //(Type type, Boolean logError)

		System.Type typeFromHandle22 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyEmissiveColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local107 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle22, local107) //(Type type, Boolean logError)

		System.Type typeFromHandle23 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyMetallic' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local111 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle23, local111) //(Type type, Boolean logError)

		System.Type typeFromHandle24 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertySmoothness' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local115 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle24, local115) //(Type type, Boolean logError)

		System.Type typeFromHandle25 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertySmoothnessRemapMax' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local119 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle25, local119) //(Type type, Boolean logError)

		System.Type typeFromHandle26 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertySmoothnessRemapMin' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local123 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle26, local123) //(Type type, Boolean logError)

		System.Type typeFromHandle27 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertySpecularColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local127 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle27, local127) //(Type type, Boolean logError)

		System.Type typeFromHandle28 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyThickness' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local131 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle28, local131) //(Type type, Boolean logError)

		System.Type typeFromHandle29 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyThicknessRemap' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local135 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle29, local135) //(Type type, Boolean logError)

		System.Type typeFromHandle30 = System.Type.GetTypeFromHandle({'HDRPMaterialPropertyUnlitColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local139 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle30, local139) //(Type type, Boolean logError)

		System.Type typeFromHandle31 = System.Type.GetTypeFromHandle({'URPMaterialPropertyBaseColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local143 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle31, local143) //(Type type, Boolean logError)

		System.Type typeFromHandle32 = System.Type.GetTypeFromHandle({'URPMaterialPropertyBumpScale' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local147 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle32, local147) //(Type type, Boolean logError)

		System.Type typeFromHandle33 = System.Type.GetTypeFromHandle({'URPMaterialPropertyCutoff' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local151 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle33, local151) //(Type type, Boolean logError)

		System.Type typeFromHandle34 = System.Type.GetTypeFromHandle({'URPMaterialPropertyEmissionColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local155 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle34, local155) //(Type type, Boolean logError)

		System.Type typeFromHandle35 = System.Type.GetTypeFromHandle({'URPMaterialPropertyMetallic' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local159 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle35, local159) //(Type type, Boolean logError)

		System.Type typeFromHandle36 = System.Type.GetTypeFromHandle({'URPMaterialPropertyOcclusionStrength' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local163 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle36, local163) //(Type type, Boolean logError)

		System.Type typeFromHandle37 = System.Type.GetTypeFromHandle({'URPMaterialPropertySmoothness' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local167 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle37, local167) //(Type type, Boolean logError)

		System.Type typeFromHandle38 = System.Type.GetTypeFromHandle({'URPMaterialPropertySpecColor' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local171 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle38, local171) //(Type type, Boolean logError)

		System.Type typeFromHandle39 = System.Type.GetTypeFromHandle({'HybridChunkInfo' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local175 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle39, local175) //(Type type, Boolean logError)

		System.Type typeFromHandle40 = System.Type.GetTypeFromHandle({'RenderBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local179 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle40, local179) //(Type type, Boolean logError)

		System.Type typeFromHandle41 = System.Type.GetTypeFromHandle({'WorldRenderBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local183 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle41, local183) //(Type type, Boolean logError)

		System.Type typeFromHandle42 = System.Type.GetTypeFromHandle({'ChunkWorldRenderBounds' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local187 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle42, local187) //(Type type, Boolean logError)

		System.Type typeFromHandle43 = System.Type.GetTypeFromHandle({'HybridBatchPartition' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local191 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle43, local191) //(Type type, Boolean logError)

		System.Type typeFromHandle44 = System.Type.GetTypeFromHandle({'FrozenRenderSceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local195 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle44, local195) //(Type type, Boolean logError)

		System.Type typeFromHandle45 = System.Type.GetTypeFromHandle({'LightMaps' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local199 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle45, local199) //(Type type, Boolean logError)

		System.Type typeFromHandle46 = System.Type.GetTypeFromHandle({'RenderMesh' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local203 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle46, local203) //(Type type, Boolean logError)

		System.Type typeFromHandle47 = System.Type.GetTypeFromHandle({'EditorRenderData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local207 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle47, local207) //(Type type, Boolean logError)

		System.Type typeFromHandle48 = System.Type.GetTypeFromHandle({'SceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local211 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle48, local211) //(Type type, Boolean logError)
		System.Int64 local213 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved("Unity.Scenes.GameObjectSceneData, Unity.Scenes", local213) //(String typeStr, Boolean logError)
		System.Int64 local215 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved("Unity.Scenes.SceneSectionBundle, Unity.Scenes", local215) //(String typeStr, Boolean logError)
		System.Int64 local217 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved("Unity.Entities.BurstCompatibleSharedComponentData, Unity.Entities", local217) //(String typeStr, Boolean logError)

		System.Type typeFromHandle49 = System.Type.GetTypeFromHandle({'SectionMetadataSetup' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local221 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle49, local221) //(Type type, Boolean logError)

		System.Type typeFromHandle50 = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local225 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved(typeFromHandle50, local225) //(Type type, Boolean logError)
		System.Int64 local227 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved("Unity.Entities.CompanionLink, Unity.Entities.Hybrid", local227) //(String typeStr, Boolean logError)

		System.Type typeFromHandle51 = System.Type.GetTypeFromHandle({'Entity' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local231 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent(typeFromHandle51, local231) //(Type type, ExcludePersistenceOptions excludeComponent)

		System.Type typeFromHandle52 = System.Type.GetTypeFromHandle({'PhysicsCollider' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local235 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent(typeFromHandle52, local235) //(Type type, ExcludePersistenceOptions excludeComponent)
		ulong local237 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent("Unity.Entities.BlobAssetOwner, Unity.Entities", local237) //(String typeStr, ExcludePersistenceOptions excludeComponent)

		System.Type typeFromHandle53 = System.Type.GetTypeFromHandle({'PostLoadCommandBuffer' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local241 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent(typeFromHandle53, local241) //(Type type, ExcludePersistenceOptions excludeComponent)
		ulong local243 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent("Stunlock.Sequencer.SequenceInput, Sequencer", local243) //(String typeStr, ExcludePersistenceOptions excludeComponent)
		ulong local245 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent("Stunlock.Sequencer.SequenceAsset, ProjectM", local245) //(String typeStr, ExcludePersistenceOptions excludeComponent)
		ulong local247 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent("Stunlock.Sequencer.SequenceAssetReferences, ProjectM", local247) //(String typeStr, ExcludePersistenceOptions excludeComponent)

		System.Type typeFromHandle54 = System.Type.GetTypeFromHandle({'StaticPhysicsWorldBodyIndex' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		ulong local251 = 0

		ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent(typeFromHandle54, local251) //(Type type, ExcludePersistenceOptions excludeComponent)
		System.Int64 local253 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype("Unity.Entities.WorldTime, Unity.Entities", local253) //(String typeStr, Boolean excludeArchetype)

		System.Type typeFromHandle55 = System.Type.GetTypeFromHandle({'StaticSceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local257 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle55, local257) //(Type type, Boolean excludeArchetype)

		System.Type typeFromHandle56 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local261 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle56, local261) //(Type type, Boolean excludeArchetype)

		System.Type typeFromHandle57 = System.Type.GetTypeFromHandle({'ShowPhysicsColliders' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local265 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle57, local265) //(Type type, Boolean excludeArchetype)

		System.Type typeFromHandle58 = System.Type.GetTypeFromHandle({'PhysicsStep' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local269 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle58, local269) //(Type type, Boolean excludeArchetype)

		System.Type typeFromHandle59 = System.Type.GetTypeFromHandle({'PhysicsDebugDisplayData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local273 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle59, local273) //(Type type, Boolean excludeArchetype)

		System.Type typeFromHandle60 = System.Type.GetTypeFromHandle({'RequestSceneLoaded' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local277 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle60, local277) //(Type type, Boolean excludeArchetype)

		System.Type typeFromHandle61 = System.Type.GetTypeFromHandle({'SceneSectionData' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local281 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle61, local281) //(Type type, Boolean excludeArchetype)

		System.Type typeFromHandle62 = System.Type.GetTypeFromHandle({'SceneSection' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local285 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype(typeFromHandle62, local285) //(Type type, Boolean excludeArchetype)
		System.Int64 local287 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype("Unity.Scenes.PublicEntityRef, Unity.Scenes", local287) //(String typeStr, Boolean excludeArchetype)
		System.Int64 local289 = 1

		ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype("Unity.Entities.RetainBlobAssets, Unity.Entities", local289) //(String typeStr, Boolean excludeArchetype)
		  = typeFromHandle62.

		System.String string = System.String.Concat()

		UnityEngine.Debug.LogError(string) //(Object message)
		return
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Boolean IsFromExcludedAssembly(System.Type type)
		System.Collections.Generic.HashSet`1<System.String> _ExcludedAssemblies = ProjectM.Shared.PersistenceV2Utility._ExcludedAssemblies

		if (type != 0)

		    System.Reflection.Assembly assembly = type.Assembly

		    if (assembly != 0)

		        System.String fullName = assembly.FullName

		        if (fullName != 0)
                    goto INSN_183875131
                endif
		    endif
            

		    INSN_183875131:

		    System.Boolean boolean = _ExcludedAssemblies.Contains("") //(T item)
		    return boolean
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Boolean IsCustomExcluded(System.Type type)
		ulong local1 = 0
		System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		System.Boolean boolean = _CustomHandledTypeData.TryGetValue(type, local1) //(TKey key, TValue& value)

		if (boolean != False)

		    if ( != 0)
		        return True
		    endif
            
		    return local1
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void SetCustomExcludeComponent(System.Type type, ProjectM.ExcludePersistenceOptions excludeComponent)
		System.Int32 local2 = excludeComponent.value__
		ulong local3 = 0
		ulong local5 = 0

		System.Boolean boolean = type.Equals(local5) //(Object obj)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		    System.Boolean boolean2 = _CustomHandledTypeData.TryGetValue(type, local3) //(TKey key, TValue& value)

		    ..ctor(local2) //(T value)
		    System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData2 = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		    _CustomHandledTypeData2.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void SetCustomExcludeComponent(System.String typeStr, ProjectM.ExcludePersistenceOptions excludeComponent)
		System.Int32 local2 = excludeComponent.value__

		System.Boolean boolean = ProjectM.Shared.PersistenceV2Utility.TryGetType()

		if (boolean != False)

		    ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeComponent()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void SetCustomComponentExcludesArchetype(System.Type type, System.Boolean excludeArchetype)
		ulong local2 = 0
		ulong local4 = 0

		System.Boolean boolean = type.Equals(local4) //(Object obj)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		    System.Boolean boolean2 = _CustomHandledTypeData.TryGetValue(type, local2) //(TKey key, TValue& value)

		    if ( == 0)
		        ulong local8 = 0

		        ..ctor(local8) //(T value)
		    endif
            
		    System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData2 = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		    _CustomHandledTypeData2.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void SetCustomComponentExcludesArchetype(System.String typeStr, System.Boolean excludeArchetype)

		System.Boolean boolean = ProjectM.Shared.PersistenceV2Utility.TryGetType()

		if (boolean != False)

		    ProjectM.Shared.PersistenceV2Utility.SetCustomComponentExcludesArchetype()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void SetCustomExcludeAndLogErrorIfTypeSaved(System.Type type, System.Boolean logError)
		ulong local2 = 0
		ulong local4 = 0

		System.Boolean boolean = type.Equals(local4) //(Object obj)

		if (boolean == False)
		    System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		    System.Boolean boolean2 = _CustomHandledTypeData.TryGetValue(type, local2) //(TKey key, TValue& value)
		    ulong local8 = 0

		    ..ctor(local8) //(T value)
		    System.Collections.Generic.Dictionary`2<System.Type,ProjectM.Shared.PersistenceV2Utility/CustomTypeData> _CustomHandledTypeData2 = ProjectM.Shared.PersistenceV2Utility._CustomHandledTypeData

		    _CustomHandledTypeData2.set_Item()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void SetCustomExcludeAndLogErrorIfTypeSaved(System.String typeStr, System.Boolean logError)

		System.Boolean boolean = ProjectM.Shared.PersistenceV2Utility.TryGetType()

		if (boolean != False)

		    ProjectM.Shared.PersistenceV2Utility.SetCustomExcludeAndLogErrorIfTypeSaved()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Boolean TryGetType(System.String typeStr, System.Type& type, System.String errorHeader, System.Boolean logError)
		type. = " - Type "

		[instruction error - managed method being called is null]

		if (" - Type " != 0)

		    System.String string = System.String.Concat(errorHeader, " - Type ", typeStr, " could not be found") //(String str0, String str1, String str2, String str3)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        

		[instruction error - managed method being called is null]
		return " - Type "



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.PersistenceV2Utility
	static System.Void ExcludeAssembly(System.String assemblyName)
		ulong local1 = 0

		[instruction error - managed method being called is null]

		System.Reflection.Assembly[] assemblies = .GetAssemblies()
		ulong local4 = 0
		System.Int32 length = assemblies.Length

		if (local4 < length)
		    ulong local7 = 0
		    System.Reflection.Assembly assembly = assemblies[local4]

		    System.Boolean boolean = System.Reflection.Assembly.op_Equality(assembly, local7) //(Assembly left, Assembly right)

		    if (boolean == False)

		        System.Reflection.AssemblyName name = assembly.GetName()
		        System.String name2 = name.name

		        System.Boolean boolean2 = System.String.op_Inequality(name2, assemblyName) //(String a, String b)

		        if (boolean2 == False)
		            System.Collections.Generic.HashSet`1<System.String> _ExcludedAssemblies = ProjectM.Shared.PersistenceV2Utility._ExcludedAssemblies

		            System.String fullName = assembly.FullName

		            System.Boolean boolean3 = _ExcludedAssemblies.Add(fullName) //(T item)
		        endif
                
		        local4 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()


