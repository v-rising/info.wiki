Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneNetworkedPrefabConversionSystem/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SubSceneNetworkedPrefabConversionSystem/<>c__DisplayClass1_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, ProjectM.Network.NetworkedComponent prefabComponent, ProjectM.PrefabGuidComponent prefabGuidComponent)

		UnityEngine.GameObject gameObject = prefabGuidComponent.gameObject

		UnityEngine.SceneManagement.Scene scene = gameObject.scene

		System.String path = gameObject.path

		if (path != 0)
		    ProjectM.StaticTransformIndexConversion transformIndexingConversion = this.transformIndexingConversion

		    UnityEngine.GameObject gameObject2 = prefabGuidComponent.gameObject

		    System.Boolean boolean = transformIndexingConversion.TryGetStaticTransformIndex()

		    if (boolean == False)
                goto INSN_181D06325
            endif

		    ProjectM.Gameplay.Script_Inspect_Target component = prefabComponent.GetComponent<ProjectM.Gameplay.Script_Inspect_Target>()

		    UnityEngine.Transform transform = prefabComponent.transform

		    UnityEngine.Transform parent = transform.parent
		    ulong local22 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(parent, local22) //(Object x, Object y)

		    if (boolean2 != False)
		    else

		        UnityEngine.Transform transform2 = prefabComponent.transform

		        UnityEngine.Transform parent2 = transform2.parent

		        ProjectM.Network.NetworkedComponent componentInParent = parent2.GetComponentInParent<ProjectM.Network.NetworkedComponent>()
		        ulong local30 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(componentInParent, local30) //(Object x, Object y)
		    endif
            

		    System.Int32 guidHash = prefabGuidComponent.GuidHash

		    UnityEngine.Transform transform3 = prefabComponent.transform

		    UnityEngine.Vector3 position = prefabComponent.position

		    UnityEngine.Transform transform4 = prefabComponent.transform

		    UnityEngine.Quaternion rotation = prefabComponent.rotation
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this = this.<>4__this
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup = this.gameObjectLookup

		    UnityEngine.Transform transform5 = prefabComponent.transform

		    ProjectM.ConversionUtilities.DestroyEntityAndChildren(<>4__this, gameObjectLookup, transform5) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)

		    if (boolean3 == False)
                goto INSN_181D062F2
            endif
		    ProjectM.GameObjectLookupConversionSystem gameObjectLookup2 = this.gameObjectLookup
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this2 = this.<>4__this
		    UnityEngine.GameObject terrain = gameObjectLookup2.Terrain

		    Unity.Entities.Entity entity = <>4__this2.CreateAdditionalEntity(terrain) //(Object uobject)
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager = <>4__this3.DstEntityManager
		    ulong local56 = 0

		    System.Boolean boolean4 = <>4__this3.AddComponentData<ProjectM.Terrain.TerrainChunk>(entity, local56) //(Entity entity, T componentData)
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this4 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager2 = <>4__this4.DstEntityManager

		    System.Boolean boolean5 = <>4__this4.AddComponentData<ProjectM.SubSceneNetworkedPrefab>()
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager3 = <>4__this5.DstEntityManager
		    ulong local65 = 0

		    [instruction error - managed method being called is null]
		      = dstEntityManager3.

		    System.Boolean boolean6 = <>4__this5.AddComponentData<Unity.Transforms.Translation>(entity, local65) //(Entity entity, T componentData)
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this6 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager4 = <>4__this6.DstEntityManager
		    ulong local70 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean7 = .AddComponentData<Unity.Transforms.Rotation>(entity, local70) //(Entity entity, T componentData)
		    ulong local73 = 0

		    System.Boolean boolean8 = UnityEngine.Object.op_Inequality(component, local73) //(Object x, Object y)

		    if (boolean8 == False)
                goto INSN_181D06264
            endif
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this7 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager5 = <>4__this7.DstEntityManager
		    ulong local79 = 0

		    System.Guid guid = <>4__this7.ToGuid()

		    System.Boolean boolean9 = <>4__this7.AddComponentData<ProjectM.Gameplay.Script_InspectTarget_Data>(entity, local79) //(Entity entity, T componentData)

		    INSN_181D06264:
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this8 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager6 = <>4__this8.DstEntityManager

		    System.Boolean boolean10 = <>4__this8.AddComponentData<ProjectM.StaticTransformIndex>(entity, local79) //(Entity entity, T componentData)
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager7 = <>4__this9.DstEntityManager

		    System.Boolean boolean11 = <>4__this9.AddComponent<Unity.Entities.Prefab>(entity) //(Entity entity)
		    ProjectM.SubSceneNetworkedPrefabConversionSystem <>4__this10 = this.<>4__this

		    Unity.Entities.EntityManager dstEntityManager8 = <>4__this10.DstEntityManager

		    System.Boolean boolean12 = <>4__this10.AddComponent<ProjectM.PersistenceV2/StoreSubSceneEntity>(entity) //(Entity entity)
		endif
        
		return

		INSN_181D06325:

		System.String name = prefabGuidComponent.name

		System.String string = System.String.Concat("BUG! Missing StaticTransformIndex for NetworkedComponent ", name) //(String str0, String str1)

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()


