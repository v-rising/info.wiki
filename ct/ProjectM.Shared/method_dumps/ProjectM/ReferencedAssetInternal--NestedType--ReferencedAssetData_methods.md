Type: ReferencedAssetData


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferencedAssetData
	System.Reflection.FieldInfo ProjectM.ReferencedAssetAssemblyDataCache.IReferencedAssetData.get_Field()
		System.Reflection.FieldInfo field = this.Field
		return field



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferencedAssetData
	System.Void .ctor(System.Reflection.FieldInfo field, System.Boolean allowNullReference, ProjectM.AssetReferenceType referenceType, ProjectM.ConvertToEntityTarget convertToEntity)
		System.Int32 local5 = referenceType.value__

		base..ctor()
		this.Field = field
		this.ReferenceType = local5
		this.ConvertToEntity = 0
		this.AllowNullReference = allowNullReference
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferencedAssetData
	System.Void TestAndDeclareReferences(ProjectM.ReferencedAssetInternal/ReferenceTester testData, System.Object fieldOwner, System.Collections.Generic.HashSet`1<System.String> allowedNullFields)
		. = 18446744073709551614
		ulong local4 = 0
		ProjectM.ReferencedAssetInternal/ReferencedAssetData/<>c__DisplayClass7_0 enumeratorInstance = new ProjectM.ReferencedAssetInternal/ReferencedAssetData/<>c__DisplayClass7_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		enumeratorInstance.allowedNullFields = allowedNullFields
		System.Collections.Generic.HashSet`1<System.Object> referenceStack = testData.ReferenceStack

		System.Boolean boolean = referenceStack.Add(fieldOwner) //(T item)

		if (boolean != False)

		    if (allowedNullFields != 0)
		        System.Reflection.FieldInfo field = this.Field

		        System.String name = field.Name

		        System.Boolean boolean2 = allowedNullFields.Contains(name) //(T item)
		    else
		    endif
            
		    System.Boolean local13 = field != 0
		    enumeratorInstance.allowLocalNullReference = local13
		    System.Reflection.FieldInfo field2 = this.Field

		    System.Object value = field2.GetValue(fieldOwner) //(Object obj)
		    System.Reflection.FieldInfo field3 = this.Field

		    System.Type fieldType = field3.FieldType

		    System.Boolean isEnumerableNonAsset = ProjectM.UnityReflectionUtilities.IsEnumerableNonAsset()

		    if (isEnumerableNonAsset != False)
                goto INSN_181F3CDE3
            endif
		    System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement> callStack = testData.CallStack

		    callStack.Push()
		    System.Reflection.FieldInfo field4 = this.Field

		    System.Type fieldType2 = field4.FieldType
		    ProjectM.AssetReferenceType referenceType = this.ReferenceType
		    System.Boolean allowLocalNullReference = enumeratorInstance.allowLocalNullReference

		    this.TestReference()

		    T t = .Pop()

		    if (value != 0)
                goto INSN_181F3CE8C
            endif

		    if (local27 == 0)
                goto INSN_181F3CDE1
            endif
		    System.UInt32 local29 = local27 - 1

		    if ( != 228)
                goto INSN_181F3CDE1
            endif

		    INSN_181F3CDE1:

		    INSN_181F3CDE3:
		    System.Action`2<ProjectM.ReferencedAssetInternal/ReferenceTester,System.Object> action = new System.Action`2<ProjectM.ReferencedAssetInternal/ReferenceTester,System.Object>()

		    action..ctor(enumeratorInstance, {'<TestAndDeclareReferences>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ProjectM.ReferencedAssetInternal/TestShared.IterateEnumerable()

		    System.Boolean boolean3 = local27.Remove()

		    if (value != 0)
                goto INSN_181F3CEAB
            endif
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181F3CE8C:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181F3CEAB:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferencedAssetData
	System.Void TestReference(ProjectM.ReferencedAssetInternal/ReferenceTester testData, System.Type fieldObjectType, System.Object fieldObjectValue, ProjectM.AssetReferenceType referenceType, System.Boolean allowNullReference, System.Collections.Generic.HashSet`1<System.String> allowedNullFields)

		System.Boolean isWeakAssetReference = ProjectM.UnityReflectionUtilities.IsWeakAssetReference(fieldObjectType) //(Type type)

		if (isWeakAssetReference == False)

		    System.Boolean isAssetType = ProjectM.UnityReflectionUtilities.IsAssetType(fieldObjectType) //(Type type)

		    if (isAssetType == False)
                goto INSN_181F3D307
            endif

		    if (fieldObjectValue != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local11 = 0

		        if (fieldObjectValue == 0)
                    goto INSN_181F3D424
                endif
		    else
		        ulong local13 = 0
		    endif
            

		    System.Boolean isUnityValueNull = ProjectM.UnityReflectionUtilities.IsUnityValueNull(local13) //(Object value)

		    if (isUnityValueNull != False)
                goto INSN_181F3D3FC
            endif

		    if (local13 == 0)
                goto INSN_181F3D307
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    if ( != Component)
                goto INSN_181F3D1F9
            endif

		    INSN_181F3D1F9:
		    ulong local16 = 0

		    if (local13 != 0)
                goto INSN_181F3D31D
            endif

		    if (local13 != 0)
                goto INSN_181F3D375
            endif
		    ProjectM.ConvertToEntityTarget convertToEntity = this.ConvertToEntity
		    ProjectM.ReferencedAssetResult result = testData.Result
		    System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> referencedAssets = result.ReferencedAssets

		    if (referencedAssets == 0)
                goto INSN_181F3D2BE
            endif

		    ProjectM.ReferencedAssetDependency referencedAssetDependency = ProjectM.ReferencedAssetDependency.CreateAsset()
		    UnityEngine.Object dependsOn = referencedAssetDependency.DependsOn

		    referencedAssets.Add()

		    INSN_181F3D2BE:

		    if (testData.<TestRecursiveNonPrefabReferences>k__BackingField == False)
                goto INSN_181F3D307
            endif
		    System.Collections.Generic.HashSet`1<System.Object> assetStack = testData.AssetStack

		    System.Boolean boolean = assetStack.Add(local13) //(T item)

		    if (boolean == False)
                goto INSN_181F3D307
            endif

		    System.Collections.Generic.HashSet`1<System.String> allowedChildFields = ProjectM.ReferencedAssetInternal/NestedReferencedAssetData.GetAllowedChildFields()
		    ulong local32 = 0

		    ProjectM.ReferencedAssetInternal/NestedReferencedAssetData.TestNestedReferences(testData, local13, allowedChildFields) //(ReferenceTester testData, Object fieldValue, HashSet`1 allowedNestedNullFields)

		    INSN_181F3D307:
		    return

		    INSN_181F3D31D:
		      = allowedChildFields.

		    if ( != local32)
                goto INSN_181F3D335
            endif

		    INSN_181F3D335:
		    ulong local33 = 0
		      = allowedChildFields.

		    if ( != local32)
                goto INSN_181F3D361
            endif

		    INSN_181F3D361:
		    ulong local35 = 0

		    UnityEngine.GameObject gameObject = local13.gameObject

		    INSN_181F3D375:

		    UnityEngine.GameObject gameObject2 = convertToEntity.FindPrefabToReference(gameObject) //(GameObject referencedGameObject)
		      = convertToEntity.

		    testData.NewGameObjectDependency()
		    ulong local43 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(gameObject2, local43) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_181F3D307
            endif

		    if (testData.<TestRecursivePrefabReferences>k__BackingField == False)
                goto INSN_181F3D307
            endif

		    ProjectM.ReferencedAssetInternal/ReferencedAssetData.TestRecursivePrefab(testData, gameObject2) //(ReferenceTester testData, GameObject prefab)

		    INSN_181F3D3FC:

		    testData.CreateIssue()
		    throw new System.NullReferenceException()

		    INSN_181F3D424:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferencedAssetData
	static System.Void TestRecursivePrefab(ProjectM.ReferencedAssetInternal/ReferenceTester testData, UnityEngine.GameObject prefab)
		ulong local3 = 0
		System.Collections.Generic.HashSet`1<System.Object> assetStack = testData.AssetStack

		System.Boolean boolean = assetStack.Add(prefab) //(T item)

		if (boolean != False)

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Component' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    UnityEngine.Component[] componentsInChildren = prefab.GetComponentsInChildren(typeFromHandle, True) //(Type type, Boolean includeInactive)

		    if (componentsInChildren == 0)
                goto INSN_181F3D06A
            endif
		    ulong local14 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(componentsInChildren, local14) //(Object x, Object y)

		    if (boolean2 == False)
		    endwhile
            
		    goto INSN_181F3D0AA
            
		    ulong local17 = 0

		    ProjectM.ReferencedAssetInternal/NestedReferencedAssetData.TestNestedReferences(testData, componentsInChildren, local17) //(ReferenceTester testData, Object fieldValue, HashSet`1 allowedNestedNullFields)

		    INSN_181F3D06A:

		    if (componentsInChildren == 0)
                goto INSN_181F3D097
            endif

		    INSN_181F3D097:

		    if (local18 != 0)
                goto INSN_181F3D0B0
            endif
		endif
        
		return

		INSN_181F3D0AA:
		throw new System.NullReferenceException()

		INSN_181F3D0B0:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferencedAssetData
	UnityEngine.GameObject FindPrefabToReference(UnityEngine.GameObject referencedGameObject)

		UnityEngine.SceneManagement.Scene scene = referencedGameObject.scene

		System.String path = .path

		[instruction error - managed method being called is null]

		if (path != 0)

		    UnityEngine.Transform transform = referencedGameObject.transform

		    UnityEngine.Transform parent = transform.parent
		    ulong local13 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(parent, local13) //(Object x, Object y)

		    if (boolean == False)

		        UnityEngine.Transform transform2 = referencedGameObject.transform

		        UnityEngine.Transform root = transform2.root

		        UnityEngine.GameObject gameObject = root.gameObject
		        return gameObject
		    endif
            
		    return referencedGameObject
		endif
        
		ulong local21 = 0
		return local21
		throw new System.NullReferenceException()


