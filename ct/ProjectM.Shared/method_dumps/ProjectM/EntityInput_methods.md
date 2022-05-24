Type: EntityInput


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityInput
	System.Boolean TryGetAimDirectionPlane(Unity.Mathematics.float3 playerPosition, Unity.Mathematics.float3& direction)
		System.Single single = this.AimPositionPlane.z
		System.Single single2 = playerPosition.z
		ulong local5 = 0
		direction.x = local5
		direction.z = local5
		return local5
		ulong local6 = 0
		System.Single single3 = this.AimPositionPlane.z

		if (single > 1.1754943508222875E-38)
		else
		endif
        
		direction.z = local6
		direction.y = 0
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityInput
	System.Void SetAllAimPositions(Unity.Mathematics.float3 pos)
		System.Single single = pos.z
		this.AimPosition.z = single
		this.AimPositionPlane.z = single
		this.ProjectileAimPosition.z = single
		return


