Type: DarkForeground


	Generated Pseudocode:

	Declaring Type: DarkForeground
	System.Boolean IsActive()
		UnityEngine.Material m_Material = this.m_Material
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_Material, local3) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.Rendering.ClampedFloatParameter intensity = this.intensity
		     += 504
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local6 = 0
		    return constant22
		endif
        
		ulong local7 = 0
		return local7
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: DarkForeground
	UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint get_injectionPoint()
		return 3



	Generated Pseudocode:

	Declaring Type: DarkForeground
	System.Void Setup()

		UnityEngine.Shader shader = UnityEngine.Shader.Find("Hidden/Shader/DarkForeground") //(String name)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(shader, local4) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Unable to find shader 'Hidden/Shader/DarkForeground'. Post Process Volume DarkForeground is unable to load.") //(Object message)
		    return
		endif
        

		UnityEngine.Shader shader2 = UnityEngine.Shader.Find("Hidden/Shader/DarkForeground") //(String name)
		UnityEngine.Material material = new UnityEngine.Material()

		material..ctor(shader2) //(Shader shader)
		this.m_Material = material



	Generated Pseudocode:

	Declaring Type: DarkForeground
	System.Void Render(UnityEngine.Rendering.CommandBuffer cmd, UnityEngine.Rendering.HighDefinition.HDCamera camera, UnityEngine.Rendering.RTHandle source, UnityEngine.Rendering.RTHandle destination)
		UnityEngine.Material m_Material = this.m_Material
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(m_Material, local7) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Rendering.ClampedFloatParameter intensity = this.intensity
		    UnityEngine.Material m_Material2 = this.m_Material

		    System.Single value = intensity.value

		    m_Material2.SetFloat("_Intensity", value) //(String name, Single value)
		    UnityEngine.Rendering.ClampedFloatParameter interpolatedDepth = this.interpolatedDepth
		    UnityEngine.Material m_Material3 = this.m_Material

		    System.Single value2 = interpolatedDepth.value
		    value = value2

		    m_Material3.SetFloat("_InterpolatedDepth", value) //(String name, Single value)
		    UnityEngine.Rendering.ColorParameter foregroundColor = this.foregroundColor
		    UnityEngine.Material m_Material4 = this.m_Material

		    T value3 = .value

		    m_Material4.SetColor()
		    UnityEngine.Rendering.ClampedFloatParameter distance = this.distance
		    UnityEngine.Material m_Material5 = this.m_Material

		    System.Single value4 = distance.value
		    value = value4

		    m_Material5.SetFloat("_Distance", value) //(String name, Single value)
		    DarkForeground/BlendModeParameter blendMode = this.blendMode
		    UnityEngine.Material m_Material6 = this.m_Material

		    DarkForeground/BlendMode value5 = blendMode.value
		    System.Int32 local30 = value5.value__

		    m_Material6.SetInt("_BlendMode", local30) //(String name, Int32 value)
		    UnityEngine.Material m_Material7 = this.m_Material

		    UnityEngine.Texture texture = UnityEngine.Rendering.RTHandle.op_Implicit(source) //(RTHandle handle)

		    m_Material7.SetTexture("_InputTexture", texture) //(String name, Texture value)
		    ulong local36 = 0

		    UnityEngine.Rendering.HighDefinition.HDUtils.DrawFullScreen()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: DarkForeground
	System.Void Cleanup()
		UnityEngine.Material m_Material = this.m_Material

		UnityEngine.Rendering.CoreUtils.Destroy(m_Material) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: DarkForeground
	System.Void .ctor()
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter = new UnityEngine.Rendering.ClampedFloatParameter()
		ulong local2 = 0
		ulong local3 = 0

		clampedFloatParameter..ctor(local3, local2, 1, local5) //(Single value, Single min, Single max, Boolean overrideState)
		this.intensity = clampedFloatParameter
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter2 = new UnityEngine.Rendering.ClampedFloatParameter()
		ulong local7 = 0
		ulong local8 = 0

		clampedFloatParameter2..ctor(local8, local7, 20, local10) //(Single value, Single min, Single max, Boolean overrideState)
		this.interpolatedDepth = clampedFloatParameter2

		UnityEngine.Color red = UnityEngine.Color.red
		UnityEngine.Rendering.ColorParameter colorParameter = new UnityEngine.Rendering.ColorParameter()

		colorParameter..ctor()
		this.foregroundColor = colorParameter
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter3 = new UnityEngine.Rendering.ClampedFloatParameter()
		ulong local18 = 0

		clampedFloatParameter3..ctor(0.699999988079071, local18, 1, local20) //(Single value, Single min, Single max, Boolean overrideState)
		this.distance = clampedFloatParameter3
		DarkForeground/BlendModeParameter blendModeParameter = new DarkForeground/BlendModeParameter()
		ulong local23 = 0
		ulong local24 = 0

		blendModeParameter..ctor(local24, local23) //(BlendMode value, Boolean overrideState)
		this.blendMode = blendModeParameter

		base..ctor()
		return


