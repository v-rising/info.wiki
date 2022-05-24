Type: ProxyPlanarReflectionPrefabComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefabComponent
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

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefabComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = this.TryGetChild<UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe>()

		if (boolean != False)
		    ProjectM.Presentation.ProxyPlanarReflectionPrefab proxyPlanarReflectionPrefab = new ProjectM.Presentation.ProxyPlanarReflectionPrefab()

		    proxyPlanarReflectionPrefab..ctor()

		    UnityEngine.Rendering.HighDefinition.InfluenceVolume influenceVolume = local5.influenceVolume

		    ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData influenceVolumeData = ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData.CopyFrom()
		    proxyPlanarReflectionPrefab.InfluenceVolume = constant15
		    UnityEngine.Vector3 m_BoxBlendDistancePositive = influenceVolumeData.m_BoxBlendDistancePositive
		    proxyPlanarReflectionPrefab.InfluenceVolume.m_BoxBlendDistancePositive = m_BoxBlendDistancePositive
		    System.Single single = influenceVolumeData.m_BoxBlendDistanceNegative.y
		    proxyPlanarReflectionPrefab.InfluenceVolume.m_BoxBlendDistanceNegative.y = single
		    System.Single single2 = influenceVolumeData.m_BoxBlendNormalDistancePositive.z
		    proxyPlanarReflectionPrefab.InfluenceVolume.m_BoxBlendNormalDistancePositive.z = single2
		    UnityEngine.Vector3 m_BoxSideFadePositive = influenceVolumeData.m_BoxSideFadePositive
		    proxyPlanarReflectionPrefab.InfluenceVolume.m_BoxSideFadePositive = m_BoxSideFadePositive
		    System.Single single3 = influenceVolumeData.m_BoxSideFadeNegative.y
		    proxyPlanarReflectionPrefab.InfluenceVolume.m_BoxSideFadeNegative.y = single3
		    System.Single m_SphereBlendNormalDistance = influenceVolumeData.m_SphereBlendNormalDistance
		    proxyPlanarReflectionPrefab.InfluenceVolume.m_SphereBlendNormalDistance = m_SphereBlendNormalDistance

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Presentation.ProxyPlanarReflectionPrefab>(dstManager, entity, proxyPlanarReflectionPrefab) //(EntityManager manager, Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefabComponent
	System.Void .ctor()

		base..ctor()
		return


