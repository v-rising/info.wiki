Type: VisionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.VisionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()
		System.UInt16 _Identifier = modifiableFloat._Identifier

		ProjectM.ModifiableBool modifiableBool = ProjectM.ModifiableBool.Create()

		System.Boolean boolean = .AddComponentData<ProjectM.Vision>()

		Unity.Entities.DynamicBuffer`1<ProjectM.EntitiesInView_Server> dynamicBuffer = .AddBuffer<ProjectM.EntitiesInView_Server>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VisionComponent
	System.Void OnDrawGizmosSelected()

		UnityEngine.Color red = UnityEngine.Color.red

		UnityEngine.Gizmos.set_color()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 position = .position
		System.Single single = position.z

		UnityEngine.Gizmos.DrawWireSphere()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VisionComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Vision>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VisionComponent
	System.Void .ctor()
		this.Range = 20

		base..ctor()
		return


