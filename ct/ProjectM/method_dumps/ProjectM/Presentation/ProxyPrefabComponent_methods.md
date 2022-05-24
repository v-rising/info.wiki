Type: ProxyPrefabComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		UnityEngine.GameObject prefab = this.Prefab
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(prefab, local6) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Presentation.ProxyPrefab proxyPrefab = new ProjectM.Presentation.ProxyPrefab()
		    ulong local9 = 0

		    proxyPrefab.FieldGetter(local9, local5, conversionSystem) //(String typeName, String fieldName, Object& val)
		    UnityEngine.GameObject prefab2 = this.Prefab
		    proxyPrefab.Prefab = prefab2

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Presentation.ProxyPrefab>(dstManager, entity, proxyPrefab) //(EntityManager manager, Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabComponent
	System.Void .ctor()

		base..ctor()
		return


