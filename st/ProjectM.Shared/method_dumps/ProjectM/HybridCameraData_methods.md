Type: HybridCameraData


	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	System.Single get_FieldOfView()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float2 get_Resolution()
		  = this.
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	System.Single get_NearClipPlane()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	System.Single get_FarClipPlane()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	System.Single get_AspectRatio()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float4x4 get_ProjectionMatrix()
		this.Viewport = 
		this. = 
		this. = 
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	ProjectM.Shared.Mathematics.Ray ViewportPointToRay(Unity.Mathematics.float3 position)
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.

		ProjectM.Shared.Mathematics.Ray ray = CameraMath.ViewportPointToRay()
		this.Viewport = constant4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	ProjectM.Shared.Mathematics.Ray ScreenPointToRay(Unity.Mathematics.float3 position)
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.

		ProjectM.Shared.Mathematics.Ray ray = CameraMath.ScreenPointToRay()
		this.Viewport = constant4
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float3 ScreenToWorldPoint(Unity.Mathematics.float3 position)
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.ScreenToWorldPoint()
		System.Single single = float3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float3 ScreenToViewPortPoint(Unity.Mathematics.float3 position)
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.ScreenToViewPortPoint()
		System.Single single = float3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	System.Boolean IsOnScreen(Unity.Mathematics.float3 screenPosition, System.Single offset)
		ulong local3 = 0
		  = this.
		  = this.
		System.Single single = screenPosition.z
		return single
		ulong local5 = 0
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float3 ViewportToScreenPoint(Unity.Mathematics.float3 position)
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.ViewportToScreenPoint()
		System.Single single = float3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float3 WorldToScreenPoint(Unity.Mathematics.float3 position)
		  = position.
		  = position.
		  = position.
		  = position.
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.WorldToScreenPoint()
		System.Single single = float3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float3 ViewportToWorldPoint(Unity.Mathematics.float3 position)
		  = position.
		  = position.
		  = position.
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.ViewportToWorldPoint()
		System.Single single = float3.z
		this. = single
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.HybridCameraData
	Unity.Mathematics.float3 WorldToViewportPoint(Unity.Mathematics.float3 position)
		  = position.
		  = position.
		  = position.
		  = position.

		Unity.Mathematics.float3 float3 = CameraMath.WorldToViewportPoint()
		System.Single single = float3.z
		this. = single
		return this


