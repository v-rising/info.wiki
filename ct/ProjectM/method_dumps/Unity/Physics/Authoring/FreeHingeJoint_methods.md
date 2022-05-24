Type: FreeHingeJoint


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.FreeHingeJoint
	System.Void UpdateAuto()

		base.UpdateAuto()

		if ( != 0)

		    Unity.Mathematics.RigidTransform worldFromB = base.worldFromB

		    Unity.Mathematics.RigidTransform rigidTransform = Unity.Mathematics.math.inverse()

		    Unity.Mathematics.RigidTransform worldFromA = base.worldFromA

		    Unity.Mathematics.RigidTransform rigidTransform2 = Unity.Mathematics.math.mul()
		    System.Single single = this.HingeAxisLocal.z
		      =  * .
		      =  * .
		      =  * .
		      =  * .
		    this.HingeAxisInConnectedEntity.z = local15
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.FreeHingeJoint
	System.Void Create(Unity.Entities.EntityManager entityManager, GameObjectConversionSystem conversionSystem)
		ulong local3 = 0

		this.UpdateAuto()
		System.Single local4 = this.HingeAxisLocal.z
		ulong local5 = 0

		Unity.Physics.Math.CalculatePerpendicularNormalized()
		System.Single local6 = this.HingeAxisInConnectedEntity.z
		ulong local7 = 0

		Unity.Physics.Math.CalculatePerpendicularNormalized()
		ulong local8 = 0

		Unity.Entities.World local9 = conversionSystem.World

		Unity.Physics.Authoring.EndJointConversionSystem local10 = local9.GetOrCreateSystem<Unity.Physics.Authoring.EndJointConversionSystem>()
		ulong local11 = 0

		Unity.Physics.PhysicsConstrainedBodyPair local12 = .GetConstrainedBodyPair()
		ulong local13 = 0
		System.Int32 local14 = local12.EnableCollision
		System.Single local15 = this.HingeAxisLocal.z
		System.Single local16 = this.PositionLocal.z
		System.Single local18 = this.HingeAxisInConnectedEntity.z
		System.Single local21 = this.PositionInConnectedEntity.z

		Unity.Physics.PhysicsJoint local25 = Unity.Physics.PhysicsJoint.CreateHinge()
		  = local25.
		  = local25.
		Unity.Mathematics.float3 local27 = local25.m_BodyBFromJoint.Axis
		System.Single local28 = local25.m_BodyBFromJoint.PerpendicularAxis.y



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.FreeHingeJoint
	System.Void .ctor()

		base..ctor()
		return


