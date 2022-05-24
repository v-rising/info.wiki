Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity entity, Unity.Physics.Authoring.PhysicsBodyAuthoring physicsBody)
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(physicsBody, local4) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.Terrain.PhysicsStrippingConversionSystem <>4__this = this.<>4__this
		    System.Boolean serverStripping = this.serverStripping

		    UnityEngine.GameObject gameObject = physicsBody.gameObject

		    <>4__this.DeleteAllStackedStaticParentBodies(serverStripping, gameObject) //(Boolean serverStripping, GameObject gameObject)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__1(Unity.Entities.Entity entity, Unity.Physics.Authoring.PhysicsShapeAuthoring physicsShape)
		ProjectM.Terrain.PhysicsStrippingConversionSystem <>4__this = this.<>4__this
		System.Boolean serverStripping = this.serverStripping

		UnityEngine.GameObject gameObject = physicsShape.gameObject

		<>4__this.DeleteAllStackedStaticParentBodies(serverStripping, gameObject) //(Boolean serverStripping, GameObject gameObject)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.PhysicsStrippingConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__2(Unity.Entities.Entity entity, Unity.Physics.Authoring.PhysicsBodyAuthoring physicsBody)
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(physicsBody, local5) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.PhysicsStrippingConversionSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = .RemoveComponent<Unity.Physics.Authoring.PhysicsBodyAuthoring>(entity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()


