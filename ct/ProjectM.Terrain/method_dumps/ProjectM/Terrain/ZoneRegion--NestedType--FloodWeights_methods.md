Type: FloodWeights


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ZoneRegion/FloodWeights
	static ProjectM.Terrain.ZoneRegion/FloodWeights op_Multiply(ProjectM.Terrain.ZoneRegion/FloodWeights a, ProjectM.Terrain.ZoneRegion/FloodWeights b)
		System.Single local2 =  * b.CliffCollision
		System.Single local3 =  * b.Abyss
		System.Single local4 =  * b.Water
		local4 = local3
		local4 = local2
		a.Noise = local4
		return a



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.ZoneRegion/FloodWeights
	System.Single Sum()
		System.Single abyss = this.Abyss
		System.Single local2 =  * 0.3
		return abyss


