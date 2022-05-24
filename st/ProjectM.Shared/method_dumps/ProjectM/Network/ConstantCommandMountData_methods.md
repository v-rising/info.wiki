Type: ConstantCommandMountData


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ConstantCommandMountData
	static System.Void FromMounter(ProjectM.Mounter& mounter, ProjectM.Network.ConstantCommandMountData& result)
		System.UInt16 _Identifier = mounter.Acceleration._Identifier

		[instruction error - managed method being called is null]
		result.Acceleration = 
		System.Single deceleration = mounter.Deceleration
		result.Deceleration = deceleration
		System.UInt16 _Identifier2 = mounter.TurnRate._Identifier

		[instruction error - managed method being called is null]
		result.TurnRate = 
		System.Single maxSpeedReverse = mounter.MaxSpeedReverse
		result.MaxSpeedReverse = maxSpeedReverse
		System.Single degallopSpeedThreshold = mounter.DegallopSpeedThreshold
		result.DegallopSpeedThreshold = degallopSpeedThreshold
		System.Single destroyOnCollisionSpeedThreshold = mounter.DestroyOnCollisionSpeedThreshold
		result.DestroyOnCollisionSpeedThreshold = destroyOnCollisionSpeedThreshold
		System.Single maxAimAngle = mounter.MaxAimAngle
		result.MaxAimAngle = maxAimAngle
		ProjectM.CurveReference turnRatePerSpeedCurve = mounter.TurnRatePerSpeedCurve
		result.TurnRatePerSpeedCurve = turnRatePerSpeedCurve
		ProjectM.CurveReference frictionCurve = mounter.FrictionCurve
		result.FrictionCurve = frictionCurve
		return


