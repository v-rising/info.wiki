Type: ProxyVFXPrefabComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyVFXPrefabComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		UnityEngine.Transform transform = base.transform

		UnityEngine.VFX.VisualEffect[] componentsInChildren = transform.GetComponentsInChildren<UnityEngine.VFX.VisualEffect>()

		if (componentsInChildren.Length != 0)

		    ProjectM.Presentation.ProxyVFXPrefab proxyVFXPrefab = ProjectM.Presentation.ProxyVFXPrefab.CopyFrom(componentsInChildren) //(VisualEffect[] visualEffects)

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.Presentation.ProxyVFXPrefab>(dstManager, entity, proxyVFXPrefab) //(EntityManager manager, Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyVFXPrefabComponent
	System.Void .ctor()

		base..ctor()
		return


