Type: ProxyPlanarReflectionPrefab


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab
	static ProjectM.Presentation.ProxyPlanarReflectionPrefab CopyFrom(UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe probe)
		ProjectM.Presentation.ProxyPlanarReflectionPrefab proxyPlanarReflectionPrefab = new ProjectM.Presentation.ProxyPlanarReflectionPrefab()

		proxyPlanarReflectionPrefab..ctor()

		UnityEngine.Rendering.HighDefinition.InfluenceVolume influenceVolume = probe.influenceVolume

		ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData influenceVolumeData = ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData.CopyFrom()
		proxyPlanarReflectionPrefab.InfluenceVolume = constant8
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
		return proxyPlanarReflectionPrefab
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab
	static System.Void CopyTo(UnityEngine.Rendering.HighDefinition.PlanarReflectionProbe probe, ProjectM.Presentation.ProxyPlanarReflectionPrefab data)

		UnityEngine.Rendering.HighDefinition.InfluenceVolume influenceVolume = probe.influenceVolume
		ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData influenceVolume2 = data.InfluenceVolume
		System.Single m_SphereBlendNormalDistance = data.InfluenceVolume.m_SphereBlendNormalDistance
		UnityEngine.Vector3 m_BoxBlendDistancePositive = data.InfluenceVolume.m_BoxBlendDistancePositive
		System.Single single = data.InfluenceVolume.m_BoxBlendDistanceNegative.y
		System.Single single2 = data.InfluenceVolume.m_BoxBlendNormalDistancePositive.z
		UnityEngine.Vector3 m_BoxSideFadePositive = data.InfluenceVolume.m_BoxSideFadePositive
		System.Single single3 = data.InfluenceVolume.m_BoxSideFadeNegative.y

		ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData.CopyTo(influenceVolume, influenceVolume2) //(InfluenceVolume influenceVolume, InfluenceVolumeData data)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab
	System.Object System.ICloneable.Clone()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab
	System.Void .ctor()

		base..ctor()
		return


