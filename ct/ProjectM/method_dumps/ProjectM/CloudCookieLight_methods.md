Type: CloudCookieLight


	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void OnEnable()
		System.Int32 cookieResolution = this.CookieResolution
		System.Int32 1 = 1

		System.Int32 int32 = UnityEngine.Mathf.Max(1, cookieResolution) //(Int32 a, Int32 b)
		this.CookieResolution = int32
		ProjectM.CloudInProjectionSpace[] local4 = new ProjectM.CloudInProjectionSpace[300]
		this._Clouds = local4

		System.Int32 int322 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf<ProjectM.CloudInProjectionSpace>()
		UnityEngine.ComputeBuffer computeBuffer = new UnityEngine.ComputeBuffer()

		computeBuffer..ctor(300, int322) //(Int32 count, Int32 stride)
		this._CloudsComputeBuffer = computeBuffer

		CloudManager cloudManager = UnityEngine.Resources.Load<CloudManager>("CloudManager") //(String path)
		this._CloudManager = cloudManager
		ulong local9 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode
		ulong local11 = 0

		if (isBatchMode == False)
		    UnityEngine.RenderTexture renderTexture = new UnityEngine.RenderTexture()
		    int322 = local12

		    renderTexture..ctor()

		    renderTexture.enableRandomWrite = True
		    System.Int32 1 = 1

		    renderTexture.wrapMode = 1
		    ulong local19 = 0

		    renderTexture.useMipMap = local19

		    renderTexture.name = "Dynamic Cookie"
		    this._RenderTexture = renderTexture
		    UnityEngine.RenderTexture _RenderTexture = this._RenderTexture

		    System.Boolean boolean = _RenderTexture.Create()
		endif
        
		CloudManager _CloudManager = this._CloudManager

		UnityEngine.Texture2D texture = _CloudManager.GetTexture(local11) //(Int32 index)
		ulong local28 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(texture, local28) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182476245
        endif

		System.String string = System.String.Format("CloudTexture index {0} is missing in the CloudManager!", local30) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string, _CloudManager) //(Object message, Object context)

		INSN_182476245:
		local11 += 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Boolean HasAllResources()
		CloudManager _CloudManager = this._CloudManager
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(_CloudManager, local3) //(Object x, Object y)

		if (boolean != False)

		    CloudManager cloudManager = UnityEngine.Resources.Load<CloudManager>("CloudManager") //(String path)
		    this._CloudManager = cloudManager
		endif
        
		CloudManager _CloudManager2 = this._CloudManager
		ulong local8 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(_CloudManager2, local8) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_18247456C
        endif
		CloudManager _CloudManager3 = this._CloudManager
		UnityEngine.Texture2D[] cloudTextures = _CloudManager3.CloudTextures

		if (cloudTextures.Length == 0)
            goto INSN_182474545
        endif
		UnityEngine.Camera _Camera = this._Camera
		ulong local14 = 0

		System.Boolean boolean3 = UnityEngine.Object.op_Equality(_Camera, local14) //(Object x, Object y)

		if (boolean3 != False)
            goto INSN_1824744ED
        endif

		UnityEngine.GameObject gameObject = _Camera.gameObject

		System.Boolean activeInHierarchy = gameObject.activeInHierarchy

		if (activeInHierarchy != False)
            goto INSN_182474502
        endif

		INSN_1824744ED:
		ulong local20 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		this._Camera = main

		INSN_182474502:

		System.Boolean boolean4 = UnityEngine.Object.op_Equality()
		System.Boolean local25 = boolean4 == False
		return local25

		INSN_182474545:

		INSN_18247456C:

		UnityEngine.Debug.LogError("No CloudManager found at path Assets/Resources/CloudManager.asset") //(Object message)
		ulong local27 = 0
		return local27
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void LateUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean isBatchMode = UnityEngine.Application.isBatchMode

		if (isBatchMode == False)

		    if (this.DotsSystemControlUpdate == local3)

		        System.Boolean boolean = this.HasAllResources()

		        if (boolean != False)
		            ulong local8 = 0

		            System.Boolean isPlaying = UnityEngine.Application.isPlaying

		            if (isPlaying == False)

		                UnityEngine.Vector3 up = UnityEngine.Vector3.up
		                System.Single single = up.z

		                UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		                System.Single single2 = zero.z

		                ..ctor()
		                UnityEngine.Camera _Camera = this._Camera

		                UnityEngine.Transform transform = _Camera.transform

		                UnityEngine.Vector3 position = .position
		                System.Single single3 = position.z
		                UnityEngine.Camera _Camera2 = this._Camera

		                UnityEngine.Transform transform2 = _Camera2.transform

		                UnityEngine.Vector3 forward = .forward
		                System.Single single4 = forward.z

		                ..ctor()
		                ulong local30 = 0

		                System.Boolean boolean2 = .Raycast(local1, local2) //(Ray ray, Single& enter)

		                if (boolean2 != False)

		                    [instruction error - managed method being called is null]
		                      = boolean2.

		                    [instruction error - managed method being called is null]
		                      = boolean2.
		                else
		                endif
                        
		                ulong local35 = 0

		                ProjectM.CloudCookieEditorSingleton instance = ProjectM.CloudCookieEditorSingleton.Instance
		                System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> cloudLights = instance.CloudLights
		                System.Int32 _size = cloudLights._size
		                System.Boolean local39 = _size < 300

		                UnityEngine.Assertions.Assert.IsTrue(local39) //(Boolean condition)

		                Unity.Mathematics.float4x4 projectionMatrixStable = .GetProjectionMatrixStable()
		                Unity.Mathematics.float4 float4 = projectionMatrixStable.c1
		                Unity.Mathematics.float4 float42 = projectionMatrixStable.c2
		                Unity.Mathematics.float4 float43 = projectionMatrixStable.c3

		                UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()
		                System.Single single5 = matrix4x4.m01
		                System.Single single6 = matrix4x4.m02
		                System.Single single7 = matrix4x4.m03
		                System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> list = new System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring>()

		                list..ctor()
		                System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring> list2 = new System.Collections.Generic.List`1<ProjectM.CloudCookieAuthoring>()

		                list2..ctor()

		                System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean3 = .MoveNext()

		                if (boolean3 == False)
                            goto INSN_182474BB3
                        endif

		                if ( == 0)
                            goto INSN_182474B99
                        endif

		                list2.Add(local1) //(T item)

		                INSN_182474B99:

		                list.Add(local1) //(T item)

		                INSN_182474BB3:
		                ulong local59 = 0

		                .Dispose()

		                if (local58 != 0)
                            goto INSN_182474F9F
                        endif

		                UnityEngine.Transform transform3 = .transform

		                UnityEngine.Vector3 right = .right
		                System.Single single8 = right.z
		                System.Int64 local65 = 32
		                System.Int32 _size2 = list._size

		                if (local59 >= _size2)
                            goto INSN_182474D4A
                        endif
		                ulong local67 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                ProjectM.CloudInProjectionSpace cloudInProjectionSpace = ProjectM.CloudCookieLight.CalculateCloud()
		                local59 += 1
		                System.Int32 0 = 0
		                 += 0
		                local59 += 1
		                local65 += 8

		                INSN_182474D4A:
		                System.Int64 local74 = 32
		                System.Int32 _size3 = list2._size

		                if (local59 >= _size3)
                            goto INSN_182474E49
                        endif
		                ulong local76 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()

		                ProjectM.CloudInProjectionSpace cloudInProjectionSpace2 = ProjectM.CloudCookieLight.CalculateCloud()
		                local59 += 1
		                local59 += local59
		                System.Int32 0 = 0
		                 += 0
		                local59 += 1
		                local74 += 8

		                INSN_182474E49:
		                System.Int32 0 = 0

		                local59.SetData()

		                UnityEngine.Transform transform4 = .transform

		                UnityEngine.Vector3 forward2 = .forward
		                System.Single single9 = forward2.z
		                ulong local91 = 0

		                System.Single time = UnityEngine.Time.time
		                  = forward2.

		                .Dispatch()
		                ulong local96 = 0

		                UnityEngine.Rendering.HighDefinition.VisionManager instance2 = UnityEngine.Rendering.HighDefinition.VisionManager.Instance

		                instance2.SetSunCookieTexture()
		            endif
                    
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_182474F9F:



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void SetDataAndDispatch(Unity.Collections.NativeList`1<ProjectM.CloudInProjectionSpace> clouds, System.Int32 cloudShadowCount, System.Int32 cloudLightCount, System.Boolean dynamicCloudsEnabled, UnityEngine.Vector3 lightForward, System.Double time, System.Single cloudiness, Unity.Mathematics.float4x4& projectionMatrix)
		UnityEngine.ComputeBuffer _CloudsComputeBuffer = this._CloudsComputeBuffer
		ulong local10 = 0

		Unity.Collections.NativeArray`1<T> nativeArray = .AsArray()

		_CloudsComputeBuffer.SetData<ProjectM.CloudInProjectionSpace>()
		  = _CloudsComputeBuffer.
		  = _CloudsComputeBuffer.

		UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()
		System.Single single = matrix4x4.m01
		System.Single single2 = matrix4x4.m02
		System.Single single3 = matrix4x4.m20

		this.Dispatch()
		ulong local24 = 0

		UnityEngine.Rendering.HighDefinition.VisionManager instance = UnityEngine.Rendering.HighDefinition.VisionManager.Instance
		  = _CloudsComputeBuffer.
		  = _CloudsComputeBuffer.

		UnityEngine.Matrix4x4 matrix4x42 = Unity.Mathematics.float4x4.op_Implicit(local24) //(float4x4 m)
		System.Single single4 = matrix4x42.m01

		instance.SetSunCookieTexture()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	Unity.Mathematics.double2 GetWindVector(System.Double time)
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void Dispatch(System.Int32 cloudShadowCount, System.Int32 cloudLightCount, System.Boolean dynamicCloudsEnabled, UnityEngine.Vector3 lightForward, System.Double time, System.Single cloudiness, UnityEngine.Matrix4x4& projectionMatrix)
		UnityEngine.ComputeShader shader = this.Shader

		System.Int32 int32 = shader.FindKernel("Main") //(String name)
		CloudManager _CloudManager = this._CloudManager
		UnityEngine.ComputeShader shader2 = this.Shader
		ulong local14 = 0

		UnityEngine.Texture2D textureAndMagentaIfMissing = _CloudManager.GetTextureAndMagentaIfMissing(local14) //(Int32 index)
		ulong local16 = 0

		shader2.SetTexture(int32, "CloudTexture0", textureAndMagentaIfMissing) //(Int32 kernelIndex, String name, Texture texture)
		CloudManager _CloudManager2 = this._CloudManager
		UnityEngine.ComputeShader shader3 = this.Shader
		System.Int32 1 = 1

		UnityEngine.Texture2D textureAndMagentaIfMissing2 = _CloudManager2.GetTextureAndMagentaIfMissing(1) //(Int32 index)

		shader3.SetTexture(int32, "CloudTexture1", textureAndMagentaIfMissing2) //(Int32 kernelIndex, String name, Texture texture)
		CloudManager _CloudManager3 = this._CloudManager
		UnityEngine.ComputeShader shader4 = this.Shader
		System.Int32 2 = 2

		UnityEngine.Texture2D textureAndMagentaIfMissing3 = _CloudManager3.GetTextureAndMagentaIfMissing(2) //(Int32 index)

		shader4.SetTexture(int32, "CloudTexture2", textureAndMagentaIfMissing3) //(Int32 kernelIndex, String name, Texture texture)
		CloudManager _CloudManager4 = this._CloudManager
		UnityEngine.ComputeShader shader5 = this.Shader
		System.Int32 3 = 3

		UnityEngine.Texture2D textureAndMagentaIfMissing4 = _CloudManager4.GetTextureAndMagentaIfMissing(3) //(Int32 index)

		shader5.SetTexture(int32, "CloudTexture3", textureAndMagentaIfMissing4) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader shader6 = this.Shader
		UnityEngine.RenderTexture _RenderTexture = this._RenderTexture

		shader6.SetTexture(int32, "CloudResult", _RenderTexture) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader shader7 = this.Shader
		UnityEngine.ComputeBuffer _CloudsComputeBuffer = this._CloudsComputeBuffer

		shader7.SetBuffer(int32, "_Clouds", _CloudsComputeBuffer) //(Int32 kernelIndex, String name, ComputeBuffer buffer)
		UnityEngine.ComputeShader shader8 = this.Shader

		shader8.SetFloat()
		UnityEngine.ComputeShader shader9 = this.Shader

		shader9.SetInt("_CloudShadowCount", cloudShadowCount) //(String name, Int32 val)
		UnityEngine.ComputeShader shader10 = this.Shader
		cloudShadowCount = cloudLightCount

		shader10.SetInt("_CloudLightCount", cloudShadowCount) //(String name, Int32 val)
		UnityEngine.ComputeShader shader11 = this.Shader

		shader11.SetInt("_DynamicCloudsEnabled", dynamicCloudsEnabled) //(String name, Int32 val)
		UnityEngine.ComputeShader shader12 = this.Shader

		shader12.SetFloat("_Cloudiness", 1) //(String name, Single val)
		CloudManager _CloudManager5 = this._CloudManager
		UnityEngine.ComputeShader shader13 = this.Shader

		[instruction error - managed method being called is null]

		UnityEngine.Vector4 vector4 = UnityEngine.Vector4.op_Implicit()

		shader13.SetVector()
		UnityEngine.ComputeShader shader14 = this.Shader
		System.Single single = vector4.z

		UnityEngine.Vector4 vector42 = UnityEngine.Vector4.op_Implicit()

		shader14.SetVector()
		UnityEngine.ComputeShader shader15 = this.Shader
		  = vector42.
		  = vector42.
		  = vector42.

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c2
		Unity.Mathematics.float4 float43 = float4x4.c3

		Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.math.inverse()
		Unity.Mathematics.float4 float44 = float4x42.c1
		Unity.Mathematics.float4 float45 = float4x42.c2
		Unity.Mathematics.float4 float46 = float4x42.c3

		UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()
		System.Single single2 = matrix4x4.m01
		System.Single single3 = matrix4x4.m02
		System.Single single4 = matrix4x4.m03

		shader15.SetMatrix()
		CloudManager _CloudManager6 = this._CloudManager
		UnityEngine.ComputeShader shader16 = this.Shader

		UnityEngine.Vector4 vector43 = UnityEngine.Vector4.op_Implicit()

		shader16.SetVector()
		CloudManager _CloudManager7 = this._CloudManager
		UnityEngine.ComputeShader shader17 = this.Shader
		UnityEngine.Texture2D movingCloudTexture = _CloudManager7.MovingCloudTexture
		ulong local91 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(movingCloudTexture, local91) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Texture2D magentaTexture = _CloudManager7.GetMagentaTexture()
		else
		    UnityEngine.Texture2D movingCloudTexture2 = _CloudManager7.MovingCloudTexture
		endif
        

		shader17.SetTexture(int32, "MovingCloudTexture", movingCloudTexture2) //(Int32 kernelIndex, String name, Texture texture)
		UnityEngine.ComputeShader shader18 = this.Shader
		System.Int32 cookieResolution = this.CookieResolution
		cookieResolution += int32

		shader18.Dispatch(int32, cookieResolution, cookieResolution, local98) //(Int32 kernelIndex, Int32 threadGroupsX, Int32 threadGroupsY, Int32 threadGroupsZ)
		UnityEngine.RenderTexture _RenderTexture2 = this._RenderTexture

		_RenderTexture2.IncrementUpdateCount()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void OnDisable()

		this.OnDestroy()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void OnDestroy()
		ulong local1 = 0
		UnityEngine.RenderTexture _RenderTexture = this._RenderTexture
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_RenderTexture, local4) //(Object x, Object y)

		if (boolean != False)
		    UnityEngine.RenderTexture _RenderTexture2 = this._RenderTexture

		    _RenderTexture2.Release()
		endif
        
		UnityEngine.ComputeBuffer _CloudsComputeBuffer = this._CloudsComputeBuffer

		if (_CloudsComputeBuffer == 0)
            goto INSN_1824750E5
        endif

		_CloudsComputeBuffer.Dispose()

		INSN_1824750E5:
		UnityEngine.RenderTexture _RenderTexture3 = this._RenderTexture
		ulong local12 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(_RenderTexture3, local12) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182475172
        endif
		ulong local14 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying
		UnityEngine.RenderTexture _RenderTexture4 = this._RenderTexture

		if (isPlaying != False)
            goto INSN_182475151
        endif

		UnityEngine.Object.DestroyImmediate(_RenderTexture4) //(Object obj)

		INSN_182475151:

		if ( == 4)
            goto INSN_182475168
        endif

		if ( != 0)
            goto INSN_182475168
        endif

		INSN_182475168:

		UnityEngine.Object.Destroy(_RenderTexture4) //(Object obj)

		INSN_182475172:
		ulong local19 = 0

		UnityEngine.Rendering.HighDefinition.VisionManager instance = UnityEngine.Rendering.HighDefinition.VisionManager.Instance
		ulong local22 = 0
		ulong local23 = 0

		instance.SetSunCookieTexture(local23, local22, local1) //(Texture texture, Int32 cookieSize, Matrix4x4& projectionMatrix)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	Unity.Mathematics.float4x4 GetProjectionMatrix(UnityEngine.Vector3 lookAtPosition)

		UnityEngine.Transform transform = lookAtPosition.transform

		UnityEngine.Quaternion rotation = lookAtPosition.rotation

		UnityEngine.Vector3 one = UnityEngine.Vector3.one
		System.Single single = one.z
		ulong local10 = 0

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.TRS()
		System.Single single2 = matrix4x4.m03

		UnityEngine.Matrix4x4 inverse = .inverse
		ulong local18 = 0
		System.Single local22 =  * 0.5
		single2 = local22

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.Ortho(200, single2, local22, single2, local22, local18) //(Single left, Single right, Single bottom, Single top, Single zNear, Single zFar)

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		UnityEngine.Matrix4x4 matrix4x43 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Matrix4x4 matrix4x44 = UnityEngine.Matrix4x4.op_Multiply()

		UnityEngine.Matrix4x4 matrix4x45 = UnityEngine.Matrix4x4.op_Multiply()

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		Unity.Mathematics.float4 float4 = float4x4.c1
		this. = constant45
		Unity.Mathematics.float4 float42 = float4x4.c2
		this.m_CachedPtr = float4
		Unity.Mathematics.float4 float43 = float4x4.c3
		this.Shader = float42
		this._RenderTexture = float43
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	Unity.Mathematics.float4x4 GetProjectionMatrixStable(UnityEngine.Vector3 lookAtPosition)
		ulong local2 = 0
		  = lookAtPosition.
		System.Boolean local3 =  > 0

		UnityEngine.Assertions.Assert.IsTrue(local3) //(Boolean condition)
		ulong local5 = 0

		Unity.Mathematics.float4x4 projectionMatrix = local3.GetProjectionMatrix(lookAtPosition) //(Vector3 lookAtPosition)

		UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()
		System.Single single = matrix4x4.m01
		System.Single single2 = matrix4x4.m02
		System.Single single3 = matrix4x4.m03

		UnityEngine.Vector3 vector3 = .MultiplyPoint()
		System.Single single4 = vector3.z

		UnityEngine.Matrix4x4 inverse = .inverse

		UnityEngine.Vector3 vector32 = .MultiplyPoint()
		System.Single single5 = vector32.z

		Unity.Mathematics.float4x4 projectionMatrix2 = .GetProjectionMatrix(lookAtPosition) //(Vector3 lookAtPosition)
		this. = constant28
		Unity.Mathematics.float4 float4 = projectionMatrix2.c1
		Unity.Mathematics.float4 float42 = projectionMatrix2.c2
		this.m_CachedPtr = float4
		Unity.Mathematics.float4 float43 = projectionMatrix2.c3
		this.Shader = float42
		this._RenderTexture = float43
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	static ProjectM.CloudInProjectionSpace CalculateCloud(UnityEngine.Matrix4x4& projectionMatrix, UnityEngine.Vector3 ligthRight, ProjectM.CloudCookieAuthoring cloud)

		UnityEngine.Transform transform = il2cppMethodInfo.transform

		UnityEngine.Vector3 position = il2cppMethodInfo.position

		UnityEngine.Transform transform2 = il2cppMethodInfo.transform

		UnityEngine.Vector3 localScale = il2cppMethodInfo.localScale
		ulong local13 = 0

		UnityEngine.Assertions.Assert.IsTrue()

		UnityEngine.Vector3 vector3 = .MultiplyPoint(ligthRight) //(Vector3 point)

		[instruction error - managed method being called is null]
		  = cloud.

		UnityEngine.Vector3 vector32 = .MultiplyVector(ligthRight) //(Vector3 vector)
		ulong local21 = 0
		System.Boolean local22 = "{il2cpp array field il2cppMethodInfo->}" != local21

		if ("{il2cpp array field il2cppMethodInfo->}" != 1)
		    ulong local23 = 0

		    UnityEngine.Vector2 zero = UnityEngine.Vector2.zero
		else
		endif
        

		[instruction error - managed method being called is null]
		projectionMatrix.m00 = constant13
		projectionMatrix.m01 = constant14
		projectionMatrix.m02 = constant13
		return projectionMatrix
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	static System.Boolean IsCloudInFrustrum(ProjectM.CloudInProjectionSpace& cloud)
		  = cloud.
		return True
		ulong local2 = 0
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void OnDrawGizmos()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 right = this.right

		UnityEngine.Transform transform2 = base.transform

		UnityEngine.Vector3 position = this.position
		System.Single single = position.z

		Unity.Mathematics.float4x4 projectionMatrixStable = this.GetProjectionMatrixStable()

		UnityEngine.Matrix4x4 matrix4x4 = Unity.Mathematics.float4x4.op_Implicit()

		if (this.DrawGizmos != False)

		    UnityEngine.Color white = UnityEngine.Color.white

		    UnityEngine.Gizmos.set_color()

		    UnityEngine.Matrix4x4 identity = UnityEngine.Matrix4x4.identity
		    ulong local27 = 0

		    UnityEngine.Gizmos.set_matrix()

		    UnityEngine.Matrix4x4 inverse = .inverse

		    UnityEngine.Vector3 vector3 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single2 = vector3.z

		    UnityEngine.Vector3 vector32 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single3 = vector32.z

		    UnityEngine.Vector3 vector33 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single4 = vector33.z

		    UnityEngine.Vector3 vector34 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single5 = vector34.z

		    UnityEngine.Vector3 vector35 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single6 = vector35.z

		    UnityEngine.Vector3 vector36 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single7 = vector36.z

		    UnityEngine.Vector3 vector37 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single8 = vector37.z

		    UnityEngine.Vector3 vector38 = .MultiplyPoint(local27) //(Vector3 point)
		    System.Single single9 = vector38.z

		    UnityEngine.Gizmos.DrawLine()
		    single3 = single9

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    UnityEngine.Gizmos.DrawLine()

		    ProjectM.CloudCookieAuthoring[] cloudCookieAuthoringArray = UnityEngine.Object.FindObjectsOfType<ProjectM.CloudCookieAuthoring>()
		    ulong local75 = 0
		    System.Int32 length = cloudCookieAuthoringArray.Length

		    if (local75 < length)
		        ProjectM.CloudCookieAuthoring cloudCookieAuthoring = cloudCookieAuthoringArray[local75]

		        ProjectM.CloudInProjectionSpace cloudInProjectionSpace = ProjectM.CloudCookieLight.CalculateCloud()
		          = cloudInProjectionSpace.
		        single9 = local79
		        single9 = local79

		        UnityEngine.Matrix4x4 inverse2 = length.inverse

		        UnityEngine.Vector3 vector39 = length.MultiplyPoint(local75) //(Vector3 point)

		        UnityEngine.Matrix4x4 inverse3 = length.inverse
		        System.Single single10 = inverse3.m02
		        single10 = single9
		        System.Single single11 = inverse3.m03

		        UnityEngine.Vector3 vector310 = length.MultiplyPoint(local75) //(Vector3 point)
		        single10 = single11

		        UnityEngine.Matrix4x4 inverse4 = length.inverse
		        local100 = local79

		        UnityEngine.Vector3 vector311 = length.MultiplyPoint(local75) //(Vector3 point)
		        local100 = local101

		        UnityEngine.Matrix4x4 inverse5 = length.inverse
		        System.Single single12 = inverse5.m03

		        UnityEngine.Vector3 vector312 = length.MultiplyPoint(local75) //(Vector3 point)

		        if (single12 < 1)

		            UnityEngine.Color white2 = UnityEngine.Color.white
		        else

		            UnityEngine.Color red = UnityEngine.Color.red
		        endif
                

		        UnityEngine.Gizmos.set_color()

		        UnityEngine.Gizmos.DrawLine()

		        UnityEngine.Gizmos.DrawLine()

		        UnityEngine.Gizmos.DrawLine()

		        UnityEngine.Gizmos.DrawLine()
		        local75 += 1
		    endif
            
		    return
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CloudCookieLight
	System.Void .ctor()
		this.CookieResolution = 512
		this.CookieSize = 128

		base..ctor()
		return


