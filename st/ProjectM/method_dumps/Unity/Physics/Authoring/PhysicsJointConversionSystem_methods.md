Type: PhysicsJointConversionSystem


	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void CreateJoint(Unity.Physics.Authoring.BaseJoint joint)

		System.Boolean enabled = joint.enabled

		if (enabled != False)

		    Unity.Physics.Authoring.PhysicsBodyAuthoring localBody = joint.LocalBody

		    Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(localBody) //(Component component)
		    Unity.Physics.Authoring.PhysicsBodyAuthoring connectedBody = joint.ConnectedBody
		    joint.<EntityA>k__BackingField = primaryEntity
		    ulong local10 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(connectedBody, local10) //(Object x, Object y)

		    if (boolean != False)
		        ulong local12 = 0

		        System.Int64 workingSet = System.Environment.WorkingSet
		    else
		        Unity.Physics.Authoring.PhysicsBodyAuthoring connectedBody2 = joint.ConnectedBody

		        Unity.Entities.Entity primaryEntity2 = base.GetPrimaryEntity(connectedBody2) //(Component component)
		    endif
            
		    joint.<EntityB>k__BackingField = primaryEntity2

		    Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		    joint.Create(dstEntityManager, this) //(EntityManager entityManager, GameObjectConversionSystem conversionSystem)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<Unity.Physics.Authoring.BallAndSocketJoint>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		System.Int32 112 = 112
		  = entities2.

		..ctor(this, {'<OnUpdate>b__1_1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<Unity.Physics.Authoring.FreeHingeJoint>()

		Unity.Entities.EntityQueryBuilder entities3 = .Entities
		System.Int32 112 = 112
		  = entities3.
		  = entities3.
		  = entities3.
		  = entities3.

		..ctor(this, {'<OnUpdate>b__1_2' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<Unity.Physics.Authoring.LimitedHingeJoint>()

		Unity.Entities.EntityQueryBuilder entities4 = .Entities
		  = entities4.
		System.Int32 112 = 112
		  = entities4.
		  = entities4.
		  = entities4.

		..ctor(this, {'<OnUpdate>b__1_3' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<Unity.Physics.Authoring.RagdollJoint>()
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void <OnUpdate>b__1_0(Unity.Physics.Authoring.BallAndSocketJoint joint)

		Unity.Physics.Authoring.BallAndSocketJoint[] components = joint.GetComponents<Unity.Physics.Authoring.BallAndSocketJoint>()
		ulong local3 = 0
		System.Int32 length = components.Length

		if (local3 < length)
		    Unity.Physics.Authoring.BallAndSocketJoint ballAndSocketJoint = components[local3]

		    this.CreateJoint(ballAndSocketJoint) //(BaseJoint joint)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void <OnUpdate>b__1_1(Unity.Physics.Authoring.FreeHingeJoint joint)

		Unity.Physics.Authoring.FreeHingeJoint[] components = joint.GetComponents<Unity.Physics.Authoring.FreeHingeJoint>()
		ulong local3 = 0
		System.Int32 length = components.Length

		if (local3 < length)
		    Unity.Physics.Authoring.FreeHingeJoint freeHingeJoint = components[local3]

		    this.CreateJoint(freeHingeJoint) //(BaseJoint joint)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void <OnUpdate>b__1_2(Unity.Physics.Authoring.LimitedHingeJoint joint)

		Unity.Physics.Authoring.LimitedHingeJoint[] components = joint.GetComponents<Unity.Physics.Authoring.LimitedHingeJoint>()
		ulong local3 = 0
		System.Int32 length = components.Length

		if (local3 < length)
		    Unity.Physics.Authoring.LimitedHingeJoint limitedHingeJoint = components[local3]

		    this.CreateJoint(limitedHingeJoint) //(BaseJoint joint)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void <OnUpdate>b__1_3(Unity.Physics.Authoring.RagdollJoint joint)

		Unity.Physics.Authoring.RagdollJoint[] components = joint.GetComponents<Unity.Physics.Authoring.RagdollJoint>()
		ulong local3 = 0
		System.Int32 length = components.Length

		if (local3 < length)
		    Unity.Physics.Authoring.RagdollJoint ragdollJoint = components[local3]

		    this.CreateJoint(ragdollJoint) //(BaseJoint joint)
		    local3 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: Unity.Physics.Authoring.PhysicsJointConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


