Type: UseHybridModelComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.String modelPath = this.ModelPath

		System.Boolean boolean = System.String.op_Inequality(modelPath, "") //(String a, String b)

		if (boolean != False)

		    System.String name = base.name

		    System.String string = System.String.Concat("UseHybridModelComponent is not upgraded ", name, ".") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string) //(Object message)
		endif
        
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels = this.HybridModels

		System.Int32 length = hybridModels.Length
		System.Collections.Generic.List`1<UnityEngine.GameObject> list = new System.Collections.Generic.List`1<UnityEngine.GameObject>()

		list..ctor(length) //(Int32 capacity)
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels2 = this.HybridModels
		ulong local16 = 0

		System.Int32 length2 = hybridModels2.Length

		if (local16 >= length2)
            goto INSN_1827E44A4
        endif
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels3 = this.HybridModels

		ProjectM.Hybrid.HybridModelTransformComponent item = hybridModels3.Item
		ulong local21 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(item, local21) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1827E4445
        endif

		System.String name2 = base.name

		System.String string2 = System.String.Format("Hybrid model is missing in {0} at array element: {1}.", name2, local25) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_1827E4445:
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels4 = this.HybridModels

		ProjectM.Hybrid.HybridModelTransformComponent item2 = hybridModels4.Item

		UnityEngine.GameObject gameObject = item2.gameObject

		list.Add(gameObject) //(T item)
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels5 = this.HybridModels
		local16 += 1

		INSN_1827E44A4:

		if ( == local16)
            goto INSN_1827E46E3
        endif

		if (this.UseSkinColorCollection == local16)
            goto INSN_1827E4542
        endif
		ProjectM.NPCServantSkinColorCollection skinColorCollection = this.SkinColorCollection
		ulong local36 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(skinColorCollection, local36) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1827E4542
        endif

		System.String name3 = base.name
		ulong local40 = 0

		System.String string3 = System.String.Concat("SkinColor Collection is missing on ", name3, ".") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string3) //(Object message)

		INSN_1827E4542:
		ProjectM.Hybrid.UseHybridModel useHybridModel = new ProjectM.Hybrid.UseHybridModel()
		ulong local44 = 0

		useHybridModel.FieldGetter(local44, ".", local40) //(String typeName, String fieldName, Object& val)

		UnityEngine.GameObject[] gameObjectArray = list.ToArray()
		useHybridModel.Prefabs = gameObjectArray
		ProjectM.NPCServantSkinColorCollection skinColorCollection2 = this.SkinColorCollection
		useHybridModel.SkinColorCollection = skinColorCollection2
		System.Boolean useSkinColorCollection = this.UseSkinColorCollection
		useHybridModel.UseSkinColorCollection = useSkinColorCollection

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Hybrid.UseHybridModel>()
		ulong local48 = 0

		System.Boolean boolean4 = .AddComponentData<ProjectM.Hybrid.HybridModelOffset>(entity, local48) //(Entity entity, T componentData)
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels6 = this.HybridModels
		System.Func`2<ProjectM.Hybrid.HybridModelTransformComponent,System.Boolean> <>9__5_0 = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9__5_0

		if (<>9__5_0 != 0)
            goto INSN_1827E4686
        endif
		ProjectM.Hybrid.UseHybridModelComponent/<>c <>c = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9
		System.Func`2<ProjectM.Hybrid.HybridModelTransformComponent,System.Boolean> func = new System.Func`2<ProjectM.Hybrid.HybridModelTransformComponent,System.Boolean>()

		func..ctor(<>c, {'<Convert>b__5_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		 += 16
		ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9 = func

		INSN_1827E4686:

		System.Boolean boolean5 = System.Linq.Enumerable.Any<ProjectM.Hybrid.HybridModelTransformComponent>(hybridModels6, func) //(IEnumerable`1 source, Func`2 predicate)

		if (boolean5 == False)
            goto INSN_1827E46B0
        endif

		System.Boolean boolean6 = .AddComponent<ProjectM.Hybrid.DeathRagdollForce>(entity) //(Entity entity)

		INSN_1827E46B0:

		System.Boolean boolean7 = .AddComponentData<ProjectM.Hybrid.HybridModelSeed>(entity, local16) //(Entity entity, T componentData)
		return

		INSN_1827E46E3:

		System.String name4 = func.name

		System.String string4 = System.String.Concat("Hybrid model is missing on ", name4, ".") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string4) //(Object message)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels = this.HybridModels
		System.Func`2<ProjectM.Hybrid.HybridModelTransformComponent,System.Boolean> <>9__6_0 = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9__6_0

		if (<>9__6_0 == 0)
		    ProjectM.Hybrid.UseHybridModelComponent/<>c <>c = ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9
		    System.Func`2<ProjectM.Hybrid.HybridModelTransformComponent,System.Boolean> func = new System.Func`2<ProjectM.Hybrid.HybridModelTransformComponent,System.Boolean>()

		    func..ctor(<>c, {'<GetRequiredNetworked>b__6_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 32
		    ProjectM.Hybrid.UseHybridModelComponent/<>c.<>9 = func
		endif
        

		System.Boolean boolean = System.Linq.Enumerable.Any<ProjectM.Hybrid.HybridModelTransformComponent>(hybridModels, <>9__6_0) //(IEnumerable`1 source, Func`2 predicate)

		if (boolean == False)
            goto INSN_1827E48A4
        endif

		syncedCollection.Include<ProjectM.Hybrid.DeathRagdollForce>(this) //(StunlockBehaviour componentSource)

		INSN_1827E48A4:

		syncedCollection.Include<ProjectM.Hybrid.HybridModelSeed>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		. = 18446744073709551614
		ulong local3 = 0
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModels = this.HybridModels

		System.Collections.Generic.IEnumerator`1<ProjectM.Hybrid.HybridModelTransformComponent> enumerator = hybridModels.GetEnumerator()

		if (local3 < local6)
		    local3 += local3
		    local3 += 1
		endif
        
		  = enumerator.

		if (enumerator == 0)
            goto INSN_1827E4B01
        endif

		if (local3 >= local8)
            goto INSN_1827E4A2B
        endif
		local3 += local3

		if (local3 == local8)
            goto INSN_1827E4AB4
        endif
		local3 += 1

		INSN_1827E4A2B:
		  = local3.
		ulong local11 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(local3, local11) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1827E4ACE
        endif

		UnityEngine.GameObject gameObject = local3.gameObject
		ulong local15 = 0

		ProjectM.ContentTesting.MaterialTests.TestFadeOutSupport(gameObject, outIssues) //(GameObject gameObject, List`1 outIssues)
		endwhile
    
		goto INSN_1827E4B57
    
		outIssues += outIssues
		gameObject += constant18

		INSN_1827E4AB4:
		outIssues += outIssues
		gameObject += constant18

		INSN_1827E4ACE:
		  = context.
		System.Int32 8 = 8

		ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(8, "Hybrid models is missing.", local15) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue) //(T item)

		INSN_1827E4B01:

		if (enumerator == 0)
        goto INSN_1827E4B31
    endif

		INSN_1827E4B31:

		if (local18 != 0)
        goto INSN_1827E4B5D
    endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1827E4B57:
		throw new System.NullReferenceException()

		INSN_1827E4B5D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.UseHybridModelComponent
	System.Void .ctor()
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray hybridModelTransformComponentArray = new ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray()

		hybridModelTransformComponentArray..ctor()
		this.HybridModels = hybridModelTransformComponentArray

		base..ctor()
		return


