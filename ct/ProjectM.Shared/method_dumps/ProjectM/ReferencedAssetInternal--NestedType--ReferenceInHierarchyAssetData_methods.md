Type: ReferenceInHierarchyAssetData


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData
	System.Reflection.FieldInfo ProjectM.ReferencedAssetAssemblyDataCache.IReferencedAssetData.get_Field()
		System.Reflection.FieldInfo field = this.Field
		return field



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData
	System.Void .ctor(System.Reflection.FieldInfo field, System.Boolean allowNullReference)

		base..ctor()
		this.Field = field
		this.AllowNullReference = allowNullReference
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData
	System.Void TestAndDeclareReferences(ProjectM.ReferencedAssetInternal/ReferenceTester testData, System.Object fieldOwner, System.Collections.Generic.HashSet`1<System.String> allowedNullFields)
		. = 18446744073709551614
		ulong local4 = 0
		ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData/<>c__DisplayClass5_0 enumeratorInstance = new ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData/<>c__DisplayClass5_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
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

		    System.Boolean isEnumerableNonAsset = ProjectM.UnityReflectionUtilities.IsEnumerableNonAsset(fieldType, True, local4) //(Type type, Boolean allowOnlyAssetEnumerable, Type& enumerableType)

		    if (isEnumerableNonAsset != False)
                goto INSN_181F3B407
            endif
		    System.Reflection.FieldInfo field4 = this.Field

		    System.Type fieldType2 = field4.FieldType

		    System.Boolean isAssetType = ProjectM.UnityReflectionUtilities.IsAssetType(fieldType2) //(Type type)

		    if (isAssetType == False)
                goto INSN_181F3B3FA
            endif
		    System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement> callStack = testData.CallStack

		    callStack.Push()

		    System.Boolean isUnityValueNull = ProjectM.UnityReflectionUtilities.IsUnityValueNull(value) //(Object value)

		    if (isUnityValueNull != False)
                goto INSN_181F3B380
            endif
		    System.Boolean allowLocalNullReference = enumeratorInstance.allowLocalNullReference

		    this.TestReference(testData, value, allowLocalNullReference) //(ReferenceTester testData, Object fieldObjectValue, Boolean allowNullReference)

		    INSN_181F3B380:

		    if (enumeratorInstance.allowLocalNullReference != False)
                goto INSN_181F3B391
            endif
		    ulong local31 = 0

		    testData.CreateIssue()

		    INSN_181F3B391:

		    T t = .Pop()

		    if (this != 0)
                goto INSN_181F3B4AE
            endif

		    if (local33 == 0)
                goto INSN_181F3B3FA
            endif
		    System.UInt32 local35 = local33 - 1

		    if ( != 232)
                goto INSN_181F3B3FA
            endif

		    INSN_181F3B3FA:

		    INSN_181F3B407:
		    System.Boolean allowLocalNullReference2 = enumeratorInstance.allowLocalNullReference
		    System.Action`2<ProjectM.ReferencedAssetInternal/ReferenceTester,System.Object> action = new System.Action`2<ProjectM.ReferencedAssetInternal/ReferenceTester,System.Object>()

		    action..ctor(enumeratorInstance, {'<TestAndDeclareReferences>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ProjectM.ReferencedAssetInternal/TestShared.IterateEnumerable()

		    System.Boolean boolean3 = this.Remove()

		    if (this != 0)
                goto INSN_181F3B4D2
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_181F3B4AE:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181F3B4D2:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceInHierarchyAssetData
	System.Void TestReference(ProjectM.ReferencedAssetInternal/ReferenceTester testData, System.Object fieldObjectValue, System.Boolean allowNullReference)

		if (fieldObjectValue == 0)
		else
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local5 = 0

		    if (fieldObjectValue == 0)
                goto INSN_181F3B6C6
            endif
		endif
        

		System.Boolean isUnityValueNull = ProjectM.UnityReflectionUtilities.IsUnityValueNull(fieldObjectValue) //(Object value)

		if (isUnityValueNull != False)
            goto INSN_181F3B6A9
        endif

		if (fieldObjectValue == 0)
            goto INSN_181F3B62B
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		if ( != Component)
            goto INSN_181F3B5F2
        endif

		INSN_181F3B5F2:
		ulong local9 = 0

		if (fieldObjectValue != 0)
            goto INSN_181F3B646
        endif

		if (fieldObjectValue == 0)
            goto INSN_181F3B62B
        endif

		testData.ValidateGameObjectInHierarchy()

		INSN_181F3B62B:
		return

		INSN_181F3B646:
		  = fieldObjectValue.

		if ( != Component)
            goto INSN_181F3B65E
        endif

		INSN_181F3B65E:
		ulong local11 = 0
		  = fieldObjectValue.
		ulong local12 = 0

		UnityEngine.GameObject gameObject = .gameObject

		INSN_181F3B6A9:

		if (constant26 != 0)
            goto INSN_181F3B62B
        endif

		.CreateIssue()

		INSN_181F3B6C6:


