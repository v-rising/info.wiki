Type: BaseBodyPairConnector


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	Unity.Physics.Authoring.PhysicsBodyAuthoring get_LocalBody()

		Unity.Physics.Authoring.PhysicsBodyAuthoring component = base.GetComponent<Unity.Physics.Authoring.PhysicsBodyAuthoring>()
		return component



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	Unity.Mathematics.RigidTransform get_worldFromA()

		Unity.Physics.Authoring.PhysicsBodyAuthoring component = il2cppMethodInfo.GetComponent<Unity.Physics.Authoring.PhysicsBodyAuthoring>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local3) //(Object x, Object y)

		if (boolean != False)
		else

		    Unity.Physics.Authoring.PhysicsBodyAuthoring component2 = il2cppMethodInfo.GetComponent<Unity.Physics.Authoring.PhysicsBodyAuthoring>()

		    UnityEngine.Transform transform = component2.transform

		    UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		    System.Single single = localToWorldMatrix.m01
		    System.Single single2 = localToWorldMatrix.m02
		    System.Single single3 = localToWorldMatrix.m03

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		    Unity.Mathematics.float4 float4 = float4x4.c1
		    Unity.Mathematics.float4 float42 = float4x4.c2
		    Unity.Mathematics.float4 float43 = float4x4.c3

		    Unity.Mathematics.RigidTransform rigidTransform = Unity.Physics.Math.DecomposeRigidBodyTransform()
		endif
        
		System.Single single4 = rigidTransform.pos.z
		this. = constant41
		this.ConnectedBody = single4
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	Unity.Mathematics.RigidTransform get_worldFromB()

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		else

		    UnityEngine.Transform transform = .transform

		    UnityEngine.Matrix4x4 localToWorldMatrix = .localToWorldMatrix
		    System.Single single = localToWorldMatrix.m01
		    System.Single single2 = localToWorldMatrix.m02
		    System.Single single3 = localToWorldMatrix.m03

		    Unity.Mathematics.float4x4 float4x4 = Unity.Mathematics.float4x4.op_Implicit()
		    Unity.Mathematics.float4 float4 = float4x4.c1
		    Unity.Mathematics.float4 float42 = float4x4.c2
		    Unity.Mathematics.float4 float43 = float4x4.c3

		    Unity.Mathematics.RigidTransform rigidTransform = Unity.Physics.Math.DecomposeRigidBodyTransform()
		endif
        
		System.Single single4 = rigidTransform.pos.z
		this. = constant35
		this.ConnectedBody = single4
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	Unity.Entities.Entity get_EntityA()
		Unity.Entities.Entity EntityA = this.<EntityA>k__BackingField
		return EntityA



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	System.Void set_EntityA(Unity.Entities.Entity value)
		this.<EntityA>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	Unity.Entities.Entity get_EntityB()
		Unity.Entities.Entity EntityB = this.<EntityB>k__BackingField
		return EntityB



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	System.Void set_EntityB(Unity.Entities.Entity value)
		this.<EntityB>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	System.Void OnEnable()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.BaseBodyPairConnector
	System.Void .ctor()

		base..ctor()
		return


