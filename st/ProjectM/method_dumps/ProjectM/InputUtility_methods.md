Type: InputUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.InputUtility
	static Unity.Mathematics.float3 GetMouseAimPosition(Unity.Mathematics.float3 cameraLookAtPosition, UnityEngine.Camera camera)
		ulong local4 = 0

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		ulong local6 = 0
		  = camera.

		Unity.Mathematics.float3 float3 = Unity.Mathematics.float3.op_UnaryPlus(cameraLookAtPosition) //(float3 val)

		cameraLookAtPosition..ctor(local4, local6) //(Vector3 inNormal, Vector3 inPoint)

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition

		UnityEngine.Ray ray = cameraLookAtPosition.ScreenPointToRay()
		ulong local16 = 0

		System.Boolean boolean = cameraLookAtPosition.Raycast()

		if (boolean != False)

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.

		    [instruction error - managed method being called is null]
		      = boolean.
		else
		endif
        
		cameraLookAtPosition.z = local16
		return cameraLookAtPosition
		throw new System.NullReferenceException()


