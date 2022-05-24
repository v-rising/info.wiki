Type: BallAndSocketJoint


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BallAndSocketJoint
	System.Void UpdateAuto()

		if (this.AutoSetConnected != False)
		    Unity.Physics.Authoring.PhysicsBodyAuthoring connectedBody = this.ConnectedBody
		    ulong local3 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(connectedBody, local3) //(Object x, Object y)

		    if (boolean != False)
		    else
		        Unity.Physics.Authoring.PhysicsBodyAuthoring connectedBody2 = this.ConnectedBody

		        UnityEngine.Transform transform = connectedBody2.transform

		        UnityEngine.Matrix4x4 localToWorldMatrix = connectedBody2.localToWorldMatrix
		        System.Single single = localToWorldMatrix.m01
		        System.Single single2 = localToWorldMatrix.m02

		        Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		        Unity.Mathematics.float4 float4 = float4x4.c1
		        Unity.Mathematics.float4 float42 = float4x4.c2

		        Unity.Mathematics.RigidTransform rigidTransform = Unity.Physics.Math.DecomposeRigidBodyTransform()
		    endif
            

		    Unity.Mathematics.RigidTransform rigidTransform2 = Unity.Mathematics.math.inverse()
		    System.Single single3 = rigidTransform2.pos.z

		    Unity.Physics.Authoring.PhysicsBodyAuthoring component = base.GetComponent<Unity.Physics.Authoring.PhysicsBodyAuthoring>()
		    ulong local28 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local28) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_181DD8BF0
            endif

		    INSN_181DD8BF0:

		    Unity.Physics.Authoring.PhysicsBodyAuthoring component2 = base.GetComponent<Unity.Physics.Authoring.PhysicsBodyAuthoring>()

		    UnityEngine.Transform transform2 = component2.transform

		    UnityEngine.Matrix4x4 localToWorldMatrix2 = component2.localToWorldMatrix
		    System.Single single4 = localToWorldMatrix2.m01
		    System.Single single5 = localToWorldMatrix2.m02

		    Unity.Mathematics.float4x4 float4x42 = Unity.Mathematics.float4x4.op_Implicit()
		    Unity.Mathematics.float4 float43 = float4x42.c1
		    Unity.Mathematics.float4 float44 = float4x42.c2

		    Unity.Mathematics.RigidTransform rigidTransform3 = Unity.Physics.Math.DecomposeRigidBodyTransform()
		    System.Single single6 = rigidTransform3.pos.z

		    Unity.Mathematics.RigidTransform rigidTransform4 = Unity.Mathematics.math.mul()
		    System.Single single7 = rigidTransform4.pos.z
		    System.Single single8 = this.PositionLocal.z
		      =  * .
		      =  * .
		      =  * .
		      =  * .
		    System.Single single9 = rigidTransform4.pos.z
		    this.PositionInConnectedEntity.z = single9
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BallAndSocketJoint
	System.Void Create(Unity.Entities.EntityManager entityManager, GameObjectConversionSystem conversionSystem)

		this.UpdateAuto()
		ulong local3 = 0

		Unity.Entities.World local4 = conversionSystem.World

		Unity.Physics.Authoring.EndJointConversionSystem local5 = local4.GetOrCreateSystem<Unity.Physics.Authoring.EndJointConversionSystem>()
		ulong local6 = 0

		Unity.Entities.Entity local7 = conversionSystem.GetPrimaryEntity(this) //(Component component)
		Unity.Physics.Authoring.PhysicsBodyAuthoring local8 = this.ConnectedBody
		ulong local9 = 0
		ulong local10 = 0

		System.Boolean local11 = UnityEngine.Object.op_Equality(local8, local10) //(Object x, Object y)

		if (local11 != False)
		    ulong local12 = 0

		    [instruction error - managed method being called is null]
		else
		    Unity.Physics.Authoring.PhysicsBodyAuthoring local13 = this.ConnectedBody
		    ulong local14 = 0

		    Unity.Entities.Entity local15 = conversionSystem.GetPrimaryEntity(local13) //(Component component)
		endif
        
		System.Boolean local16 = this.EnableCollision
		ulong local17 = 0
		ulong local18 = 0

		..ctor(local7, local15, local16) //(Entity entityA, Entity entityB, Boolean enableCollision)
		System.Single local19 = this.PositionInConnectedEntity.z
		ulong local20 = 0
		System.Single local21 = this.PositionLocal.z

		Unity.Physics.PhysicsJoint local22 = Unity.Physics.PhysicsJoint.CreateBallAndSocket()
		  = local22.
		  = local22.
		Unity.Mathematics.float3 local23 = local22.m_BodyBFromJoint.Axis
		System.Single local24 = local22.m_BodyBFromJoint.PerpendicularAxis.y



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BallAndSocketJoint
	System.Void .ctor()
		this.AutoSetConnected = True

		base..ctor()
		return


