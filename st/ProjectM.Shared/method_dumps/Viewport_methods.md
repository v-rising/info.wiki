Type: Viewport


	Generated Pseudocode:

	Declaring Type: Viewport
	static Viewport CalculatePerspectiveViewport(Unity.Mathematics.float2 resolution, System.Single fieldOfView, System.Single nearClipPlane, System.Single farClipPlane)

		UnityEngine.Vector2 vector2 = Unity.Mathematics.float2.op_Implicit(resolution) //(float2 v)
		System.Int32 92 = 92

		resolution..ctor()
		return resolution



	Generated Pseudocode:

	Declaring Type: Viewport
	System.Void .ctor(UnityEngine.Vector2 resolution, System.Single fieldOfView, System.Single nearClipPlane, System.Single farClipPlane)
		ulong local5 = 0

		if (local5 < fieldOfView)

		    if (fieldOfView < 180)

		        if (nearClipPlane < constant5)
		        else
		            ulong local6 = 0
		        endif
                

		        if (local6 != 0)
                    goto INSN_180FEAF6A
                endif
		        ulong local8 = 0

		        UnityEngine.Vector2 vector2 = Unity.Mathematics.float2.op_Implicit(local8) //(float2 v)
		        this.Resolution = vector2
		        this.Resolution.y = 0
		        this.FieldOfView = local8
		        this.NearClipPlane = local8
		        this.AspectRatio = local8

		        INSN_180FEAF6A:

		        [instruction error - managed method being called is null]
		        ulong local11 = 0
		        this.Resolution = local10
		        this.Resolution.y = 0
		        this.AspectRatio = local10
		        this.FieldOfView = fieldOfView
		        this.NearClipPlane = nearClipPlane
		        this.FarClipPlane = 0

		        UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.Perspective()
		        System.Single single = matrix4x4.m01
		        System.Single single2 = matrix4x4.m02
		        System.Single single3 = matrix4x4.m03

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		        this.ProjectionMatrix = constant26
		        Unity.Mathematics.float4 float4 = float4x4.c1
		        this.ProjectionMatrix.c1 = float4
		        Unity.Mathematics.float4 float42 = float4x4.c2
		        this.ProjectionMatrix.c2 = float42
		        Unity.Mathematics.float4 float43 = float4x4.c3
		        this.ProjectionMatrix.c3 = float43
		        return



	Generated Pseudocode:

	Declaring Type: Viewport
	System.Void AssertValidViewport()

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		    return
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Viewport
	ProjectM.Shared.Mathematics.Ray ViewportPointToRay(Unity.Mathematics.float4x4 viewMatrix, UnityEngine.Vector3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        

		[instruction error - managed method being called is null]
		System.Single single = viewMatrix.c1.y
		Unity.Mathematics.float4 float4 = viewMatrix.c1

		ProjectM.Shared.Mathematics.Ray ray = CameraMath.ViewportPointToRay()
		this.IsValidViewport = constant19
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	ProjectM.Shared.Mathematics.Ray ScreenPointToRay(Unity.Mathematics.float4x4 viewMatrix, Unity.Mathematics.float3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        
		  = viewMatrix.
		System.Single single = viewMatrix.c1.y
		Unity.Mathematics.float4 float4 = viewMatrix.c1
		  = viewMatrix.

		ProjectM.Shared.Mathematics.Ray ray = CameraMath.ScreenPointToRay()
		this.IsValidViewport = constant17
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	UnityEngine.Vector3 ScreenToViewPortPoint(Unity.Mathematics.float3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.ScreenToViewPortPoint()
		System.Single single = float3.z

		[instruction error - managed method being called is null]
		  = single.
		this.Resolution = single
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	UnityEngine.Vector3 ScreenToWorldPoint(Unity.Mathematics.float4x4 viewMatrix, Unity.Mathematics.float3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        
		  = viewMatrix.
		  = viewMatrix.

		Unity.Mathematics.float3 float3 = CameraMath.ScreenToWorldPoint()
		System.Single single = float3.z

		[instruction error - managed method being called is null]
		  = single.
		this.Resolution = single
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	UnityEngine.Vector3 ViewportToScreenPoint(Unity.Mathematics.float3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.ViewportToScreenPoint()
		System.Single single = float3.z

		[instruction error - managed method being called is null]
		  = single.
		this.Resolution = single
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	UnityEngine.Vector3 WorldToScreenPoint(Unity.Mathematics.float4x4 viewMatrix, Unity.Mathematics.float3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        
		  = viewMatrix.
		  = viewMatrix.

		Unity.Mathematics.float3 float3 = CameraMath.WorldToScreenPoint()
		System.Single single = float3.z

		[instruction error - managed method being called is null]
		  = single.
		this.Resolution = single
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	UnityEngine.Vector3 ViewportToWorldPoint(Unity.Mathematics.float4x4 viewMatrix, UnityEngine.Vector3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        

		[instruction error - managed method being called is null]

		Unity.Mathematics.float3 float3 = CameraMath.ViewportToWorldPoint()
		System.Single single = float3.z

		[instruction error - managed method being called is null]
		  = single.
		this.Resolution = single
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	UnityEngine.Vector3 WorldToViewportPoint(Unity.Mathematics.float4x4 viewMatrix, UnityEngine.Vector3 position)

		if (constant5 == 0)

		    UnityEngine.Debug.LogError("Attempted a transformation operation on an invalid viewport.") //(Object message)
		endif
        

		[instruction error - managed method being called is null]

		Unity.Mathematics.float3 float3 = CameraMath.WorldToViewportPoint()
		System.Single single = float3.z

		[instruction error - managed method being called is null]
		  = single.
		this.Resolution = single
		return this



	Generated Pseudocode:

	Declaring Type: Viewport
	System.Boolean IsSameAs(Viewport viewport)
		return True
		ulong local9 = 0
		return local9



	Generated Pseudocode:

	Declaring Type: Viewport
	System.Boolean IsOnScreen(Unity.Mathematics.float3 screenPosition, System.Single offset)
		ulong local3 = 0
		System.Single single = screenPosition.z
		return single
		ulong local5 = 0
		return local5


