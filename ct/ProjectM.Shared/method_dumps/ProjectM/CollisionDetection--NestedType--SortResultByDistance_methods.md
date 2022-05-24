Type: SortResultByDistance


	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionDetection/SortResultByDistance
	System.Int32 Compare(ProjectM.CastResult x, ProjectM.CastResult y)
		System.Single distanceSquared = x.DistanceSquared

		System.Int32 int32 = .CompareTo(distanceSquared) //(Single value)
		return int32


