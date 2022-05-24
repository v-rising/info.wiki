Type: RagdollJoint


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.RagdollJoint
	System.Void UpgradeVersionIfNecessary()

		if (this.m_Version < 1)
		    System.Single minPerpendicularAngle = this.MinPerpendicularAngle
		    this.m_Version = 1
		    this.MinPerpendicularAngle = minPerpendicularAngle
		    System.Single maxPerpendicularAngle = this.MaxPerpendicularAngle
		    this.MaxPerpendicularAngle = maxPerpendicularAngle
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.RagdollJoint
	System.Void OnValidate()

		if (this.m_Version < 1)
		    System.Single minPerpendicularAngle = this.MinPerpendicularAngle
		    System.Single maxPerpendicularAngle = this.MaxPerpendicularAngle
		    this.m_Version = 1
		    this.MinPerpendicularAngle = minPerpendicularAngle
		    this.MaxPerpendicularAngle = maxPerpendicularAngle
		endif
        
		System.Single maxConeAngle = this.MaxConeAngle

		System.Boolean isNaN = System.Single.IsNaN(maxConeAngle) //(Single f)

		if (isNaN != False)
            goto INSN_1828FB99A
        endif

		if (maxConeAngle <= 180)
            goto INSN_1828FB99E
        endif

		INSN_1828FB99A:

		INSN_1828FB99E:

		System.Boolean isNaN2 = System.Single.IsNaN(180) //(Single f)
		ulong local9 = 0

		if (isNaN2 != False)
            goto INSN_1828FB9B4
        endif

		if (local9 <= 180)
            goto INSN_1828FB9B7
        endif

		INSN_1828FB9B4:
		ulong local10 = 0

		INSN_1828FB9B7:
		this.MaxConeAngle = local10
		System.Single maxPerpendicularAngle2 = this.MaxPerpendicularAngle

		System.Boolean isNaN3 = System.Single.IsNaN(maxPerpendicularAngle2) //(Single f)

		if (isNaN3 != False)
            goto INSN_1828FB9DA
        endif

		if (maxPerpendicularAngle2 <= 90)
            goto INSN_1828FB9DD
        endif

		INSN_1828FB9DA:

		INSN_1828FB9DD:

		System.Boolean isNaN4 = System.Single.IsNaN(90) //(Single f)

		if (isNaN4 != False)
            goto INSN_1828FB9FA
        endif

		INSN_1828FB9FA:
		this.MaxPerpendicularAngle = constant7
		System.Single minPerpendicularAngle2 = this.MinPerpendicularAngle

		System.Boolean isNaN5 = System.Single.IsNaN(minPerpendicularAngle2) //(Single f)

		if (isNaN5 != False)
            goto INSN_1828FBA21
        endif

		if (minPerpendicularAngle2 <= 90)
            goto INSN_1828FBA24
        endif

		INSN_1828FBA21:

		INSN_1828FBA24:

		System.Boolean isNaN6 = System.Single.IsNaN(90) //(Single f)

		if (isNaN6 != False)
            goto INSN_1828FBA38
        endif

		INSN_1828FBA38:
		System.Single maxPerpendicularAngle3 = this.MaxPerpendicularAngle
		this.MinPerpendicularAngle = constant7

		[instruction error - managed method being called is null]

		Unity.Physics.Math/FloatRange floatRange = .Sorted()
		this.MinPerpendicularAngle = floatRange
		this.MaxPerpendicularAngle = 0
		System.Single minTwistAngle = this.MinTwistAngle

		System.Boolean isNaN7 = System.Single.IsNaN(minTwistAngle) //(Single f)

		if (isNaN7 != False)
            goto INSN_1828FBAD1
        endif

		if (minTwistAngle <= 180)
            goto INSN_1828FBAD5
        endif

		INSN_1828FBAD1:

		INSN_1828FBAD5:

		System.Boolean isNaN8 = System.Single.IsNaN(180) //(Single f)

		if (isNaN8 != False)
            goto INSN_1828FBAF0
        endif

		INSN_1828FBAF0:
		this.MinTwistAngle = -180
		System.Single maxTwistAngle = this.MaxTwistAngle

		System.Boolean isNaN9 = System.Single.IsNaN(maxTwistAngle) //(Single f)

		if (isNaN9 != False)
            goto INSN_1828FBB17
        endif

		if (maxTwistAngle <= 180)
            goto INSN_1828FBB1B
        endif

		INSN_1828FBB17:

		INSN_1828FBB1B:

		System.Boolean isNaN10 = System.Single.IsNaN(180) //(Single f)

		if (isNaN10 != False)
            goto INSN_1828FBB2E
        endif

		INSN_1828FBB2E:
		System.Single minTwistAngle2 = this.MinTwistAngle
		this.MaxTwistAngle = -180

		if (minTwistAngle2 <= -180)
            goto INSN_1828FBBA1
        endif

		[instruction error - managed method being called is null]

		Unity.Physics.Math/FloatRange floatRange2 = .Sorted()
		this.MinTwistAngle = floatRange2
		this.MaxTwistAngle = 0

		INSN_1828FBBA1:
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.RagdollJoint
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
		    System.Single single4 = this.TwistAxisLocal.z
		      =  * .
		      =  * .
		    this.TwistAxisInConnectedEntity.z = local17
		    System.Single single5 = this.PerpendicularAxisLocal.z
		      =  * .
		      =  * .
		    this.PerpendicularAxisInConnectedEntity.z = local19
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.RagdollJoint
	System.Void Create(Unity.Entities.EntityManager entityManager, GameObjectConversionSystem conversionSystem)

		this.UpdateAuto()
		System.Single maxPerpendicularAngle = this.MaxPerpendicularAngle
		System.Single minPerpendicularAngle = this.MinPerpendicularAngle

		if (this.m_Version < 1)
		    this.m_Version = 1
		    this.MinPerpendicularAngle = minPerpendicularAngle
		    this.MaxPerpendicularAngle = maxPerpendicularAngle
		endif
        
		System.Single single = this.TwistAxisLocal.z
		ulong local11 = 0
		System.Single single2 = this.PerpendicularAxisLocal.z
		System.Single single3 = this.PositionLocal.z
		System.Single single4 = this.TwistAxisInConnectedEntity.z
		System.Single single5 = this.PositionInConnectedEntity.z

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		local23 = local15

		Unity.Physics.PhysicsJoint.CreateRagdoll()

		Unity.Entities.World world = conversionSystem.World

		Unity.Physics.Authoring.EndJointConversionSystem orCreateSystem = world.GetOrCreateSystem<Unity.Physics.Authoring.EndJointConversionSystem>()

		Unity.Physics.PhysicsConstrainedBodyPair constrainedBodyPair = .GetConstrainedBodyPair()
		System.Int32 1 = 1
		System.Int64 local35 = 2
		System.Int32 enableCollision = constrainedBodyPair.EnableCollision

		..ctor()
		local35.m_value = .ctor
		local35. = local18
		local35. = .ctor
		local35. = local18
		local35. = .ctor
		local35. = local18
		local35. = .ctor
		local35. = .ctor
		local35.m_value = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = constrainedBodyPair
		local35. = local38
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35.m_value = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = local38
		local35. = local39
		local35 += 204
		local35.m_value = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35.m_value = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = .ctor
		local35. = local39
		local35. = local40
		ulong local41 = 0

		orCreateSystem.CreateJointEntities()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.RagdollJoint
	System.Void .ctor()

		base..ctor()
		return


