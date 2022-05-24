Type: AiMoveJob


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/AiMoveJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		Unity.Entities.ComponentTypeHandle`1<ProjectM.EntityInput> entityInputType = this.EntityInputType

		Unity.Collections.NativeArray`1<ProjectM.EntityInput> nativeArray = .GetNativeArray<ProjectM.EntityInput>()
		Unity.Entities.ComponentTypeHandle`1<ProjectM.Dead> deadType = this.DeadType

		System.Boolean boolean = chunk.Has<ProjectM.Dead>(deadType) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		if (boolean == False)
		    Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> translationType = this.TranslationType

		    Unity.Collections.NativeArray`1<Unity.Transforms.Translation> nativeArray2 = .GetNativeArray<Unity.Transforms.Translation>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Velocity> velocityType = this.VelocityType

		    Unity.Collections.NativeArray`1<ProjectM.Velocity> nativeArray3 = .GetNativeArray<ProjectM.Velocity>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AiMove_Shared> aiMoveSharedType = this.AiMoveSharedType

		    Unity.Collections.NativeArray`1<ProjectM.AiMove_Shared> nativeArray4 = .GetNativeArray<ProjectM.AiMove_Shared>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.AiMove_Server> aiMoveServerType = this.AiMoveServerType

		    Unity.Collections.NativeArray`1<ProjectM.AiMove_Server> nativeArray5 = .GetNativeArray<ProjectM.AiMove_Server>()
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.MapCollision> mapCollisionType = this.MapCollisionType

		    Unity.Collections.NativeArray`1<ProjectM.MapCollision> nativeArray6 = .GetNativeArray<ProjectM.MapCollision>()
		    ulong local19 = 0

		    System.Int32 count = chunk.Count

		    if (count <= 0)
                goto INSN_181B59532
            endif

		    ProjectM.AiMove_Server elementAsReadonlyRef = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Velocity>()

		    ProjectM.EntityInput elementAsReadonlyRef2 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Velocity>()

		    ProjectM.AiMove_Shared elementAsReadonlyRef3 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.AiMove_Shared>()

		    Unity.Transforms.Translation elementAsReadonlyRef4 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<Unity.Transforms.Translation>()

		    ProjectM.Velocity elementAsReadonlyRef5 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.Velocity>()

		    ProjectM.MapCollision elementAsReadonlyRef6 = SLSNativeArrayExtensions.GetElementAsReadonlyRef<ProjectM.MapCollision>()

		    .UpdateAIMove(elementAsReadonlyRef, elementAsReadonlyRef2, elementAsReadonlyRef3, elementAsReadonlyRef4, elementAsReadonlyRef5, elementAsReadonlyRef6) //(AiMove_Server& aiMoveServer, EntityInput& entityInput, AiMove_Shared& aiMoveShared, Translation& translation, Velocity& velocity, MapCollision& mapCollision)
		    local19 += 1

		    System.Int32 count2 = .Count
		else
		    ulong local37 = 0

		    System.Int32 count3 = chunk.Count

		    if (count3 > 0)
		          = .
		        local37 += 1
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = count3.
		          = count3.
		          = count3.
		          = count3.
		          = count3.
		        Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		          = .
		        local7. = zero
		        local7. = 
		        local7. = zero
		        local7. = 
		        local7. = zero
		        local7. = 
		        local7. = zero
		        . = 
		        Unity.Mathematics.float2.zero = zero
		        . = 
		        . = zero
		        . = 
		        . = zero
		        . = 

		        System.Int32 count4 = chunk.Count
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/AiMoveJob
	System.Void UpdateAIMove(ProjectM.AiMove_Server& aiMoveServer, ProjectM.EntityInput& entityInput, ProjectM.AiMove_Shared& aiMoveShared, Unity.Transforms.Translation& translation, ProjectM.Velocity& velocity, ProjectM.MapCollision& mapCollision)
		ulong local7 = 0

		if (aiMoveServer.TargettingMode != local7)
		      =  * .
		    ulong local8 = 0
		    ulong local9 = 0
		    System.Single local10 = local9 * this.DeltaTime

		    if (aiMoveServer.TargettingMode != constant12)

		        System.Boolean boolean = this.TryMoveToPositionOrEntity()

		        if (boolean == False)
                    goto INSN_181B59C68
                endif

		        if (boolean == False)

		            if (boolean == False)
		            else
		            endif
                    

		            if (1 != 0)
                        goto INSN_181B59B7C
                    endif

		            if (aiMoveServer.FreezeRotationWhenStationary != local7)
                        goto INSN_181B59C68
                    endif
		        endif
                
		    else

		        ProjectM.AiMoveUtility.FollowPath()
		        Unity.Entities.Entity targetEntity_Ability = aiMoveServer.TargetEntity_Ability
		        ulong local16 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (Math == 0)
                    goto INSN_181B59C68
                endif

		        [instruction error - managed method being called is null]

		        System.Boolean boolean2 = ProjectM.AiUtility.TryGetTargetPositionFromNetworkedEntity()

		        if (boolean2 == False)
                    goto INSN_181B59C68
                endif
		    endif
            

		    ProjectM.AiUtility.SetAimInputs()

		    INSN_181B59C68:

		    if (aiMoveServer.TargettingMode != constant23)
                goto INSN_181B59C97
            endif

		    Unity.Entities.Entity targetEntity = ProjectM.AiMoveSystem_Server.GetTargetEntity(aiMoveServer) //(AiMove_Server& aiMoveServer)
		    entityInput.HoveredEntity = targetEntity

		    INSN_181B59C97:
		    ulong local26 = 0

		    [instruction error - managed method being called is null]
		    entityInput.HoveredEntity = targetEntity
		else
		      = .
		    Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/AiMoveJob
	static System.Single GetCurrentGoalDistance(ProjectM.AiMove_Server& aiMoveServer)

		if (aiMoveServer.SeekOutwards != False)
		    System.Single goalDistanceInner = aiMoveServer.GoalDistanceInner
		    return goalDistanceInner
		endif
        
		System.Single goalDistanceOuter = aiMoveServer.GoalDistanceOuter
		return goalDistanceOuter



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveSystem_Server/AiMoveJob
	System.Boolean TryMoveToPositionOrEntity(ProjectM.AiMove_Server& aiMoveServer, ProjectM.EntityInput& entityInput, ProjectM.AiMove_Shared& aiMoveShared, Unity.Mathematics.float2 position, Unity.Mathematics.float2& targetPosition)

		System.Boolean boolean = ProjectM.AiMoveSystem_Server.TryGetTargetPositionFromPositionOrEntity()

		if (boolean != False)

		    System.Single single = Unity.Mathematics.math.length()

		    System.Single currentGoalDistance = ProjectM.AiMoveSystem_Server/AiMoveJob.GetCurrentGoalDistance(aiMoveServer) //(AiMove_Server& aiMoveServer)
		    ProjectM.AiMovePattern movePattern = aiMoveServer.MovePattern

		    if (movePattern != constant6)

		        if (movePattern == constant7)

		            if (aiMoveServer.IsSeekingGoalPosition != False)
		            else
		            endif
                    
		            currentGoalDistance = single

		            System.Single single2 = aiMoveServer.Evaluate()

		            System.Single single3 = aiMoveServer.Evaluate()
		            System.Single local24 =  * 5
		            single2 = single3
		            aiMoveServer.IsSeekingGoalPosition = False

		            if (1 == 0)
                        goto INSN_181B59834
                    endif

		            Unity.Mathematics.float2 float2 = Unity.Mathematics.math.normalize()

		            if (aiMoveServer.CircleClockwise == False)
                        goto INSN_181B597D8
                    endif

		            INSN_181B597D8:

		            if (single > currentGoalDistance)
                        goto INSN_181B597ED
                    endif

		            INSN_181B597ED:

		            Unity.Mathematics.float2 float22 = Unity.Mathematics.math.normalize()
		            entityInput.Movement = float22

		            if (aiMoveServer.IsSeekingGoalPosition == False)
                        goto INSN_181B59834
                    endif

		            if (aiMoveServer.SeekOutwards == False)
                        goto INSN_181B59867
                    endif

		            if (single > currentGoalDistance)
                        goto INSN_181B5986C
                    endif
		        endif
                
		        return True

		        INSN_181B59867:

		        if (constant19 <= constant20)
                    goto INSN_181B59834
                endif

		        INSN_181B5986C:
		        aiMoveServer.IsSeekingGoalPosition = False
		    endif
            

		    if (aiMoveServer.IsSeekingGoalPosition == False)
                goto INSN_181B5996A
            endif

		    if (aiMoveServer.SeekOutwards == False)
                goto INSN_181B59887
            endif

		    INSN_181B59887:

		    if (currentGoalDistance > single)
                goto INSN_181B59966
            endif
		    single = currentGoalDistance
		    currentGoalDistance = single

		    if (currentGoalDistance > 1.1754943508222875E-38)
                goto INSN_181B59944
            endif

		    INSN_181B59944:

		    if (aiMoveServer.SeekOutwards == False)
                goto INSN_181B59958
            endif

		    INSN_181B59958:
		    entityInput.Movement = constant34
		    entityInput. = constant34

		    INSN_181B59966:
		    aiMoveServer.IsSeekingGoalPosition = False

		    INSN_181B5996A:
		      = .
		    Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		endif
        
		  = .
		Unity.Mathematics.float2 zero2 = Unity.Mathematics.float2.zero


