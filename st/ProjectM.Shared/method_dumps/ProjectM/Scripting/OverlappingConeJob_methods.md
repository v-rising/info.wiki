Type: OverlappingConeJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OverlappingConeJob
	System.Void Execute()
		System.Single single = this.Position.z
		System.Single single2 = this.Direction.z
		System.Single angle = this.Angle
		System.Int32 groupIndex = this.CollisionFilter.GroupIndex
		System.Boolean showDebugCasts = this.ShowDebugCasts
		System.Boolean debugOneShot = this.DebugOneShot

		System.Boolean boolean = ProjectM.Physics.Raycasting.ConeCast()
		return


