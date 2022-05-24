Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedPrefabAttributeConversionSystem/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedPrefabAttributeConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, UnityEngine.Transform transform)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.ReferencedPrefabAttributeConversionSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .AddComponent<ProjectM.ReferencedPrefabAttributeConversionSystem/Handled>(entity) //(Entity entity)

		UnityEngine.Transform parent = transform.parent
		ulong local12 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, local12) //(Object x, Object y)

		if (boolean2 != False)

		    UnityEngine.Transform parent2 = transform.parent
		endwhile
        
		goto INSN_1846D088F
        

		System.Boolean isPrefab = ProjectM.UnityEngineExtensions.IsPrefab(transform) //(Object this)

		if (isPrefab == False)
            goto INSN_1846D04DB
        endif
		ProjectM.ReferencedAssetResult result = this.result
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> referencedAssets = result.ReferencedAssets

		UnityEngine.GameObject gameObject = parent2.gameObject

		UnityEngine.GameObject gameObject2 = parent2.gameObject

		ProjectM.ReferencedAssetDependency referencedAssetDependency = ProjectM.ReferencedAssetDependency.CreatePrefab()
		UnityEngine.Object dependsOn = referencedAssetDependency.DependsOn

		referencedAssets.Add()

		INSN_1846D04DB:

		UnityEngine.GameObject gameObject3 = transform.gameObject
		ulong local30 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(gameObject3, local30) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1846D0604
        endif

		UnityEngine.Transform transform = gameObject3.transform

		UnityEngine.Transform parent3 = transform.parent
		ulong local37 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Inequality(parent3, local37) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1846D0604
        endif

		ProjectM.PrefabGuidComponent component = gameObject3.GetComponent<ProjectM.PrefabGuidComponent>()
		ulong local41 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Equality(component, local41) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_1846D0604
        endif

		UnityEngine.Transform transform2 = gameObject3.transform

		UnityEngine.Transform parent4 = transform2.parent

		UnityEngine.GameObject gameObject4 = parent4.gameObject

		INSN_1846D0604:

		UnityEngine.GameObject gameObject5 = transform.gameObject
		ProjectM.ReferencedAssetResult result2 = this.result

		ProjectM.ReferencedAssetUtility.AnalyzeGameObject(gameObject4, gameObject5, 1, result2) //(Object rootAsset, GameObject gameObjectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)

		UnityEngine.Debug.LogException()
		ulong local53 = 0

		System.Boolean boolean6 = .TryGetComponent<ProjectM.PrefabCollectionAuthoring>(local3) //(T& component)

		if (boolean6 == False)
            goto INSN_1846D084E
        endif
		  = local3.

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean7 = .MoveNext()

		if (boolean7 == False)
            goto INSN_1846D081E
        endif
		  = boolean7.

		UnityEngine.GameObject gameObject6 = local3.gameObject
		ulong local60 = 0

		ProjectM.ReferencedAssetDependency referencedAssetDependency2 = ProjectM.ReferencedAssetDependency.CreateAsset()
		UnityEngine.Object dependsOn2 = referencedAssetDependency2.DependsOn

		component.Add()

		ProjectM.ReferencedAssetUtility.AnalyzeNonGameObject(local4, local4, 1, local60) //(Object rootAsset, Object objectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)

		UnityEngine.Debug.LogException()

		INSN_1846D081E:

		.Dispose()

		if (local3 != 0)
            goto INSN_1846D08A5
        endif

		INSN_1846D084E:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1846D088F:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1846D08A5:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedPrefabAttributeConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, UnityEngine.RectTransform rectTransform)
		. = 18446744073709551614
		ulong local3 = 0
		ProjectM.ReferencedPrefabAttributeConversionSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .AddComponent<ProjectM.ReferencedPrefabAttributeConversionSystem/Handled>(entity) //(Entity entity)

		UnityEngine.Transform transform = rectTransform.transform

		UnityEngine.Transform parent = transform.parent
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(parent, local13) //(Object x, Object y)

		if (boolean2 != False)

		    UnityEngine.Transform parent2 = transform.parent
		endwhile
        
		goto INSN_1846D0BFD
        

		System.Boolean isPrefab = ProjectM.UnityEngineExtensions.IsPrefab(transform) //(Object this)

		if (isPrefab == False)
            goto INSN_1846D0A6A
        endif
		ProjectM.ReferencedAssetResult result = this.result
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> referencedAssets = result.ReferencedAssets

		UnityEngine.GameObject gameObject = parent2.gameObject

		UnityEngine.GameObject gameObject2 = parent2.gameObject

		ProjectM.ReferencedAssetDependency referencedAssetDependency = ProjectM.ReferencedAssetDependency.CreatePrefab()
		UnityEngine.Object dependsOn = referencedAssetDependency.DependsOn

		referencedAssets.Add()

		INSN_1846D0A6A:

		UnityEngine.GameObject gameObject3 = rectTransform.gameObject
		ulong local31 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Inequality(gameObject3, local31) //(Object x, Object y)

		if (boolean3 == False)
            goto INSN_1846D0B35
        endif

		ProjectM.PrefabGuidComponent component = gameObject3.GetComponent<ProjectM.PrefabGuidComponent>()
		ulong local35 = 0

		System.Boolean boolean4 = UnityEngine.Object.op_Equality(component, local35) //(Object x, Object y)

		if (boolean4 == False)
            goto INSN_1846D0B35
        endif

		UnityEngine.Transform transform2 = gameObject3.transform

		UnityEngine.Transform parent3 = transform2.parent

		UnityEngine.GameObject gameObject4 = parent3.gameObject

		INSN_1846D0B35:

		UnityEngine.GameObject gameObject5 = rectTransform.gameObject
		ProjectM.ReferencedAssetResult result2 = this.result

		ProjectM.ReferencedAssetUtility.AnalyzeGameObject(gameObject4, gameObject5, 1, result2) //(Object rootAsset, GameObject gameObjectToTest, TestConfig testConfig, ReferencedAssetResult out_Result)

		UnityEngine.Debug.LogException(local3) //(Exception exception)
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1846D0BFD:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()


