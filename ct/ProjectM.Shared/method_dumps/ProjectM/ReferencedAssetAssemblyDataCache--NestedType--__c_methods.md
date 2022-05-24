Type: <>c


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	static System.Void .cctor()
		ProjectM.ReferencedAssetAssemblyDataCache/<>c enumeratorInstance = new ProjectM.ReferencedAssetAssemblyDataCache/<>c()

		enumeratorInstance..ctor()
		ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9 = enumeratorInstance



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	System.Type <VerifyInitialized>b__5_0(System.Reflection.FieldInfo x)

		System.Reflection.FieldAttributes attributes = x.Attributes
		return attributes
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	System.Type <VerifyInitialized>b__5_1(System.Reflection.FieldInfo x)

		System.Reflection.FieldAttributes attributes = x.Attributes
		return attributes
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	System.Type <VerifyInitialized>b__5_2(System.Reflection.FieldInfo x)

		System.Reflection.FieldAttributes attributes = x.Attributes
		return attributes
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	ProjectM.ReferencedAssetInternal/NestedReferencedAssetData <VerifyInitialized>b__5_3(System.Reflection.FieldInfo field)

		System.Type fieldType = field.FieldType

		System.Boolean isEnumerableNonAsset = ProjectM.UnityReflectionUtilities.IsEnumerableNonAsset()

		if (isEnumerableNonAsset != False)
		else

		    System.Type fieldType2 = field.FieldType
		endif
        

		System.Boolean isWeakAssetReference = ProjectM.UnityReflectionUtilities.IsWeakAssetReference(fieldType2) //(Type type)

		if (isWeakAssetReference != False)
            goto INSN_181F4119D
        endif

		ProjectM.NestedReferencedAssetAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.NestedReferencedAssetAttribute>(field) //(MemberInfo element)

		System.Collections.Generic.IEnumerable`1<ProjectM.AllowNestedNullReferenceAttribute> customAttributes = System.Reflection.CustomAttributeExtensions.GetCustomAttributes<ProjectM.AllowNestedNullReferenceAttribute>(field) //(MemberInfo element)
		System.Boolean allowNullReference = customAttribute.AllowNullReference
		System.Func`2<ProjectM.AllowNestedNullReferenceAttribute,System.String> <>9__5_5 = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9__5_5

		if (<>9__5_5 != 0)
            goto INSN_181F410E7
        endif
		ProjectM.ReferencedAssetAssemblyDataCache/<>c <>c = ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9
		System.Func`2<ProjectM.AllowNestedNullReferenceAttribute,System.String> func = new System.Func`2<ProjectM.AllowNestedNullReferenceAttribute,System.String>()

		func..ctor(<>c, {'<VerifyInitialized>b__5_5' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 32
		ProjectM.ReferencedAssetAssemblyDataCache/<>c.<>9 = func

		INSN_181F410E7:

		System.Collections.Generic.IEnumerable`1<ProjectM.AllowNestedNullReferenceAttribute> iEnumerable = System.Linq.Enumerable.Select<ProjectM.AllowNestedNullReferenceAttribute, System.String>(customAttributes, func) //(IEnumerable`1 source, Func`2 selector)
		ProjectM.ReferencedAssetInternal/NestedReferencedAssetData nestedReferencedAssetData = new ProjectM.ReferencedAssetInternal/NestedReferencedAssetData()

		nestedReferencedAssetData..ctor()
		nestedReferencedAssetData.Field = field
		nestedReferencedAssetData.AllowNullReference = allowNullReference
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor(iEnumerable) //(IEnumerable`1 collection)
		nestedReferencedAssetData.AllowedNestedNullFields = hashSet
		return nestedReferencedAssetData

		INSN_181F4119D:
		System.Int64 local20 = 5
		System.String[] local21 = new System.String[5]

		if ("[NestedReferencedAsset] on field " == 0)
            goto INSN_181F411E5
        endif

		if ("[NestedReferencedAsset] on field " == 0)
            goto INSN_181F4137D
        endif

		INSN_181F411E5:
		local21[0] = "[NestedReferencedAsset] on field "

		System.String name = field.Name

		if (name == 0)
            goto INSN_181F41231
        endif

		if (name == 0)
            goto INSN_181F4139D
        endif

		INSN_181F41231:
		local21[1] = name

		if (" in type " == 0)
            goto INSN_181F41275
        endif

		if (" in type " == 0)
            goto INSN_181F413BD
        endif

		INSN_181F41275:
		local21[2] = " in type "

		System.Type declaringType = field.DeclaringType

		System.String name2 = declaringType.Name

		if (name2 == 0)
            goto INSN_181F412DE
        endif

		if (name2 == 0)
            goto INSN_181F413DD
        endif

		INSN_181F412DE:
		local21[3] = name2

		if (" can not be put on WeakAssetReference-fields." == 0)
            goto INSN_181F41322
        endif

		if (" can not be put on WeakAssetReference-fields." == 0)
            goto INSN_181F413FD
        endif

		INSN_181F41322:
		local21[4] = " can not be put on WeakAssetReference-fields."

		System.String string = System.String.Concat(local21) //(String[] values)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()

		INSN_181F4137D:

		INSN_181F4139D:

		INSN_181F413BD:

		INSN_181F413DD:

		INSN_181F413FD:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	System.String <VerifyInitialized>b__5_5(ProjectM.AllowNestedNullReferenceAttribute x)
		System.String nestedFieldName = x.NestedFieldName
		return nestedFieldName
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetAssemblyDataCache/<>c
	System.Boolean <VerifyInitialized>b__5_4(ProjectM.ReferencedAssetInternal/NestedReferencedAssetData x)
		System.Boolean local2 = x != 0
		return local2


