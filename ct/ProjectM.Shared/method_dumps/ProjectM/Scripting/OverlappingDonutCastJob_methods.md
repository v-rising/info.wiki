Type: OverlappingDonutCastJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.OverlappingDonutCastJob
	System.Void Execute()
		System.Single single = this.Position.z
		System.Int32 groupIndex = this.CollisionFilter.GroupIndex
		System.Boolean showDebugCasts = this.ShowDebugCasts
		System.Boolean debugOneShot = this.DebugOneShot

		System.Boolean boolean = ProjectM.Physics.Raycasting.OverlappingDonutCast()
		return


