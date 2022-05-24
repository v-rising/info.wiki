Type: LerpVariables


	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraState/LerpVariables
	static ProjectM.OrbitCameraState/LerpVariables SmoothLerp(ProjectM.OrbitCameraState/LerpVariables& current, ProjectM.OrbitCameraState/LerpVariables& lastTarget, ProjectM.OrbitCameraState/LerpVariables& target, System.Single deltaTime, ProjectM.OrbitCamera/LerpLambdaVars& lerpLambdas)

		System.Single single = ProjectM.CameraMathHelper.SuperSmoothLerp()
		System.Single single2 = lastTarget.AnchorPosition.z

		[instruction error - managed method being called is null]
		  = single2.
		System.Single single3 = target.AnchorPosition.z

		[instruction error - managed method being called is null]
		  = single3.

		[instruction error - managed method being called is null]
		ulong local12 = 0
		  = single3.

		UnityEngine.Vector3 vector3 = ProjectM.CameraMathHelper.SuperSmoothLerp()
		ulong local15 = 0
		System.Single single4 = vector3.z

		[instruction error - managed method being called is null]
		  = single4.
		System.Single orbitYaw = target.OrbitYaw
		System.Single orbitYaw2 = lastTarget.OrbitYaw

		System.Single single5 = ProjectM.CameraMathHelper.SuperSmoothLerp(orbitYaw2, orbitYaw, local15, deltaTime, deltaTime) //(Single pastSource, Single pastTarget, Single target, Single deltaTime, Single speed)
		System.Single orbitPitch = target.OrbitPitch
		System.Single orbitPitch2 = lastTarget.OrbitPitch

		System.Single single6 = ProjectM.CameraMathHelper.SuperSmoothLerp(orbitPitch2, orbitPitch, local15, deltaTime, deltaTime) //(Single pastSource, Single pastTarget, Single target, Single deltaTime, Single speed)
		  =  * .

		[instruction error - managed method being called is null]

		if (single4 == 0)
		endif
        

		[instruction error - managed method being called is null]
		ulong local25 = 0

		if (single4 != 0)
            goto INSN_1807805AF
        endif

		if (local25 <= 0x3F800000)
            goto INSN_1807805B3
        endif

		INSN_1807805AF:

		INSN_1807805B3:
		Unity.Mathematics.quaternion anchorRotation = lastTarget.AnchorRotation
		current.OrbitDistance = local25
		current.AnchorPosition.y = anchorRotation
		return current


