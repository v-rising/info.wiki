Type: ProxyLightPrefab


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyLightPrefab
	System.Object System.ICloneable.Clone()
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyLightPrefab
	static ProjectM.Presentation.ProxyLightPrefab CopyFrom(UnityEngine.Rendering.HighDefinition.HDAdditionalLightData light)

		UnityEngine.Light component = light.GetComponent<UnityEngine.Light>()
		ProjectM.Presentation.ProxyLightPrefab proxyLightPrefab = new ProjectM.Presentation.ProxyLightPrefab()

		proxyLightPrefab..ctor()

		UnityEngine.Color color = .color
		proxyLightPrefab.color = constant10

		System.Single range = light.range
		proxyLightPrefab.range = range
		System.Single m_Intensity = light.m_Intensity
		proxyLightPrefab.intensity = m_Intensity

		UnityEngine.Rendering.HighDefinition.HDLightType type = light.type
		proxyLightPrefab.type = type

		UnityEngine.Texture cookie = component.cookie
		proxyLightPrefab.cookie = cookie
		UnityEngine.Rendering.HighDefinition.SpotLightShape m_SpotLightShape = light.m_SpotLightShape
		proxyLightPrefab.spotLightShape = m_SpotLightShape
		System.Single m_ShapeRadius = light.m_ShapeRadius
		proxyLightPrefab.shapeRadius = m_ShapeRadius

		System.Single spotAngle = component.spotAngle
		proxyLightPrefab.spotAngle = spotAngle
		System.Single m_InnerSpotPercent = light.m_InnerSpotPercent
		proxyLightPrefab.innerSpotPercent = m_InnerSpotPercent
		System.Single m_AspectRatio = light.m_AspectRatio
		proxyLightPrefab.aspectRatio = m_AspectRatio
		System.Single m_ShapeWidth = light.m_ShapeWidth
		proxyLightPrefab.shapeWidth = m_ShapeWidth
		System.Single m_ShapeHeight = light.m_ShapeHeight
		proxyLightPrefab.shapeHeight = m_ShapeHeight
		return proxyLightPrefab
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyLightPrefab
	static System.Void CopyTo(UnityEngine.Rendering.HighDefinition.HDAdditionalLightData light, ProjectM.Presentation.ProxyLightPrefab data)

		UnityEngine.Light component = light.GetComponent<UnityEngine.Light>()
		UnityEngine.Color color = data.color

		light.color = color
		System.Single range = data.range

		light.range = range
		System.Single intensity = data.intensity

		light.intensity = intensity
		UnityEngine.Rendering.HighDefinition.HDLightType type = data.type

		light.type = type
		UnityEngine.Texture cookie = data.cookie

		component.cookie = cookie
		UnityEngine.Rendering.HighDefinition.SpotLightShape spotLightShape = data.spotLightShape

		light.spotLightShape = spotLightShape
		System.Single shapeRadius = data.shapeRadius

		light.shapeRadius = shapeRadius
		System.Single spotAngle = data.spotAngle

		component.spotAngle = spotAngle
		System.Single innerSpotPercent = data.innerSpotPercent

		light.innerSpotPercent = innerSpotPercent
		System.Single aspectRatio = data.aspectRatio

		light.aspectRatio = aspectRatio
		System.Single shapeWidth = data.shapeWidth

		light.shapeWidth = shapeWidth
		System.Single shapeHeight = data.shapeHeight

		light.shapeHeight = shapeHeight
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyLightPrefab
	System.Void .ctor()

		base..ctor()
		return


