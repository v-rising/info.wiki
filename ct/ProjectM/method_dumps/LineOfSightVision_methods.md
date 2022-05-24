Type: LineOfSightVision


	Generated Pseudocode:

	Declaring Type: LineOfSightVision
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

	Declaring Type: LineOfSightVision
	UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint get_injectionPoint()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: LineOfSightVision
	System.Void Setup()

		UnityEngine.Shader shader = UnityEngine.Shader.Find("Hidden/Shader/LineOfSightVision") //(String name)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(shader, local4) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Unable to find shader 'Hidden/Shader/LineOfSightVision'. Post Process Volume LineOfSightVision is unable to load.") //(Object message)
		    return
		endif
        

		UnityEngine.Shader shader2 = UnityEngine.Shader.Find("Hidden/Shader/LineOfSightVision") //(String name)
		UnityEngine.Material material = new UnityEngine.Material()

		material..ctor(shader2) //(Shader shader)
		this.m_Material = material



	Generated Pseudocode:

	Declaring Type: LineOfSightVision
	System.Void Render(UnityEngine.Rendering.CommandBuffer cmd, UnityEngine.Rendering.HighDefinition.HDCamera camera, UnityEngine.Rendering.RTHandle source, UnityEngine.Rendering.RTHandle destination)
		UnityEngine.Material m_Material = this.m_Material
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(m_Material, local7) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Rendering.ClampedFloatParameter intensity = this.intensity
		    UnityEngine.Material m_Material2 = this.m_Material

		    System.Single value = intensity.value

		    m_Material2.SetFloat("_Intensity", value) //(String name, Single value)
		    UnityEngine.Rendering.FloatParameter fadeDistanceStart = this.FadeDistanceStart
		    UnityEngine.Material m_Material3 = this.m_Material

		    System.Single value2 = fadeDistanceStart.value
		    value = value2

		    m_Material3.SetFloat("_FadeDistanceStart", value) //(String name, Single value)
		    UnityEngine.Rendering.FloatParameter fadeDistanceEnd = this.FadeDistanceEnd
		    UnityEngine.Material m_Material4 = this.m_Material

		    System.Single value3 = fadeDistanceEnd.value
		    value = value3

		    m_Material4.SetFloat("_FadeDistanceEnd", value) //(String name, Single value)
		    UnityEngine.Material m_Material5 = this.m_Material

		    UnityEngine.Texture texture = UnityEngine.Rendering.RTHandle.op_Implicit(source) //(RTHandle handle)

		    m_Material5.SetTexture("_InputTexture", texture) //(String name, Texture value)
		    ulong local26 = 0

		    UnityEngine.Rendering.HighDefinition.HDUtils.DrawFullScreen()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: LineOfSightVision
	System.Void Cleanup()
		UnityEngine.Material m_Material = this.m_Material

		UnityEngine.Rendering.CoreUtils.Destroy(m_Material) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: LineOfSightVision
	System.Void .ctor()
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter = new UnityEngine.Rendering.ClampedFloatParameter()
		ulong local2 = 0
		ulong local3 = 0

		clampedFloatParameter..ctor(local3, local2, 1, local5) //(Single value, Single min, Single max, Boolean overrideState)
		this.intensity = clampedFloatParameter
		UnityEngine.Rendering.FloatParameter floatParameter = new UnityEngine.Rendering.FloatParameter()
		ulong local8 = 0

		floatParameter..ctor(20, local8) //(Single value, Boolean overrideState)
		this.FadeDistanceStart = floatParameter
		UnityEngine.Rendering.FloatParameter floatParameter2 = new UnityEngine.Rendering.FloatParameter()
		ulong local11 = 0

		floatParameter2..ctor(30, local11) //(Single value, Boolean overrideState)
		this.FadeDistanceEnd = floatParameter2

		base..ctor()
		return


