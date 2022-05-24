Type: LerpVariables


	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraState/LerpVariables
	static ProjectM.FreeCameraState/LerpVariables SmoothLerp(ProjectM.FreeCameraState/LerpVariables& current, ProjectM.FreeCameraState/LerpVariables& lastTarget, ProjectM.FreeCameraState/LerpVariables& target, System.Single deltaTime, ProjectM.FreeCamera/LerpLambdaVars& lerpLambdas)

		System.Single single = ProjectM.CameraMathHelper.SuperSmoothLerp()
		System.Single pitch = target.Pitch

		System.Single single2 = ProjectM.CameraMathHelper.SuperSmoothLerp()
		System.Single single3 = lastTarget.Position.z

		[instruction error - managed method being called is null]
		  = single3.
		System.Single single4 = target.Position.z

		[instruction error - managed method being called is null]
		  = single4.

		[instruction error - managed method being called is null]
		  = single4.

		UnityEngine.Vector3 vector3 = ProjectM.CameraMathHelper.SuperSmoothLerp()
		System.Single single5 = vector3.z

		[instruction error - managed method being called is null]
		single = single2
		  = single5.
		current.Yaw = single
		current.Position.z = current
		return current


