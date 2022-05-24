Type: BatFormFog


	Generated Pseudocode:

	Declaring Type: BatFormFog
	System.Boolean IsActive()
		UnityEngine.Material m_Material = this.m_Material
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_Material, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        
		UnityEngine.Rendering.ClampedFloatParameter intensity = this.intensity
		 += 504
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local6 = 0
		return constant12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: BatFormFog
	UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint get_injectionPoint()
		return 3



	Generated Pseudocode:

	Declaring Type: BatFormFog
	System.Void Setup()

		UnityEngine.Shader shader = UnityEngine.Shader.Find("Hidden/Shader/BatFormFog") //(String name)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(shader, local4) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Unable to find shader 'Hidden/Shader/BatFormFog'. Post Process Volume BatFormFog is unable to load.") //(Object message)
		    return
		endif
        

		UnityEngine.Shader shader2 = UnityEngine.Shader.Find("Hidden/Shader/BatFormFog") //(String name)
		UnityEngine.Material material = new UnityEngine.Material()

		material..ctor(shader2) //(Shader shader)
		this.m_Material = material

		System.Int32 int32 = UnityEngine.Shader.PropertyToID("_Intensity") //(String name)
		this.IntensityProperty = int32

		System.Int32 int322 = UnityEngine.Shader.PropertyToID("_InputTexture") //(String name)
		this.InputTextureProperty = int322

		System.Int32 int323 = UnityEngine.Shader.PropertyToID("_FogRadius") //(String name)
		this.FogRadiusProperty = int323

		System.Int32 int324 = UnityEngine.Shader.PropertyToID("_FogBlendStartDist") //(String name)
		this.FogBlendStartProperty = int324

		System.Int32 int325 = UnityEngine.Shader.PropertyToID("_BatFogColor") //(String name)
		this.BatFogColorProperty = int325

		System.Int32 int326 = UnityEngine.Shader.PropertyToID("_LocalPlayerPositionWS") //(String name)
		this.LocalPlayerPosProperty = int326
		return



	Generated Pseudocode:

	Declaring Type: BatFormFog
	System.Void Render(UnityEngine.Rendering.CommandBuffer cmd, UnityEngine.Rendering.HighDefinition.HDCamera camera, UnityEngine.Rendering.RTHandle source, UnityEngine.Rendering.RTHandle destination)
		UnityEngine.Material m_Material = this.m_Material
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(m_Material, local7) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Rendering.ClampedFloatParameter intensity = this.intensity
		    UnityEngine.Material m_Material2 = this.m_Material
		    System.Int32 intensityProperty = this.IntensityProperty

		    System.Single value = intensity.value

		    m_Material2.SetFloatImpl(intensityProperty, value) //(Int32 name, Single value)
		    UnityEngine.Rendering.ClampedFloatParameter fogRadius = this.fogRadius
		    UnityEngine.Material m_Material3 = this.m_Material
		    System.Int32 fogRadiusProperty = this.FogRadiusProperty

		    System.Single value2 = fogRadius.value
		    UnityEngine.Rendering.ClampedFloatParameter fogRadius2 = this.fogRadius

		    System.Single value3 = fogRadius2.value
		    value = value3

		    m_Material3.SetFloatImpl(fogRadiusProperty, value) //(Int32 name, Single value)
		    UnityEngine.Rendering.ClampedFloatParameter fogBlendStartDistance = this.fogBlendStartDistance
		    UnityEngine.Material m_Material4 = this.m_Material
		    System.Int32 fogBlendStartProperty = this.FogBlendStartProperty

		    System.Single value4 = fogBlendStartDistance.value
		    UnityEngine.Rendering.ClampedFloatParameter fogBlendStartDistance2 = this.fogBlendStartDistance
		    value2 = value4

		    System.Single value5 = fogBlendStartDistance2.value
		    value = value5

		    m_Material4.SetFloatImpl(fogBlendStartProperty, value) //(Int32 name, Single value)
		    UnityEngine.Rendering.ColorParameter fogColor = this.fogColor
		    UnityEngine.Material m_Material5 = this.m_Material

		    T value6 = .value

		    m_Material5.SetColor()
		    UnityEngine.Material m_Material6 = this.m_Material
		    ulong local36 = 0

		    UnityEngine.Rendering.HighDefinition.VisionManager instance = UnityEngine.Rendering.HighDefinition.VisionManager.Instance
		    System.Single single = instance.<PlayerPosition>k__BackingField.z

		    UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()

		    m_Material6.SetVector()
		    UnityEngine.Material m_Material7 = this.m_Material
		    System.Int32 inputTextureProperty = this.InputTextureProperty

		    UnityEngine.Texture texture = UnityEngine.Rendering.RTHandle.op_Implicit(source) //(RTHandle handle)

		    m_Material7.SetTextureImpl(inputTextureProperty, texture) //(Int32 name, Texture value)
		    ulong local49 = 0

		    UnityEngine.Rendering.HighDefinition.HDUtils.DrawFullScreen()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: BatFormFog
	System.Void Cleanup()
		UnityEngine.Material m_Material = this.m_Material

		UnityEngine.Rendering.CoreUtils.Destroy(m_Material) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: BatFormFog
	System.Void .ctor()
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter = new UnityEngine.Rendering.ClampedFloatParameter()
		ulong local2 = 0
		ulong local3 = 0

		clampedFloatParameter..ctor(local3, local2, 1, local5) //(Single value, Single min, Single max, Boolean overrideState)
		this.intensity = clampedFloatParameter

		UnityEngine.Color black = UnityEngine.Color.black
		UnityEngine.Rendering.ColorParameter colorParameter = new UnityEngine.Rendering.ColorParameter()

		colorParameter..ctor()
		this.fogColor = colorParameter
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter2 = new UnityEngine.Rendering.ClampedFloatParameter()

		clampedFloatParameter2..ctor(60, 0.0010000000474974513, 200, local14) //(Single value, Single min, Single max, Boolean overrideState)
		this.fogRadius = clampedFloatParameter2
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter3 = new UnityEngine.Rendering.ClampedFloatParameter()

		clampedFloatParameter3..ctor(45, 0.0010000000474974513, 200, local17) //(Single value, Single min, Single max, Boolean overrideState)
		this.fogBlendStartDistance = clampedFloatParameter3

		base..ctor()
		return


