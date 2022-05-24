Type: ReferenceTester


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	UnityEngine.Object get_Asset()
		UnityEngine.Object Asset = this.<Asset>k__BackingField
		return Asset



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void set_Asset(UnityEngine.Object value)
		this.<Asset>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	UnityEngine.Object get_ObjectToTest()
		UnityEngine.Object ObjectToTest = this.<ObjectToTest>k__BackingField
		return ObjectToTest



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void set_ObjectToTest(UnityEngine.Object value)
		this.<ObjectToTest>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Boolean get_TestAllGameObjectChildren()
		System.Boolean TestAllGameObjectChildren = this.<TestAllGameObjectChildren>k__BackingField
		return TestAllGameObjectChildren



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void set_TestAllGameObjectChildren(System.Boolean value)
		this.<TestAllGameObjectChildren>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Boolean get_TestRecursiveNonPrefabReferences()
		System.Boolean TestRecursiveNonPrefabReferences = this.<TestRecursiveNonPrefabReferences>k__BackingField
		return TestRecursiveNonPrefabReferences



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void set_TestRecursiveNonPrefabReferences(System.Boolean value)
		this.<TestRecursiveNonPrefabReferences>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Boolean get_TestRecursivePrefabReferences()
		System.Boolean TestRecursivePrefabReferences = this.<TestRecursivePrefabReferences>k__BackingField
		return TestRecursivePrefabReferences



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void set_TestRecursivePrefabReferences(System.Boolean value)
		this.<TestRecursivePrefabReferences>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void AnalyzeGameObject(UnityEngine.Object rootAsset, UnityEngine.GameObject gameObjectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig, ProjectM.ReferencedAssetResult out_Result)
		ulong local6 = 0
		this.Result = 0
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(gameObjectToTest, local8) //(Object x, Object y)

		if (boolean == False)

		    if (testConfig == constant19)

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Component' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        UnityEngine.Component[] components = gameObjectToTest.GetComponents(typeFromHandle) //(Type type)
		    else

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Component' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        UnityEngine.Component[] componentsInChildren = gameObjectToTest.GetComponentsInChildren(typeFromHandle2, True) //(Type type, Boolean includeInactive)
		    endif
            

		    if (componentsInChildren == 0)
                goto INSN_1808BCA3B
            endif
		    ulong local22 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(componentsInChildren, local22) //(Object x, Object y)
		endwhile
        
		goto INSN_1808BCA94
        

		System.Type type = componentsInChildren.GetType()

		System.Boolean boolean3 = ProjectM.ReferencedAssetAssemblyDataCache.TryGetReferenceData(type, local6) //(Type type, TypeReferenceData& coreTypeDefinition)

		if (boolean3 != False)

		    this.ProcessObject(rootAsset, componentsInChildren, testConfig, local6) //(Object asset, Object objectToTest, TestConfig testConfig, TypeReferenceData typeReferences)

		    INSN_1808BCA3B:

		    if (componentsInChildren == 0)
                goto INSN_1808BCA71
            endif

		    INSN_1808BCA71:

		    if (local28 != 0)
                goto INSN_1808BCA9A
            endif
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1808BCA94:
		throw new System.NullReferenceException()

		INSN_1808BCA9A:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void AnalyzeObject(UnityEngine.Object asset, UnityEngine.Object objectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig, ProjectM.ReferencedAssetResult out_Result)
		this.Result = 0
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(objectToTest, local7) //(Object x, Object y)

		System.Type type = objectToTest.GetType()

		System.Boolean boolean2 = ProjectM.ReferencedAssetAssemblyDataCache.TryGetReferenceData()

		if (boolean2 != False)

		    this.ProcessObject()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void ProcessObject(UnityEngine.Object asset, UnityEngine.Object objectToTest, ProjectM.ReferencedAssetUtility/TestConfig testConfig, ProjectM.ReferencedAssetAssemblyDataCache/TypeReferenceData typeReferences)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.HashSet`1<System.Object> assetStack = this.AssetStack

		System.Boolean boolean = assetStack.Add(asset) //(T item)
		this.<Asset>k__BackingField = asset
		this.<ObjectToTest>k__BackingField = objectToTest
		this.<TestRecursiveNonPrefabReferences>k__BackingField = 0
		this.<TestRecursivePrefabReferences>k__BackingField = 0
		this.<TestAllGameObjectChildren>k__BackingField = 0

		if (constant18 == 0)

		    if (constant18 != 0)

		        System.Boolean boolean2 = .Add()

		        System.String string = System.String.Concat()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    endif
            
		    System.Collections.Generic.HashSet`1<System.Object> referenceStack = this.ReferenceStack

		    referenceStack.Clear()
		    System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement> callStack = this.CallStack

		    callStack.Clear()

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean3 = .MoveNext()

		    if (boolean3 == False)
                goto INSN_1808BD5EB
            endif

		    if (local6 >= local20)
                goto INSN_1808BD5A7
            endif
		    local6 += local6
		    local6 += 1

		    INSN_1808BD5A7:
		      = local6.
		    this += this
		    local6 += 328
		    local6 += constant45

		    INSN_1808BD5EB:

		    .Dispose()

		    if (local24 != 0)
                goto INSN_1808BD63B
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1808BD63B:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.String GetHierarchicPath()
		UnityEngine.Object ObjectToTest = this.<ObjectToTest>k__BackingField
		ulong local2 = 0

		if (ObjectToTest != 0)

		    System.Type type = ObjectToTest.GetType()

		    System.String name = type.Name
		else
		endif
        
		System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement> callStack = this.CallStack

		System.Collections.Generic.IEnumerable`1<ProjectM.ReferencedAssetInternal/CallstackElement> iEnumerable = System.Linq.Enumerable.Reverse<ProjectM.ReferencedAssetInternal/CallstackElement>(callStack) //(IEnumerable`1 source)
		System.Func`2<ProjectM.ReferencedAssetInternal/CallstackElement,System.String> <>9__27_0 = ProjectM.ReferencedAssetInternal/ReferenceTester/<>c.<>9__27_0

		if (<>9__27_0 != 0)
            goto INSN_1808BD042
        endif
		ProjectM.ReferencedAssetInternal/ReferenceTester/<>c <>c = ProjectM.ReferencedAssetInternal/ReferenceTester/<>c.<>9
		System.Func`2<ProjectM.ReferencedAssetInternal/CallstackElement,System.String> func = new System.Func`2<ProjectM.ReferencedAssetInternal/CallstackElement,System.String>()

		func..ctor(<>c, {'<GetHierarchicPath>b__27_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 8
		ProjectM.ReferencedAssetInternal/ReferenceTester/<>c.<>9 = func

		INSN_1808BD042:

		System.Collections.Generic.IEnumerable`1<ProjectM.ReferencedAssetInternal/CallstackElement> iEnumerable2 = System.Linq.Enumerable.Select<ProjectM.ReferencedAssetInternal/CallstackElement, System.String>(iEnumerable, func) //(IEnumerable`1 source, Func`2 selector)

		System.String string = System.String.Join(".", iEnumerable2) //(String separator, IEnumerable`1 values)

		System.String string2 = System.String.Concat(local2, " at field ", string) //(String str0, String str1, String str2)
		UnityEngine.Object ObjectToTest2 = this.<ObjectToTest>k__BackingField

		if (ObjectToTest2 == 0)
            goto INSN_1808BD09A
        endif

		System.String name2 = ObjectToTest2.name

		INSN_1808BD09A:
		UnityEngine.Object Asset = this.<Asset>k__BackingField

		if (Asset == 0)
            goto INSN_1808BD0AF
        endif

		System.String name3 = Asset.name

		INSN_1808BD0AF:

		System.Boolean boolean = System.String.op_Inequality(local2, local2) //(String a, String b)

		if (boolean == False)
            goto INSN_1808BD0F7
        endif
		UnityEngine.Object ObjectToTest3 = this.<ObjectToTest>k__BackingField

		if (ObjectToTest3 == 0)
            goto INSN_1808BD0E3
        endif

		System.String name4 = ObjectToTest3.name

		INSN_1808BD0E3:

		System.String string3 = System.String.Concat(string2, " for object ", name4) //(String str0, String str1, String str2)

		INSN_1808BD0F7:
		return string3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void CreateIssue()
		ProjectM.ReferencedAssetResult result = this.Result
		System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> issues = result.Issues

		if (issues != 0)
		    System.String[] local3 = new System.String[5]

		    if ("Asset " != 0)

		        if ("Asset " == 0)
                    goto INSN_1808BCDFA
                endif
		    endif
            
		    local3[0] = "Asset "
		    UnityEngine.Object Asset = this.<Asset>k__BackingField

		    if (Asset == 0)
                goto INSN_1808BCCCA
            endif

		    System.String name = Asset.name

		    if (name == 0)
                goto INSN_1808BCCCC
            endif

		    if (name == 0)
                goto INSN_1808BCE1A
            endif

		    INSN_1808BCCCA:

		    INSN_1808BCCCC:
		    local3[1] = local7

		    if (" has an unassigned reference in " == 0)
                goto INSN_1808BCD10
            endif

		    if (" has an unassigned reference in " == 0)
                goto INSN_1808BCE3A
            endif

		    INSN_1808BCD10:
		    local3[2] = " has an unassigned reference in "

		    System.String hierarchicPath = this.GetHierarchicPath()

		    if (hierarchicPath == 0)
                goto INSN_1808BCD53
            endif

		    if (hierarchicPath == 0)
                goto INSN_1808BCE5A
            endif

		    INSN_1808BCD53:
		    local3[3] = hierarchicPath

		    if (". This field does not accept missing/null references." == 0)
                goto INSN_1808BCD97
            endif

		    if (". This field does not accept missing/null references." == 0)
                goto INSN_1808BCE7A
            endif

		    INSN_1808BCD97:
		    local3[4] = ". This field does not accept missing/null references."

		    System.String string = System.String.Concat(local3) //(String[] values)
		    UnityEngine.Object Asset2 = this.<Asset>k__BackingField
		    System.Int32 7 = 7

		    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(7, string, Asset2) //(IssueCategory category, String title, Object asset)

		    issues.Add(contentIssue) //(T item)
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_1808BCDFA:

		INSN_1808BCE1A:

		INSN_1808BCE3A:

		INSN_1808BCE5A:

		INSN_1808BCE7A:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void NewGameObjectDependency(UnityEngine.GameObject prefab, ProjectM.AssetReferenceType referenceType, ProjectM.ConvertToEntityTarget convertToEntity)
		System.Int32 local4 = convertToEntity.value__
		System.Int32 local5 = referenceType.value__
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(prefab, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.ReferencedAssetResult result = this.Result
		    System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> referencedAssets = result.ReferencedAssets

		    if (referencedAssets != 0)

		        ProjectM.ReferencedAssetDependency referencedAssetDependency = ProjectM.ReferencedAssetDependency.CreatePrefab()
		        UnityEngine.Object dependsOn = referencedAssetDependency.DependsOn

		        referencedAssets.Add()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void NewAssetDependency(UnityEngine.Object asset, ProjectM.AssetReferenceType referenceType, ProjectM.ConvertToEntityTarget convertToEntity)
		System.Int32 local4 = convertToEntity.value__
		System.Int32 local5 = referenceType.value__
		ProjectM.ReferencedAssetResult result = this.Result
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> referencedAssets = result.ReferencedAssets

		if (referencedAssets != 0)

		    ProjectM.ReferencedAssetDependency referencedAssetDependency = ProjectM.ReferencedAssetDependency.CreateAsset()
		    UnityEngine.Object dependsOn = referencedAssetDependency.DependsOn

		    referencedAssets.Add()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void ValidateGameObjectInHierarchy(UnityEngine.GameObject gameObject)
		UnityEngine.Object Asset = this.<Asset>k__BackingField
		ulong local3 = 0

		if (Asset != 0)

		    if (Asset != 0)

		        UnityEngine.SceneManagement.Scene scene = gameObject.scene

		        System.String name = .name

		        [instruction error - managed method being called is null]

		        if (name != 0)

		            UnityEngine.Transform transform = gameObject.transform

		            UnityEngine.Transform root = transform.root

		            UnityEngine.GameObject gameObject = root.gameObject
		            UnityEngine.Object Asset2 = this.<Asset>k__BackingField

		            System.Boolean boolean = UnityEngine.Object.op_Inequality(gameObject, Asset2) //(Object x, Object y)

		            if (boolean != False)
		                ProjectM.ReferencedAssetResult result = this.Result
		                System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> issues = result.Issues

		                if (issues != 0)
		                    System.String[] local20 = new System.String[5]

		                    if ("Asset " != 0)

		                        if ("Asset " == 0)
                                    goto INSN_1808BD99A
                                endif
		                    endif
                            
		                    local20[0] = "Asset "
		                    UnityEngine.Object Asset3 = this.<Asset>k__BackingField

		                    if (Asset3 == 0)
                                goto INSN_1808BD86C
                            endif

		                    System.String name2 = Asset3.name

		                    if (name2 == 0)
                                goto INSN_1808BD86C
                            endif

		                    if (name2 == 0)
                                goto INSN_1808BD9BA
                            endif

		                    INSN_1808BD86C:
		                    local20[1] = name2

		                    if (" has an object reference in " == 0)
                                goto INSN_1808BD8B0
                            endif

		                    if (" has an object reference in " == 0)
                                goto INSN_1808BD9DA
                            endif

		                    INSN_1808BD8B0:
		                    local20[2] = " has an object reference in "

		                    System.String hierarchicPath = this.GetHierarchicPath()

		                    if (hierarchicPath == 0)
                                goto INSN_1808BD8F3
                            endif

		                    if (hierarchicPath == 0)
                                goto INSN_1808BD9FA
                            endif

		                    INSN_1808BD8F3:
		                    local20[3] = hierarchicPath

		                    if (" that is supposed to be referencing something in it's own GameObject hierarchy, but the reference points elsewhere." == 0)
                                goto INSN_1808BD937
                            endif

		                    if (" that is supposed to be referencing something in it's own GameObject hierarchy, but the reference points elsewhere." == 0)
                                goto INSN_1808BDA1A
                            endif

		                    INSN_1808BD937:
		                    local20[4] = " that is supposed to be referencing something in it's own GameObject hierarchy, but the reference points elsewhere."

		                    System.String string = System.String.Concat(local20) //(String[] values)
		                    UnityEngine.Object Asset4 = this.<Asset>k__BackingField
		                    System.Int32 7 = 7

		                    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(7, string, Asset4) //(IssueCategory category, String title, Object asset)

		                    issues.Add(contentIssue) //(T item)
		                endif
                        
		            endif
                    
		            return
		            throw new System.NullReferenceException()

		            INSN_1808BD99A:

		            INSN_1808BD9BA:

		            INSN_1808BD9DA:

		            INSN_1808BD9FA:

		            INSN_1808BDA1A:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/ReferenceTester
	System.Void .ctor()
		System.Collections.Generic.HashSet`1<System.Object> hashSet = new System.Collections.Generic.HashSet`1<System.Object>()

		hashSet..ctor()
		this.AssetStack = hashSet
		System.Collections.Generic.HashSet`1<System.Object> hashSet2 = new System.Collections.Generic.HashSet`1<System.Object>()

		hashSet2..ctor()
		this.ReferenceStack = hashSet2
		System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement> stack = new System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement>()

		stack..ctor()
		this.CallStack = stack

		base..ctor()
		return


