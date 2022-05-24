Type: PhysicsBugfixSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PhysicsBugfixSystem
	System.Void OnCreate()
		Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider> blobAssetReference = Unity.Physics.BoxCollider.Create()
		this._Collider = blobAssetReference

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.PersistenceV2/DontSaveEntity>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.PhysicsCollider>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()
		local7[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local7[3] = componentType4

		Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)
		this._Entity = entity

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		this.SetComponentData<Unity.Physics.PhysicsCollider>()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.SetComponentData<Unity.Physics.Systems.StaticPhysicsWorldBodyIndex>()

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		this.SetComponentData<Unity.Transforms.LocalToWorld>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PhysicsBugfixSystem
	System.Void OnDestroy()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity _Entity = this._Entity

		.DestroyEntity(_Entity) //(Entity entity)

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PhysicsBugfixSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PhysicsBugfixSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PhysicsBugfixSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


