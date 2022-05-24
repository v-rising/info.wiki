Type: FadeOutConversion


	Generated Pseudocode:

	Declaring Type: ProjectM.FadeOutConversion
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithNone<ProjectM.Presentation.CanFadeOutComponent>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		System.Int32 112 = 112
		  = entityQueryBuilder.
		  = entityQueryBuilder.

		..ctor(this, {'<OnUpdate>b__0_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<Unity.Physics.Authoring.PhysicsShapeAuthoring>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeOutConversion
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeOutConversion
	System.Void <OnUpdate>b__0_0(Unity.Entities.Entity entity, Unity.Physics.Authoring.PhysicsShapeAuthoring physicsShape)

		UnityEngine.GameObject gameObject = physicsShape.gameObject

		ProjectM.Presentation.CanFadeOutComponent componentInParent = ProjectM.GetComponentUtility.GetComponentInParent<ProjectM.Presentation.CanFadeOutComponent>(gameObject) //(GameObject gameObject)
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(componentInParent, local8) //(Object x, Object y)

		if (boolean != False)

		    Unity.Physics.Authoring.PhysicsMaterialTemplate materialTemplate = physicsShape.MaterialTemplate
		    ulong local13 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(materialTemplate, local13) //(Object x, Object y)

		    if (boolean2 != False)

		        Unity.Physics.Authoring.PhysicsMaterialTemplate materialTemplate2 = physicsShape.MaterialTemplate

		        Unity.Physics.Authoring.PhysicsCategoryTags belongsTo = .BelongsTo

		        if (belongsTo != 0)

		            Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(physicsShape) //(Component component)

		            Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		            System.Boolean boolean3 = .AddComponent<Unity.Physics.Authoring.FadeOutConversionTag>(primaryEntity) //(Entity entity)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FadeOutConversion
	System.Void OnCreateForCompiler()

		base..ctor()
		return


