Type: CameraMath


	Generated Pseudocode:

	Declaring Type: CameraMath
	static ProjectM.Shared.Mathematics.Ray ViewportPointToRay(Unity.Mathematics.float4x4& viewMatrix, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float3 position, System.Single nearClipPlane, System.Single farClipPlane)

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.inverse(viewMatrix) //(float4x4 m)

		Unity.Mathematics.float3 float3 = CameraMath.ViewportToWorldPoint(viewMatrix, projectionMatrix, position) //(float4x4& viewMatrix, float4x4& projectionMatrix, float3 position)
		System.Single single = float3.z

		Unity.Mathematics.float3 float32 = CameraMath.ViewportToWorldPoint(viewMatrix, projectionMatrix, position) //(float4x4& viewMatrix, float4x4& projectionMatrix, float3 position)
		System.Single single2 = float32.z

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()
		ulong local20 = 0
		viewMatrix.c0 = local20
		viewMatrix. = local20
		viewMatrix.c1 = local20

		viewMatrix..ctor()
		return viewMatrix



	Generated Pseudocode:

	Declaring Type: CameraMath
	static ProjectM.Shared.Mathematics.Ray ScreenPointToRay(Unity.Mathematics.float4x4& viewMatrix, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float2 resolution, Unity.Mathematics.float3 position, System.Single nearClipPlane, System.Single farClipPlane)

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.inverse(viewMatrix) //(float4x4 m)

		Unity.Mathematics.float4 float4 = CameraMath.TransformPoint()

		Unity.Mathematics.float3 float3 = CameraMath.ViewportToWorldPoint()
		System.Single single = float3.z

		Unity.Mathematics.float3 float32 = CameraMath.ViewportToWorldPoint()
		System.Single single2 = float32.z

		Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalize()
		System.Single single3 = float33.z
		ulong local28 = 0

		..ctor()
		viewMatrix.c0 = local28
		return viewMatrix



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 ScreenToViewPortPoint(Unity.Mathematics.float2 resolution, Unity.Mathematics.float3 position)
		resolution.y = 
		resolution. = 0
		resolution.x = 
		return resolution



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 ScreenToWorldPoint(Unity.Mathematics.float4x4& viewMatrix, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float2 resolution, Unity.Mathematics.float3 position)

		Unity.Mathematics.float3 float3 = CameraMath.ViewportToWorldPoint()
		System.Single single = float3.z
		viewMatrix. = single
		return viewMatrix



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 ViewportToScreenPoint(Unity.Mathematics.float2 screenResolution, Unity.Mathematics.float3 position)
		screenResolution.x = position
		screenResolution.y = 0
		screenResolution. = 0
		return screenResolution



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 WorldToScreenPoint(Unity.Mathematics.float4x4& viewMatrix, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float2 resolution, Unity.Mathematics.float3 position)

		Unity.Mathematics.float4 float4 = CameraMath.TransformPoint()

		Unity.Mathematics.float4 float42 = CameraMath.TransformPoint()
		System.Single local15 =  * 0.5
		System.Single local16 =  * 0.5
		  = local15 * .
		  = local16 * .
		viewMatrix. = local14
		return viewMatrix



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 ViewportToWorldPoint(Unity.Mathematics.float4x4& viewMatrix, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float3 position)
		  = position.
		System.Single local3 =  * 2
		System.Single local4 =  * 2
		  = position.
		  = local3 * .
		  = local4 * .
		  = position.

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.math.inverse(viewMatrix) //(float4x4 m)
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c2
		Unity.Mathematics.float4 float43 = float4x4.c3
		ulong local15 = 0

		Unity.Mathematics.float4 float44 = CameraMath.TransformPoint()

		Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.math.inverse()
		Unity.Mathematics.float4 float45 = float4x42.c1
		Unity.Mathematics.float4 float46 = float4x42.c2
		Unity.Mathematics.float4 float47 = float4x42.c3

		Unity.Mathematics.float4 float48 = CameraMath.TransformPoint()
		viewMatrix.c0 = constant14
		viewMatrix. = constant14
		viewMatrix. = constant14
		return viewMatrix



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 WorldToViewportPoint(Unity.Mathematics.float4x4& viewMatrix, Unity.Mathematics.float4x4& projectionMatrix, Unity.Mathematics.float3 position)

		Unity.Mathematics.float4 float4 = CameraMath.TransformPoint()

		Unity.Mathematics.float4 float42 = CameraMath.TransformPoint()
		viewMatrix. = constant6
		System.Single local13 =  * 0.5
		System.Single local14 =  * 0.5
		viewMatrix. = local13
		viewMatrix.c0 = local14
		return viewMatrix



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float4x4 CreateViewMatrix(Unity.Mathematics.float3 cameraPosition, Unity.Mathematics.quaternion cameraRotation)
		  = cameraRotation.

		Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.TRS()
		Unity.Mathematics.float4 float4 = float4x4.c1
		Unity.Mathematics.float4 float42 = float4x4.c2
		Unity.Mathematics.float4 float43 = float4x4.c3

		Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.math.inverse()
		Unity.Mathematics.float4 float44 = float4x42.c1
		cameraPosition.x = constant19
		Unity.Mathematics.float4 float45 = float4x42.c2
		cameraPosition. = float44
		Unity.Mathematics.float4 float46 = float4x42.c3
		cameraPosition. = float45
		cameraPosition. = float46
		return cameraPosition



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float2 ProjectionSpaceToUnityViewPort(Unity.Mathematics.float2 projSpace)
		System.Single local1 = projSpace * 0.5
		System.Single local2 =  * 0.5
		return 



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float2 UnityViewPortSpaceToProjection(Unity.Mathematics.float2 viewPortSpace)
		System.Single local1 = viewPortSpace * 2
		System.Single local2 =  * 2
		return 



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 NormalizePoint(Unity.Mathematics.float4 point)
		point.x = constant1
		point.y = 
		point.z = 
		return point



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float3 UnNormalizePoint(Unity.Mathematics.float4 point)
		  =  * .
		  =  * .
		point.y = 
		point.z = 
		point.x = 
		return point



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.float4 TransformPoint(Unity.Mathematics.float4x4& transformationMatrix, Unity.Mathematics.float4 point)
		  = point.
		  = point.
		  = point.
		transformationMatrix.c0 = constant2
		return transformationMatrix



	Generated Pseudocode:

	Declaring Type: CameraMath
	static Unity.Mathematics.quaternion LookRotationExtended(Unity.Mathematics.float3 alignWithVector, Unity.Mathematics.float3 alignWithNormal, Unity.Mathematics.float3 customForward, Unity.Mathematics.float3 customUp)
		System.Single single = customForward.z
		System.Single single2 = alignWithNormal.z

		Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()
		System.Single single3 = customUp.z

		Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.LookRotation()
		alignWithVector.x = constant18
		return alignWithVector


