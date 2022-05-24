Type: CollisionRadiusComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionRadiusComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		System.Boolean boolean = .AddComponentData<ProjectM.CollisionRadius>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionRadiusComponent
	System.Void OnDrawGizmosSelected()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Gizmos.DrawWireSphere()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CollisionRadiusComponent
	System.Void .ctor()
		this.Radius = 0.5

		base..ctor()
		return


