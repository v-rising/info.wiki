Type: CustomVignette


	Generated Pseudocode:

	Declaring Type: CustomVignette
	System.Boolean IsActive()
		UnityEngine.Material m_Material = this.m_Material
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(m_Material, local3) //(Object x, Object y)

		if (boolean == False)
		    return boolean
		endif
        
		UnityEngine.Rendering.FloatParameter intensity = this.Intensity
		 += 504
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local6 = 0
		return constant12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CustomVignette
	UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint get_injectionPoint()
		return 2



	Generated Pseudocode:

	Declaring Type: CustomVignette
	System.Void Setup()

		UnityEngine.Shader shader = UnityEngine.Shader.Find("Hidden/Shader/CustomVignette") //(String name)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(shader, local4) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Debug.LogError("Unable to find shader 'Hidden/Shader/CustomVignette'. Post Process Volume CustomVignette is unable to load.") //(Object message)
		    return
		endif
        

		UnityEngine.Shader shader2 = UnityEngine.Shader.Find("Hidden/Shader/CustomVignette") //(String name)
		UnityEngine.Material material = new UnityEngine.Material()

		material..ctor(shader2) //(Shader shader)
		this.m_Material = material



	Generated Pseudocode:

	Declaring Type: CustomVignette
	System.Void Override(UnityEngine.Rendering.VolumeComponent state, System.Single interpFactor)
		  = state.

		[instruction error - managed method being called is null]
		UnityEngine.Rendering.FloatParameter intensity = this.Intensity

		System.Single value = intensity.value
		interpFactor = value

		[instruction error - managed method being called is null]
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		state.OnDestroy()
		  = state.

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CustomVignette
	System.Void Render(UnityEngine.Rendering.CommandBuffer cmd, UnityEngine.Rendering.HighDefinition.HDCamera camera, UnityEngine.Rendering.RTHandle source, UnityEngine.Rendering.RTHandle destination)
		UnityEngine.Material m_Material = this.m_Material
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(m_Material, local7) //(Object x, Object y)

		if (boolean == False)
		    UnityEngine.Rendering.TextureParameter overlayTexture = this.OverlayTexture

		    UnityEngine.Texture value = overlayTexture.value
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(value, local12) //(Object x, Object y)

		    if (boolean2 == False)
		        UnityEngine.Rendering.TextureParameter secOverlayTex = this.SecOverlayTex

		        UnityEngine.Texture value2 = secOverlayTex.value
		        ulong local17 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(value2, local17) //(Object x, Object y)

		        if (boolean3 == False)
		            UnityEngine.Rendering.TextureParameter maskTexture = this.MaskTexture

		            UnityEngine.Texture value3 = maskTexture.value
		            ulong local22 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality(value3, local22) //(Object x, Object y)

		            if (boolean4 == False)
		                UnityEngine.Rendering.TextureParameter distortionTexture = this.DistortionTexture

		                UnityEngine.Texture value4 = distortionTexture.value
		                ulong local27 = 0

		                System.Boolean boolean5 = UnityEngine.Object.op_Equality(value4, local27) //(Object x, Object y)

		                if (boolean5 == False)
		                    UnityEngine.Rendering.ColorParameter colorTint = this.ColorTint

		                    T value5 = .value
		                    UnityEngine.Rendering.ColorParameter colorTint2 = this.ColorTint
		                    UnityEngine.Material m_Material2 = this.m_Material

		                    T value6 = .value

		                    m_Material2.SetColor()
		                    ulong local36 = 0
		                    UnityEngine.Rendering.BoolParameter uvPolarCoordinates = this.UvPolarCoordinates

		                    System.Boolean boolean6 = UnityEngine.Rendering.VolumeParameter`1.op_Equality(uvPolarCoordinates, local36) //(VolumeParameter`1 lhs, T rhs)
		                    UnityEngine.Material m_Material3 = this.m_Material

		                    if (boolean6 == False)
		                    else
		                        ulong local40 = 0
		                    endif
                            

		                    m_Material3.SetFloat("_UsePolarCoord", local40) //(String name, Single value)
		                    UnityEngine.Rendering.ClampedFloatParameter distortion = this.Distortion
		                    UnityEngine.Material m_Material4 = this.m_Material

		                    System.Single value7 = distortion.value

		                    m_Material4.SetFloat("_Distortion", value7) //(String name, Single value)
		                    UnityEngine.Rendering.FloatParameter intensity = this.Intensity
		                    UnityEngine.Material m_Material5 = this.m_Material

		                    System.Single value8 = intensity.value
		                    value7 = value8

		                    m_Material5.SetFloat("_Intensity", value7) //(String name, Single value)
		                    UnityEngine.Rendering.Vector4Parameter overlayTilingScrolling = this.OverlayTilingScrolling
		                    UnityEngine.Material m_Material6 = this.m_Material

		                    T value9 = .value

		                    m_Material6.SetVector()
		                    UnityEngine.Rendering.Vector4Parameter secOverlayTilingScrolling = this.SecOverlayTilingScrolling
		                    UnityEngine.Material m_Material7 = this.m_Material

		                    T value10 = .value

		                    m_Material7.SetVector()
		                    UnityEngine.Rendering.Vector4Parameter distortionTilingScrolling = this.DistortionTilingScrolling
		                    UnityEngine.Material m_Material8 = this.m_Material

		                    T value11 = .value

		                    m_Material8.SetVector()
		                    UnityEngine.Rendering.TextureParameter overlayTexture2 = this.OverlayTexture
		                    UnityEngine.Material m_Material9 = this.m_Material

		                    UnityEngine.Texture value12 = overlayTexture2.value

		                    m_Material9.SetTexture("_OverlayTex", value12) //(String name, Texture value)
		                    UnityEngine.Rendering.TextureParameter secOverlayTex2 = this.SecOverlayTex
		                    UnityEngine.Material m_Material10 = this.m_Material

		                    UnityEngine.Texture value13 = secOverlayTex2.value

		                    m_Material10.SetTexture("_SecOverlayTex", value13) //(String name, Texture value)
		                    UnityEngine.Rendering.TextureParameter maskTexture2 = this.MaskTexture
		                    UnityEngine.Material m_Material11 = this.m_Material

		                    UnityEngine.Texture value14 = maskTexture2.value

		                    m_Material11.SetTexture("_MaskTex", value14) //(String name, Texture value)
		                    UnityEngine.Rendering.TextureParameter distortionTexture2 = this.DistortionTexture
		                    UnityEngine.Material m_Material12 = this.m_Material

		                    UnityEngine.Texture value15 = distortionTexture2.value

		                    m_Material12.SetTexture("_DistTex", value15) //(String name, Texture value)
		                    UnityEngine.Material m_Material13 = this.m_Material

		                    UnityEngine.Texture texture = UnityEngine.Rendering.RTHandle.op_Implicit(source) //(RTHandle handle)

		                    m_Material13.SetTexture("_InputTexture", texture) //(String name, Texture value)
		                    ulong local86 = 0

		                    UnityEngine.Rendering.HighDefinition.HDUtils.DrawFullScreen()
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: CustomVignette
	System.Void Cleanup()
		UnityEngine.Material m_Material = this.m_Material

		UnityEngine.Rendering.CoreUtils.Destroy(m_Material) //(Object obj)
		return



	Generated Pseudocode:

	Declaring Type: CustomVignette
	System.Void .ctor()
		UnityEngine.Rendering.FloatParameter floatParameter = new UnityEngine.Rendering.FloatParameter()
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		floatParameter..ctor(local4, local3) //(Single value, Boolean overrideState)
		this.Intensity = floatParameter

		UnityEngine.Color white = UnityEngine.Color.white
		UnityEngine.Rendering.ColorParameter colorParameter = new UnityEngine.Rendering.ColorParameter()

		colorParameter..ctor()
		this.ColorTint = colorParameter
		UnityEngine.Rendering.BoolParameter boolParameter = new UnityEngine.Rendering.BoolParameter()
		ulong local14 = 0
		ulong local15 = 0

		boolParameter..ctor(local15, local14) //(Boolean value, Boolean overrideState)
		this.UvPolarCoordinates = boolParameter
		UnityEngine.Rendering.TextureParameter textureParameter = new UnityEngine.Rendering.TextureParameter()
		ulong local18 = 0
		ulong local19 = 0

		textureParameter..ctor(local19, local18) //(Texture value, Boolean overrideState)
		this.OverlayTexture = textureParameter
		ulong local20 = 0
		ulong local21 = 0

		[instruction error - managed method being called is null]
		UnityEngine.Rendering.Vector4Parameter vector4Parameter = new UnityEngine.Rendering.Vector4Parameter()
		ulong local25 = 0

		vector4Parameter..ctor(local20, local25) //(Vector4 value, Boolean overrideState)
		this.OverlayTilingScrolling = vector4Parameter
		UnityEngine.Rendering.TextureParameter textureParameter2 = new UnityEngine.Rendering.TextureParameter()
		ulong local28 = 0
		ulong local29 = 0

		textureParameter2..ctor(local29, local28) //(Texture value, Boolean overrideState)
		this.SecOverlayTex = textureParameter2
		ulong local30 = 0

		[instruction error - managed method being called is null]
		UnityEngine.Rendering.Vector4Parameter vector4Parameter2 = new UnityEngine.Rendering.Vector4Parameter()
		ulong local34 = 0

		vector4Parameter2..ctor(local30, local34) //(Vector4 value, Boolean overrideState)
		this.SecOverlayTilingScrolling = vector4Parameter2
		UnityEngine.Rendering.TextureParameter textureParameter3 = new UnityEngine.Rendering.TextureParameter()
		ulong local37 = 0
		ulong local38 = 0

		textureParameter3..ctor(local38, local37) //(Texture value, Boolean overrideState)
		this.MaskTexture = textureParameter3
		UnityEngine.Rendering.TextureParameter textureParameter4 = new UnityEngine.Rendering.TextureParameter()
		ulong local41 = 0
		ulong local42 = 0

		textureParameter4..ctor(local42, local41) //(Texture value, Boolean overrideState)
		this.DistortionTexture = textureParameter4
		ulong local43 = 0

		[instruction error - managed method being called is null]
		UnityEngine.Rendering.Vector4Parameter vector4Parameter3 = new UnityEngine.Rendering.Vector4Parameter()
		ulong local47 = 0

		vector4Parameter3..ctor(local43, local47) //(Vector4 value, Boolean overrideState)
		this.DistortionTilingScrolling = vector4Parameter3
		UnityEngine.Rendering.ClampedFloatParameter clampedFloatParameter = new UnityEngine.Rendering.ClampedFloatParameter()
		ulong local49 = 0
		ulong local50 = 0

		clampedFloatParameter..ctor(local50, local49, 1, local21) //(Single value, Single min, Single max, Boolean overrideState)
		this.Distortion = clampedFloatParameter

		base..ctor()
		return


