Type: ProxyLightPrefabComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyLightPrefabComponent
	System.Boolean TryGetChild(System.Int32 index, T& component)

		UnityEngine.Transform transform = base.transform

		System.Int32 childCount = transform.childCount

		if (index < childCount)

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Transform child = transform2.GetChild(index) //(Int32 index)
		    component. = child

		    System.Boolean boolean = UnityEngine.Object.op_Inequality()
		    return boolean
		endif
        
		ulong local14 = 0
		component. = local14
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyLightPrefabComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = this.TryGetChild<UnityEngine.Rendering.HighDefinition.HDAdditionalLightData>()

		if (boolean != False)

		    UnityEngine.Light component = local5.GetComponent<UnityEngine.Light>()
		    ProjectM.Presentation.ProxyLightPrefab proxyLightPrefab = new ProjectM.Presentation.ProxyLightPrefab()

		    proxyLightPrefab..ctor()

		    UnityEngine.Color color = .color
		    proxyLightPrefab.color = constant17

		    System.Single range = local5.range
		    proxyLightPrefab.range = range
		      = local5.
		    proxyLightPrefab.intensity = color

		    UnityEngine.Rendering.HighDefinition.HDLightType type = local5.type
		    proxyLightPrefab.type = type

		    UnityEngine.Texture cookie = component.cookie
		    proxyLightPrefab.cookie = cookie
		      = local5.
		    proxyLightPrefab.spotLightShape = cookie
		      = local5.
		    proxyLightPrefab.shapeRadius = cookie

		    System.Single spotAngle = component.spotAngle
		    proxyLightPrefab.spotAngle = spotAngle
		      = local5.
		    proxyLightPrefab.innerSpotPercent = cookie
		      = local5.
		    proxyLightPrefab.aspectRatio = cookie
		      = local5.
		    proxyLightPrefab.shapeWidth = cookie
		      = local5.
		    proxyLightPrefab.shapeHeight = cookie

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Presentation.ProxyLightPrefab>(dstManager, entity, proxyLightPrefab) //(EntityManager manager, Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyLightPrefabComponent
	System.Void .ctor()

		base..ctor()
		return


