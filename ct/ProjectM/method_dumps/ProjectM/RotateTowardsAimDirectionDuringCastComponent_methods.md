Type: RotateTowardsAimDirectionDuringCastComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsAimDirectionDuringCastComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Single manualDuration = this.ManualDuration
		System.Single minDegrees = this.MinDegrees
		ulong local7 = 0
		ProjectM.CurveReference curve = this.Curve
		System.Boolean excludePostCastDuration = this.ExcludePostCastDuration
		System.Boolean useManualDuration = this.UseManualDuration
		ProjectM.RotateDirectionType clockwise = this.Clockwise
		System.Boolean allowTargetRotationChangeDuringCast = this.AllowTargetRotationChangeDuringCast
		minDegrees = local6

		System.Boolean boolean = .AddComponentData<ProjectM.RotateTowardsAimDirectionDuringCastData>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RotateTowardsAimDirectionDuringCastComponent
	System.Void .ctor()
		this.ManualDuration = 1

		base..ctor()
		return


