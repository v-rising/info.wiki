Type: LerpVariables


	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraState/LerpVariables
	static ProjectM.TopdownCameraState/LerpVariables SmoothLerp(ProjectM.TopdownCameraState/LerpVariables& current, ProjectM.TopdownCameraState/LerpVariables& lastTarget, ProjectM.TopdownCameraState/LerpVariables& target, System.Single deltaTime, System.Boolean lerpOffset, ProjectM.TopdownCamera/LerpLambdaVars& lerpLambdas)
		System.Single single = lastTarget.LookAtRootPos.z

		[instruction error - managed method being called is null]
		  = single.
		System.Single single2 = target.LookAtRootPos.z

		[instruction error - managed method being called is null]
		  = single2.

		[instruction error - managed method being called is null]
		  = single2.
		ulong local11 = 0

		UnityEngine.Vector3 vector3 = ProjectM.CameraMathHelper.SuperSmoothLerp()
		System.Single single3 = vector3.z

		[instruction error - managed method being called is null]
		  = single3.

		if ( == local11)
		else
		    System.Single single4 = lastTarget.NormalizedLookAtOffset.z

		    [instruction error - managed method being called is null]
		      = single4.
		    System.Single single5 = target.NormalizedLookAtOffset.z

		    [instruction error - managed method being called is null]
		      = single5.

		    [instruction error - managed method being called is null]
		    ulong local20 = 0
		      = single5.

		    UnityEngine.Vector3 vector32 = ProjectM.CameraMathHelper.SuperSmoothLerp()
		    System.Single single6 = vector32.z

		    [instruction error - managed method being called is null]
		      = single6.
		endif
        

		System.Single single7 = ProjectM.CameraMathHelper.SuperSmoothLerp()
		System.Single pitch = target.Pitch

		System.Single single8 = ProjectM.CameraMathHelper.SuperSmoothLerp()
		pitch = single7
		current.Zoom = pitch
		current.NormalizedLookAtOffset = single8
		return current


