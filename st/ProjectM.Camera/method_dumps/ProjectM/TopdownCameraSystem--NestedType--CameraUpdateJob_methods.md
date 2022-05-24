Type: CameraUpdateJob


	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void Execute(Unity.Entities.Entity entity, ProjectM.CameraTarget& cameraTarget, ProjectM.TopdownCamera& topdownCamera, ProjectM.Audio.StudioListener& studioListener, ProjectM.TopdownCameraState& cameraState, Unity.Transforms.Rotation& rotation)

		T item = .Item
		  = .

		this.UpdateCamera()

		this.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void UpdateCamera(ProjectM.CameraTarget& cameraTarget, ProjectM.TopdownCamera& topdownCamera, ProjectM.TopdownCameraState& cameraState, Unity.Transforms.Translation& cameraTranslation, Unity.Transforms.Rotation& cameraRotation)

		[instruction error - managed method being called is null]
		cameraState.LastTargetEntity = constant3

		this.UpdateZoomState(cameraTarget, topdownCamera, cameraState) //(CameraTarget& cameraTarget, TopdownCamera& topdownCamera, TopdownCameraState& cameraState)

		this.UpdateTargetLookAtPos(cameraTarget, topdownCamera, cameraState, local7) //(CameraTarget& cameraTarget, TopdownCamera& topdownCamera, TopdownCameraState& cameraState, Boolean hasNewTarget)

		if ( == 0)

		    if (cameraState.InstantJump == )

		        this.UpdateCameraLerp(topdownCamera, cameraState) //(TopdownCamera& topdownCamera, TopdownCameraState& cameraState)
		    else
		        ProjectM.TopdownCameraState/LerpVariables target = cameraState.Target
		        Unity.Mathematics.float3 normalizedLookAtOffset = cameraState.Target.NormalizedLookAtOffset
		        cameraState.Current = target
		        cameraState.LastTarget = target
		        cameraState.Current.NormalizedLookAtOffset = normalizedLookAtOffset
		        cameraState.LastTarget.NormalizedLookAtOffset = normalizedLookAtOffset
		        cameraState.InstantJump = False
		    endif
            

		    this.SetCameraPositionRotation()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void UpdateZoomState(ProjectM.CameraTarget& cameraTarget, ProjectM.TopdownCamera& topdownCamera, ProjectM.TopdownCameraState& cameraState)
		System.Boolean inBuildMode = this.InBuildMode
		cameraState.InBuildMode = inBuildMode
		System.Boolean local5 = cameraState.InBuildMode != inBuildMode

		if (topdownCamera.BuildZoomEnabled != False)

		    if (this.InBuildItemMode == False)

		        if (inBuildMode != False)
		        else
		            cameraState.InBuildMode = False
		        endif
                
		        ProjectM.ZoomSettings standardZoomSettings = topdownCamera.StandardZoomSettings
		        ulong local10 = 0
		    endif
            

		    if (local5 == False)
                goto INSN_181E475BA
            endif

		    if (local10 != 0)
                goto INSN_181E47571
            endif

		    INSN_181E47571:

		    if (local10 != 0)
                goto INSN_181E4759E
            endif

		    INSN_181E4759E:

		    ..ctor(cameraTarget) //(T value)

		    INSN_181E475BA:

		    ProjectM.ZoomSettings zoomSettings = .ApplyZoomModifierLayers()
		    cameraState.ZoomSettings = constant19

		    if ( != 0)
                goto INSN_181E4764C
            endif

		    if ( == 0)
                goto INSN_181E4764C
            endif

		    if ( == 0)
                goto INSN_181E4764C
            endif

		    INSN_181E4764C:

		    System.Single value = .Value
		    cameraState.Target = value
		    System.Single maxPitch = cameraState.ZoomSettings.MaxPitch
		    System.Single local27 = maxPitch * cameraState.PitchPercent
		    cameraState.Target.Pitch = local27
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	ProjectM.ZoomSettings ApplyZoomModifierLayers(Unity.Entities.Entity cameraTarget, ProjectM.ZoomSettings& coreLayer, ProjectM.ZoomSettings layerBelowZoomSettings, System.Int32 lastLayer)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0
		System.Int64 local9 = 0x7FFFFFFF
		ulong local10 = 0

		System.Int32 length = cameraTarget.Length

		if (length > 0)

		    T item = cameraTarget.Item
		      = .

		    if (cameraTarget > )

		        [instruction error - managed method being called is null]

		        if (item == 0)

		            if (constant14 < local9)
		                ulong local15 = 0
		            endif
                    

		            System.Single single = Unity.Mathematics.math.max()
		        endif
                
		        local10 += 1

		        System.Int32 length2 = cameraTarget.Length

		        if (local8 == 0)
                    goto INSN_181E44EFF
                endif

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44CFE
                endif

		        INSN_181E44CFE:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44EBA
                endif

		        if (local6 > 0x3F800000)
                    goto INSN_181E44EBA
                endif

		        if (0x3F800000 <= local6)
                    goto INSN_181E44EBA
                endif
		          = local10.
		          = local10.
		          = local10.

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44DCF
                endif

		        INSN_181E44DCF:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44DF1
                endif

		        if (0x3F800000 <= 3.4028234663852886E+38)
                    goto INSN_181E44DF5
                endif

		        INSN_181E44DF1:

		        INSN_181E44DF5:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44E10
                endif

		        if (constant9 <= 3.4028234663852886E+38)
                    goto INSN_181E44E14
                endif

		        INSN_181E44E10:

		        INSN_181E44E14:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44E28
                endif

		        if (0x3F800000 <= 3.4028234663852886E+38)
                    goto INSN_181E44E2C
                endif

		        INSN_181E44E28:

		        INSN_181E44E2C:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44E4F
                endif

		        INSN_181E44E4F:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44E68
                endif

		        if (local6 <= 0x3FC7C82D)
                    goto INSN_181E44E6C
                endif

		        INSN_181E44E68:

		        INSN_181E44E6C:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44E86
                endif

		        if (constant8 <= 0x3FC7C82D)
                    goto INSN_181E44E89
                endif

		        INSN_181E44E86:

		        INSN_181E44E89:

		        [instruction error - managed method being called is null]

		        if (length2 != 0)
                    goto INSN_181E44E9D
                endif

		        if (local6 <= 0x3FC7C82D)
                    goto INSN_181E44EA1
                endif

		        INSN_181E44E9D:

		        INSN_181E44EA1:
		        local10.m_value = local6

		        INSN_181E44EBA:

		        ProjectM.ZoomSettings zoomSettings = .ApplyZoomModifierLayers()
		    else
		    endif
            
		    this.TranslationAccessor = constant40
		    return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void JumpInstantToLookAtTargetPosition(ProjectM.TopdownCameraState& cameraState)
		ProjectM.TopdownCameraState/LerpVariables target = cameraState.Target
		Unity.Mathematics.float3 normalizedLookAtOffset = cameraState.Target.NormalizedLookAtOffset
		cameraState.Current = target
		cameraState.LastTarget = target
		cameraState.Current.NormalizedLookAtOffset = normalizedLookAtOffset
		cameraState.LastTarget.NormalizedLookAtOffset = normalizedLookAtOffset
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	Unity.Mathematics.quaternion GetCameraRotation(ProjectM.TopdownCameraState& cameraState, System.Single currentYaw)
		ulong local3 = 0
		this.TranslationAccessor = constant14
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void UpdateTargetLookAtPos(ProjectM.CameraTarget& cameraTarget, ProjectM.TopdownCamera& topdownCamera, ProjectM.TopdownCameraState& cameraState, System.Boolean hasNewTarget)
		ulong local5 = 0

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .

		    this.GetLookAtOffset()
		    cameraState.LastLookAtMouseOffset.z = local5
		else
		    System.Single single = cameraState.Current.LookAtRootPos.z
		endif
        

		if ( == 0)
            goto INSN_181E4745C
        endif

		if (boolean != False)
            goto INSN_181E4745C
        endif
		  = .

		INSN_181E4745C:
		cameraState.Target.LookAtRootPos.z = single
		cameraState.Target.NormalizedLookAtOffset.z = single
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void GetLookAtOffset(Unity.Mathematics.float3 lookAtWorldPosition, System.Boolean targetExists, ProjectM.TopdownCamera& topdownCamera, ProjectM.TopdownCameraState& cameraState, Unity.Mathematics.float3& additionalLookAtMouseOffset)
		ulong local6 = 0

		if ( != local6)

		    if (targetExists != False)
		        System.Boolean isRotating = this.IsRotating

		        if (isRotating != False)

		            if (topdownCamera.RotateBehaviour != 2)
		            endif
                    

		            if (this.FreezeMouseInput == False)

		                if (isRotating != False)
		                    ProjectM.MousePanRotateBehaviour rotateBehaviour = topdownCamera.RotateBehaviour

		                    if (rotateBehaviour == 0)
                                goto INSN_181E45D3B
                            endif

		                    if (rotateBehaviour == 1)
		                    else
		                        System.Single single = this.MousePosition.z
		                    endif
                            
		                      = .

		                    Unity.Mathematics.float4x4 float4x4 = CameraMath.CreateViewMatrix()

		                    Unity.Mathematics.float4x4 projectionMatrix = .ProjectionMatrix
		                    Unity.Mathematics.float4 float4 = projectionMatrix.c2

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                    ulong local30 = 0

		                    ProjectM.Shared.Mathematics.Ray ray = CameraMath.ScreenPointToRay()

		                    Unity.Mathematics.float4x4 projectionMatrix2 = .ProjectionMatrix
		                    Unity.Mathematics.float4 float42 = projectionMatrix2.c2

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]
		                    System.Single local42 =  * 0.5
		                    System.Single local43 = float4 * 0.5

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    ProjectM.Shared.Mathematics.Ray ray2 = CameraMath.ScreenPointToRay()
		                    ulong local47 = 0

		                    ProjectM.Shared.Mathematics.Plane plane = ProjectM.Shared.Mathematics.Plane.FromNormalAndPosition()

		                    System.Boolean boolean = .Raycast()

		                    if (boolean != False)
                                goto INSN_181E45B97
                            endif
		                      = .
		                    return

		                    INSN_181E45B97:
		                    ulong local55 = 0
		                    System.Single maxMouseOffsetDistance = topdownCamera.MaxMouseOffsetDistance

		                    if (constant55 <= maxMouseOffsetDistance)
                                goto INSN_181E45C6A
                            endif

		                    INSN_181E45C6A:

		                    System.Single single2 = .Evaluate()

		                    [instruction error - managed method being called is null]
		                      = local55.

		                    [instruction error - managed method being called is null]
		                    System.Single horizontalFloatiness = topdownCamera.HorizontalFloatiness
		                      = local55.

		                    System.Single single3 = UnityEngine.Mathf.Clamp01(horizontalFloatiness) //(Single value)
		                    topdownCamera.MouseAffectionCurve = local55
		                endif
                        
		                isRotating. = quaternion
		            endif
                    
		              = .



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void UpdateCameraLerp(ProjectM.TopdownCamera& topdownCamera, ProjectM.TopdownCameraState& cameraState)
		System.Single scaledDeltaTime = this.ScaledDeltaTime

		if (topdownCamera.LerpEnabled != False)
		    System.Boolean lerpMousePan = topdownCamera.LerpMousePan

		    ProjectM.TopdownCameraState/LerpVariables lerpVariables = ProjectM.TopdownCameraState/LerpVariables.SmoothLerp()
		    cameraState.Current = constant7
		    Unity.Mathematics.float3 normalizedLookAtOffset = lerpVariables.NormalizedLookAtOffset
		    cameraState.Current.NormalizedLookAtOffset = normalizedLookAtOffset
		else
		    ProjectM.TopdownCameraState/LerpVariables target = cameraState.Target
		    Unity.Mathematics.float3 normalizedLookAtOffset2 = cameraState.Target.NormalizedLookAtOffset
		    cameraState.Current = target
		    cameraState.Current.NormalizedLookAtOffset = normalizedLookAtOffset2
		endif
        
		ProjectM.TopdownCameraState/LerpVariables target2 = cameraState.Target
		Unity.Mathematics.float3 normalizedLookAtOffset3 = cameraState.Target.NormalizedLookAtOffset
		cameraState.LastTarget = target2
		cameraState.LastTarget.NormalizedLookAtOffset = normalizedLookAtOffset3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TopdownCameraSystem/CameraUpdateJob
	System.Void SetCameraPositionRotation(ProjectM.TopdownCamera& topdownCamera, ProjectM.TopdownCameraState& cameraState, Unity.Transforms.Translation& cameraTranslation, Unity.Transforms.Rotation& cameraRotation)
		System.Single single = cameraState.Yaw
		System.Single pitch = cameraState.Current.Pitch
		local8.m_value = constant14
		System.Single single2 = cameraState.Yaw
		System.Single single3 = cameraState.Current.NormalizedLookAtOffset.z
		  =  * .
		  =  * .
		  =  * .
		  =  * .
		  = local11.
		ulong local15 = 0
		cameraState.RotatedLookAtOffset.z = local16
		System.Single single4 = cameraState.Current.LookAtRootPos.z

		[instruction error - managed method being called is null]
		  = .

		[instruction error - managed method being called is null]
		  = .
		cameraTranslation. = local15
		return


