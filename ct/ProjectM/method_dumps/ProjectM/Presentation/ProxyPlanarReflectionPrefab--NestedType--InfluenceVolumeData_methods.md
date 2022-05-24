Type: InfluenceVolumeData


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData
	static ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData CopyFrom(UnityEngine.Rendering.HighDefinition.InfluenceVolume influenceVolume)
		influenceVolume. = 
		influenceVolume.m_EditorAdvancedModeBlendDistancePositive = 
		influenceVolume.m_EditorAdvancedModeBlendDistanceNegative.y = 
		influenceVolume.m_EditorAdvancedModeBlendNormalDistancePositive.y = 
		influenceVolume.m_EditorAdvancedModeBlendNormalDistanceNegative.z = 
		influenceVolume.m_EditorAdvancedModeFaceFadePositive.y = 
		influenceVolume.m_EditorAdvancedModeFaceFadeNegative.z = 
		return influenceVolume
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData
	static System.Void CopyTo(UnityEngine.Rendering.HighDefinition.InfluenceVolume influenceVolume, ProjectM.Presentation.ProxyPlanarReflectionPrefab/InfluenceVolumeData data)
		System.Single m_SphereBlendNormalDistance = data.m_SphereBlendNormalDistance
		influenceVolume.m_Shape = m_SphereBlendNormalDistance
		System.Single m_SphereBlendNormalDistance2 = data.m_SphereBlendNormalDistance
		local20 = local10
		UnityEngine.Vector3 m_BoxSideFadePositive = data.m_BoxSideFadePositive
		System.Single m_SphereRadius = data.m_SphereRadius
		influenceVolume.m_SphereRadius = m_SphereRadius
		System.Single m_SphereBlendDistance = data.m_SphereBlendDistance
		influenceVolume.m_SphereBlendDistance = m_SphereBlendDistance
		influenceVolume.m_SphereBlendNormalDistance = m_BoxSideFadePositive
		return
		throw new System.NullReferenceException()


