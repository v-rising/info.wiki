Type: Critter


	Generated Pseudocode:

	Declaring Type: ProjectM.Critter
	System.Void Awake()

		UnityEngine.Animator componentInChildren = base.GetComponentInChildren<UnityEngine.Animator>()
		this.Animator = componentInChildren
		UnityEngine.Transform escapePoint = this.EscapePoint

		UnityEngine.Vector3 position = .position
		System.Single single = position.z
		this.GoalPoint.z = single

		System.Single single2 = UnityEngine.Random.Range()
		this.RestDuration = single2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Critter
	System.Void UpdateCritter()
		ulong local1 = 0

		if (this.Escape != local1)

		    if (this.Escape == local1)
		        System.Single escapeDelay = this.EscapeDelay
		        UnityEngine.Transform transformToMove = this.TransformToMove
		        System.Single single = this.GoalPoint.z
		        this.EscapeDelayTimer = escapeDelay

		        UnityEngine.Vector3 position = .position
		        System.Single single2 = position.z
		        escapeDelay = local2

		        System.Single magnitude = .magnitude
		        this.DistanceToEscapeTargetSnapshot = magnitude
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Critter
	System.Void OnDrawGizmosSelected()
		UnityEngine.Transform escapePoint = this.EscapePoint
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(escapePoint, local3) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.Color red = UnityEngine.Color.red

		    UnityEngine.Gizmos.set_color()

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Vector3 position = this.position

		    UnityEngine.Transform transform2 = base.transform

		    UnityEngine.Vector3 position2 = this.position

		    UnityEngine.Vector3 up = UnityEngine.Vector3.up
		    System.Single single = up.z

		    UnityEngine.Gizmos.DrawLine()
		    return
		endif
        
		ulong local22 = 0

		[instruction error - managed method being called is null]

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform3 = base.transform

		UnityEngine.Vector3 position3 = this.position
		UnityEngine.Transform escapePoint2 = this.EscapePoint

		UnityEngine.Vector3 position4 = this.position

		UnityEngine.Gizmos.DrawLine()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Critter
	System.Void .ctor()
		this.AnimationVelocity = 1
		this.BaseLayerAnimSpeedMultiplier = 1
		this.AnimSpeedMultiplier = 1
		this.RotationSpeed = 3
		this.MovementSpeed = 4
		this.GoalPositionRadiusAllowance = 0.3
		this.RestDurationMinMax = 1073741824
		this.RestDurationMinMax.y = 6
		this.TurnLayerIndex = 3
		this.MaxAngleThreshold = 10
		this.LayerLerpStepSize = 2
		this.AdditivePoseStrength = 1
		this.EscapeDelayTimer = 100

		base..ctor()
		return


