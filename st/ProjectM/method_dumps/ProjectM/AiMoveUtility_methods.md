Type: AiMoveUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveUtility
	static System.Boolean TryGetTargetPositionFromPath(ProjectM.AiMove_Shared& aiMoveShared, Unity.Mathematics.float2 position, System.Single speed, System.Single worldSpaceRadius, Unity.Mathematics.float2& targetPosition)

		if (aiMoveShared.HasWaypoint == False)

		    if (aiMoveShared.HasNextWaypoint == False)
		    else
		        Unity.Mathematics.int2 nextWaypoint = aiMoveShared.NextWaypoint

		        Unity.Mathematics.float2 float2 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld(nextWaypoint, worldSpaceRadius) //(int2 tile, Single worldSpaceRadius)
		    else

		        Unity.Mathematics.float2 float22 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()

		        System.Single single = Unity.Mathematics.math.distance()

		        if (speed < single)
		        else

		            if (aiMoveShared.HasNextWaypoint == False)
		            else
		                Unity.Mathematics.int2 nextWaypoint2 = aiMoveShared.NextWaypoint

		                Unity.Mathematics.float2 float23 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld(nextWaypoint2, worldSpaceRadius) //(int2 tile, Single worldSpaceRadius)
		            endif
                    
		        endif
                
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.AiMoveUtility
	static System.Void FollowPath(ProjectM.AiMove_Shared& aiMoveShared, ProjectM.EntityInput& entityInput, Unity.Mathematics.float3 position, System.Single speed, System.Single worldSpaceRadius)
		System.Single single = position.z

		if (aiMoveShared.HasWaypoint == False)

		    if (aiMoveShared.HasNextWaypoint != False)
		    else

		        Unity.Mathematics.float2 float2 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()

		        System.Single single2 = Unity.Mathematics.math.distance()

		        if (speed < single2)
		        else

		            if (aiMoveShared.HasNextWaypoint != False)
		            endif
                    
		            Unity.Mathematics.int2 nextWaypoint = aiMoveShared.NextWaypoint

		            Unity.Mathematics.float2 float22 = ProjectM.Pathfinding.PathfindingUtility.PathfindingTileToWorld()
		        endif
                
		        ulong local15 = 0

		        ProjectM.AiUtility.SetAimInputs()
		    else
		          = .
		        Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero
		    endif
            
		    return


