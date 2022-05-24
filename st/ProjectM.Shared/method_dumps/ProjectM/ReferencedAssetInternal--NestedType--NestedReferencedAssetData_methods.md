Type: NestedReferencedAssetData


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/NestedReferencedAssetData
	System.Reflection.FieldInfo ProjectM.ReferencedAssetAssemblyDataCache.IReferencedAssetData.get_Field()
		System.Reflection.FieldInfo field = this.Field
		return field



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/NestedReferencedAssetData
	System.Void .ctor(System.Reflection.FieldInfo field, System.Boolean allowNull, System.Collections.Generic.IEnumerable`1<System.String> allowedNestedNullFields)

		base..ctor()
		this.Field = field
		this.AllowNullReference = allowNull
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor(allowedNestedNullFields) //(IEnumerable`1 collection)
		this.AllowedNestedNullFields = hashSet



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/NestedReferencedAssetData
	System.Void TestAndDeclareReferences(ProjectM.ReferencedAssetInternal/ReferenceTester testData, System.Object fieldOwner, System.Collections.Generic.HashSet`1<System.String> allowedNullFields)
		. = 18446744073709551614
		ulong local4 = 0
		System.Collections.Generic.HashSet`1<System.Object> referenceStack = testData.ReferenceStack

		System.Boolean boolean = referenceStack.Add(fieldOwner) //(T item)

		if (boolean != False)
		    System.Reflection.FieldInfo field = this.Field

		    System.Object value = field.GetValue(fieldOwner) //(Object obj)

		    if (allowedNullFields != 0)
		        System.Reflection.FieldInfo field2 = this.Field

		        System.String name = field2.Name

		        System.Boolean boolean2 = allowedNullFields.Contains(name) //(T item)
		    else
		    endif
            
		    System.Boolean allowNullReference = this.AllowNullReference
		    System.Boolean local13 = field2 != 0
		    System.Reflection.FieldInfo field3 = this.Field

		    System.Type fieldType = field3.FieldType
		    ulong local17 = 0

		    System.Boolean isEnumerableNonAsset = ProjectM.UnityReflectionUtilities.IsEnumerableNonAsset(fieldType, local17, local4) //(Type type, Boolean allowOnlyAssetEnumerable, Type& enumerableType)

		    if (isEnumerableNonAsset != False)
                goto INSN_1808B9DD0
            endif
		    System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement> callStack = testData.CallStack

		    callStack.Push()

		    System.Boolean isUnityValueNull = ProjectM.UnityReflectionUtilities.IsUnityValueNull(value) //(Object value)

		    if (isUnityValueNull != False)
                goto INSN_1808B9D56
            endif
		    System.Collections.Generic.HashSet`1<System.String> allowedNestedNullFields = this.AllowedNestedNullFields

		    System.Collections.Generic.HashSet`1<System.String> allowedChildFields = ProjectM.ReferencedAssetInternal/NestedReferencedAssetData.GetAllowedChildFields(allowedNullFields, allowedNestedNullFields) //(HashSet`1 allowedNullFieldsFromParent, HashSet`1 allowedNestedNullFields)

		    ProjectM.ReferencedAssetInternal/NestedReferencedAssetData.TestNestedReferences(testData, value, allowedChildFields) //(ReferenceTester testData, Object fieldValue, HashSet`1 allowedNestedNullFields)

		    INSN_1808B9D56:

		    if (allowNullReference != False)
                goto INSN_1808B9D65
            endif
		    ulong local29 = 0

		    testData.CreateIssue()

		    INSN_1808B9D65:

		    T t = .Pop()

		    if (value != 0)
                goto INSN_1808B9E70
            endif

		    if (local31 == 0)
                goto INSN_1808B9DCE
            endif
		    System.UInt32 local33 = local31 - 1

		    if ( != 190)
                goto INSN_1808B9DCE
            endif

		    INSN_1808B9DCE:

		    INSN_1808B9DD0:
		    System.Action`2<ProjectM.ReferencedAssetInternal/ReferenceTester,System.Object> action = new System.Action`2<ProjectM.ReferencedAssetInternal/ReferenceTester,System.Object>()

		    action..ctor(local31, {'<TestAndDeclareReferences>b__6_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		    ProjectM.ReferencedAssetInternal/TestShared.IterateEnumerable()

		    System.Boolean boolean3 = local31.Remove()

		    if (value != 0)
                goto INSN_1808B9E8F
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1808B9E70:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1808B9E8F:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/NestedReferencedAssetData
	static System.Void TestNestedReferences(ProjectM.ReferencedAssetInternal/ReferenceTester testData, System.Object fieldValue, System.Collections.Generic.HashSet`1<System.String> allowedNestedNullFields)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		System.Type type = fieldValue.GetType()

		System.Boolean boolean = ProjectM.ReferencedAssetAssemblyDataCache.TryGetReferenceData(type, local3) //(Type type, TypeReferenceData& coreTypeDefinition)

		if (boolean != False)
		      = local3.

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        if (local3 < local12)
		            local3 += local3
		            local3 += 1
		        endif
                
		          = boolean2.
		        testData += testData
		        boolean2 += constant21
		    endif
            

		    .Dispose()

		    if (local15 != 0)
                goto INSN_1808BA0A2
            endif
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1808BA0A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/NestedReferencedAssetData
	static System.Collections.Generic.HashSet`1<System.String> GetAllowedChildFields(System.Collections.Generic.HashSet`1<System.String> allowedNullFieldsFromParent, System.Collections.Generic.HashSet`1<System.String> allowedNestedNullFields)
		ulong local3 = 0

		if (allowedNullFieldsFromParent != 0)

		    if (allowedNestedNullFields != 0)
		        System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		        hashSet..ctor(allowedNestedNullFields) //(IEnumerable`1 collection)
		    endif
            

		    System.Collections.Generic.HashSet`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_1808B9AC3
            endif

		    System.Int32 int32 = .IndexOf({'46' (constant value of type System.Char)}) //(Char value)

		    if (int32 == -1)
                goto INSN_1808B9A30
            endif
		    System.Int32 local10 = int32 + 1
		    ulong local12 = 0

		    System.String string = .Remove(local12, local10) //(Int32 startIndex, Int32 count)

		    if (local3 != 0)
                goto INSN_1808B9AAC
            endif
		    System.Collections.Generic.HashSet`1<System.String> hashSet2 = new System.Collections.Generic.HashSet`1<System.String>()

		    hashSet2..ctor()

		    INSN_1808B9AAC:

		    System.Boolean boolean2 = hashSet2.Add(string) //(T item)

		    INSN_1808B9AC3:

		    .Dispose()

		    if (local16 != 0)
                goto INSN_1808B9B2D
            endif
		    return hashSet2
		endif
        
		return allowedNestedNullFields
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1808B9B2D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/NestedReferencedAssetData
	System.Void <TestAndDeclareReferences>b__6_0(ProjectM.ReferencedAssetInternal/ReferenceTester td, System.Object value)
		System.Collections.Generic.HashSet`1<System.String> allowedNestedNullFields = this.AllowedNestedNullFields

		ProjectM.ReferencedAssetInternal/NestedReferencedAssetData.TestNestedReferences(td, value, allowedNestedNullFields) //(ReferenceTester testData, Object fieldValue, HashSet`1 allowedNestedNullFields)
		return


