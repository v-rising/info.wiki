Type: CameraUpdateJob


	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	System.Void Execute(Unity.Entities.Entity entity, ProjectM.CameraTarget& cameraTarget, ProjectM.OrbitCamera& orbitCamera, ProjectM.Audio.StudioListener& listener, ProjectM.OrbitCameraState& cameraState, Unity.Transforms.Rotation& rotation)

		if (constant1 == 0)
		endif
        

		T item = .Item
		  = .

		this.UpdateCamera()

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	System.Void UpdateCamera(ProjectM.CameraTarget& cameraTarget, ProjectM.OrbitCamera& orbitData, ProjectM.OrbitCameraState& orbitState, Unity.Transforms.Translation& cameraTranslation, Unity.Transforms.Rotation& cameraRotation)
		ulong local6 = 0

		this.UpdateInputs(orbitData, orbitState) //(OrbitCamera& orbitData, OrbitCameraState& orbitState)

		this.GetAnchorPosition()

		[instruction error - managed method being called is null]
		  = local6.
		orbitState.Target.AnchorPosition.z = local6

		[instruction error - managed method being called is null]
		orbitState.Target.AnchorRotation = constant17

		this.UpdateCameraLerp(orbitData, orbitState, local7) //(OrbitCamera& orbitCamera, OrbitCameraState& orbitState, Boolean hasNewTarget)

		this.SetCameraPositionRotation()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	System.Void SetCameraPositionRotation(ProjectM.OrbitCameraState& orbitState, Unity.Transforms.Translation& cameraTranslation, Unity.Transforms.Rotation& cameraRotation)
		System.Single orbitPitch = orbitState.Current.OrbitPitch
		ulong local5 = 0
		System.Single local6 = orbitPitch * 0.017453292
		System.Single orbitYaw = orbitState.Current.OrbitYaw
		System.Single local9 = orbitYaw * 0.017453292
		System.Single local13 =  * -1
		cameraRotation.Value = local13

		Unity.Mathematics.float3 eulerAngles = quaternionextensions.GetEulerAngles()
		System.Single local17 =  * 0.5
		  = .
		System.Single single = orbitState.Current.AnchorPosition.z
		local17 = local9

		Unity.Mathematics.float3 backward = quaternionextensions.GetBackward()
		System.Single single2 = backward.z
		cameraTranslation. = single2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	System.Void UpdateCameraLerp(ProjectM.OrbitCamera& orbitCamera, ProjectM.OrbitCameraState& orbitState, System.Boolean hasNewTarget)

		if (hasNewTarget == False)

		    if (constant2 != hasNewTarget)
		        . = 0

		        ProjectM.OrbitCameraState/LerpVariables lerpVariables = ProjectM.OrbitCameraState/LerpVariables.SmoothLerp()
		        orbitState.Current = constant9
		        System.Single single = lerpVariables.AnchorPosition.y
		        orbitState.Current.AnchorPosition.y = single
		    else
		        ProjectM.OrbitCameraState/LerpVariables target = orbitState.Target
		        orbitState.Current = target
		        orbitState.Current.AnchorPosition.y = 
		    endif
            
		    orbitState.LastTarget = target
		    orbitState.LastTarget.AnchorPosition.y = 
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	System.Void UpdateInputs(ProjectM.OrbitCamera& orbitData, ProjectM.OrbitCameraState& orbitState)
		  = this.

		[instruction error - managed method being called is null]

		if ( != 0)
		else
		    System.Single autoRotationDelta = this.Inputs.AutoRotationDelta
		    System.Single local7 = autoRotationDelta * this.DeltaTime
		    System.Single local8 = local7 * orbitData.AutoRotationSensitivity
		endif
        
		orbitState.AutomaticRotationSpeed = local8

		if ( == 0)
            goto INSN_183908393
        endif
		System.Single scrollDelta = this.Inputs.ScrollDelta
		System.Single local10 = scrollDelta * orbitData.AnchorHeightSensitivity
		orbitState.AnchorHeightOffset = constant3

		INSN_183908393:

		if ( == 0)
            goto INSN_1839083B1
        endif
		System.Single scrollDelta2 = this.Inputs.ScrollDelta
		System.Single local12 = scrollDelta2 * orbitData.OverTheShoulderSensitivity
		System.Single overTheShoulderOffset = orbitState.OverTheShoulderOffset
		orbitState.OverTheShoulderOffset = overTheShoulderOffset

		INSN_1839083B1:
		System.Single orbitYaw = orbitState.Target.OrbitYaw

		if ( == 0)
            goto INSN_1839083E5
        endif
		System.Single local16 =  * orbitData.MouseRotationSensitivity
		System.Single local17 =  * orbitData.MouseRotationSensitivity

		INSN_1839083E5:
		System.Single local18 = local8 * this.DeltaTime
		local16 = local15

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_18390843B
        endif

		if (local16 <= constant9)
            goto INSN_18390843F
        endif

		INSN_18390843B:

		INSN_18390843F:

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_183908453
        endif

		if (constant9 <= constant9)
            goto INSN_183908457
        endif

		INSN_183908453:

		INSN_183908457:
		orbitState.Target.OrbitYaw = orbitYaw
		orbitState.Target.OrbitPitch = constant9

		if ( != 0)
            goto INSN_183908498
        endif

		if ( != 0)
            goto INSN_183908498
        endif
		System.Single scrollDelta3 = this.Inputs.ScrollDelta
		System.Single local23 = scrollDelta3 * orbitData.ZoomSpeed
		System.Single maxZoom = orbitData.MaxZoom
		System.Single minZoom = orbitData.MinZoom

		System.Single single = Unity.Mathematics.math.clamp(local23, minZoom, maxZoom) //(Single x, Single a, Single b)
		orbitState.Target = single

		INSN_183908498:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	System.Void GetAnchorPosition(ProjectM.CameraTarget& cameraTarget, ProjectM.OrbitCamera& orbitCamera, ProjectM.OrbitCameraState& cameraState, System.Boolean& hasNewTarget, UnityEngine.Vector3& anchorPos, UnityEngine.Quaternion& anchorRotation)

		if (cameraState.UseCustomLookAtTarget == False)
		else
		    Unity.Entities.Entity customLookAtTarget = cameraState.CustomLookAtTarget
		endif
        

		System.Boolean boolean = .HasComponent(customLookAtTarget) //(Entity entity)

		[instruction error - managed method being called is null]
		cameraState.LastTargetEntity = customLookAtTarget

		if (boolean != False)
            goto INSN_1839069D4
        endif
		System.Single single = cameraState.Target.AnchorPosition.z

		[instruction error - managed method being called is null]
		  = single.
		Unity.Mathematics.quaternion anchorRotation = cameraState.Target.AnchorRotation

		[instruction error - managed method being called is null]
		return

		INSN_1839069D4:

		.GetObjectWorldPositionRotation()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	static System.Single ClampPitch(ProjectM.OrbitCamera orbitData, System.Single pitch)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (pitch > constant2)
		    endif
            
		endif
        

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_183906532
        endif

		if (constant2 <= pitch)
            goto INSN_183906536
        endif

		INSN_183906532:

		INSN_183906536:
		return constant2



	Generated Pseudocode:

	Declaring Type: ProjectM.OrbitCameraSystem/CameraUpdateJob
	System.Void GetObjectWorldPositionRotation(Unity.Entities.Entity lookAtTarget, System.Boolean followLookAtRotation, UnityEngine.Vector3& position, UnityEngine.Quaternion& rotation)

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero
		System.Single single = zero.z
		position.z = single

		UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		System.Boolean boolean = .HasComponent(lookAtTarget) //(Entity entity)

		if (boolean != False)

		    T item = .Item
		      = .

		    [instruction error - managed method being called is null]
		      = .
		    position.z = 0

		    UnityEngine.Quaternion identity2 = UnityEngine.Quaternion.identity
		endif
        
		return


