Type: SetVisionDataSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Presentation.CalculateVisionSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Presentation.CalculateVisionSystem>()
		this._CalculateVisionSystem = orCreateSystem

		UnityEngine.ComputeShader computeShader = UnityEngine.Resources.Load<UnityEngine.ComputeShader>("Rendering/BlurVisionTexture") //(String path)
		this._ComputeShader = computeShader

		ProjectM.LineOfSightVisionSettings lineOfSightVisionSettings = UnityEngine.Resources.Load<ProjectM.LineOfSightVisionSettings>("Rendering/LineOfSightVisionSettings") //(String path)
		this._Settings = lineOfSightVisionSettings
		UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()
		ulong local7 = 0
		ulong local8 = 0

		renderTexture..ctor(128, 128, local8, local7) //(Int32 width, Int32 height, Int32 depth, RenderTextureFormat format)

		renderTexture.name = "VisionRenderTextureSmall"

		renderTexture.enableRandomWrite = True
		this._SmallRenderTexture = renderTexture
		UnityEngine.RenderTexture _SmallRenderTexture = this._SmallRenderTexture

		System.Boolean boolean = _SmallRenderTexture.Create()
		UnityEngine.RenderTexture renderTexture2 = new UnityEngine.RenderTexture()
		ulong local15 = 0

		renderTexture2..ctor(256, 256, local15, local7) //(Int32 width, Int32 height, Int32 depth, RenderTextureFormat format)

		renderTexture2.name = "VisionRenderTextureUpscaled"

		renderTexture2.enableRandomWrite = True
		this._UpscaledRenderTexture = renderTexture2
		UnityEngine.RenderTexture _UpscaledRenderTexture = this._UpscaledRenderTexture

		System.Boolean boolean2 = _UpscaledRenderTexture.Create()
		ProjectM.LineOfSightVisionSettings _Settings = this._Settings
		System.Boolean pointSamplingRawTexture = _Settings.PointSamplingRawTexture

		UnityEngine.Texture2D texture2D = this.CreateRawDataTexture(pointSamplingRawTexture) //(Boolean pointSampling)
		this._RawDataTexture = texture2D
		UnityEngine.Texture2D texture2D2 = new UnityEngine.Texture2D()

		texture2D2..ctor(1, 1, 1, local7, local26) //(Int32 width, Int32 height, TextureFormat textureFormat, Boolean mipChain, Boolean linear)

		texture2D2.name = "DefaultVisionTexture"
		this._DefaultTexture = texture2D2
		System.Int32 1 = 1
		UnityEngine.Texture2D _DefaultTexture = this._DefaultTexture
		System.Byte[] local29 = new System.Byte[0]
		local29[0] = 255

		_DefaultTexture.SetPixelData<System.Byte>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void MakeSureLastFrameTextureIsSameSizeAsCurrent(UnityEngine.Texture currentTexture)
		UnityEngine.RenderTexture _LastFrameRenderTexture = this._LastFrameRenderTexture
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_LastFrameRenderTexture, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RenderTexture _LastFrameRenderTexture2 = this._LastFrameRenderTexture

		    System.Int32 width = _LastFrameRenderTexture2.width

		    System.Int32 width2 = currentTexture.width

		    if (width == width2)
		        UnityEngine.RenderTexture _LastFrameRenderTexture3 = this._LastFrameRenderTexture

		        System.Int32 height = _LastFrameRenderTexture3.height
		        width = height

		        System.Int32 height2 = currentTexture.height

		        if (width == height2)
                    goto INSN_180AC37A2
                endif
		    endif
            
		    UnityEngine.RenderTexture _LastFrameRenderTexture4 = this._LastFrameRenderTexture

		    _LastFrameRenderTexture4.Release()
		    this._LastFrameRenderTexture = 0
		endif
        
		UnityEngine.RenderTexture _LastFrameRenderTexture5 = this._LastFrameRenderTexture
		ulong local17 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_LastFrameRenderTexture5, local17) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_180AC3895
        endif

		System.Int32 width3 = currentTexture.width

		System.Int32 height3 = currentTexture.height
		UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()

		renderTexture..ctor()

		renderTexture.name = "VisionRenderLastFrameTexture"

		renderTexture.enableRandomWrite = True
		this._LastFrameRenderTexture = renderTexture
		UnityEngine.RenderTexture _LastFrameRenderTexture6 = this._LastFrameRenderTexture

		System.Boolean boolean3 = _LastFrameRenderTexture6.Create()
		ulong local30 = 0
		this._LastFrameState = local30
		this._LastFrameState.TextureOffset.y = local30

		INSN_180AC3895:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	UnityEngine.Texture2D CreateRawDataTexture(System.Boolean pointSampling)
		UnityEngine.Texture2D texture2D = new UnityEngine.Texture2D()

		texture2D..ctor()

		texture2D.name = "RawVisionTexture"

		texture2D.set_filterMode()
		System.Int32 1 = 1

		texture2D.wrapMode = 1
		return texture2D
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void OnDestroy()
		UnityEngine.RenderTexture _SmallRenderTexture = this._SmallRenderTexture

		_SmallRenderTexture.Release()
		UnityEngine.RenderTexture _UpscaledRenderTexture = this._UpscaledRenderTexture

		_UpscaledRenderTexture.Release()
		UnityEngine.RenderTexture _LastFrameRenderTexture = this._LastFrameRenderTexture
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_LastFrameRenderTexture, local7) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RenderTexture _LastFrameRenderTexture2 = this._LastFrameRenderTexture

		    _LastFrameRenderTexture2.Release()
		endif
        
		UnityEngine.Texture2D _RawDataTexture = this._RawDataTexture

		UnityEngine.Object.Destroy(_RawDataTexture) //(Object obj)
		UnityEngine.Texture2D _DefaultTexture = this._DefaultTexture

		UnityEngine.Object.Destroy(_DefaultTexture) //(Object obj)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void OnStopRunning()
		ulong local1 = 0
		UnityEngine.Texture2D _DefaultTexture = this._DefaultTexture

		ProjectM.Presentation.SetVisionDataSystem.SetShaderData()
		ulong local5 = 0

		base.FieldGetter(local5, null, local1) //(String typeName, String fieldName, Object& val)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void OnUpdate()
		ProjectM.Presentation.CalculateVisionSystem _CalculateVisionSystem = this._CalculateVisionSystem
		ulong local3 = 0

		ProjectM.Presentation.CalculateVisionSystem/VisionData visionDataAsync = .GetVisionDataAsync()
		UnityEngine.Texture2D _DefaultTexture = this._DefaultTexture
		ulong local7 = 0
		ulong local9 = 0

		ProjectM.Presentation.SetVisionDataSystem.SetShaderData(_DefaultTexture, _CalculateVisionSystem, null, local3, local7) //(Texture texture, float2 offset, float2 scale, float3 playerPosition, Boolean enabled)
		return

		_DefaultTexture.Complete()
		UnityEngine.Texture2D _RawDataTexture = this._RawDataTexture
		ulong local13 = 0

		UnityEngine.FilterMode filterMode = _RawDataTexture.filterMode
		ProjectM.LineOfSightVisionSettings _Settings = this._Settings
		System.Boolean local16 = filterMode == 0

		if (_Settings.PointSamplingRawTexture != local16)
		    UnityEngine.Texture2D _RawDataTexture2 = this._RawDataTexture

		    UnityEngine.Object.Destroy(_RawDataTexture2) //(Object obj)
		    ProjectM.LineOfSightVisionSettings _Settings2 = this._Settings
		    System.Boolean pointSamplingRawTexture = _Settings2.PointSamplingRawTexture

		    UnityEngine.Texture2D texture2D = this.CreateRawDataTexture(pointSamplingRawTexture) //(Boolean pointSampling)
		    this._RawDataTexture = texture2D
		endif
        
		UnityEngine.Texture2D _RawDataTexture3 = this._RawDataTexture
		ulong local24 = 0
		ulong local26 = 0

		_RawDataTexture3.SetPixelData<System.Byte>(local13, local26, local24) //(NativeArray`1 data, Int32 mipLevel, Int32 sourceDataStartIndex)
		UnityEngine.Texture2D _RawDataTexture4 = this._RawDataTexture

		_RawDataTexture4.Apply()
		UnityEngine.ComputeShader _ComputeShader = this._ComputeShader

		System.Int32 int32 = _ComputeShader.FindKernel("Blur") //(String name)
		UnityEngine.ComputeShader _ComputeShader2 = this._ComputeShader
		UnityEngine.Texture2D _RawDataTexture5 = this._RawDataTexture
		ulong local34 = 0

		_ComputeShader2.SetTexture(int32, "SourceTexture", _RawDataTexture5) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader3 = this._ComputeShader
		UnityEngine.RenderTexture _SmallRenderTexture = this._SmallRenderTexture

		_ComputeShader3.SetTexture(int32, "Texture", _SmallRenderTexture) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader4 = this._ComputeShader
		System.Int64 local38 = 16

		_ComputeShader4.Dispatch(int32, local38, local38, local39) //(Int32 kernelIndex, Int32 threadGroupsX, Int32 threadGroupsY, Int32 threadGroupsZ)
		UnityEngine.ComputeShader _ComputeShader5 = this._ComputeShader

		System.Int32 int322 = _ComputeShader5.FindKernel("Upscale") //(String name)
		UnityEngine.ComputeShader _ComputeShader6 = this._ComputeShader
		int32 = int322
		UnityEngine.RenderTexture _SmallRenderTexture2 = this._SmallRenderTexture

		_ComputeShader6.SetTexture(int322, "InputTexture", _SmallRenderTexture2) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader7 = this._ComputeShader
		UnityEngine.RenderTexture _UpscaledRenderTexture = this._UpscaledRenderTexture
		int322 = int32

		_ComputeShader7.SetTexture(int322, "UpscaledTexture", _UpscaledRenderTexture) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader8 = this._ComputeShader
		System.Int64 local48 = 32
		int322 = int32

		_ComputeShader8.Dispatch(int322, local48, local48, local49) //(Int32 kernelIndex, Int32 threadGroupsX, Int32 threadGroupsY, Int32 threadGroupsZ)
		ProjectM.LineOfSightVisionSettings _Settings3 = this._Settings
		ProjectM.LineOfSightVisionSettings/LineOfSightVisionTextureEnum texture = _Settings3.Texture

		if (texture == 0)
            goto INSN_180AC4171
        endif

		if (texture == 1)
            goto INSN_180AC416B
        endif

		INSN_180AC416B:

		INSN_180AC4171:
		UnityEngine.Texture2D _RawDataTexture6 = this._RawDataTexture

		this.MakeSureLastFrameTextureIsSameSizeAsCurrent(_RawDataTexture6) //(Texture currentTexture)

		if (this._LastFrameState == local34)
            goto INSN_180AC440A
        endif

		if (_RawDataTexture6 == 0)
            goto INSN_180AC440A
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local57 = 0

		if (_RawDataTexture6 == 0)
            goto INSN_180AC440A
        endif
		Unity.Mathematics.int2 textureOffset = this._LastFrameState.TextureOffset
		 -= textureOffset
		int32 -= textureOffset
		UnityEngine.ComputeShader _ComputeShader9 = this._ComputeShader

		System.Int32 int323 = _ComputeShader9.FindKernel("AddLastFrameTextureToCurrent") //(String name)
		UnityEngine.ComputeShader _ComputeShader10 = this._ComputeShader
		UnityEngine.RenderTexture _LastFrameRenderTexture = this._LastFrameRenderTexture

		_ComputeShader10.SetTexture(int323, "InputLastFrameTexture", _LastFrameRenderTexture) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader11 = this._ComputeShader

		_ComputeShader11.SetTexture(int323, "OutputNewFrameTexture", _RawDataTexture6) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader12 = this._ComputeShader

		_ComputeShader12.SetInt()
		UnityEngine.ComputeShader _ComputeShader13 = this._ComputeShader

		_ComputeShader13.SetInt()
		UnityEngine.ComputeShader _ComputeShader14 = this._ComputeShader

		System.Int32 width = _RawDataTexture6.width

		_ComputeShader14.SetInt("TextureWidth", width) //(String name, Int32 val)
		UnityEngine.ComputeShader _ComputeShader15 = this._ComputeShader

		System.Int32 height = _RawDataTexture6.height
		width = height

		_ComputeShader15.SetInt("TextureHeight", width) //(String name, Int32 val)
		ProjectM.LineOfSightVisionSettings _Settings4 = this._Settings
		UnityEngine.ComputeShader _ComputeShader16 = this._ComputeShader
		System.Single historyFadeSpeed = _Settings4.HistoryFadeSpeed

		Unity.Core.TimeData time = base.Time
		System.Single local80 = historyFadeSpeed * time.DeltaTime

		_ComputeShader16.SetFloat("HistoryFadeSpeed", local80) //(String name, Single val)
		ProjectM.LineOfSightVisionSettings _Settings5 = this._Settings
		UnityEngine.ComputeShader _ComputeShader17 = this._ComputeShader

		Unity.Core.TimeData time2 = base.Time
		System.Single deltaTime = time2.DeltaTime

		System.Single single = UnityEngine.Mathf.Clamp01(deltaTime) //(Single value)
		local80 = single

		_ComputeShader17.SetFloat("SeeNewVisionLerpValue", local80) //(String name, Single val)
		UnityEngine.ComputeShader _ComputeShader18 = this._ComputeShader

		System.Int32 width2 = _RawDataTexture6.width

		System.Int32 height2 = _RawDataTexture6.height

		_ComputeShader18.Dispatch()

		INSN_180AC440A:
		UnityEngine.ComputeShader _ComputeShader19 = this._ComputeShader

		System.Int32 int324 = _ComputeShader19.FindKernel("CopyCurrentTextureToHistoryTexture") //(String name)
		UnityEngine.ComputeShader _ComputeShader20 = this._ComputeShader

		_ComputeShader20.SetTexture(int324, "InputNewFrameTexture", _RawDataTexture6) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader21 = this._ComputeShader
		UnityEngine.RenderTexture _LastFrameRenderTexture2 = this._LastFrameRenderTexture

		_ComputeShader21.SetTexture(int324, "OutputLastFrameTexture", _LastFrameRenderTexture2) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader _ComputeShader22 = this._ComputeShader

		System.Int32 width3 = _RawDataTexture6.width
		int323 = width3

		System.Int32 height3 = _RawDataTexture6.height
		height3 = int323

		_ComputeShader22.Dispatch()
		this._LastFrameState = 1

		Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		System.Single single2 = ProjectM.Tiles.SpaceConversion.TileToLocal(128) //(Single value)

		ProjectM.Presentation.SetVisionDataSystem.SetShaderData()
		this._LastFrameState.TextureOffset = int32
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void SetDefaultShaderData()
		UnityEngine.Texture2D _DefaultTexture = this._DefaultTexture
		ulong local2 = 0

		ProjectM.Presentation.SetVisionDataSystem.SetShaderData()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	static System.Void SetShaderData(UnityEngine.Texture texture, Unity.Mathematics.float2 offset, Unity.Mathematics.float2 scale, Unity.Mathematics.float3 playerPosition, System.Boolean enabled)
		ulong local5 = 0

		UnityEngine.Rendering.HighDefinition.VisionManager instance = UnityEngine.Rendering.HighDefinition.VisionManager.Instance

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Single single = playerPosition.z

		[instruction error - managed method being called is null]
		  = instance.

		instance.SetVisionData()

		UnityEngine.Shader.SetGlobalTexture("g_VisionTexture", texture) //(String name, Texture value)

		UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()

		UnityEngine.Shader.SetGlobalVector()
		System.Single single2 = playerPosition.z

		[instruction error - managed method being called is null]
		  = single2.

		UnityEngine.Vector4 vector42 = UnityEngine.Vector4.op_Implicit()

		UnityEngine.Shader.SetGlobalVector()

		UnityEngine.Vector4 vector43 = UnityEngine.Vector4.op_Implicit()

		UnityEngine.Shader.SetGlobalVector()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.SetVisionDataSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


