Type: BoxCastJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.BoxCastJob
	System.Void Execute()
		System.Single single = this.From.z
		System.Single single2 = this.To.z
		Unity.Mathematics.quaternion rotation = this.Rotation
		System.Single single3 = this.Size.z
		System.Int32 groupIndex = this.CollisionFilter.GroupIndex
		System.Boolean showDebugCasts = this.ShowDebugCasts
		System.Boolean debugOneShot = this.DebugOneShot

		System.Boolean boolean = ProjectM.Physics.Raycasting.BoxCast()
		return


