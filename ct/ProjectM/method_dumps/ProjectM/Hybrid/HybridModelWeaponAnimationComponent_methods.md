Type: HybridModelWeaponAnimationComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelWeaponAnimationComponent
	System.Void AddComponent(Unity.Entities.World world, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Entities.Entity hybridEntity)

		Unity.Entities.EntityManager entityManager = world.EntityManager

		.AddComponentObject(hybridEntity, this) //(Entity entity, Object componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelWeaponAnimationComponent
	System.Void Reset()

		UnityEngine.Animator componentInChildren = base.GetComponentInChildren<UnityEngine.Animator>()
		this.Animator = componentInChildren



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.HybridModelWeaponAnimationComponent
	System.Void .ctor()

		base..ctor()
		return


