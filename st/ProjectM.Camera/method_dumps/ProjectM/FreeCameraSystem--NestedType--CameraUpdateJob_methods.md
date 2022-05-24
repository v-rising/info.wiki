Type: CameraUpdateJob


	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/CameraUpdateJob
	System.Void Execute(Unity.Entities.Entity entity, ProjectM.CameraTarget& cameraTarget, ProjectM.FreeCamera& freeCamera, ProjectM.Audio.StudioListener& listener, ProjectM.FreeCameraState& cameraState, Unity.Transforms.Rotation& rotation)

		T item = .Item
		  = .

		this.UpdateCamera()

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/CameraUpdateJob
	System.Void UpdateCamera(ProjectM.CameraTarget& cameraTarget, ProjectM.FreeCamera& freeCamera, ProjectM.FreeCameraState& cameraState, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)

		this.UpdateInputs()

		ProjectM.FreeCameraState/LerpVariables lerpVariables = ProjectM.FreeCameraState/LerpVariables.SmoothLerp()
		cameraState.Current = constant11
		System.Single single = lerpVariables.Position.z
		ProjectM.FreeCameraState/LerpVariables target = cameraState.Target
		cameraState.Current.Position.z = single
		System.Single single2 = cameraState.Target.Position.z
		cameraState.LastTarget = target
		cameraState.LastTarget.Position.z = single2
		System.Single pitch = cameraState.Current.Pitch
		System.Single local18 = pitch * 0.017453292
		ProjectM.FreeCameraState/LerpVariables current = cameraState.Current
		System.Single local20 = current * 0.017453292
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FreeCameraSystem/CameraUpdateJob
	System.Void UpdateInputs(ProjectM.FreeCamera& freeCamera, ProjectM.FreeCameraState& cameraState, System.Single deltaTime)

		if (constant5 == 0)
		    System.Single pitch = cameraState.Target.Pitch
		    ProjectM.FreeCameraState/LerpVariables target = cameraState.Target
		    System.Single local6 = pitch * 0.017453292
		    System.Single single = cameraState.Target.Position.z
		    System.Single movementSpeed = cameraState.MovementSpeed
		    System.Single local9 = target * 0.017453292
		    System.Single speedAxis = this.Inputs.SpeedAxis
		    System.Single local13 = speedAxis * freeCamera.SpeedChangeSensitivity
		    cameraState.MovementSpeed = constant13

		    if ( != 0)
		        System.Single local14 =  * freeCamera.SpeedBoostMultiplier
		    endif
            

		    if ( == 0)
                goto INSN_181E470C6
            endif
		    System.Single local15 =  * freeCamera.SpeedCrawlMultiplier

		    INSN_181E470C6:
		    ProjectM.FreeCameraSystem/FreeInputs inputs = this.Inputs

		    Unity.Mathematics.float3 right = quaternionextensions.GetRight()
		    ProjectM.FreeCameraSystem/FreeInputs inputs2 = this.Inputs
		      = this.

		    Unity.Mathematics.float3 forward = quaternionextensions.GetForward()
		      = this.
		    cameraState.Target.Position.z = single

		    if ( == 0)
                goto INSN_181E472B7
            endif
		    Unity.Mathematics.float2 rotationDelta = this.Inputs.RotationDelta
		    System.Single local25 = rotationDelta * freeCamera.MouseRotationSensitivity
		    System.Single single2 = this.Inputs.RotationDelta.y
		    System.Single local27 = single2 * freeCamera.MouseRotationSensitivity
		    local15 = local27

		    System.Boolean isNaN = System.Single.IsNaN(local27) //(Single f)

		    if (isNaN != False)
                goto INSN_181E47287
            endif

		    if (local15 <= 170)
                goto INSN_181E4728A
            endif

		    INSN_181E47287:

		    INSN_181E4728A:

		    System.Boolean isNaN2 = System.Single.IsNaN(170) //(Single f)

		    if (isNaN2 != False)
                goto INSN_181E472A5
            endif

		    INSN_181E472A5:
		    cameraState.Target.Pitch = constant23
		    cameraState.Target = target

		    INSN_181E472B7:
		endif
        
		return


