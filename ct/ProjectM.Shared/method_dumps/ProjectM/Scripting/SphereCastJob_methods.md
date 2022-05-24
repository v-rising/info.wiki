Type: SphereCastJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.SphereCastJob
	System.Void Execute()
		System.Single single = this.From.z
		System.Single single2 = this.To.z
		System.Int32 groupIndex = this.CollisionFilter.GroupIndex
		System.Boolean showDebugCasts = this.ShowDebugCasts
		System.Boolean debugOneShot = this.DebugOneShot

		System.Boolean boolean = ProjectM.Physics.Raycasting.SphereCast()
		return


