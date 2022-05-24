Type: LimitedHingeJoint


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.LimitedHingeJoint
	System.Void UpdateAuto()

		base.UpdateAuto()

		if ( != 0)

		    Unity.Mathematics.RigidTransform worldFromB = .worldFromB
		    System.Single single = worldFromB.pos.z

		    Unity.Mathematics.RigidTransform rigidTransform = Unity.Mathematics.math.inverse()
		    System.Single single2 = rigidTransform.pos.z

		    Unity.Mathematics.RigidTransform worldFromA = .worldFromA
		    System.Single single3 = worldFromA.pos.z

		    Unity.Mathematics.RigidTransform rigidTransform2 = Unity.Mathematics.math.mul()
		    System.Single single4 = this.HingeAxisLocal.z
		      =  * .
		      =  * .
		    this.HingeAxisInConnectedEntity.z = local17
		    System.Single single5 = this.PerpendicularAxisLocal.z
		      =  * .
		      =  * .
		    this.PerpendicularAxisInConnectedEntity.z = local19
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.LimitedHingeJoint
	System.Void Create(Unity.Entities.EntityManager entityManager, GameObjectConversionSystem conversionSystem)

		this.UpdateAuto()
		ulong local3 = 0

		Unity.Entities.World local4 = conversionSystem.World

		Unity.Physics.Authoring.EndJointConversionSystem local5 = local4.GetOrCreateSystem<Unity.Physics.Authoring.EndJointConversionSystem>()
		ulong local6 = 0

		Unity.Physics.PhysicsConstrainedBodyPair local7 = .GetConstrainedBodyPair()
		ulong local8 = 0
		System.Int32 local9 = local7.EnableCollision
		System.Single local10 = this.HingeAxisLocal.z

		Unity.Mathematics.float3 local11 = Unity.Mathematics.math.normalize()
		ulong local12 = 0
		System.Single local13 = local11.z
		System.Single local14 = this.PerpendicularAxisLocal.z

		Unity.Mathematics.float3 local15 = Unity.Mathematics.math.normalize()
		ulong local16 = 0
		System.Single local17 = local15.z
		System.Single local18 = this.PositionLocal.z
		System.Single local19 = this.HingeAxisInConnectedEntity.z

		Unity.Mathematics.float3 local22 = Unity.Mathematics.math.normalize()
		ulong local23 = 0
		System.Single local24 = local22.z
		System.Single local25 = this.PerpendicularAxisInConnectedEntity.z

		Unity.Mathematics.float3 local26 = Unity.Mathematics.math.normalize()
		System.Single local27 = this.MaxAngle
		System.Single local28 = this.MinAngle
		ulong local29 = 0
		System.Single local30 = local26.z
		System.Single local31 = this.PositionInConnectedEntity.z

		[instruction error - managed method being called is null]
		ulong local32 = 0

		[instruction error - managed method being called is null]
		ulong local33 = 0
		System.Single local34 =  * 0.017453292
		System.Single local35 = local28 * 0.017453292

		[instruction error - managed method being called is null]

		Unity.Physics.PhysicsJoint local39 = Unity.Physics.PhysicsJoint.CreateLimitedHinge()
		  = local39.
		  = local39.
		Unity.Mathematics.float3 local41 = local39.m_BodyBFromJoint.Axis
		System.Single local42 = local39.m_BodyBFromJoint.PerpendicularAxis.y



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.LimitedHingeJoint
	System.Void .ctor()

		base..ctor()
		return


