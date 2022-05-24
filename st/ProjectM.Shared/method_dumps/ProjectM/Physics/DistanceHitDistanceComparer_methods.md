Type: DistanceHitDistanceComparer


	Generated Pseudocode:

	Declaring Type: ProjectM.Physics.DistanceHitDistanceComparer
	System.Int32 Compare(Unity.Physics.DistanceHit a, Unity.Physics.DistanceHit b)
		ulong local3 = 0

		System.Single fraction = a.Fraction

		System.Single fraction2 = b.Fraction

		System.Int32 int32 = .CompareTo(fraction2) //(Single value)
		return int32


