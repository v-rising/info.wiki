Type: EntityAimData


	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAimData
	System.Boolean TryGetAimDirection(Unity.Mathematics.float3 playerPosition, Unity.Mathematics.float3& direction)
		System.Single single = playerPosition.z
		  = this.
		  = this.
		ulong local4 = 0
		direction.x = local4
		direction.z = local4
		return local4
		ulong local5 = 0
		  = this.
		direction.z = local10
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAimData
	System.Boolean TryGetAimDirectionProjectile(Unity.Mathematics.float3 playerPosition, Unity.Mathematics.float3& direction)
		System.Single single = playerPosition.z
		ulong local7 = 0
		direction.x = local7
		direction.z = local7
		return local7
		System.Single single2 = this.ProjectileAimPosition.z
		direction.z = single2
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.EntityAimData
	System.Boolean TryGetAimDirectionPlane(Unity.Mathematics.float3 playerPosition, Unity.Mathematics.float3& direction)
		System.Single single = playerPosition.z
		System.Single single2 = this.AimPositionPlane.z
		ulong local7 = 0
		direction.x = local7
		direction.z = local7
		return local7
		ulong local8 = 0
		System.Single single3 = this.AimPositionPlane.z

		if (single2 > 1.1754943508222875E-38)
		else
		endif
        
		direction.z = local8
		return True


